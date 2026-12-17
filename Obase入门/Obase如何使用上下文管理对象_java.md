Obase的对象上下文负责对象的创建、查询、跟踪和保存,是使用Obase时接触最多的类型.本文介绍如何通过上下文管理对象,包括附加新对象、查询旧对象、标记删除、保存更改、批量导入和就地修改.对象仓、对象状态与变更探测等内部机制,可以参考[Obase的对象管理](../Obase基础知识/Obase的对象管理_java.md).

## 附加新对象

新创建的对象需要先附加(attach)到上下文,saveChanges时才会写入数据源:

```java
Class clazz = new Class();
clazz.setName("一班");
context.attach(clazz);
context.saveChanges();
```

也可以使用对象集(通过上下文的createSet方法获得)提供的attach和create方法:

```java
ObjectSet<Class> set = context.createSet(Class.class);

//附加已有实例
Class c1 = new Class();
c1.setName("二班");
set.attach(c1);

//按模型配置的构造函数创建实例并附加
Class c2 = set.create(Class.class);
c2.setName("三班");
```

附加的内部机制:

- 上下文为每个被附加的对象建立一个对象仓(ObjectHouse),记录对象、对象类型和对象状态.新对象的状态为Added,同时进入新对象集合;
- 同一实例重复附加不会重复建立对象仓;
- attach只处理传入的对象本身,不会查询或附加它的关联对象,也不会触发延迟加载;对象上的关联引用如果指向尚未附加或查询的对象,需要自行处理;
- saveChanges时,新对象按拓扑顺序插入,单条保存路径会把自增主键回填到对象上.

## 查询旧对象

通过createSet方法获得ObjectSet,再使用查询方法获取数据源中的对象:

```java
ObjectSet<Class> set = context.createSet(Class.class);

List<Class> list = set.filter(p -> p.getName().contains("班")).sorted(p -> p.getClassId()).toList();
Class one = set.findFirst(p -> p.getClassId() == 1).orElse(null);
```

查询执行时:

- Obase会把可以映射的查询翻译为Sql并在数据源执行,无法映射的部分由内存中的补充执行完成.哪些方法可以映射为原生Sql,可以参考[Obase的查询和原生Sql映射](../Obase基础知识/Obase的查询和原生Sql映射_java.md);
- 查询得到的对象以"旧对象"身份附加到上下文:进入旧对象集合,初始状态为Unchanged,同时记录属性快照(对象实现了介入者接口时改用介入者监视属性修改);
- 同一标识的对象在上下文中只保留一个实例,后续查询会复用该实例并合并数据;
- include方法和延迟加载会把关联对象一并读取并附加到上下文;
- 因为旧对象参与跟踪,修改它们的属性后调用saveChanges,变更探测能够识别出修改.

## 标记删除

上下文和对象集的remove方法用于标记删除:

```java
//从上下文删除
context.remove(clazz);

//从对象集删除 等价于context.remove
context.createSet(Class.class).remove(clazz);
```

标记删除的行为:

- remove只把对象状态标记为Deleted,并不会立刻执行Sql;真正删除发生在下一次saveChanges;
- 对象必须已经在上下文中(通过附加或查询得到),对不在上下文中的对象调用remove不执行任何操作;
- 删除关联型对象时,框架会按模型配置处理聚合端的级联删除;
- 标记删除的对象仍参与对象跟踪,保存时会按模型中的关联配置处理关联端.

## 保存更改

saveChanges负责把上下文中的变化写入数据源,执行顺序为:

1. 变更探测:比较属性快照或介入者记录的修改,并探测关联引用的变化;
2. 对象分类:区分新增、修改、删除以及伴随对象;
3. 执行保存:按拓扑顺序处理新增、修改和删除;
4. 对象仓迁移:新增对象转为旧对象,接受变更并重新建立属性快照;
5. 6.6.0起,最后执行已登记的批量导入.

跟踪机制对各类对象的影响:

- 通过attach、create附加的对象和查询得到的对象会被跟踪,后续修改会在saveChanges时被探测;
- 批量导入的对象不被跟踪,因此重复调用saveChanges不会重复插入,也不能用remove标记删除,需要删除时使用ObjectSet的delete方法;
- 就地修改不经过跟踪,方法调用时直接执行Sql;
- 未被修改的对象不会在saveChanges时产生任何Sql,重复调用saveChanges不会重复保存.

## 批量导入

对象集和上下文都提供批量导入入口,它只登记对象,在saveChanges时统一执行:

```java
context.createSet(Class.class).insertRange(classes);
context.saveChanges();
```

批量导入与attach的区别:

- attach会让对象参与对象跟踪,保存时逐个对象生成Sql;批量导入不跟踪对象,把多行合并为少量INSERT语句,适合一次性导入大量数据;
- 批量导入不探测关联对象,也不处理隐式关联(中间表);导入的数据如果存在父子关联,需要按批量导入文档中的两阶段写法处理;
- 批量导入写入后的对象不能再次attach,也不能用remove标记删除;
- 需要自增主键时,可以通过identityRetrieval选项回填.

批量导入的详细用法、自增主键回填和父子关联写法,可以参考[Obase的批量导入](../Obase基础知识/Obase的批量导入_java.md).

## 就地修改

ObjectSet提供了四个就地修改方法,它们直接生成并执行Sql,不查询对象,也不经过对象跟踪和变更探测:

- delete(筛选条件,类型):立即删除符合条件的行,返回受影响行数;
- removeDirectly(筛选条件,类型):delete的别名,保留此名称是为了与标记删除的remove相区分;
- setAttributes(键值对,筛选条件,类型):立即更新指定属性的值;键可以是属性名称,也可以是toField配置的映射字段名称;不允许修改自增主键;
- increaseAttributes(键值对,筛选条件,类型):立即执行"字段=字段+增量"的更新;属性必须是值类型(含包装类型),不允许对自增主键做增量.

它们与标记删除、普通修改的区别:

- remove是标记删除,对象必须已在上下文中,Sql在saveChanges时才执行,参与对象跟踪和对象变更通知;
- delete和removeDirectly立即执行,不要求对象已在上下文中,不参与对象跟踪,也不会产生新增、修改、删除的对象变更通知;
- 普通修改是先查询或附加对象,再修改属性,由saveChanges生成UPDATE;它参与变更探测、并发处理策略和对象变更通知;
- setAttributes和increaseAttributes直接执行UPDATE,不经过变更探测与并发处理策略,也不会刷新上下文中已加载的对象;如果注册了变更通知模块,它们会触发直接修改通知.

就地修改的完整说明、与标记删除和普通修改的对比以及事务行为,可以参考[Obase的就地修改](../Obase基础知识/Obase的就地修改_java.md).
