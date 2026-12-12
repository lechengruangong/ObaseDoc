日常查询中最常用的操作是筛选(filter),而筛选条件往往需要根据请求参数动态拼接.直接拼装Lambda表达式既繁琐,又容易触发Java版Lambda表达式的限制(表达式中参与运算的值必须来自本地变量).为此Obase提供了PredicateCombiner类,用于在运行时拼接筛选条件.

关于查询方法与原生Sql的对应关系,可以参考[Obase的查询和原生Sql映射](./Obase的查询和原生Sql映射_java.md).

## 拼合条件

and和or各有三个重载,分别是

- public PredicateCombiner<T> and(final SerializedPredicate<T> filterExpression) 接受一个普通的谓词逻辑表达式

- public PredicateCombiner<T> and(LambdaExpression second) 接受一个解析完成的Lambda表达式

- public <R> PredicateCombiner<T> and(final SerializedFunction<T, R> getExpression, EPredicateType predicateType, Object value)  接受成员表达式,谓词运算符,参数值

其中第一个重载即接受普通的p->p.getCode() == parameter 这种的表达式,其中parameter必须为本地变量.

第二个重载可以接受predicateCombiner.getWrapper()的eq相等,ne不相等,lt小于,gt大于等数个方法的返回值,或者接受另外一个predicateCombiner.getLambdaExpression()的返回值.

第三个重载的参数分别为成员表达式p->p.getCode() ,谓词运算符(等于,不等于,大于,小于等等)和参数值,此处的第三个参数值可以不是普通变量.

然后还提供了一组equal,notEqual,lessThan等方法,这些方法均有两个重载

- public <R> PredicateCombiner<T> equal(final SerializedFunction<T, R> getExpression, Object value) 接受成员表达式和参数值

- public <R> PredicateCombiner<T> equal(final SerializedFunction<T, R> getExpression, Object value, ECombineType combineType) 接受成员表达式,参数值和拼合类型

第一个重载可以接受成员表达式p->p.getCode(),第二个参数为要运算的参数值并且以and的方式拼合条件

第二个重载可以接受成员表达式p->p.getCode(),第二个参数为要运算的参数值并且以第三个参数指定的方式拼合条件

这些方法的返回值都是拼合器自身以方便链式调用,这些方法当然可以混用,最终通过拼合器的.getLambdaExpression()获取最终的返回值.

## 示例

以下用一个分页查询的示例演示这些方法的使用.


```
/**
 * 表示客户
 */
public class Client {

    /**
     *表示年龄
     */
    private int age;

    /**
     * 客户ID
     */
    private long clientId;

    /**
     * 创建时间
     */
    private LocalDateTime createdTime = LocalDateTime.now();

    /**
     * 客户姓名
     */
    private String name;

    /**
     * 客户手机号
     */
    private String phoneNumber;

    /**
     * 性别
     */
    private eSex sex;

    /**
     * 反持久化构造函数
     * @param clientId 客户ID
     */
    protected Client(long clientId)
    {
        this.clientId = clientId;
    }

    /**
     * 使用姓名和手机号初始化客户
     * @param name 客户姓名
     * @param phoneNumber 客户手机号
     */
    public Client(String name,String phoneNumber){
        this.name = name;
        this.phoneNumber = phoneNumber;
    }

    /**
     * 获取客户姓名
     * @return 客户姓名
     */
    public String getName() {
        return name;
    }

    /**
     * 设置客户姓名
     * @param name 客户姓名
     */
    public void setName(String name) {
        this.name = name;
    }

    /**
     * 获取创建时间
     * @return 创建时间
     */
    public LocalDateTime getCreatedTime() {
        return createdTime;
    }

    /**
     * 反持久化用设置创建时间
     * @param createdTime 创建时间
     */
    void setCreatedTime(LocalDateTime createdTime) {
        this.createdTime = createdTime;
    }

    /**
     * 获取年龄
     * @return 年龄
     */
    public int getAge() {
        return age;
    }

    /**
     * 设置年龄
     * @param age 年龄
     */
    public void setAge(int age) {
        this.age = age;
    }

    /**
     * 获取客户ID
     * @return 客户ID
     */
    public long getClientId() {
        return clientId;
    }

    /**
     * 反持久化设置客户ID
     * @param clientId 客户ID
     */
    void setClientId(long clientId) {
        this.clientId = clientId;
    }

    /**
     * 获取客户手机号
     * @return 客户手机号
     */
    public String getPhoneNumber() {
        return phoneNumber;
    }

    /**
     * 设置客户手机号
     * @param phoneNumber 客户手机号
     */
    public void setPhoneNumber(String phoneNumber) {
        this.phoneNumber = phoneNumber;
    }

    /**
     * 获取性别
     * @return 性别
     */
    public eSex getSex() {
        return sex;
    }

    /**
     * 设置性别
     * @param sex 性别
     */
    public void setSex(eSex sex) {
        this.sex = sex;
    }

    @Override
    public String toString() {
        return "Client{" +
                "age=" + age +
                ", clientId=" + clientId +
                ", createdTime=" + createdTime +
                ", name='" + name + '\'' +
                ", phoneNumber='" + phoneNumber + '\'' +
                ", sex=" + sex +
                '}';
    }
}

```

这是一个简单的域类,假设我们有一个接口来分页的查询此域类对象,并使用以下的Dto作为参数.


```
/**
 * 通用的Api请求分页参数
 */
@Data
@NoArgsConstructor
@ToString
public class ClientRequest implements Serializable {

      /**
     * 客户名称
     */
    private String name;

    /**
     * 客户手机号
     */
    private String phoneNumber;

    /**
     * 性别
     */
    private eSex sex;

    /**
     *表示年龄
     */
    private int age;

    /**
     * 创建时间
     */
    @DateTimeFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime createdTime;

    /**
     * 页大小
     */
    private int pageSize;

    /**
     * 从1开始的页索引
     */
    private int pageIndex;

    /**
     * 获取具体跳过的数量
     * @return 具体跳过的数量
     */
    public int skip(){
        if(pageSize <= 0)
            pageSize = 0;
        if(pageIndex < 1)
            pageIndex = 1;

        return pageSize * (pageIndex - 1);
    }

    /**
     * 获取具体提取的数量
     * @return 具体提取的数量
     */
    public int limit(){
        if(pageSize <= 0)
            pageSize = 10;

        return pageSize;
    }
}
```

接口的代码如下:


```
//获取上下文
SampleObjectContext sampleObjectContext = this.context;
//构造条件拼合器
PredicateCombiner<Client> predicateCombiner = new PredicateCombiner<>();
//使用predicateCombiner.getWrapper()构造传入的拼合条件 此处也可以传入其他的表达式拼合的getLambdaExpression()
predicateCombiner.and(predicateCombiner.getWrapper().eq(Client::getSex, clientRequest.getSex()));
//如果存在关键字
if(clientRequest.getName() != null && !clientRequest.getName().isEmpty()){
    //使用指定EPredicateType进行拼合 需要成员表达式和值
    predicateCombiner.and(Client::getName, EPredicateType.Contains, clientRequest.getName());
}
//使用其他拼合方法 如equal lessThan greaterThanOrEqual 需要成员表达式和值 默认为与逻辑运算 也可以在第三个参数指定逻辑运算
predicateCombiner.equal(Client::getPhoneNumber,clientRequest.getPhoneNumber())
        .lessThan(Client::getCreatedTime,clientRequest.getCreatedTime())
        .greaterThanOrEqual(Client::getAge,clientRequest.getAge());
//查询总数
long count = sampleObjectContext.createSet(Client.class).count(predicateCombiner.getLambdaExpression());
if(count == 0)
    return ApiPagingResponse.success(clientRequest.getPageSize(),clientRequest.getPageIndex(),0);
//查询对象
List<Client> clients = sampleObjectContext.createSet(Client.class).filter(predicateCombiner.getLambdaExpression()).skip(clientRequest.skip()).limit(clientRequest.limit()).toList();
//组装结果
ClientDto[] result = clients.stream().map(p->new ClientDto(p.getAge(),p.getClientId(),
        p.getCreatedTime(),p.getName(),p.getPhoneNumber(),p.getSex())).toArray(ClientDto[]::new);
return ApiPagingResponse.success(result,clientRequest.getPageSize(),clientRequest.getPageIndex(),count);
```

这里的第6行,第10行和第13行分别使用了新的拼合方法:

第6行使用的方法需要调用predicateCombiner.getWrapper()的方法进行拼合,predicateCombiner.getWrapper()提供了eq相等运算,ne不相等运算,lt小于运算,gt大于运算,le小于等于运算,ge大于等于运算,cs字符串包含运算,sw字符串以XX开头运算,ew字符串以XX结尾运算.

第10行使用的方法需要自己指定运算符,EPredicateType包括的运算类型与predicateCombiner.getWrapper()提供的方法相同.

第13行的方法是指定运算类型的方法,如equal表示相等运算,此方法的第三个参数如果不传默认为与逻辑运算.

这些方法内部都有相应的检查,比如只支持Obase基元类型参与运算,某些类型不支持某些运算等.

## 复合条件

不过由于条件拼合器默认是平展的,即各个条件之间都是在同一优先级,形如A and B or C.

那么如果要拼合复合条件,比如(A or B) and(C or D)这种时,条件拼合器无法满足.

拼合器有两个静态方法用于构造复杂的表达式树.

```
PredicateCombiner<JavaBean> sub1 = new PredicateCombiner<>();
sub1.or(combiner.getWrapper().eq(JavaBean::getIntNumber,1)).or(combiner.getWrapper().eq(JavaBean::getIntNumber,20));
PredicateCombiner<JavaBean> sub2 = new PredicateCombiner<>();
sub2.or(combiner.getWrapper().eq(JavaBean::getString,"1号字符串")).or(combiner.getWrapper().eq(JavaBean::getString,"19号字符串"));

List<JavaBean> list = context.createSet(JavaBean.class).filter(PredicateCombiner.and(sub1.getLambdaExpression(),sub2.getLambdaExpression())).toList();
```

这里我们使用了两个条件拼合器,sub1和sub2.

他们各自的条件是intNumber=1 or intNumber=20和string="1号字符串" or string = "19号字符串".

在使用PredicateCombiner.and()这一静态方法后,拼合为条件((intNumber=1 or intNumber=20) and (string="1号字符串" or string = "19号字符串"))

那么获得的结果就是intNumber=1 且 string="1号字符串"的对象.

当然,对于较为简单的情况,你可以直接在拼合条件时增加括号来指定优先级.

## 说明

条件拼合器在拼接条件时直接获取值作为表达式的一部分,而不是把外部对象作为表达式的一部分传入,因此不会触发Lambda表达式"值必须为本地变量"的限制;关于该限制可以参考[Obase的查询和原生Sql映射](./Obase的查询和原生Sql映射_java.md)中Lambda表达式的限制一节.

拼合器默认是平展的,即各条件处于同一优先级;需要构造带括号的复合条件时,按上文"复合条件"一节拆成多个拼合器再组合.
