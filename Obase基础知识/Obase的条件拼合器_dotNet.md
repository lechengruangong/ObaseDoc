日常查询中最常用的操作是筛选(Where),而筛选条件往往需要根据请求参数动态拼接.如果为每一种参数组合都写一条查询,代码会变得冗长且难以维护.为此Obase在Obase.Core.Common命名空间提供了PredicateCombiner类,为Expression<Func<T, bool>>提供了And和Or两个扩展方法,用于在运行时组合筛选条件.

关于查询方法与原生Sql的对应关系,可以参考[Obase的查询和原生Sql映射](./Obase的查询和原生Sql映射_dotNet.md).

## 基本用法

And方法把一个条件追加到已有条件的"与"逻辑上,Or方法则追加"或"逻辑.两个方法的返回值仍是Expression<Func<T, bool>>,因此可以链式组合,也可以继续传给Where、Count、Any等查询方法:

```csharp
using System;
using System.Linq.Expressions;
using Obase.Core.Common;

//以恒真条件作为起点
Expression<Func<Client, bool>> predicate = p => true;

if (!string.IsNullOrEmpty(name))
    predicate = predicate.And(p => p.Name.Contains(name));

if (minAge > 0)
    predicate = predicate.And(p => p.Age >= minAge);

//组合后的表达式仍然会被翻译为Sql
var clients = context.CreateSet<Client>().Where(predicate).ToList();
```

## 组合复合条件

And和Or都是二元运算,组合顺序就是调用顺序,因此它们本身不提供括号优先级.需要构造"(A or B) and (C or D)"这类条件时,先分别用Or构造两个子表达式,再用And合并:

```csharp
Expression<Func<Client, bool>> agePart = p => false;
agePart = agePart.Or(p => p.Age < 18).Or(p => p.Age > 60);

Expression<Func<Client, bool>> namePart = p => false;
namePart = namePart.Or(p => p.Name.StartsWith("A")).Or(p => p.Name.StartsWith("B"));

//(年龄小于18或大于60) 且 (姓名以A或B开头)
Expression<Func<Client, bool>> predicate = agePart.And(namePart);
```

## 说明

- And和Or只适用于Expression<Func<T, bool>>,已经编译为委托的Func<T, bool>不能使用这两个扩展方法;
- 合并时会把右侧表达式的参数重绑定到左侧表达式的参数上,因此两侧直接使用各自的参数名不会冲突;
- 传入的表达式为null时返回另一个表达式,两侧都为null时抛出ArgumentNullException;
- 组合后的表达式仍然是表达式树,可以继续被查询方法翻译为Sql;和普通表达式的处理方式相同,如果存在不能直接翻译为原生Sql的表达式的部分会由Obase在内存中补充执行.
- 组合时两侧的参数数量和参数类型必须一致,不一致时抛出ArgumentException;
- 自6.6.2起,Obase在解析查询时会先归一化lambda中以Expression.Invoke调用内联lambda的写法(例如自定义组合器使用Expression.AndAlso(left.Body, Expression.Invoke(right, left.Parameters))),使其同样能翻译为Sql并下推Where条件;嵌套的Invoke也会递归内联.推荐仍使用And/Or或按参数重绑的方式组合表达式.目标不是内联lambda的Invoke(如委托变量)不属于该归一化范围,行为与之前一致;
- And/Or已负责参数重绑和body内联,无需自行替换闭包捕获变量;闭包变量在Obase翻译表达式时由SubTreeEvaluator统一求值,可以正常生成参数化的Sql条件.