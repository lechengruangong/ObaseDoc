# 如何进行批量插入

本文介绍Obase的批量插入功能,适用于一次性导入大量对象的场景.此功能自6.6.0起可用.

## 批量插入解决什么问题

普通的保存方式是逐个附加对象再调用SaveChanges,每个对象都会产生一次数据库往返.导入几千条数据时,往返次数本身就成了主要开销.批量插入把多行合并为少量INSERT语句,一次执行插入多行,从而大幅减少往返次数.

## 基本用法

批量插入分两步:先用InsertRange登记对象,再调用SaveChanges统一执行:

```
var context = new MyContext();

var questions = new List<Question>();
for (var i = 0; i < 3000; i++)
    questions.Add(new Question { QuestionNo = $"Q{i}", Title = $"第{i}题" });

//只登记 不访问数据库
context.CreateSet<Question>().InsertRange(questions);
//统一执行
context.SaveChanges();
```

登记之后、SaveChanges之前,数据源中不会有任何写入.调用SaveChanges时,先处理原有的新增/修改/删除对象,再按登记顺序执行批量插入.

## 对象不会被跟踪

批量插入的对象不进入对象仓,不参与对象变更跟踪:它们既不出现在新对象集合中,也不出现在旧对象集合中,插入成功后对象状态保持不变.因此:

- 再次调用SaveChanges不会重复插入同一批对象;
- 上下文中已加载的同标识对象不会被批量插入影响;
- 需要修改或删除已插入的数据时,请重新查询,或使用ObjectSet的Delete、SetAttributes等方法按条件操作.

框架会主动杜绝重复插入:

1. 同一实例重复登记时,只保留第一次;
2. 对象先通过Attach或Create被跟踪、之后又登记为批量插入时,登记阶段会把它从对象仓摘除,一次SaveChanges只写入一行;
3. 批量写入成功后,再对同一实例调用Attach会抛出InvalidOperationException;
4. 使用Auto或PerRow取回并回填了标识后,即使换一个实例承载同一标识,再次Attach或登记也会抛出InvalidOperationException.

不跟踪的代价是:使用默认的None模式(不回填标识)时,框架无法按标识识别"同一行",这种情形需要调用方保证同一次导入不要既走批量又走单条.

## 自增主键的处理

批量插入用BatchInsertOptions的IdentityRetrieval选项控制自增标识的取回方式:

| 取值 | 含义 | 是否回填主键 |
|---|---|---|
| None(默认) | 不取回标识,语句中不生成OUTPUT/RETURNING | 不回填 |
| Auto | 多行插入后按数据源能力取回标识 | 回填到对象的键属性 |
| PerRow | 每行一条INSERT并逐行取回标识 | 回填到对象的键属性 |

各数据源在Auto模式下的取回方式:

| 数据源 | Auto的取回方式 |
|---|---|
| SqlServer | OUTPUT INSERTED.[键列] |
| PostgreSql | RETURNING "键列" |
| Sqlite | RETURNING `键列` |
| MySql | 无精确取回能力,按LAST_INSERT_ID()返回首行反推区间(要求auto_increment_increment为1) |

PerRow模式每行单独插入并立即取回该行标识,标识逐行精确.在MySql、PostgreSql、Sqlite上仍只有一次往返;在SqlServer上会降级为逐对象单条插入(不减少往返).

## 两个典型场景

### 无关联对象的批量插入

不需要引用刚插入的对象时,使用默认选项即可:

```
context.CreateSet<Product>().InsertRange(products);
context.SaveChanges();
```

自增主键也不需要回填,这是最快的路径.

### 有关联对象的批量插入(父子都是自增主键)

以3000道试题、每题4个选项为例,选项上保存试题的主键.需要分两个阶段:

```
//阶段一:主表批量插入 并要求回填主键
var questionOptions = new BatchInsertOptions { IdentityRetrieval = EIdentityRetrieval.Auto };
context.CreateSet<Question>().InsertRange(questions, questionOptions);
context.SaveChanges();   //执行后 questions[i].Id 已被回填

//阶段二:用原实例给选项设置外键 再批量插入从表
foreach (var question in questions)
    for (var i = 0; i < 4; i++)
        options.Add(new QuestionOption { QuestionId = question.Id, OptionKey = ..., Content = ... });

context.CreateSet<QuestionOption>().InsertRange(options);
context.SaveChanges();
```

两阶段要在同一事务内整体原子时,先调用BeginTransaction,两次SaveChanges都成功后再调用Commit;任一步失败则RollbackTransaction.

如果父子主键都不是自增(使用业务编号),外键在内存中已有值,可以在一次SaveChanges内先登记父、再登记子,框架按登记顺序执行:

```
context.CreateSet<Question>().InsertRange(questions);
context.CreateSet<QuestionOption>().InsertRange(options);
context.SaveChanges();
```

### 兜底:父表不回填主键

父表自增但使用None模式时,主键不会回填,不能用阶段一的原实例给子对象设外键(外键会写成0,且不报错).此时可以落库后回读:

```
var batchNo = Guid.NewGuid().ToString("N");
foreach (var q in questions) q.ImportBatchNo = batchNo;
context.CreateSet<Question>().InsertRange(questions);   //不回填
context.SaveChanges();

var saved = context.CreateSet<Question>().Where(q => q.ImportBatchNo == batchNo).ToList();
var byNo = saved.ToDictionary(q => q.QuestionNo);
foreach (var option in options) option.QuestionId = byNo[option.QuestionNo].Id;
context.CreateSet<QuestionOption>().InsertRange(options);
context.SaveChanges();
```

回读时不要用IN(3000项):SqlServer单语句参数上限为2100.按批号列或主键区间查询一次即可.

## 分块与参数上限

一条INSERT语句能携带的参数个数受数据源限制,批量插入会自动分块:

| 数据源 | 参数上限(保守取值) | 默认每语句行数 |
|---|---|---|
| SqlServer | 2000 | 1000 |
| MySql / PostgreSql | 60000 | 1000 |
| Sqlite | 900 | 500 |

实际行数还会按"参数上限 ÷ 列数"收缩.例如SqlServer上8列的对象每语句约250行,3000行会拆成约12条语句.因此不要期望"永远只有一条SQL".可以通过BatchInsertOptions的MaxRowsPerStatement限制每语句行数.

## 与其它功能的关系

- 多租户:批量插入前会逐个对象触发保存单元开始事件,多租户模块照常写入租户字段;
- 创建通知:整批成功后会逐个对象触发保存单元结束事件,启用了创建通知的对象会收到Create通知;
- 逻辑删除:逻辑删除只介入查询管道,批量插入照常写入;
- 结构映射:需要目标表已存在;开启NeedStructMapping时由框架自动建表.

## 性能比较

以本文的导入场景为例(3000道试题、每题4个选项,共15000行),对比"逐个Attach后保存"与"批量插入":

| 数据源 | 普通插入耗时 | 普通插入INSERT条数 | 批量插入耗时 | 批量插入INSERT条数 | 提速 |
|---|---|---|---|---|---|
| MySql | 7068 ms | 15000 | 773 ms | 15 | 9.1x |
| PostgreSql | 9481 ms | 15000 | 547 ms | 15 | 17.3x |
| Sqlite | 6175 ms | 15000 | 825 ms | 50 | 7.5x |
| SqlServer | 396723 ms | 15000 | 51771 ms | 24 | 7.7x |

说明:

- 测试环境:MySQL、PostgreSQL、SQLite为本机数据库,SQL Server为远程测试服务器,网络往返延迟会明显放大普通插入的耗时;
- 普通插入为试题与选项分别逐个Attach后两次SaveChanges;批量插入为试题使用Auto回填主键、选项使用默认None;
- INSERT条数由保存管道的执行前事件统计,不含取回标识的标量查询;
- 数值为单次测量,会随硬件、网络与数据库状态波动,仅供量级参考.

## 注意事项

- 一个批次内的对象类型必须完全相同;ObjectSet的InsertRange只接受单一类型,ObjectContext的InsertRange会按类型自动分组;
- 批量插入不探测关联对象,不处理隐式关联(中间表),不会触发查询或延迟加载;
- 插入后的对象不被跟踪,不能通过Remove标记删除,请使用Delete按条件删除;
- 长生命周期的上下文中导入完成后,可调用ClearPendingBatchInserts释放已插入对象的引用;
- 跨对象上下文的重复插入无法被框架拦截,建议为导入表建立唯一约束作为最后一道防线;
- 事务回滚不会清空待插入登记,下次SaveChanges仍会执行;需要丢弃时调用ClearPendingBatchInserts.
