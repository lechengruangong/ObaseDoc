对象管理指对象上下文对对象生命周期的管理,包括对象如何被附加到上下文、如何被跟踪、如何被标记删除以及如何保存到数据源.本文介绍attach、remove和saveChanges三个操作的内部机制与行为细节;使用层面的示例可以参考[Obase如何使用上下文管理对象](../Obase入门/Obase如何使用上下文管理对象_java.md).

## 对象仓与对象状态

对象上下文为每个被跟踪的对象建立一个对象仓(ObjectHouse),记录对象实例、对象类型、对象标识、当前状态、是否根对象以及属性快照.

对象状态共有四种:

| 状态 | 含义 |
|---|---|
| Unchanged | 未修改,查询得到或保存成功后的状态 |
| Added | 新增,已附加但尚未保存 |
| Modified | 已修改,变更探测时发现属性或关联引用发生变化 |
| Deleted | 已标记删除,等待保存时删除 |

上下文用三个集合保存这些对象仓:

- 对象仓集合:所有被跟踪对象的对象仓;
- 新对象集合:以对象实例为键,保存新增对象的对象仓;
- 旧对象集合:以对象标识为键,保存已存在于数据源的对象.

旧对象集合以标识为键,因此同一标识在上下文中只保留一个实例:再次查询或按旧对象附加同一行时会复用已有实例并合并数据.

属性的修改通过两种方式跟踪:对象实现IIntervene接口时(通常是模型生成的代理对象),由对象仓作为介入者直接记录属性修改;普通对象则在成为旧对象时建立属性快照,saveChanges时逐属性比较当前值与快照值.

## 附加对象 Attach

附加的入口有三个:上下文的attach方法、对象集的attach方法以及对象集的create方法.三者最终都会把对象放入对象仓:

```java
Article article = new Article();
article.setCode("A0001");
article.setTitle("标题");

//直接附加已有实例
context.attach(article);

//通过对象集附加
context.createSet(Article.class).attach(article);

//创建并附加(使用模型配置的构造函数)
Article another = context.createSet(Article.class).create(Article.class);
```

附加新对象时:

- 对象仓状态置为Added,对象加入新对象集合与对象仓集合;
- 自增主键的标识暂时为空,保存成功后再回填并写入对象仓的标识;
- 对象实现了IIntervene时注册介入者;新对象按整体插入,不需要建立属性快照;
- attach只处理传入的对象本身,不会遍历、查询或附加它的关联对象,也不会触发延迟加载;
- 同一实例重复附加不会重复建立对象仓;对象若已作为旧对象存在于上下文中,则按标识复用已有对象仓.

附加只是把对象交给上下文管理,不会访问数据源;真正写入发生在saveChanges.

## 标记删除 Remove

上下文的remove和对象集的remove都会把对象标记为删除:

```java
context.remove(article);
context.createSet(Article.class).remove(article);
```

内部处理:

- 对象必须在上下文中(通过附加或查询得到),否则remove不执行任何操作;
- 对象仓状态置为Deleted,对象从"保留"变为"待删除";
- 如果对象是关联型,会级联把聚合端的关联端对象一并标记删除;端对象尚未附加时先附加再标记;
- remove只设置状态,不生成Sql;DELETE语句在saveChanges的删除阶段执行;
- 保存成功后,被删除对象的对象仓从上下文中移除,再次saveChanges不会重复删除.

标记删除执行的是物理删除;需要逻辑删除时使用逻辑删除扩展,两者的区别见[Obase如何配置逻辑删除](../Obase进阶使用/Obase如何配置逻辑删除_java.md).

## 保存更改 SaveChanges

saveChanges把上下文中的变化写入数据源,依次执行以下阶段:

1. 变更探测:从根对象出发探测关联引用的变化;对每个状态为Unchanged的对象仓比较属性快照(或读取介入者记录的修改),把有变化的对象置为Modified;
2. 对象分类:把对象仓分为新增、修改、删除以及伴随对象;
3. 执行保存:按对象之间的依赖关系生成拓扑顺序,新增执行INSERT、修改执行UPDATE、删除执行DELETE;过程中应用配置的并发冲突处理策略,并在每个映射单元前后触发保存管道事件(多租户、更改通知等模块在此介入);
4. 对象仓迁移:新增对象在标识回填后转为旧对象,被删除对象移出上下文;未被删除的对象接受更改,状态回到Unchanged并重新建立属性快照;
5. 6.6.0起,最后执行已登记的批量导入.

需要注意:

- 没有变化时,saveChanges不会生成保存Sql,只做必要的收尾;
- 保存失败时事务回滚,但上下文中对象的状态不会被重置,修正问题后可以再次调用saveChanges;
- 外层通过beginTransaction开启事务时,saveChanges共享该事务;没有外层事务时,保存过程内部开启事务;
- 批量导入的对象和就地修改的对象不参与上述变更探测,分别见[Obase的批量导入](./Obase的批量导入_java.md)和入门文档中的就地修改一节;
- 并发冲突(版本冲突、重复创建、更新幻影)在保存阶段按模型配置的策略处理,可以参考[Obase如何配置并发处理策略](../Obase进阶使用/Obase如何配置并发处理策略_java.md).

## 状态流转示例

```java
Article article = new Article();
article.setCode("A0001");                   //尚未被上下文跟踪
context.attach(article);                    //Added
context.saveChanges();                      //保存后 Unchanged

article.setTitle("新标题");                  //属性已改,状态仍是Unchanged
context.saveChanges();                      //变更探测置为Modified并执行UPDATE,随后回到Unchanged

context.remove(article);                    //Deleted
context.saveChanges();                      //执行DELETE并从上下文移除
```

修改属性不会立刻把状态改为Modified,而是在下一次saveChanges的变更探测阶段统一判定;这也是为什么修改对象后必须调用saveChanges才会生效.
