有些时候我们的系统中可能存在多个不同的用户,他们购买我们的服务支撑自己的业务,这些业务对象需要根据用户进行区分.

为了应对这个需求,Obase提供了多租户的功能.

## 模型内配置多租户

首先,需要在引用Obase本体及数据源提供器之外,引用多租户插件.通常情况下,由于引用传递只需要引用对应的数据源提供器和多租户插件即可.

引入的配置类似如下形式,版本改为你需要的版本即可:

```
<dependency>
    <groupId>io.obase</groupId>
    <artifactId>providers.mysql</artifactId>
    <version>x.x.x</version>
</dependency>
<dependency>
    <groupId>io.obase</groupId>
    <artifactId>multi.tenant</artifactId>
    <version>x.x.x</version>
</dependency>
```
在引用了多租户件之后,模型配置中增加了一种新的扩展配置MultiTenantExtensionConfiguration<TEntity>,使用hasExtension方法即可配置多租户,此方法可以由实体型配置对象或者关联型配置对象调用.

hasExtension方法会返回MultiTenantExtensionConfiguration<TEntity>的实例,MultiTenantExtensionConfiguration有hasStringTenantIdMark(按多租户属性的类型还分为hasIntTenantIdMark、hasLongTenantIdMark和hasUUIDTenantIdMark)和hasTenantIdField方法用于配置多租户的标记属性和数据源字段,以下代码中的multiTenant就是要在配置多的实体型或者关联型配置对象(Java中需要把扩展配置类作为参数传入hasExtension,再自行声明返回值的类型):

```
//此处的Domain就是要配置多租户的类型
//创建多租户扩展
MultiTenantExtensionConfiguration<Domain> multiTenantExt = multiTenant.hasExtension(MultiTenantExtensionConfiguration.class);
//当类中有定义多租户属性时 指定某个属性为多租户标记
multiTenantExt.hasStringTenantIdMark(p -> p.getTenantId());
//当类中没有定义多租户属性时或者数据源的字段与属性名称不一致时 需要指定多租户映射字段和字段类型
multiTenantExt.hasTenantIdField("TenantId", String.class);
//设置全局的多租户ID 如果系统中需要一些属于全局的 可以被每个租户都查询的 需要配置此项
multiTenantExt.hasGlobalTenantId("00000000");
//在配置了全局多租户ID后 如果需要每个租户都查询到全局的 需要配置此项为true
multiTenantExt.hasLoadingGlobal(true);
```
此处可以分为两种配置,一种是类内有定义多租户的属性,一种是没有定义多租户的属性.

当然,对于Sql数据源,这两种情况都需要在映射表内存在多租户的字段.

第5行就是类内有定义多租户属性的情况,此种情况需要指定哪个属性是多租户属性,如果数据源的字段与属性名称相同,则只需要配置hasStringTenantIdMark

第7行是类内没有定义多租户字段或者数据源的字段与属性名称不一致的情况,此时需要配置数据源中哪个字段是多租户的字段和此字段的类型.

此外还有全局租户相关的配置,用于系统中存在需要被所有租户获取的对象的情况.

多租户属性只能是String,Integer,Long,UUID四种类型中的一种(hasTenantIdField的第二个参数还接受对应的int和long基本类型),hasTenantIdField的第二个参数和hasGlobalTenantId传入的值都必须与多租户属性的类型一致,否则会在配置时抛出异常.

另外,hasGlobalTenantId在设置全局租户ID的同时会把包含全局租户ID查询也一并启用(即内部会把loadingGlobal置为true),所以只有需要关闭它时才需要再调用hasLoadingGlobal(false).

## 依赖注入租户ID读取器

Obase使用依赖注入来实现对获取租户ID逻辑的解耦,所以在配置了多租户后,还要向Obase注入ITenantIdReader租户Id读取器的具体实现.

```
//为Obase注入租户ID读取器
ServiceContainerBuilder oBuilder = ObaseDependencyInjection.createBuilder(DataContext.class);
oBuilder.addSingleton(ITenantIdReader.class, TenantIdReader.class);
oBuilder.build();
```
此处的DataContext就是要注入的上下文类型,TenantIdReader则是ITenantIdReader的具体实现类,并且需要保证这段依赖注入代码仅运行一次

## 启用多租户

考虑到不一定是所有场景中都需要多租户,需要对上下文启用多租户才会根据多租户字段进行筛选,调用方法如下:

```
//省略一些构造上下文的代码 此处假定上下文已经构造出来了
MultiTenantExtensions.enableMultiTenant(context);
```

启用多租户后,此上下文对象会在查询时会根据多租户字段过滤记录并且在保存时为多租户字段赋值.

如果你希望这个上下文一直启用多租户,可以在构造函数里调用启用方法.

## 对最终生成 SQL 的影响

多租户对最终 SQL 的影响分为查询时的自动过滤和保存时的租户字段赋值两部分.

### 查询时追加的租户条件

仅当上下文调用了MultiTenantExtensions.enableMultiTenant(context)启用了多租户,并且查询的源类型(查询基点类型)配置了多租户扩展时,框架才会在查询开始执行时(BeginQuery阶段)为查询追加一个额外的Where条件.该条件由多租户模块(MultiTenantModule)根据配置自动生成:配置了租户标记属性(hasStringTenantIdMark等)时使用该属性(getter)对应的字段,否则使用框架补充的内部属性Obase_gen_tenantIdMark对应的字段(即hasTenantIdField指定的字段).

租户ID在每次查询开始执行时,通过依赖注入注册的ITenantIdReader读取当前上下文的租户ID(getTenantId),而不是在模型配置时固定.读到的值作为查询常量参与条件,最终由SQL翻译器作为参数绑定,不会直接拼接成字符串.

未启用全局租户查询时(loadingGlobal为false,这是默认值),只追加当前租户的条件.假设用户查询为:

```sql
SELECT ... FROM RoutePageVisitRecord WHERE VisitorId = @p0
```

启用多租户后,最终生成的SQL形如:

```sql
SELECT ... FROM RoutePageVisitRecord
WHERE (VisitorId = @p0) AND (<TenantId> = @tenantId)
```

启用了全局租户查询时(loadingGlobal为true),会同时允许当前租户和全局租户的数据,条件由当前租户ID和全局租户ID各生成一个等值条件后用OR连接:

```sql
SELECT ... FROM RoutePageVisitRecord
WHERE (VisitorId = @p0) AND ((<TenantId> = @tenantId) OR (<TenantId> = @globalTenantId))
```

其中<TenantId>是配置的多租户字段(hasTenantIdField,或hasStringTenantIdMark等所映射的字段),@tenantId是当前租户ID参数,@globalTenantId是全局租户ID参数.关于loadingGlobal:调用hasGlobalTenantId(...)设置全局租户ID时会把loadingGlobal默认置为true,只有需要关闭时才再调用hasLoadingGlobal(false)把它置回false.

即使没有任何用户查询条件,例如直接调用context.createSet(RoutePageVisitRecord.class).toList(),仍然会追加租户条件:

```sql
SELECT ... FROM RoutePageVisitRecord WHERE <TenantId> = @tenantId
```

filter、count、anyMatch、toList等由上下文执行的查询都会带上这个条件.未调用MultiTenantExtensions.enableMultiTenant(context),或者查询的源类型没有配置多租户扩展时,查询的SQL不会发生变化.

以上SQL均为概念性写法,实际的表名/列名引号、参数前缀(如@、?、$)、OR条件的括号与排列顺序由具体的数据源翻译器决定.

### 只作用于查询基点

与逻辑删除相同,租户条件按查询基点类型的配置追加.通过include一并加载的其它类型不会自动追加各自的多租户条件;需要以这些类型为查询基点直接查询时,才会按其配置追加租户条件.该条件也不改变include生成的关联表JOIN条件.

### 保存时写入租户字段

保存时,多租户模块会在开始保存单元(BeginSavingUnit阶段)把当前租户ID(同样通过ITenantIdReader读取)写入待保存对象的多租户字段,因此INSERT/UPDATE语句中该字段使用当前租户ID,无需在业务代码中手动赋值.查询时自动追加的租户条件只作用于查询,不能替代业务代码对显式传入租户ID的校验,也不意味着可以借助它实现所有写操作的租户隔离.

### 与其他功能叠加

租户条件与用户自己的查询条件之间是AND关系.同时启用逻辑删除或配置了TPH继承时,各功能会分别追加自己的条件,最终SQL的WHERE中各条件以AND相连,需要同时满足;某个功能未启用或源类型未配置时,不产生对应的条件.

接下来我们以一个具体的场景为例来介绍这个功能.

## 具体示例

考虑一个如下的场景,某个系统内存在多个推广员,他们会引导新用户访问一个聚合页并留下记录,这些推广员只需要查询自己推广的用户即可,此时可以将推广员视作系统的租户,他们的各种对象应当都是隔离的,此时就可以使用多租户.

示例使用SpringBoot 2.7.18进行,数据源为MySql,那么引用如下的包(具体版本号换成你需要的):

```
<dependency>
    <groupId>io.obase</groupId>
    <artifactId>providers.mysql</artifactId>
    <version>x.x.x</version>
</dependency>
<dependency>
    <groupId>io.obase</groupId>
    <artifactId>multi.tenant</artifactId>
    <version>x.x.x</version>
</dependency>
```
首先,定义实体类,这里定义了一个聚合页访问记录类,表示用户访问聚合页时留下的记录.

```
/**
 * 路由页面访问记录
 */
public class RoutePageVisitRecord {

    /**
     * 访问记录ID
     */
    private int recordId;

    /**
     * 访问者ID
     */
    private int visitorId;

    /**
     * 访问时间
     */
    private LocalDateTime visitTime;

    /**
     * 获取访问记录ID
     * @return 访问记录ID
     */
    public int getRecordId() {
        return recordId;
    }

    /**
     * 设置访问记录ID
     * @param recordId 访问记录ID
     */
    public void setRecordId(int recordId) {
        this.recordId = recordId;
    }

    /**
     * 获取访问者ID
     * @return 访问者ID
     */
    public int getVisitorId() {
        return visitorId;
    }

    /**
     * 设置访问者ID
     * @param visitorId 访问者ID
     */
    public void setVisitorId(int visitorId) {
        this.visitorId = visitorId;
    }

    /**
     * 获取访问时间
     * @return 访问时间
     */
    public LocalDateTime getVisitTime() {
        return visitTime;
    }

    /**
     * 设置访问时间
     * @param visitTime 访问时间
     */
    public void setVisitTime(LocalDateTime visitTime) {
        this.visitTime = visitTime;
    }
}
```
当然实际使用时还会有一些其他的属性,这里仅作示例,接下来进行配置:
```
//配置一个实体型
EntityTypeConfiguration<RoutePageVisitRecord> routeRecord = modelBuilder.entity(RoutePageVisitRecord.class);
routeRecord.hasKeyAttribute(p -> p.getRecordId()).hasKeyIsSelfIncreased(true);
routeRecord.toTable("RoutePageVisitRecord");
//配置多租户
MultiTenantExtensionConfiguration<RoutePageVisitRecord> multiTenantExtension = routeRecord.hasExtension(MultiTenantExtensionConfiguration.class);
//没在类内定义多租户字段 这里直接配置多租户字段名称和类型即可
multiTenantExtension.hasTenantIdField("TenantId", String.class);
```
这里的逻辑不涉及全局的租户也没有在类内定义租户ID,所以只需要配置自己的多租户字段名和类型.

再定义一个租户ID读取器TenantIdReader:

```
/**
 * 租户ID读取器
 */
public class TenantIdReader implements ITenantIdReader {
    /**
     * 获取租户ID
     *
     * @return 租户ID
     */
    @Override
    public Object getTenantId() {
        return "USER123";
    }
}
```
实际使用时,TenantIdReader的GetTenantId内改为自己的具体逻辑即可.

接下来进行依赖注入,对于SpringBoot项目,可以在启动文件里进行注入.代码如下:
```
//为Obase注入租户ID读取器
ServiceContainerBuilder oBuilder = ObaseDependencyInjection.createBuilder(DataContext.class);
oBuilder.addSingleton(ITenantIdReader.class, TenantIdReader.class);
oBuilder.build();
```
这里的第2行到第4行就是将ITenantIdReader注入Obase中的代码,注意创建依赖注入建造器时需要指定上下文的类型,且多租户需要的注入类型是ITenantIdReader,不能只将实现类的类型注入.

如果ITenantIdReader的具体实现需要用到由SpringBoot管理的某些服务,比如需要用RequestContextHolder获取某个固定的参数或者头信息,那么先定义一个Bean来获取Http请求:
```
/**
 * Http请求参数提取器
 */
@Component
public class HttpParamExtractor {

    /**
     * 提取请求参数的值
     * @param name 参数名称
     * @return 参数值
     */
    public String getParameter(String name) {
        HttpServletRequest request = getCurrentRequest();
        return request != null ? request.getParameter(name) : null;
    }

    /**
     * 提取请求头的值
     * @param name 头的键
     * @return 对应的值
     */
    public String getHeader(String name) {
        HttpServletRequest request = getCurrentRequest();
        return request != null ? request.getHeader(name) : null;
    }

    /**
     * 调用RequestContextHolder获取请求
     * @return 请求
     */
    private HttpServletRequest getCurrentRequest() {
        ServletRequestAttributes attrs =
                (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        return attrs != null ? attrs.getRequest() : null;
    }
}
```
这里定义了一个Http请求参数提取器并使用注解添加为SpringBoot的Bean,然后再修改一下TenantIdReader,在构造函数中注入一个我们定义的HttpParamExtractor:
```
/**
 * 租户ID读取器
 */
public class TenantIdReader implements ITenantIdReader {

    /**
     * Http请求提取器
     */
    private HttpParamExtractor extractor;

    /**
     * 初始化租户ID读取器
     * @param extractor Http请求提取器
     */
    public TenantIdReader(HttpParamExtractor extractor) {
        this.extractor = extractor;
    }

    /**
     * 获取租户ID
     *
     * @return 租户ID
     */
    @Override
    public Object getTenantId() {
        //没有注入提取器 返回null
        if(this.extractor == null)
            return null;
        //提取参数TenantId
        return this.extractor.getParameter("TenantId");
    }
}
```
启动文件也要做如下的修改:
```
//获取配置上下文 用于之后获取SpringBoot的Bean
ConfigurableApplicationContext context = SpringApplication.run(NoticeDemoApplication.class, args);
//为Obase注入租户ID读取器
ServiceContainerBuilder oBuilder = ObaseDependencyInjection.createBuilder(DataContext.class);
oBuilder.addSingleton(ITenantIdReader.class, TenantIdReader.class, p -> new TenantIdReader(context.getBean(HttpParamExtractor.class)));
oBuilder.build();
```
此处主要的修改为Obase依赖注入方法改为使用委托作为参数的注入方法,并在获取到ConfigurableApplicationContext后从SpringBoot的IOC容器中获取具体服务作为构造TenantIdReader的参数.

最后只要和平常一样调用保存新对象和查询的逻辑即可,唯一需要注意的是为上下文启用多租户:
```

//此处省略从SpringBoot的依赖注入中获取context的代码
//如果有需要 可以在对象上下文的构造函数里调用enableMultiTenant方法 这样所有构造出来的上下文就都是启用了多租户的

//启用多租户
MultiTenantExtensions.enableMultiTenant(context);
//新建对象
RoutePageVisitRecord record = new RoutePageVisitRecord();
record.setVisitorId(1);
record.setVisitTime(LocalDateTime.now());
//附加并保存对象
context.attach(record);
context.saveChanges();
```