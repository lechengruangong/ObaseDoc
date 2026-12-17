Obase支持多种对象查询操作,这些方法可以组合成查询链,最终通过toList、toArray等终结方法执行并获取结果.其中一部分方法可以直接映射为原生Sql中的关系运算,由数据源完成筛选、排序、分组和聚合;无法完整映射的部分则由Obase在内存中补充执行.

以下内容中的SerializedPredicate<T>,SerializedFunction<T, R>等类似的参数均为Functional Interface,可以使用Lambda表达式来作为参数.

关于这些Lambda表达的使用, 可以参考Lambda表达式的限制一节的内容.

这里需要注意的是,在java中,所有的查询表达式里作为条件的变量都必须为本地变量,即比如我们要查询Id > 0的数据,那么在写表达式时应当写作set.filter(p -> p.getId() > 0)或者定义一个本地变量int con = 0然后写作set.filter(p -> p.getId() > con).

而不能将传入的其他对象的方法作为查询条件,关于动态拼接查询条件,可以参考[Obase的条件拼合器](./Obase的条件拼合器_java.md).

## 可以映射为原生Sql的查询方法

以下为可映射为原生Sql的查询方法及其对应的关系运算:

- All方法,判断对象集内对象是否全部满足条件.

映射为获取满足条件取反的数据个数操作后返回个数是否等于0的运算.

```
allMatch(final SerializedPredicate<T> predicate);
```

- Any方法,判断对象集内是否存在满足条件的对象.

映射为获取满足条件的数据个数操作后返回个数是否大于0的运算.

```
anyMatch(final SerializedPredicate<T> predicate);
anyMatch();
```

- Average方法,获取对象集中对象某个属性的平均数.

映射为取目标字段平均数运算.

```
avg(final SerializedDoubleResult<T> doubleResult);
avg(final SerializedFloatResult<T> floatResult);
avg(final SerializedBigDecimalResult<T> bigDecimalResult);
avgInt(final SerializedIntResult<T> intResult);
```

- Contains方法,判断对象集中对象的某个属性是否被包含于某个集合中或某个属性是否包含某个值.

映射为获取满足条件的数据个数操作后返回个数是否大于0的运算.

可以支持字符串属性包含(如set.filter(p->p.getName().contains("123")))和集合包含某个属性(如set.filter(p->list.contains(p.getId()))

此外字符串属性还支持startsWith和endsWith,如set.filter(p->p.getName().startsWith("123"))

- Count方法,获取对象集中符合条件的对象个数.

映射为获取满足条件的数据个数运算.

```
count(final SerializedPredicate<T> predicate);
count();
```

- Distinct方法,获取对象集中不重复的对象.

映射为去除查询结果中的重复值运算.

```
distinct();
```

- ElementAt方法,获取对象集中位于某个索引的对象,从0开始.

映射为提取传入的索引值+1并跳过索引值条数据的运算.

```
elementAt(int index);
```

- Filter运算,指示查询时的筛选条件.

映射为获取满足条件的数据运算.

```
filter(final SerializedPredicate<T> filterExpression);
```

- FirstOrDefault方法,获取对象集中符合条件的第一个对象,不存在对象时会返回空.

映射为获取满足条件的首个数据运算.

```
findFirst(final SerializedPredicate<T> predicate);
findFirst();
```
- FindLast方法,获取对象集中符合条件的最后一个对象,不存在对象时会返回空.

映射为获取满足条件的按照排序键倒序排序的首个数据运算.

```
findLast(final SerializedPredicate<T> predicate);
findLast();
```

- FlatMap运算,将对象集中对象平展投影至关联对象.

如果目标为字段,映射为取指定字段运算.如果目标为关联对象,映射为联表查询运算.

```
flatMap(final SerializedFunction<T, Iterable<R>> mapExpression, Class<R> targetClass);
flatMap(final SerializedFunction<T, Iterable<TCollect>> getCollect, final FunctionWithTwoArgs<T, TCollect, TResult> getResult, Class<TResult> resultType);
```

- Group方法,获取对象集中将对象分组投影后的结果.

映射为分组运算.

```
groupBy(final SerializedFunction<T, TKey> getKey);
groupBy(final SerializedFunction<T, TKey> getKey, final SerializedFunction<T, TElement> getElement);
groupBy(final SerializedFunction<T, TKey> getKey, final FunctionWithTwoArgs<TKey, IAggregation<T>, TResult> getResult, Class<?> resultType);
```

- Include方法,指示查询时要一并加载的关联对象.

映射为联表查询运算.

```
include(final SerializedFunction<T, R> includeExpression);
include(String includeExpression);
```

第一个重载参数可以表示为set.include(p->p.getB().getCs()),即表示查询A时加载B,C集合.

请注意此方法只支持引用元素(关联引用或关联端)成员访问表达式,如果遇到需要加载一对多时,使用第二个重载方法.

第二个重载参数可以表示为set.include("B.Cs.D").

- Limit运算,指示查询时提取多少个对象.

映射为提取指定条数数据的运算.

```
limit(int maxSize);
```
- Map运算,将对象集中的对象投影至某个结果.

如果目标为字段,映射为取指定字段运算.如果目标为关联对象,映射为联表查询运算.

```
map(final SerializedFunction<T, R> mapExpression, Class<?> targetClass);
```

- Max运算,获取对象集中对象某个属性的最大值.

映射为取目标字段的最大值运算.

```
max(final SerializedFunction<T, R> get);
```

- Min运算,获取对象集中对象某个属性的最小值.

映射为取目标字段的最小值运算.

```
min(final SerializedFunction<T, R> get);
```

- Reverse运算,指示查询结果是否逆序返回.

映射为按照排序键倒序排序运算.

```
reverse();
```

- Single运算,获取对象集中符合条件的某个单一元素,如果不存在符合条件的元素会返回空.

映射为获取满足条件的数据后,判断数据是否只有一条的运算.

- Skip运算,指示查询时跳过多少个对象.

映射为跳过指定条数数据的运算.

```
skip(int n);
```

- Sum运算,获取对象集中对象某个属性的和.

映射为取目标字段的和运算.

```
sum(final SerializedLongResult<T> longResult);
sum(final SerializedDoubleResult<T> doubleResult);
sum(final SerializedFloatResult<T> floatResult);
sum(final SerializedBigDecimalResult<T> bigDecimalResult);
```
- Sort运算,指示查询时的排序.

映射为按目标字段排序运算.

```
sorted(final SerializedFunction<T, R> get);
sortedDesc(final SerializedFunction<T, R> get);
thenSorted(final SerializedFunction<T, R> get);
thenSortedDesc(final SerializedFunction<T, R> get);
```

这些方法中,Sorted是覆盖之前条件的正序排序,SortedByDescending是覆盖之前排序条件的倒序排序,ThenSorted是保留之前排序的正序排序,ThenSortedDesc是保留之前排序的倒序排序.


以上方法在能够完整翻译时会交由数据源执行;表达式中包含无法映射的调用或写法时,不能下推的部分会由Obase在内存中补充执行.因此同样的查询,写法不同也可能产生不同的Sql.

如果需要在运行时根据参数动态拼接筛选条件,可以参考[Obase的条件拼合器](./Obase的条件拼合器_java.md).

## Lambda表达式的限制

Obase使用的Lambda表达式主要有两个限制,分别是值要使用本地变量和查询类型必须为Obase注册的类型.

值要使用本地变量指的是在使用具体的某个值作为表达式的一部分时,存储这个值的变量必须为当前域的本地变量,代码如下:

```
String keyWord = dto.getKeyWord();
set.filter(p->p.getName() == keyWord);
```

这里的dto为假定的数据传输对象,我们想要根据Name和dto的KeyWord相等作为筛选条件,这里就需要先将dto的KeyWord存储于本地变量keyWord中.

如果直接将dto.getKeyWord()加入表达式,就会触发查询类型必须为Obase注册的类型的限制.

查询类型必须为Obase注册的类型指的是如果将没在Obase注册的类型传入表达式时,会抛出一个类似于如下的异常:

```
org.jinq.rebased.org.objectweb.asm.tree.analysis.AnalyzerException: Unknown method org/example/Examlpe:getCode()Ljava/lang/String; encountered
    at ch.epfl.labos.iu.orm.queryll2.symbolic.BasicSymbolicInterpreter.naryOperation(BasicSymbolicInterpreter.java:367)
    at org.jinq.rebased.org.objectweb.asm.tree.analysis.Frame.executeInvokeInsn(Frame.java:684)
    at org.jinq.rebased.org.objectweb.asm.tree.analysis.Frame.execute(Frame.java:609)
    at ch.epfl.labos.iu.orm.queryll2.path.CodePath.calculateReturnValueAndConditions(CodePath.java:148)
    at ch.epfl.labos.iu.orm.queryll2.path.TransformationClassAnalyzer.analyzeMethod(TransformationClassAnalyzer.java:505)
    at ch.epfl.labos.iu.orm.queryll2.path.TransformationClassAnalyzer.analyzeLambdaMethod(TransformationClassAnalyzer.java:471)
```

这个异常可以按照如下的顺序进行排查:

按照以下步骤进行排查

1. 检查异常中的 org/example/Examlpe:getCode()Ljava/lang/String 这一部分,此部分为方法签名的JNI表示形式,冒号前部分即为类名,检查此类型是否为在Obase中注册的类型.
    - 是注册类型,进入步骤2.
    - 不是注册类型,不要直接将非Obase模型类型传入表达式中,如果是Dto对象,需要先将其中包含的数据取出放置于本地变量中才能正确解析.

2. 检查抛出异常的代码行之前是否有正确的调用配置类的构造函数,建模过程是在配置类基类的构造函数内完成的,只有执行完配置类的构造函数才能在解析器中注册.
    - 有正确的执行配置类构造函数,检查此异常中的 org/example/Examlpe:getCode()Ljava/lang/String 冒号后半部分的方法签名,是不是定义了其他类似的内省方法导致此方法被内省机制识别为非Getter/Setter.如为一个boolean字段同时定义了get开头的和is开头的方法.
    - 没有正确执行,无论是PredicateCombiner还是ObjectSet的方法执行前都需要正确的完成建模过程,在调用之前先执行配置类的构造函数.

3. 特别的,在SpringBoot环境下需要特别进行如下检查:
    - 当前上下文是否是使用依赖注入获取的?如果是,继续检查.不是,同步骤2检查构造函数是否正确执行.
    - 依赖注入获取的上下文在没有被访问前并没有被真正构造,需要访问一次才会走构造函数,所以需要在调用前访问一次才能正确完成建模.

不过既然注册至解析器方法是Obase控制的,为什么不在把所有传入的表达式内的类型都在解析器里注册?这样不就不会报这个异常了吗?

这些限制主要有以下两个考量:

1. 将非Obase对象数据模型类型注册至解析器中会制造大量无意义的冗余数据.

2. 表达式解析中使用了反序列化的方式来处理,为了防止触发反序列化漏洞,解析器只允许被注册的类型才能进行解析,Obase作为解析器的调用方当然也只能允许指定的类型才能传入表达式进行解析,目前这个指定类型就是当前数据模型中的类型.如果允许任意类型都进入解析器中进行解析,反序列化的漏洞触发相当于交给了输入方,这是非常危险的.而现在的只允许对象数据模型的类型进行解析,可以由配置者进行甄别,以防止触发反序列化漏洞.

并且传入Dto对象也被注册的话,就会获得错误的解析结果,而不将传入的对象注册则会抛出此异常,防止了解析错误.例如如下的表达式

```
set.filter(p->p.getName() == dto.getKeyWord());
```

实际上想要表达的是查找A的Name与Dto中KeyWord的值相等的对象,但如果Dto对象也被注册,就会解析为A.Name == Dto.KeyWord,这显然是错误的.

当然,你可以使用[Obase的条件拼合器](./Obase的条件拼合器_java.md)来直接拼接条件里的值,条件拼合器里是直接获取值作为表达式的一部分而不是将传入参数作为表达式的一部分,所以不会触发这两个限制.
