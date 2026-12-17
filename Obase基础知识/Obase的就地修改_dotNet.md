Obase的对象集(ObjectSet)除提供查询外,还提供一组"就地修改"方法.这些方法直接在数据源上执行UPDATE或DELETE,不需要先把对象查询到上下文中,也不经过对象跟踪和SaveChanges.本文介绍这四个方法:Delete、RemoveDirectly、SetAttributes和IncreaseAttributes.

需要先区分三个容易混淆的概念:

- 标记删除:调用上下文或对象集的Remove,只把对象标记为删除,保存时才执行DELETE;
- 普通修改:查询或附加对象后修改属性,由SaveChanges生成UPDATE;
- 就地修改:调用对象集的修改方法,立即生成并执行Sql,不查询、不跟踪、不等待SaveChanges.

## 方法一览

| 方法 | 生成的Sql | 用途 | 返回值 |
|---|---|---|---|
| Delete(筛选条件) | DELETE | 立即删除符合条件的行 | 受影响行数 |
| RemoveDirectly(筛选条件) | DELETE | Delete的别名,用于与标记删除的Remove区分 | 受影响行数 |
| SetAttributes(键值对,筛选条件) | UPDATE ... SET ... | 立即把指定属性设置为新值 | 受影响行数 |
| IncreaseAttributes(键值对,筛选条件) | UPDATE ... SET 字段=字段+增量 | 立即把指定属性增加一个增量 | 受影响行数 |

筛选条件为null时,四个方法都直接返回0,不执行Sql.

## 立即删除

```csharp
var affected = context.CreateSet<Article>().Delete(p => p.CategoryId == 3);

//与Delete完全相同,只是名称上强调这是"就地"删除
var affected2 = context.CreateSet<Article>().RemoveDirectly(p => p.Code == "A0001");
```

Delete直接生成DELETE语句,不会先查询对象;也不会探测关联对象,不会处理集合中的关联、伴随对象或隐式关联表.如果数据源中有外键约束,需要调用方自己保证删除顺序.

## 立即设值

```csharp
var affected = context.CreateSet<Article>().SetAttributes(
[
    new KeyValuePair<string, object>("Title", "新标题"),
    new KeyValuePair<string, object>("CategoryId", 2)
],
p => p.Code == "A0001");
```

- 键可以是属性名称,也可以是ToField配置的映射字段名称;
- 不允许修改自增主键,否则抛出异常;
- 值由属性类型决定如何参数化,与单条保存路径使用同一套字段设值器;
- 一次调用可以同时设置多个属性,生成一条UPDATE语句.

## 立即增加

```csharp
var affected = context.CreateSet<Article>().IncreaseAttributes(
[
    new KeyValuePair<string, object>("ViewCount", 1)
],
p => p.Code == "A0001");
```

- 生成形如`字段 = 字段 + 参数`的UPDATE,增量以参数形式传入,不做字符串拼接;
- 属性必须是数值等值类型(含可空值类型),非值类型会抛出异常;
- 不允许对自增主键做增量;
- 键同样可以是属性名称或映射字段名称.

## 与标记删除、普通修改的区别

| 对比项 | 标记删除Remove | 普通修改(改属性+SaveChanges) | 就地修改方法 |
|---|---|---|---|
| 是否先查询对象 | 是,对象必须在上下文中 | 是 | 否 |
| 对象跟踪 | 参与 | 参与 | 不参与 |
| 执行时机 | SaveChanges时 | SaveChanges时 | 调用时立即执行 |
| 生成的Sql | DELETE | UPDATE | DELETE或UPDATE |
| 对象变更通知 | 有 | 有 | 无对象变更通知,有直接修改通知 |
| 并发冲突处理 | 参与 | 参与 | 不参与 |
| 上下文中已加载的对象 | 保存后移出上下文 | 随跟踪同步 | 不会刷新,需要重新查询 |
| 关联对象 | 按模型处理聚合端 | 可维护关联 | 不探测、不处理关联 |

## 执行与事务

- 就地修改立即访问数据源;如果类型分布在多个数据源,会逐个数据源执行,需要时在内部开启事务;
- 外层通过BeginTransaction开启事务时,就地修改共享该事务,可以与其他保存操作一起提交或回滚;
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
- 逻辑删除是查询层的过滤,就地Delete执行的是物理删除;需要逻辑删除时使用逻辑删除扩展;
- 批量导入与就地修改无关,批量导入的详细用法见[Obase的批量导入](./Obase的批量导入_dotNet.md).
