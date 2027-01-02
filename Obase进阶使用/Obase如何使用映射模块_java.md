在Obase中,有四条映射管道分别提供了若干的事件,这些事件会在特定的时机被触发并抛出事件数据,通过这些事件数据可以实现对特定过程中某些节点的Obase对象的查看和修改.

这四条管道分别是:

- “保存”管道,提供了如开始保存getBeginSaving()事件,开始保存映射单元getBeginSavingUnit()事件,执行Sql语句前getSavingPreExecuteCommand()事件,执行Sql语句后getSavingPostExecuteCommand()事件等保存相关的事件.
- "删除"管道,提供了如开始删除getBeginDeleting()事件,开始一组getBeginDeletingGroup()删除事件,执行Sql语句前getDeletingPreExecuteCommand()事件,执行Sql语句后getDeletingPostExecuteCommand()事件等删除相关的事件.
- "查询"管道,提供了如开始查询getBeginQuery()事件,结束查询getEndQuery()事件,执行Sql语句前getIQueryPipelinePreExecuteCommand()事件,执行Sql语句后getIQueryPipelinePostExecuteCommand()事件等查询相关的事件.
- "就地修改"管道,提供了如开始就地修改getBeginDirectlyChanging()事件,结束就地修改getEndDirectlyChanging()事件,执行Sql语句前getDirectlyChangingPreExecuteCommand()事件,执行Sql语句后getDirectlyChangingPostExecuteCommand()事件等就地修改相关的事件.

这些事件方法返回的对象都可以用addListener方法为其订阅事件并在订阅事件的代码中对事件数据对象进行处理,addListener方法为接受EventListener类型的参数,可以使用Lambda表达式来进行匿名实现.

Obase提供了IMappingModule接口,实现此接口的方法即可为传入的四条管道注册事件处理器来处理事件,此外还在上下文上提供了registerModule用于向某个上下文注册映射模块.

详细的内容可以查看源代码,接下来使用三个例子来讲解如何使用这些扩展管道.

## 查看执行的Sql语句

首先,我们定义一个QueryTestModule用于显示Sql语句的模块:

```
/**
 * 用于显示Sql语句的模块
 */
public class QueryTestModule implements IMappingModule{

    /**
     * 当前的数据源
     */
    private final EDataSource dataSource;

    /**
     * 构造用于显示Sql语句的模块
     * @param dataSource 当前的数据源
     */
    public QueryTestModule(EDataSource dataSource){

        this.dataSource = dataSource;
    }

    /**
     * 初始化映射模块
     *
     * @param savingPipeline           "保存"管道
     * @param deletingPipeline         "删除"管道
     * @param queryPipeline            "查询"管道
     * @param directlyChangingPipeline "就地修改"管道
     * @param objectContext            对象上下文
     */
    @Override
    public void init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline, IQueryPipeline queryPipeline, IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext) {
        //查询sql执行前
        queryPipeline.getIQueryPipelinePreExecuteCommand().addListener(eventObject -> {
            //用SqlParameterizedView进行处理
            var view = SqlParameterizedView.getSqlParameterizedView((QuerySql) eventObject.getContext().getCommand(), this.dataSource);
            //自行处理getSimpleSqlString()
            System.out.println(view.getSimpleSqlString());
        });
    }
}
```
这里注册了"查询"管道的执行Sql语句前getIQueryPipelinePreExecuteCommand()事件,并且在处理程序中用SqlParameterizedView类的静态方法来获取SqlParameterizedView对象,此对象上有方法getSqlString()和getSimpleSqlString(),分别用于获取参数化Sql语句和非参数化的Sql语句;另可通过getParameters()获取参数字典,通过getDataSource()获取当前数据源类型.

`getSimpleSqlString()` 不仅做文本替换,而是根据传入的数据源类型将参数格式化为对应的SQL字面量,生成的语句可以直接执行(适用于日志查看、调试或手工执行):
- 字符串统一使用单引号并双写其中的单引号;SqlServer使用 `N'...'` 前缀保留Unicode字符,MySql还会转义反斜杠与控制字符.
- `Boolean` 在PostgreSql中输出 `TRUE`/`FALSE`,在SqlServer/MySql/Sqlite中输出 `1`/`0`;数值使用不使用科学计数法的普通格式或原始数值文本;`Timestamp`/`Date`/`Time`/`LocalDateTime`/`LocalDate`/`LocalTime` 等按字面量加引号格式化;`null` 输出 `NULL`.
- 替换是单次扫描完成:只替换SQL字符串字面量之外的 `?` 参数占位符,不会重复替换已插入的值,也不会把参数值中的 `?` 误认为占位符.

注意:`getSimpleSqlString()` 返回的是未参数化的SQL文本,不应把不可信的外部输入直接拼入其中执行;正常执行仍建议使用参数化的 `getSqlString()` 和 `getParameters()`.

然后在调用上下文的registerModule来注册这个模块的实例即可实现在某个上下文查询时显示查询的Sql语句.

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.registerModule(new QueryTestModule(dataSource));
```

## 禁止执行删除语句

首先,我们定义一个DisableDeleteModule禁用删除模块的模块:

```
/**
 * 禁用删除模块
 */
public class DisableDeleteModule implements IMappingModule{

    /**
     * 初始化映射模块
     *
     * @param savingPipeline           "保存"管道
     * @param deletingPipeline         "删除"管道
     * @param queryPipeline            "查询"管道
     * @param directlyChangingPipeline "就地修改"管道
     * @param objectContext            对象上下文
     */
    @Override
    public void init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline, IQueryPipeline queryPipeline, IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext) {
        //保存(Update/Insert)Sql执行前
        savingPipeline.getSavingPreExecuteCommand().addListener(eventObject -> {
            ChangeSql changeSql = (ChangeSql)eventObject.getCommand();
            if(changeSql.getChangeType().equals(EChangeType.Delete))
                throw new RuntimeException("删除操作已被禁用");
        });
    }
}
```

这里注册了"保存"管道的执行Sql语句前getSavingPreExecuteCommand()事件,在语句类型为删除时抛出异常.需要注意的是,在保存管道上针对删除类型的语句拦截是有意为之:OnSaving的"保存"管道覆盖Update/Insert/Delete三种语句类型(getSavingPreExecuteCommand()位于ISavingPipeline上),因此删除语句同样会经过此事件,当getChangeType()为EChangeType.Delete时即可拦截删除.

然后在调用上下文的registerModule来注册这个模块的实例即可实现在某个上下文尝试删除时抛出异常.

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.registerModule(new DisableDeleteModule());
```

## 禁止删除和就地删除某个特定类型

上一个例子禁用了所有类型的删除.本例只禁止某个特定类型的普通删除和就地删除,其他类型的普通删除和就地删除不受影响,该类型的就地更新(`setAttributes`/`increaseAttributes`)也不受影响.

普通删除是指调用`remove`将对象标记为已删除,再调用`saveChanges`真正执行删除,删除在`saveChanges`时经"保存"管道执行;就地删除是指调用`ObjectSet`的`delete`或`removeDirectly`立即按条件删除对象,由"就地修改"管道立即执行,不经过`saveChanges`.因此本模块需要同时订阅"删除"管道的`getBeginDeletingGroup()`事件和"就地修改"管道的`getBeginDirectlyChanging()`事件.

由于Java的泛型擦除无法直接获取`T.class`,模块在构造器中接收目标类型的`Class`对象:

```
/**
 * 禁止删除和就地删除指定类型的模块
 */
public class DisableDeleteAndDirectlyDeleteModule implements IMappingModule {
    private final Class<?> targetType;

    public DisableDeleteAndDirectlyDeleteModule(Class<?> targetType) {
        this.targetType = targetType;
    }

    @Override
    public void init(ISavingPipeline savingPipeline, IDeletingPipeline deletingPipeline, IQueryPipeline queryPipeline,
                     IDirectlyChangingPipeline directlyChangingPipeline, ObjectContext objectContext) {
        //普通删除（remove 后 saveChanges）按对象类型分组开始删除时触发
        deletingPipeline.getBeginDeletingGroup().addListener(eventObject -> {
            if (eventObject.getObjectType().getClrType() == targetType) {
                throw new IllegalStateException(targetType.getSimpleName() + "类型的对象不允许删除");
            }
        });
        //就地修改会同时用于更新、增量和删除，这里只拦截删除
        directlyChangingPipeline.getBeginDirectlyChanging().addListener(eventObject -> {
            if (eventObject.getObjectType() == targetType && eventObject.getChangeType() == EDirectlyChangeType.Delete) {
                throw new IllegalStateException(targetType.getSimpleName() + "类型的对象不允许就地删除");
            }
        });
    }
}
```

这里通过`addListener`为两个事件注册了监听器:

- `getBeginDeletingGroup()`:"删除"管道的事件,监听器参数`eventObject`的类型为`BeginDeletingGroupEventArgs`.通过`eventObject.getObjectType().getClrType()`判断要删除对象的类型(`getObjectType()`返回`ObjectType`,需要再调用`getClrType()`得到`Class`对象),是目标类型则抛出`IllegalStateException`.该事件在`saveChanges`真正删除、按对象类型分组后、执行删除Sql语句前触发;`remove`只是打删除标记,真正删除在`saveChanges`时进行,异常抛出后保存事务回滚,目标对象不会被删除.
- `getBeginDirectlyChanging()`:"就地修改"管道的事件,监听器参数`eventObject`的类型为`BeginDirectlyChangingEventArgs`.通过`eventObject.getObjectType()`判断对象类型(这里直接是`Class`对象,无需再调用`getClrType()`),通过`eventObject.getChangeType()`是否为`EDirectlyChangeType.Delete`判断是否为就地删除,二者同时满足才抛出`IllegalStateException`.该事件同样用于`setAttributes`和`increaseAttributes`等就地更新(修改类型为`Update`/`Increment`,当前源码中二者在`getBeginDirectlyChanging()`中均传入`Update`),如果不判断`getChangeType()`会把该类型的就地更新也一并拦截.异常在直接删除的Sql语句执行前抛出,目标行保持不变.

注意:

- 本模块只限制指定类型,其他类型的普通删除和就地删除仍可正常执行;目标类型的`setAttributes`/`increaseAttributes`等就地更新不受影响.
- 模块只在注册它的上下文生效;如果需要在所有上下文生效,可以把注册代码放置于对象上下文的构造函数中.
- 如果一次`saveChanges`中同时删除多种类型,处理到目标类型时即会抛出异常,当前保存会失败并回滚;如业务上需要避免这种情况或给出更明确的提示,应在业务层先行校验.
- 示例抛出`IllegalStateException`,实际项目可按统一规范替换为业务异常.

然后在调用上下文的`registerModule`来注册这个模块的实例即可实现在某个上下文尝试删除或就地删除目标类型时抛出异常:

```
//模块仅对当前上下文有效 如果需要都生效 把注册代码放置于构造函数中
context.registerModule(new DisableDeleteAndDirectlyDeleteModule(VisitRecord.class));
```

这里的`VisitRecord`可以替换为实际要限制的类型.