欢迎使用Obase!

Obase是一款存储抽象层框架中间件,致力于为大家带来统一的存储抽象层,使得开发者可以更专注于逻辑的实现,而不必过多关注底层存储的细节.

我们将会使用一个渐进的示例来为大家讲解Obase的使用.

我现在有一个简单的博客系统,我使用MySql作为数据源,有一个文章表(Article),其中有一些字段(比如Code,Title之类的).

我为这个表定义了对应的数据模型类
```
/**
 * 博客文章
 */
public class Article {

    /**
     * 文章代码
     */
    private String code;

    /**
     * 文章标题
     */
    private String title;

    /**
     * 获取文章代码
     * @return 文章代码
     */
    public String getCode() {
        return code;
    }

    /**
     * 设置文章代码
     * @param code 文章代码
     */
    public void setCode(String code) {
        this.code = code;
    }

    /**
     * 获取文章标题
     * @return 文章标题
     */
    public String getTitle() {
        return title;
    }

    /**
     * 设置文章标题
     * @param title 文章标题
     */
    public void setTitle(String title) {
        this.title = title;
    }
}
```
我现在要怎么使用Obase来通过数据模型类操作数据库?

### 安装Obase

首先,要安装Obase,在项目中引入如下的引用:
```
<dependency>
    <groupId>io.obase</groupId>
    <artifactId>providers.mysql</artifactId>
    <version>x.x.x</version>
</dependency>
```
此处引用的是Obase的MySql提供程序,因为之前提到使用的数据源是MySql,如果需要连接其他的数据源,请参考[Obase连接兼容的Sql数据源](../Obase进阶使用/Obase如何连接兼容的Sql数据源_java.md).

此处的版本号实际使用时根据需要来确定,一般选择最新版即可,具体的修改记录可在[Obase修改记录](https://github.com/lechengruangong/Obase4Java/releases)里查看.

### 定义上下文和上下文配置提供者

我们需要定义上下文和上下文配置提供者,其中上下文继承需要ObjectContext上下文配置提供者需要继承MySqlContextConfigProvider(此处继承MySqlContextConfigProvider是因为数据源为MySql,更多信息请参考[Obase连接兼容的Sql数据源](../Obase进阶使用/Obase如何连接兼容的Sql数据源_java.md)).

```
/**
 * 示例上下文
 */
public class SampleContext extends ObjectContext {
    /**
     * 构造ObjectContext对象
     *
     */
    protected SampleContext() {
        super(new SampleContextConfiguration());
    }
}

/**
 * 示例上下文配置
 */
public class SampleContextConfiguration extends MySqlContextConfigProvider {
    /**
     * 由派生类实现，获取数据库连接字符串
     *
     * @return 数据库连接字符串
     */
    @Override
    protected String getConnectionString() {
        return "数据库连接字符串";
    }

    /**
     * 由派生类实现 获取数据库用户名
     *
     * @return 数据库用户名
     */
    @Override
    protected String getConnectionUserName() {
        return "数据库用户名";
    }

    /**
     * 由派生类实现 获取数据库密码
     *
     * @return 数据库密码
     */
    @Override
    protected String getConnectionPassWord() {
        return "数据库密码";
    }

    /**
     * 使用指定的建模器创建对象数据模型
     *
     * @param modelBuilder 建模器
     */
    @Override
    protected void createModel(ModelBuilder modelBuilder) {
        //对Article数据模型类进行配置
        EntityTypeConfiguration<Article> articleEntity = modelBuilder.entity(Article.class);
        //配置主键映射 和 主键是否自增
        articleEntity.hasKeyAttribute(p -> p.getCode()).hasKeyIsSelfIncreased(false);
        //配置映射表
        articleEntity.toTable("Article");
    }
}
```

上下文的构造函数需要提供一个ContextConfigProvider类型的参数,此处使用的是继承MySqlContextConfigProvider的SampleContextConfiguration.

在上下文配置提供者SampleContextConfiguration中,需要重写一个JDBC相关的三个方法和一个createModel(ModelBuilder modelBuilder)方法.

方法getConnectionString只需要返回所使用的数据库连接字符串即可.

方法createModel(ModelBuilder modelBuilder)则需要配置Article的映射关系,首先将Article类注册为Entity,然后设置Article的主键和主键是否自增,最后配置Article在数据库所存储的表.

这里其实还需要配置Code和Title这些属性,但这些属性是Obase的基元类型,只需要使用默认配置即可,故在此处未进行配置.

在之后的[深入理解](./深入理解_java.md)这一篇中会对配置进行深入的介绍.

然后,就可以开始使用Obase来通过数据模型类操作数据库了.

### 新增对象

新增对象只需要构造一个Article对象,然后使用上下文attach这个对象,之后使用上下文saveChanges即可.
```
//构造上下文对象
SampleContext context = new SampleContext();
//构造一篇文章
Article article = new Article();
article.setCode("A0001");
article.setTitle("标题");
//将文章附加值上下文
context.attach(article);
//保存更改至数据库
context.saveChanges();
```
在执行saveChanges方法后,Article即保存至数据库内了.

对象附加、对象跟踪与保存的详细机制可以参考[Obase的对象管理](../Obase基础知识/Obase的对象管理_java.md).

### 查询对象

查询对象需要使用上下文的createSet方法获取对象集,然后在对象集上使用查询方法即可.
```
//查询Article表内第一条数据
Article article = context.createSet(Article.class).findFirst().orElse(null);
```
如果要执行筛选之类的操作,只需要调用filter等方法即可.
```
//查询Article表内Code == "A0001" 跳过 0 个 提取 1 个的所有数据
List<Article> articles = context.createSet(Article.class).filter(p -> p.getCode() == "A0001").skip(0).limit(1).toList();
```
对象集可以看做数据源中某张表的代理,查询操作会被映射为Sql查询.哪些方法可以映射为原生Sql,可以参考[Obase的查询和原生Sql映射](../Obase基础知识/Obase的查询和原生Sql映射_java.md).

更多关于上下文管理和查询的内容,可以参考[Obase如何使用上下文管理对象](Obase如何使用上下文管理对象_java.md).

### 修改对象

修改对象首先需要查询出对象,然后修改对象的属性,之后使用上下文saveChanges即可.

```
//查询对象
Article article = context.createSet(Article.class).findFirst(p -> p.getCode() == "A0001").orElse(null);
//修改标题
article.setTitle("新标题");
//保存更改至数据库
context.saveChanges();
```

Obase会把侦测saveChanges调用之前未保存的改动持久化至数据源内.

如果不希望先查询对象,也可以使用对象集的delete、setAttributes、increaseAttributes等就地修改方法,详见[Obase的就地修改](../Obase基础知识/Obase的就地修改_java.md).

### 删除对象

删除对象首先需要查询出对象,然后调用上下文的remove方法,之后使用上下文saveChanges即可.

```
//查询对象
Article article = context.createSet(Article.class).findFirst(p -> p.getCode() == "A0001").orElse(null);
//标记删除
context.remove(article);
//保存更改至数据库
context.saveChanges();
```

标记删除的生效时机与保存过程可以参考[Obase的对象管理](../Obase基础知识/Obase的对象管理_java.md).

### Tips
这里所查询对象,修改对象,删除对象等节中使用的上下文都是在新增对象时初始化的,关于更多的Obase上下文管理的参考,请阅读[Obase的上下文管理](Obase如何定义和管理对象上下文_java.md).
