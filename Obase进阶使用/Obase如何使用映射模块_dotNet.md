在Obase中,有四条映射管道分别提供了若干的事件,这些事件会在特定的时机被触发并抛出事件数据,通过这些事件数据可以实现对特定过程中某些节点的Obase对象的查看和修改.

这四条管道分别是:

- “保存”管道,提供了如开始保存BeginSaving事件,开始保存映射单元BeginSavingUnit事件,执行Sql语句前PreExecuteCommand事件,执行Sql语句后PostExecuteCommand事件等保存相关的事件.
- "删除"管道,提供了如开始删除BeginDeleting事件,开始一组BeginDeletingGroup删除事件,执行Sql语句前PreExecuteCommand事件,执行Sql语句后PostExecuteCommand事件等删除相关的事件.
- "查询"管道,提供了如开始查询BeginQuery事件,结束查询EndQuery事件,执行Sql语句前PreExecuteCommand事件,执行Sql语句后PostExecuteCommand事件等查询相关的事件.
- "就地修改"管道,提供了如开始就地修改BeginDirectlyChanging事件,结束就地修改EndDirectlyChanging事件,执行Sql语句前PreExecuteCommand事件,执行Sql语句后PostExecuteCommand事件等就地修改相关的事件.

Obase提供了IMappingModule接口,实现此接口的方法即可为传入的四条管道注册事件处理器来处理事件,此外还在上下文上提供了RegisterModule用于向某个上下文注册映射模块.

详细的内容可以查看源代码,接下来使用三个例子来讲解如何使用这些扩展管道.

## 查看执行的Sql语句

首先,我们定义一个QueryTestModule用于显示Sql语句的模块:

```
/// <summary>
///     用于显示Sql语句的模块
/// </summary>
public class QueryTestModule : IMappingModule
{
    /// <summary>
    ///     当前的数据源
    /// </summary>
    private readonly EDataSource _dataSource;

    /// <summary>
    ///     构造用于显示Sql语句的模块
    /// </summary>
    public QueryTestModule(EDataSource dataSource)
    {
        _dataSource = dataSource;
    }

    /// <summary>
    ///     初始化映射模块。
    /// </summary>
    /// <param name="savingPipeline">"保存"管道。</param>
    /// <param name="deletingPipeline">"删除"管道。</param>
    /// <param name="queryPipeline">"查询"管道。</param>
    /// <param name="directlyChangingPipeline">"就地修改"管道。</param>
    /// <param name="objectContext">对象上下文</param>
    public void Init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline,
        IQueryPipeline queryPipeline,
        IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext)
    {
        queryPipeline.PreExecuteCommand += (sender, args) =>
        {
            //用SqlParameterizedView进行处理
            var view = SqlParameterizedView.GetSqlParameterizedView((QuerySql)args.Context.Command,
                _dataSource);
            //自行处理SimpleViewString
            Console.WriteLine(view.SimpleViewString);
        };
    }
}
```
这里注册了"查询"管道的执行Sql语句前PreExecuteCommand事件,并且在处理程序中用SqlParameterizedView类的静态方法来获取SqlParameterizedView对象,此对象上有属性访问器SqlString和SimpleViewString,分别用于获取参数化Sql语句和非参数化的Sql语句;另可通过Parameters属性获取参数字典,通过DataSource属性获取当前数据源类型.

`SimpleViewString` 不仅做文本替换,而是根据传入的数据源类型将参数格式化为对应的SQL字面量,生成的语句可以直接执行(适用于日志查看、调试或手工执行):
- 字符串统一使用单引号并双写其中的单引号;SqlServer使用 `N'...'` 前缀保留Unicode字符,MySql还会转义反斜杠与控制字符.
- `bool` 在PostgreSql中输出 `TRUE`/`FALSE`,在SqlServer/MySql/Sqlite中输出 `1`/`0`;数值使用不变区域格式;`DateTime`/`TimeSpan`/`Guid` 等按字面量加引号格式化;`null`/`DBNull` 输出 `NULL`.
- 替换是单次扫描完成:只替换SQL字符串字面量之外的参数占位符,不会重复替换已插入的值,也不会把参数值中的 `?`、`@` 等字符误认为占位符.

注意:`SimpleViewString` 是未参数化的SQL文本,不应把不可信的外部输入直接拼入其中执行;正常执行仍建议使用参数化的 `SqlString` 和 `Parameters`.

然后在调用上下文的RegisterModule来注册这个模块的实例即可实现在某个上下文查询时显示查询的Sql语句.

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.RegisterModule(new QueryTestModule(dataSource));
```

## 禁止执行删除语句

首先,我们定义一个DisableDeleteModule禁用删除模块的模块:

```
/// <summary>
///     禁用删除模块
/// </summary>
public class DisableDeleteModule : IMappingModule
{
    /// <summary>
    ///     初始化映射模块。
    /// </summary>
    /// <param name="savingPipeline">"保存"管道。</param>
    /// <param name="deletingPipeline">"删除"管道。</param>
    /// <param name="queryPipeline">"查询"管道。</param>
    /// <param name="directlyChangingPipeline">"就地修改"管道。</param>
    /// <param name="objectContext">对象上下文</param>
    public void Init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline, IQueryPipeline queryPipeline,
        IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext)
    {
        savingPipeline.PreExecuteCommand += (sender, args) =>
        {
            var changeSql = (ChangeSql)args.Command;
            if(changeSql.ChangeType == EChangeType.Delete)
                throw new InvalidOperationException("删除操作已被禁用");
        };
    }
}
```

这里注册了"保存"管道的执行Sql语句前PreExecuteCommand事件,在语句类型为删除时抛出异常.需要注意的是,在保存管道上拦截删除语句是有意为之:PreExecuteCommand属于ISavingPipeline,而删除对象的语句是由"保存"管道统一下发的,因此删除语句同样会经过此事件,当ChangeType为EChangeType.Delete时即可拦截删除.

然后在调用上下文的RegisterModule来注册这个模块的实例即可实现在某个上下文尝试删除时抛出异常.

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.RegisterModule(new DisableDeleteModule());
```

## 禁止删除和就地删除某个特定类型

上一个例子禁用了所有类型的删除.本例只禁止某个特定类型的普通删除和就地删除,其他类型的普通删除和就地删除不受影响,该类型的就地更新(`SetAttributes`/`IncreaseAttributes`)也不受影响.

普通删除是指调用`Remove`将对象标记为已删除,再调用`SaveChanges`真正执行删除,删除在`SaveChanges`时经"保存"管道执行;就地删除是指调用`ObjectSet`的`Delete`或`RemoveDirectly`立即按条件删除对象,由"就地修改"管道立即执行,不经过`SaveChanges`.因此本模块需要同时订阅"删除"管道的`BeginDeletingGroup`事件和"就地修改"管道的`BeginDirectlyChanging`事件.

首先,我们定义一个`DisableDeleteAndDirectlyDeleteModule`模块,通过泛型参数指定要限制的类型:

```
/// <summary>
///     禁止删除和就地删除指定类型的模块
/// </summary>
public class DisableDeleteAndDirectlyDeleteModule<T> : IMappingModule
{
    /// <summary>
    ///     初始化映射模块。
    /// </summary>
    /// <param name="savingPipeline">"保存"管道。</param>
    /// <param name="deletingPipeline">"删除"管道。</param>
    /// <param name="queryPipeline">"查询"管道。</param>
    /// <param name="directlyChangingPipeline">"就地修改"管道。</param>
    /// <param name="objectContext">对象上下文</param>
    public void Init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline, IQueryPipeline queryPipeline,
        IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext)
    {
        //普通删除（Remove 后 SaveChanges）按对象类型分组开始删除时触发
        deletingPipeline.BeginDeletingGroup += (sender, args) =>
        {
            if (args.ObjectType.ClrType == typeof(T))
                throw new InvalidOperationException($"{typeof(T).Name}类型的对象不允许删除");
        };

        //就地修改同时用于更新、增量和删除，这里只拦截删除
        directlyChangingPipeline.BeginDirectlyChanging += (sender, args) =>
        {
            if (args.Type == typeof(T) && args.ChangeType == EDirectlyChangeType.Delete)
                throw new InvalidOperationException($"{typeof(T).Name}类型的对象不允许就地删除");
        };
    }
}
```

这里注册了两个事件处理器:

- `BeginDeletingGroup`:"删除"管道的事件,参数类型为`BeginDeletingGroupEventArgs`.处理程序中通过`args.ObjectType.ClrType`判断要删除对象的类型,是目标类型则抛出`InvalidOperationException`.该事件在`SaveChanges`真正删除、按对象类型分组后、执行删除Sql语句前触发;`Remove`只是打删除标记,真正删除在`SaveChanges`时进行,异常抛出后保存事务回滚,目标对象不会被删除.
- `BeginDirectlyChanging`:"就地修改"管道的事件,参数类型为`BeginDirectlyChangingEventArgs`.处理程序中通过`args.Type`判断对象类型,通过`args.ChangeType`是否为`EDirectlyChangeType.Delete`判断是否为就地删除,二者同时满足才抛出`InvalidOperationException`.该事件同样用于`SetAttributes`(修改类型为`Update`)和`IncreaseAttributes`(修改类型为`Increment`)等就地更新,如果不判断`ChangeType`会把该类型的就地更新也一并拦截.异常在直接删除的Sql语句执行前抛出,目标行保持不变.

注意:

- 本模块只限制指定类型,其他类型的普通删除和就地删除仍可正常执行;目标类型的`SetAttributes`/`IncreaseAttributes`等就地更新不受影响.
- 模块只在注册它的上下文生效;如果需要在所有上下文生效,可以把注册代码放置于对象上下文的构造函数中.
- 如果一次`SaveChanges`中同时删除多种类型,处理到目标类型时即会抛出异常,当前保存会失败并回滚;如业务上需要避免这种情况或给出更明确的提示,应在业务层先行校验.
- 示例抛出`InvalidOperationException`,实际项目可按统一规范替换为业务异常.

然后在调用上下文的`RegisterModule`来注册这个模块的实例即可实现在某个上下文尝试删除或就地删除目标类型时抛出异常:

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.RegisterModule(new DisableDeleteAndDirectlyDeleteModule<VisitRecord>());
```

这里的`VisitRecord`可以替换为实际要限制的类型.