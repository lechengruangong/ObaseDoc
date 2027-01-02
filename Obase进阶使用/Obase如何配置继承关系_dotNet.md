继承是面向对象的重要的重要特性,在实际使用中我们通常会在以下两种场景里使用继承:
1. 复用父类的属性和方法
2. 表示从一般到特殊的派生关系

对于第一种情况,这些类和派生类之间并没有逻辑关系,也往往不需要存储于同一张表内一起查询,此时只要按照普通的配置逻辑,按照不同的类配置即可.

对于第二种情况,此时这些类和派生类表示的同一个类型中抽象和具体的关系,那么就往往要存储于同一张表内,且需要在查询父类时同时查询到子类的对象.

对于如何区分这两种情况,这里提出一个判断标准:

**如果继承关系中的基类没有引用其他类或被其他类引用则不需要配置继承关系,否则都需要配置继承关系.**

## 模型内配置继承关系

继承配置是包含在Obase本体中的,因此不需要额外引用软件包,通常情况下,由于引用传递只需要引用对应的数据源提供器即可.

Obase使用具体类型区分器和具体类型标记这两个概念来处理继承关系,区分器需要实现IConcreteTypeDiscriminator接口,在接口实现中处理区分字段的哪个值对应哪个子类;具体类型标记则是一个元组,表示这个类对应哪个字段的哪个值.

以下的内容中,把有派生类的类称之为父类,有父类的类称之为子类,在模型配置中有以下几个方法用于配置对象的继承关系:
1. 配置继承关系方法DeriveFrom,此方法仅子类需要调用,用于配置类的父类是哪个类.
2. 配置类的具体类型区分标志方法HasConcreteTypeSign,此方法所有的父类和子类都需要调用,用于配置这个类在表中对应哪个字段的哪个值(6.4中此方法的两个参数为判别字段名称和判别值,6.5中只有一个参数即判别值,字段名称由基类上的HasConcreteTypeDiscriminator配置后自动沿用).
3. 配置具体类型区分器的方法HasConcreteTypeDiscriminator,此方法用于配置父类如何区分子类,需要实现IConcreteTypeDiscriminator接口的实例(6.4中此方法的两个参数为具体类型区分器实例和判别字段名称,6.5中交换为判别字段名称在前,第二个参数为可选的具体类型区分器,不传入则使用Obase内置的判别器).

## 实现具体类型区分器

具体类型区分器IConcreteTypeDiscriminator接口的实现方法内,需要返回结构化类型,此接口的实现逻辑一般为根据传入参数typeCode从模型中获取对应的结构化类型.

在6.5.0中,此接口增加了默认实现,因为具体类型区分器的实现逻辑相对固定而且涉及到了一些Obase的内部,所以在增加了默认实现后大部分情况下都不再需要自己实现具体类型区分器了.

## 查询派生类

假设A有派生类A1和A2,A1有派生类A3,那么在配置了继承关系后,查询A类型会查询出所有的A,A1,A2,A3的对象;查询A1类型,会查询出A1,A3对象;查询A2和A3则只会查询出A2和A3的对象.

## 对最终生成 SQL 的影响

配置了继承关系(各层类型映射到同一张表,即TPH单表继承)后,只要模型中存在配置了具体类型判别标志(HasConcreteTypeSign)的类型,上下文就会自动注册类型判别模块(ConcreteModule).查询的基点类型配置了判别标志时,模块会在查询开始执行时(BeginQuery阶段)为其追加判别字段的WHERE条件,使查询只返回该类型及其派生类型的对象,根类型与派生类型都会追加判别条件.下面以具体示例中的Bike继承为例说明(表名Bike和判别列Type均来自该示例).

### 判别字段与判别条件

在Bike示例中,父类Bike通过HasConcreteTypeDiscriminator("Type")把共享表Bike中的Type列配置为判别字段,各层类型通过HasConcreteTypeSign配置各自在该列上的判别值:Bike为1,MyBikeA为2,MyBikeB为3,MyBikeC为4.如果实体类中没有与判别字段对应的属性,框架会补充一个内部属性obase_gen_ct来读写该列.

模块根据查询基点类型的判别标志生成条件:收集基点类型自身及其全部派生类型的判别值,为每个判别值生成一个"判别字段 = 判别值"的等值条件,再用OR连接起来,作为额外的Where追加到查询上.查询某个类型时只会收集该类型自身及其后代类型的判别值,不包含它的父类/祖先,也不包含兄弟分支或其他无关类型.

判别值在SQL中以参数形式绑定,不会直接拼成字面量;OR链的括号嵌套方式以及参数前缀由数据源翻译器决定.下面的SQL均为概念性写法,实际引号/参数前缀(如@、?、$)随数据源不同而不同.

### 树状继承关系

Bike示例的继承关系如下:

```text
Bike(Type=1)
├─ MyBikeA(Type=2)
│  └─ MyBikeC(Type=4)
└─ MyBikeB(Type=3)
```

查询不同层级时,追加的判别条件与可能返回的具体类型如下:

| 查询基点 | 追加的判别条件(概念) | 可能返回的具体类型 |
|---|---|---|
| Bike(根类型,Type=1) | Type = @type1 OR Type = @type2 OR Type = @type3 OR Type = @type4 | Bike、MyBikeA、MyBikeC、MyBikeB |
| MyBikeA(Type=2) | Type = @type2 OR Type = @type4 | MyBikeA、MyBikeC |
| MyBikeB(Type=3) | Type = @type3 | MyBikeB |
| MyBikeC(Type=4) | Type = @type4 | MyBikeC |

表中的@typeN表示判别值N对应的参数(概念写法,参数名与OR条件的排列顺序由数据源翻译器和模型遍历顺序决定).具体含义:

- 查询Bike(根类型)时,判别条件包含Type为1、2、3、4的四个参数用OR连接,返回Bike本身(若Bike可实例化)以及全部派生类型MyBikeA、MyBikeC、MyBikeB的对象.
- 查询MyBikeA时,判别条件只包含Type为2和4的两个参数用OR连接,返回MyBikeA和它的派生类型MyBikeC的对象,不返回父类Bike,也不返回兄弟类型MyBikeB.
- 查询MyBikeB时判别条件只有Type=3,仅返回MyBikeB;查询MyBikeC时判别条件只有Type=4,仅返回MyBikeC.

### 条件叠加示例

用户自己的查询条件与判别条件之间是AND关系.例如:

```csharp
context.CreateSet<MyBikeA>().Where(p => p.Code == "AAA").ToList();
```

最终生成的SQL形如:

```sql
SELECT ... FROM Bike
WHERE (Type = @type2 OR Type = @type4) AND (Code = @p0)
```

Count、Any、First、FirstOrDefault、ToList等由上下文执行的查询同样会带上判别条件,例如统计或判断是否存在时只会计入符合判别类型的对象.

### 抽象基类占位值与结果实例化

- 判别值必须是共享表中判别字段的值,且在继承链上唯一、类型一致,否则会在配置或模型完整性检查时报错.如果基类是抽象类,可以按示例注释的建议为它配置一个不会被实际写入的占位判别值(如-1);该值同样会出现在以基类为查询基点的OR条件中,但表中不会存在判别值为-1的行,因此不会改变实际能查到的具体类型集合.
- 查询虽然访问的是同一张共享表,但读出的对象按结果行的判别值实例化为对应的具体派生类型(使用内置判别器或自定义的IConcreteTypeDiscriminator),因此查询Bike得到的对象可能是Bike、MyBikeA、MyBikeC或MyBikeB的实例,查询MyBikeA得到的可能是MyBikeA或MyBikeC的实例,查询MyBikeB只会得到MyBikeB的实例.

### 保存和更新时的判别字段

保存(插入)或更新对象时,判别字段由框架根据对象的实际具体类型自动写入,不需要在业务代码中手动赋值:判别字段对应的属性(或内部属性obase_gen_ct)的取值/设值由框架包装,会按对象的具体类型返回并写入对应的判别值.例如保存MyBikeA的对象时写入Type=2,保存MyBikeC的对象时写入Type=4.

### 与其他功能叠加

判别条件与用户自己的查询条件之间是AND关系.同时启用逻辑删除或多租户时,各功能会分别追加自己的条件,最终SQL的WHERE中各条件以AND相连,需要同时满足;未配置判别标志的类型或未启用的功能不产生对应的条件.

## 具体示例

考虑一个例子,Bike表示自行车,BikeWheel表示车轮,BikeLight表示车灯.

而后有一个特殊的MyBikeA继承Bike,有一个额外的旗子BikeFlag.一个特殊的MyBikeB继承Bike,有一个额外的车筐BikeBucket. 一个特殊的MyBIkeC继承MyBikeA,是可以共享的.

类定义如下:
```
/// <summary>
///     表示自行车
/// </summary>
public class Bike
{
    /// <summary>
    ///     自行车编码
    /// </summary>
    private string _code;

    /// <summary>
    ///     自行车灯
    /// </summary>
    private BikeLight _light;

    /// <summary>
    ///     车灯编码
    /// </summary>
    private string _lightCode;

    /// <summary>
    ///     自行车名称
    /// </summary>
    private string _name;

    /// <summary>
    ///     1-普通车 2-MyBikeA 3-MyBikeB
    /// </summary>
    private int _type;

    /// <summary>
    ///     自行车轮
    /// </summary>
    private List<BikeWheel> _wheels;

    /// <summary>
    ///     自行车编码
    /// </summary>
    public string Code
    {
        get => _code;
        set => _code = value;
    }

    /// <summary>
    ///     自行车名称
    /// </summary>
    public string Name
    {
        get => _name;
        set => _name = value;
    }

    /// <summary>
    ///     自行车灯
    /// </summary>
    public virtual BikeLight Light
    {
        get => _light;
        set => _light = value;
    }

    /// <summary>
    ///     自行车轮
    /// </summary>
    public virtual List<BikeWheel> Wheels
    {
        get => _wheels;
        set => _wheels = value;
    }

    /// <summary>
    ///     车灯编码
    /// </summary>
    public string LightCode
    {
        get => _lightCode;
        set => _lightCode = value;
    }

    /// <summary>
    ///     1-普通车 2-MyBikeA 3-MyBikeB
    /// </summary>
    public int Type
    {
        get => _type;
        protected internal set => _type = value;
    }
}

/// <summary>
///     车轮
/// </summary>
public class BikeWheel
{
    /// <summary>
    ///     车编码
    /// </summary>
    private string _bikeCode;

    /// <summary>
    ///     车轮编码
    /// </summary>
    private string _code;

    /// <summary>
    ///     车轮编码
    /// </summary>
    public string Code
    {
        get => _code;
        set => _code = value;
    }

    /// <summary>
    ///     车编码
    /// </summary>
    public string BikeCode
    {
        get => _bikeCode;
        set => _bikeCode = value;
    }
}

/// <summary>
///     车灯
/// </summary>
public class BikeLight
{
    /// <summary>
    ///     车灯编码
    /// </summary>
    private string _code;

    /// <summary>
    ///     亮度
    /// </summary>
    private int _value;

    /// <summary>
    ///     车灯编码
    /// </summary>
    public string Code
    {
        get => _code;
        set => _code = value;
    }

    /// <summary>
    ///     亮度
    /// </summary>
    public int Value
    {
        get => _value;
        set => _value = value;
    }
}

/// <summary>
///     特殊的我的自行车A 有一个额外的旗子
/// </summary>
public class MyBikeA : Bike
{
    /// <summary>
    ///     旗子
    /// </summary>
    private BikeFlag _flag;

    /// <summary>
    ///     旗子编码
    /// </summary>
    private string _flagCode;

    /// <summary>
    ///     旗子编码
    /// </summary>
    public string FlagCode
    {
        get => _flagCode;
        set => _flagCode = value;
    }

    /// <summary>
    ///     旗子
    /// </summary>
    public virtual BikeFlag Flag
    {
        get => _flag;
        set => _flag = value;
    }
}

/// <summary>
///     车旗子
/// </summary>
public class BikeFlag
{
    /// <summary>
    ///     车旗子编码
    /// </summary>
    private string _code;

    /// <summary>
    ///     车旗子文字
    /// </summary>
    private string _value;

    /// <summary>
    ///     车旗子编码
    /// </summary>
    public string Code
    {
        get => _code;
        set => _code = value;
    }

    /// <summary>
    ///     车旗子文字
    /// </summary>
    public string Value
    {
        get => _value;
        set => _value = value;
    }
}

/// <summary>
///     特殊的我的自行车B 有一个额外的车筐
/// </summary>
public class MyBikeB : Bike
{
    /// <summary>
    ///     车筐
    /// </summary>
    private BikeBucket _bucket;

    /// <summary>
    ///     车筐编码
    /// </summary>
    private string _bucketCode;

    /// <summary>
    ///     车筐
    /// </summary>
    public virtual BikeBucket Bucket
    {
        get => _bucket;
        set => _bucket = value;
    }

    /// <summary>
    ///     车筐编码
    /// </summary>
    public string BucketCode
    {
        get => _bucketCode;
        set => _bucketCode = value;
    }
}

/// <summary>
///     车筐
/// </summary>
public class BikeBucket
{
    /// <summary>
    ///     车筐编码
    /// </summary>
    private string _code;

    /// <summary>
    ///     车筐大小
    /// </summary>
    private string _sp;

    /// <summary>
    ///     车筐编码
    /// </summary>
    public string Code
    {
        get => _code;
        set => _code = value;
    }

    /// <summary>
    ///     车筐大小
    /// </summary>
    public string Sp
    {
        get => _sp;
        set => _sp = value;
    }
}

/// <summary>
///      特殊的我的自行车C 是可以共享的
/// </summary>
public class MyBikeC : MyBikeA
{
    /// <summary>
    ///     是否可共享
    /// </summary>
    private bool _canShared;


    /// <summary>
    ///     是否可共享
    /// </summary>
    public bool CanShared
    {
        get => _canShared;
        set => _canShared = value;
    }
}
```

这些类都存储于Bike表中,使用Type作为区分每个类型的字段.

**目前需要注意的是,子类的所独有的字段不能设置为非空的,因为在插入其他子类时会将这些字段设为空.**


由于在6.5版本中对继承配置进行了优化,所以接下来的内容区分为6.4和6.5.

## 6.4版本配置

配置时要为父类配置具体类型判别器,父类和子类配置判别类型标识,子类配置派生自哪个类.

```
//定义一个自行车实体配置
var bikeEntity = modelBuilder.Entity<Bike>();
bikeEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//此处需要配置类型判别器和根据哪个数据源字段的值来判断 不再需要配置自定义的构造器
//具体配置见下方的BikeConcreteTypeDiscriminator
bikeEntity.HasConcreteTypeDiscriminator(new BikeConcreteTypeDiscriminator(), "Type");
//Bike的Type字段是1 这里的值需要根据具体的类型进行调整 
//如果此基础类型是抽象的 此处可以配置一个如-1一类的值抽象的类型不会被创建 所以配置一个特殊值即可
//字段名需要与基类类型的HasConcreteTypeDiscriminator方法的第二个参数相同
bikeEntity.HasConcreteTypeSign("Type", 1);

//定义车灯实体配置
var bikeLightEntity = modelBuilder.Entity<BikeLight>();
bikeLightEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车轮实体配置
var bikeWheelEntity = modelBuilder.Entity<BikeWheel>();
bikeWheelEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车旗实体配置
var bikeFlagEntity = modelBuilder.Entity<BikeFlag>();
bikeFlagEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车筐实体配置
var bikeBucketEntity = modelBuilder.Entity<BikeBucket>();
bikeBucketEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义一个特定的我的自行车A
var myBikeAEntity = modelBuilder.Entity<MyBikeA>();
myBikeAEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeAEntity.DeriveFrom<Bike>();
//MyBikeA的Type字段是2 这里的值需要根据具体的类型进行调整
//字段名需要与基类类型的HasConcreteTypeDiscriminator方法的第二个参数相同
myBikeAEntity.HasConcreteTypeSign("Type", 2);
//设置A和C的具体类型区分器
myBikeAEntity.HasConcreteTypeDiscriminator(new MyBikeConcreteTypeDiscriminator(), "Type");
//此处与父类一起保存于Bike
myBikeAEntity.ToTable("Bike");

//定义一个特定的我的自行车B
var myBikeBEntity = modelBuilder.Entity<MyBikeB>();
myBikeBEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeBEntity.DeriveFrom<Bike>();
//MyBikeB的Type字段是3 这里的值需要根据具体的类型进行调整
//字段名需要与基类类型的HasConcreteTypeDiscriminator方法的第二个参数相同
myBikeBEntity.HasConcreteTypeSign("Type", 3);
//此处与父类一起保存于Bike
myBikeBEntity.ToTable("Bike");

//定义一个特定的我的自行车C
var myBikeCEntity = modelBuilder.Entity<MyBikeC>();
myBikeCEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeCEntity.DeriveFrom<MyBikeA>();
//MyBikeB的Type字段是4 这里的值需要根据具体的类型进行调整
//字段名需要与基类类型的HasConcreteTypeDiscriminator方法的第二个参数相同
myBikeCEntity.HasConcreteTypeSign("Type", 4);
//此处与父类一起保存于Bike
myBikeCEntity.ToTable("Bike");

//定义车灯的关联
var bikeAssLight = modelBuilder.Association();
//关联端 关联映射
var bikeEnd1 = bikeAssLight.AssociationEnd<Bike>();
//启用延迟加载
bikeEnd1.AssociationReference(p => p.Light).HasEnableLazyLoading(true);
bikeEnd1.HasMapping("Code", "Code");
bikeAssLight.AssociationEnd<BikeLight>().HasMapping("Code", "LightCode");
bikeAssLight.ToTable("Bike");

//定义车轮的关联
var bikeAssWheel = modelBuilder.Association();
//关联端 关联映射
var bikeEnd2 = bikeAssWheel.AssociationEnd<Bike>();
//启用延迟加载
bikeEnd2.AssociationReference(p => p.Wheels).HasEnableLazyLoading(true);
bikeEnd2.HasMapping("Code", "BikeCode");
bikeAssWheel.AssociationEnd<BikeWheel>().HasMapping("Code", "Code");
bikeAssWheel.ToTable("BikeWheel");

//定义车旗的关联
var mybikeAssFlag = modelBuilder.Association();
//关联端 关联映射
var myBikeEnd1 = mybikeAssFlag.AssociationEnd<MyBikeA>();
myBikeEnd1.AssociationReference(p => p.Flag).HasEnableLazyLoading(true);
//启用延迟加载
myBikeEnd1.HasMapping("Code", "Code");
mybikeAssFlag.AssociationEnd<BikeFlag>().HasMapping("Code", "FlagCode");
mybikeAssFlag.ToTable("Bike");

//定义车筐的关联
var mybikeAssBucket = modelBuilder.Association();
//关联端 关联映射
var myBikeEnd2 = mybikeAssBucket.AssociationEnd<MyBikeB>();
myBikeEnd2.AssociationReference(p => p.Bucket).HasEnableLazyLoading(true);
//启用延迟加载
myBikeEnd2.HasMapping("Code", "Code");
mybikeAssBucket.AssociationEnd<BikeBucket>().HasMapping("Code", "BucketCode");
mybikeAssBucket.ToTable("Bike");
```
具体类型选择器代码如下
```
/// <summary>
///     自行车类型选择器
/// </summary>
public class BikeConcreteTypeDiscriminator : IConcreteTypeDiscriminator
{
    /// <summary>根据类型代码选择一个具体类型。</summary>
    /// <param name="typeCode">类型代码</param>
    public StructuralType Discriminate(object typeCode)
    {
        //这里的类型代码typeCode就是获取到的用于判别类型的值
        //这里我们规定1是Bike 2是MyBikeA 3是myBikeB 4是MyBikeC

        //从模型里取具体的类型 此处获取模型的参数是此配置属于的上下文类型
        var bikeType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(Bike));
        var myBikeAType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(MyBikeA));
        var myBikeBType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(MyBikeB));
        var myBikeCType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(MyBikeC));

        //处理参数
        if (typeCode == null)
            throw new ArgumentException("未能获取类型判别参数.");

        if (typeCode.ToString() == "1")
            return bikeType;

        if (typeCode.ToString() == "2")
            return myBikeAType;

        if (typeCode.ToString() == "3")
            return myBikeBType;

        if (typeCode.ToString() == "4")
            return myBikeCType;

        throw new ArgumentException($"未知的类型判别参数值{typeCode}.");
    }
}

/// <summary>
///     我的自行车类型选择器
/// </summary>
public class MyBikeConcreteTypeDiscriminator : IConcreteTypeDiscriminator
{
    /// <summary>根据类型代码选择一个具体类型。</summary>
    /// <param name="typeCode">类型代码</param>
    public StructuralType Discriminate(object typeCode)
    {
        //这里的类型代码typeCode就是获取到的用于判别类型的值
        //这里我们规定 2是MyBikeA 4是myBikeC

        //从模型里取具体的类型 此处获取模型的参数是此配置属于的上下文类型
        var myBikeAType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(MyBikeA));
        var myBikeCType = GlobalModelCache.Current.GetModel(typeof(SampleContext)).GetStructuralType(typeof(MyBikeC));

        //处理参数
        if (typeCode == null)
            throw new ArgumentException("未能获取类型判别参数.");

        if (typeCode.ToString() == "2")
            return myBikeAType;

        if (typeCode.ToString() == "4")
            return myBikeCType;

        throw new ArgumentException($"未知的类型判别参数值{typeCode}.");
    }
}
```

主要的配置思路为使用DeriveFrom方法来配置当前类派生自那个类,使用HasConcreteTypeSign方法来配置这个类在表里对应哪个字段的哪个值,对有子类的类使用HasConcreteTypeDiscriminator方法配置具体类型区分器,以及实现IConcreteTypeDiscriminator接口.

## 6.5版本配置

在6.5.0版本中,配置具体类型判别器的方法进行了优化,加入了没有配置具体类型判别器时使用默认的具体类型判别器的逻辑,故这个例子的配置部分可以简化为如下的样子:

```
//定义一个自行车实体配置
var bikeEntity = modelBuilder.Entity<Bike>();
bikeEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//此处需要配置类型判别器和根据哪个数据源字段的值来判断
//如果此处的具体类型判别器没有特殊逻辑 可以只传入判别字段名 使用Obase内置的判别器
bikeEntity.HasConcreteTypeDiscriminator("Type");
//Bike的Type字段是1 这里的值需要根据具体的类型进行调整 
//如果此基础类型是抽象的 此处可以配置一个如-1一类的值抽象的类型不会被创建 所以配置一个特殊值即可
bikeEntity.HasConcreteTypeSign(1);

//定义车灯实体配置
var bikeLightEntity = modelBuilder.Entity<BikeLight>();
bikeLightEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车轮实体配置
var bikeWheelEntity = modelBuilder.Entity<BikeWheel>();
bikeWheelEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车旗实体配置
var bikeFlagEntity = modelBuilder.Entity<BikeFlag>();
bikeFlagEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义车筐实体配置
var bikeBucketEntity = modelBuilder.Entity<BikeBucket>();
bikeBucketEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);

//定义一个特定的我的自行车A
var myBikeAEntity = modelBuilder.Entity<MyBikeA>();
myBikeAEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeAEntity.DeriveFrom<Bike>();
//MyBikeA的Type字段是2 这里的值需要根据具体的类型进行调整
myBikeAEntity.HasConcreteTypeSign(2);
//设置A和C的具体类型区分器 没有特殊逻辑 使用Obase内置的判别器
myBikeAEntity.HasConcreteTypeDiscriminator("Type");
//此处与父类一起保存于Bike
myBikeAEntity.ToTable("Bike");

//定义一个特定的我的自行车B
var myBikeBEntity = modelBuilder.Entity<MyBikeB>();
myBikeBEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeBEntity.DeriveFrom<Bike>();
//MyBikeB的Type字段是3 这里的值需要根据具体的类型进行调整
myBikeBEntity.HasConcreteTypeSign(3);
//此处与父类一起保存于Bike
myBikeBEntity.ToTable("Bike");

//定义一个特定的我的自行车C
var myBikeCEntity = modelBuilder.Entity<MyBikeC>();
myBikeCEntity.HasKeyAttribute(p => p.Code).HasKeyIsSelfIncreased(false);
//设置继承关系
myBikeCEntity.DeriveFrom<MyBikeA>();
//MyBikeB的Type字段是4 这里的值需要根据具体的类型进行调整
myBikeCEntity.HasConcreteTypeSign(4);
//此处与父类一起保存于Bike
myBikeCEntity.ToTable("Bike");

//定义车灯的关联
var bikeAssLight = modelBuilder.Association();
//关联端 关联映射
var bikeEnd1 = bikeAssLight.AssociationEnd<Bike>();
//启用延迟加载
bikeEnd1.AssociationReference(p => p.Light).HasEnableLazyLoading(true);
bikeEnd1.HasMapping("Code", "Code");
bikeAssLight.AssociationEnd<BikeLight>().HasMapping("Code", "LightCode");
bikeAssLight.ToTable("Bike");

//定义车轮的关联
var bikeAssWheel = modelBuilder.Association();
//关联端 关联映射
var bikeEnd2 = bikeAssWheel.AssociationEnd<Bike>();
//启用延迟加载
bikeEnd2.AssociationReference(p => p.Wheels).HasEnableLazyLoading(true);
bikeEnd2.HasMapping("Code", "BikeCode");
bikeAssWheel.AssociationEnd<BikeWheel>().HasMapping("Code", "Code");
bikeAssWheel.ToTable("BikeWheel");

//定义车旗的关联
var mybikeAssFlag = modelBuilder.Association();
//关联端 关联映射
var myBikeEnd1 = mybikeAssFlag.AssociationEnd<MyBikeA>();
myBikeEnd1.AssociationReference(p => p.Flag).HasEnableLazyLoading(true);
//启用延迟加载
myBikeEnd1.HasMapping("Code", "Code");
mybikeAssFlag.AssociationEnd<BikeFlag>().HasMapping("Code", "FlagCode");
mybikeAssFlag.ToTable("Bike");

//定义车筐的关联
var mybikeAssBucket = modelBuilder.Association();
//关联端 关联映射
var myBikeEnd2 = mybikeAssBucket.AssociationEnd<MyBikeB>();
myBikeEnd2.AssociationReference(p => p.Bucket).HasEnableLazyLoading(true);
//启用延迟加载
myBikeEnd2.HasMapping("Code", "Code");
mybikeAssBucket.AssociationEnd<BikeBucket>().HasMapping("Code", "BucketCode");
mybikeAssBucket.ToTable("Bike");
```
对于通常情况下,不再需要自行实现具体类型判别器了,接口仍然保留,如果有特殊的需求也可以自己实现,以上的例子中使用的是默认的判别器,所以原来的接口实现类都不再需要了.