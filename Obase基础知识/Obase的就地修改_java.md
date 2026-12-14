Obase的对象集(ObjectSet)除提供查询外,还提供一组"就地修改"方法.这些方法直接在数据源上执行UPDATE或DELETE,不需要先把对象查询到上下文中,也不经过对象跟踪和saveChanges.本文介绍这四个方法:delete、removeDirectly、setAttributes和increaseAttributes.

需要先区分三个容易混淆的概念:

- 标记删除:调用上下文或对象集的remove,只把对象标记为删除,保存时才执行DELETE;
- 普通修改:查询或附加对象后修改属性,由saveChanges生成UPDATE;
- 就地修改:调用对象集的修改方法,立即生成并执行Sql,不查询、不跟踪、不等待saveChanges.

## 方法一览

| 方法 | 生成的Sql | 用途 | 返回值 |
|---|---|---|---|
| delete(筛选条件,类型) | DELETE | 立即删除符合条件的行 | 受影响行数 |
| removeDirectly(筛选条件,类型) | DELETE | delete的别名,用于与标记删除的remove区分 | 受影响行数 |
| setAttributes(键值对,筛选条件,类型) | UPDATE ... SET ... | 立即把指定属性设置为新值 | 受影响行数 |
| increaseAttributes(键值对,筛选条件,类型) | UPDATE ... SET 字段=字段+增量 | 立即把指定属性增加一个增量 | 受影响行数 |

筛选条件为空时,四个方法都直接返回0,不执行Sql.

## 立即删除

```java
int affected = context.createSet(Article.class)
        .delete(p -> p.getCategoryId() == 3, Article.class);

//与delete完全相同,只是名称上强调这是"就地"删除
int affected2 = context.createSet(Article.class)
        .removeDirectly(p -> p.getCode().equals("A0001"), Article.class);
```

delete直接生成DELETE语句,不会先查询对象;也不会探测关联对象,不会处理集合中的关联、伴随对象或隐式关联表.如果数据源中有外键约束,需要调用方自己保证删除顺序.

## 立即设值

```java
Map<String, Object> newValues = new LinkedHashMap<>();
newValues.put("title", "新标题");
newValues.put("categoryId", 2);

int affected = context.createSet(Article.class)
        .setAttributes(newValues, p -> p.getCode().equals("A0001"), Article.class);
```

- 键可以是属性名称,也可以是toField配置的映射字段名称;
- 不允许修改自增主键,否则抛出异常;
- 值由属性类型决定如何参数化,与单条保存路径使用同一套字段设值器;
- 一次调用可以同时设置多个属性,生成一条UPDATE语句.

## 立即增加

```java
Map<String, Object> increaseValues = new LinkedHashMap<>();
increaseValues.put("viewCount", 1);

int affected = context.createSet(Article.class)
        .increaseAttributes(increaseValues, p -> p.getCode().equals("A0001"), Article.class);
```

- 生成形如`字段 = 字段 + 参数`的UPDATE,增量以参数形式传入,不做字符串拼接;
- 属性必须是原生类型或包装类型,非数值类型会抛出异常;
- 不允许对自增主键做增量;
- 键同样可以是属性名称或映射字段名称.

## 与标记删除、普通修改的区别

| 对比项 | 标记删除remove | 普通修改(改属性+saveChanges) | 就地修改方法 |
|---|---|---|---|
| 是否先查询对象 | 是,对象必须在上下文中 | 是 | 否 |
| 对象跟踪 | 参与 | 参与 | 不参与 |
| 执行时机 | saveChanges时 | saveChanges时 | 调用时立即执行 |
| 生成的Sql | DELETE | UPDATE | DELETE或UPDATE |
| 对象变更通知 | 有 | 有 | 无对象变更通知,有直接修改通知 |
| 并发冲突处理 | 参与 | 参与 | 不参与 |
| 上下文中已加载的对象 | 保存后移出上下文 | 随跟踪同步 | 不会刷新,需要重新查询 |
| 关联对象 | 按模型处理聚合端 | 可维护关联 | 不探测、不处理关联 |

## 执行与事务

- 就地修改立即访问数据源;如果类型分布在多个数据源,会逐个数据源执行,需要时在内部开启事务;
- 外层通过beginTransaction开启事务时,就地修改共享该事务,可以与其他保存操作一起提交或回滚;
- 返回值为受影响的行数,可用于判断条件是否命中;
- 没有命中任何行时,DELETE或UPDATE的影响行数为0.

## 变更通知

如果注册了对象更改通知模块,就地修改会触发直接修改通知(DirectlyChangingNotice),包含变更类型(Update/Delete)、新值和筛选条件;它不会触发对象更改通知(ObjectChangeNotice),因为后者依赖对象跟踪和保存单元事件.订阅方需要同时处理这两类通知,才能覆盖所有修改来源.

## 适用场景与注意事项

适合的场景:

- 按条件批量更新或删除大量数据,不希望把对象加载到内存;
- 只需要修改某几个字段,不需要触发对象跟踪与并发策略;
- 计数、库存等字段的自增;
- 与事务配合,保证多条就地修改的原子性.

注意事项:

- 就地修改立即执行且不可撤销,建议先用查询确认筛选条件;
- 不会同步上下文中已加载的对象,需要重新查询刷新;
- 不检查关联关系,外键约束和关联表需要调用方自行维护;
- 逻辑删除是查询层的过滤,就地delete执行的是物理删除;需要逻辑删除时使用逻辑删除扩展;
- 批量导入与就地修改无关,批量导入的详细用法见[Obase的批量导入](./Obase的批量导入_java.md).
