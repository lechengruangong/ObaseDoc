配置对象数据模型时,如果配置有误,一般需要等到建造对象数据模型时才会通过完整性检查发现,而建造对象数据模型需要配置数据源和连接字符串等与数据源相关的内容.有些场景下,我们希望在不进行任何数据源操作的前提下直接验证注册的模型,例如在单元测试中验证模型配置,或者在应用启动时提前发现模型配置的错误.

为此,Obase提供了一个抽象类OdmValidator,继承此抽象类并实现createModel方法注册模型之后,调用validate方法即可直接建造一次对象数据模型并对其进行完整性检查,整个过程不需要构造对象上下文,也不会连接或者访问数据源.

验证器自6.5.4可用.

在6.5.5中,验证通过时返回的完整映射关系视图增加了显式关联型属性的输出,建模过程中的部分配置错误也改为抛出带有明确说明的异常,这些变化在下文相应的位置说明.

## 定义验证器

OdmValidator位于io.obase.core.odm包,其中包含validate方法和抽象方法createModel(ModelBuilder modelBuilder),validate方法的返回值为ValidationResult,此返回值的内容见后文.

继承OdmValidator并实现createModel方法,将模型注册代码放入此方法即可:

```
/**
 * 班级模型的ODM验证器
 */
public class ClassOdmValidator extends OdmValidator {

    /**
     * 使用指定的建模器创建对象数据模型
     *
     * @param modelBuilder 对象数据模型建造器
     */
    @Override
    protected void createModel(ModelBuilder modelBuilder) {
        //配置班级
        EntityTypeConfiguration<Class> classEntity = modelBuilder.entity(Class.class);
        classEntity.hasKeyAttribute(p -> p.getId()).hasKeyIsSelfIncreased(true);
        classEntity.toTable("Class");

        //配置学生
        EntityTypeConfiguration<Student> studentEntity = modelBuilder.entity(Student.class);
        studentEntity.hasKeyAttribute(p -> p.getId()).hasKeyIsSelfIncreased(true);
        studentEntity.toTable("Student");
        modelBuilder.complex(Address.class);

        //配置教师
        EntityTypeConfiguration<Teacher> teacherEntity = modelBuilder.entity(Teacher.class);
        teacherEntity.hasKeyAttribute(p -> p.getId()).hasKeyIsSelfIncreased(true);
        teacherEntity.toTable("Teacher");

        //配置班级和学生的关系
        AssociationConfiguratorBuilder classStudent = modelBuilder.association();
        classStudent.associationEnd(Class.class).hasMapping("Id", "ClassId");
        classStudent.associationEnd(Student.class).hasMapping("Id", "Id");
        classStudent.toTable("Student");

        //配置任课关系
        AssociationTypeConfiguration<Teaching> teaching = modelBuilder.association(Teaching.class);
        teaching.associationEnd(p -> p.getClazz()).hasMapping("Id", "ClassId");
        teaching.associationEnd(p -> p.getTeacher()).hasMapping("Id", "TeacherId");
        teaching.toTable("Teaching");
    }
}
```

此处的注册代码与上下文配置提供器的createModel方法内的注册代码相同,关于模型注册可以参考[Obase如何配置对象数据模型](../Obase入门/Obase如何配置对象数据模型_java.md),关于配置提供器可以参考[Obase如何定义和管理对象上下文配置提供器](../Obase入门/Obase如何定义和管理对象上下文配置提供器_java.md).

推荐将模型注册代码提取为一个公共的注册类或者注册方法,由验证器和配置提供器共同调用,这样可以保证验证的模型与实际使用的模型是一致的,避免两处配置出现不同步的情况.

## 进行验证

定义好验证器之后,构造验证器并调用validate方法即可进行验证:

```
//构造验证器
ClassOdmValidator validator = new ClassOdmValidator();
//进行验证
OdmValidator.ValidationResult result = validator.validate();

//查看验证是否通过
if (result.getIsValid())
    System.out.println("模型验证通过");
else
    //验证未通过时getMessage返回的是完整性检查的错误信息
    System.out.println(result.getMessage());
```

validate方法每次调用时都会新建一个模型建造器并重新建造模型,所以可以反复调用,上一次的验证结果不会影响下一次验证,因此也可以直接在单元测试中这样断言:

```
@Test
public void modelShouldBeValid() {
    //进行验证 验证未通过时把错误信息作为断言消息输出
    var result = new ClassOdmValidator().validate();
    assertTrue(result.getIsValid(), result.getMessage());
}
```

需要注意的是,验证器建造的模型只在本次验证中使用,不会成为任何上下文的模型;而且由于验证器不提供上下文,建造模型时上下文的类型为空,所以与上下文类型相关的配置(例如多租户的租户标识)在验证器中不会生效,这类配置需要在真实的上下文中验证.

## 验证结果

validate方法的返回值ValidationResult包含getIsValid和getMessage两个方法,getIsValid表示验证是否通过,getMessage返回验证结果信息,验证通过和验证未通过时信息的内容是不同的.

### 验证通过

验证通过时getIsValid返回true,getMessage返回的是此对象数据模型的完整映射关系视图,内容与[Obase如何查看对象数据模型的映射关系](./Obase如何查看对象数据模型的映射关系_java.md)中介绍的getFullObjectDataModelMappingView方法返回的相同,可以直接输出用于查看模型的映射关系.

以上文的班级模型为例(示例中的类均位于valdemo.domain包下),验证通过后得到的信息类似于以下内容(此处仅节选班级的部分,实际输出会包含模型中所有实体型的映射关系):

```
本模型共包含3个实体型.

实体型valdemo.domain.Class的映射表为Class.
实体型valdemo.domain.Class共有1个主键.
1. 自增主键Id,映射类型int,映射字段Id.
实体型valdemo.domain.Class共有2个属性.
1. 简单属性Id,映射类型int,映射字段Id.
2. 简单属性Name,映射类型class java.lang.String,映射字段Name.
实体型valdemo.domain.Class共有2个关联引用.
1. 关联引用Students,对应关联型为io.obase.proxy.module.ImplicitAssociation_Class_Student_1,映射表为Student
在映射表Student中,共有关联端2个.
关联端valdemo.domain.Student的映射为:
主键Id映射为Id
关联端valdemo.domain.Class的映射为:
主键Id映射为ClassId
2. 关联引用Teachings,对应关联型为valdemo.domain.Teaching,映射表为Teaching
关联型valdemo.domain.Teaching共有3个属性.
1. 简单属性ClassId,映射类型int,映射字段ClassId.
2. 简单属性Course,映射类型class java.lang.String,映射字段Course.
3. 简单属性TeacherId,映射类型int,映射字段TeacherId.
在映射表Teaching中,共有关联端2个.
关联端valdemo.domain.Teacher的映射为:
主键Id映射为TeacherId
关联端valdemo.domain.Class的映射为:
主键Id映射为ClassId
...
```

从6.5.5起,如果关联引用对应的是显式关联型(例如上文中手动配置的任课关系Teaching),信息中还会输出此关联型上的属性,形如上文中的"关联型valdemo.domain.Teaching共有3个属性."及其后的属性列表,便于检查显式关联型自身的属性配置;隐式关联型没有属性,不会有这部分输出.

### 验证未通过

验证未通过时getIsValid返回false,getMessage返回的是按照类型分组的完整性检查错误信息,每一组信息中包含了类型名称(类型的全名),此类型下的错误个数以及具体的错误信息.

以忘记为课程类型配置主键的验证器为例:

```
/**
 * 一个没有为课程配置主键的验证器
 */
public class InvalidClassValidator extends OdmValidator {

    /**
     * 使用指定的建模器创建对象数据模型
     *
     * @param modelBuilder 对象数据模型建造器
     */
    @Override
    protected void createModel(ModelBuilder modelBuilder) {
        //配置课程时忘记配置主键
        modelBuilder.entity(Course.class).toTable("Course");
    }
}
```

此时得到的信息类似于以下内容:

```
类型valdemo.domain.Course存在1个完整性检查错误:
1. [ODM]实体Course未配置主键,请为实体指定主键属性.
```

错误信息前的[ODM]表示此错误是对象数据模型(Object Data Model)的错误,[SODM]表示此错误是序列化对象数据模型(Serialization Object Data Model)的错误,这两个前缀也同样定义在IntegrityCheckFailException的ODM_MESSAGE_PREFIX和SODM_MESSAGE_PREFIX常量中.关于序列化对象数据模型可以参考[Obase如何配置属性复杂序列化](./Obase如何配置属性复杂序列化_java.md).

建造模型时会先对序列化对象数据模型进行完整性检查,如果序列化对象数据模型的配置有误,则得到的信息内只会包含带[SODM]前缀的错误信息,此时不会再进行对象数据模型的完整性检查.序列化实体相关的错误信息类似于以下内容:

```
类型XXX存在1个完整性检查错误:
1. [SODM]XXX的构造器应有5个参数,实际只配置了1个.
```

以上两种错误信息的具体处理方式可以参考[Obase的对象数据模型完整性检查与错误速查](../Obase基础知识/Obase的对象数据模型完整性检查与错误速查_java.md).

## 审阅模型与配置项

从6.6.0起,ValidationResult除了getIsValid和getMessage之外,还提供模型与配置项快照的公开访问器,可用于审阅模型与配置项:

- getModel:验证通过时建造完成的对象数据模型(ObjectDataModel);验证未通过时为null.
- getConfiguration:验证时建模器的配置项快照(ModelConfigurationSnapshot),无论验证是否通过都会提供,因为快照是在建造模型之前生成的.

ModelConfigurationSnapshot包含以下只读集合:

| 方法 | 内容 |
|---|---|
| getTypeConfigurations | 配置项字典,键为类型,值为结构化类型配置项 |
| getImplicitAssociationConfigurators | 隐式关联建造器集合,每个建造器对应一段association()配置 |
| getIgnoredTypes | 被ignore忽略的类型 |
| getRegistrations | 配置项登记记录,每条记录包含getClrType(隐式关联块为null)、getEntry(Entity/Complex/Association/Association())与getSequence(从1起的登记顺序) |

这些信息主要用于发现那些不会触发完整性检查的问题:同一类型被重复配置(后写覆盖先写)、同一组关联端写了多段隐式关联(多出不会被使用的关联型)、类型既被ignore又被配置(配置不生效)等.getRegistrations是判断重复配置的依据,因为getTypeConfigurations中每个类型只会保留一个配置项,被覆盖的记录只留在登记序列里.

以下示例列出重复登记的配置项、重复的隐式关联块、以及被ignore又被配置的类型:

```java
OdmValidator.ValidationResult result = new DemoOdmValidator().validate();
ModelConfigurationSnapshot snapshot = result.getConfiguration();

Map<Class<?>, List<TypeConfigurationRegistration>> registrations = snapshot.getRegistrations().stream()
        .filter(p -> p.getClrType() != null)
        .collect(Collectors.groupingBy(TypeConfigurationRegistration::getClrType));

//同一类型登记了多次
registrations.forEach((type, list) ->
{
    if (list.size() > 1)
        System.out.println("类型" + type.getSimpleName() + "登记了" + list.size() + "次,只有最后一次生效");
});

//同一组关联端写了多段隐式关联
Map<String, List<AssociationConfiguratorBuilder>> blocks = snapshot.getImplicitAssociationConfigurators().stream()
        .collect(Collectors.groupingBy(AssociationConfiguratorBuilder::getEndsTag));
blocks.forEach((endsTag, list) ->
{
    if (list.size() > 1)
        System.out.println("端标签" + endsTag + "写了" + list.size() + "次,导航实际使用的是最后一段");
});

//被ignore又被配置
snapshot.getIgnoredTypes().forEach(type ->
{
    if (snapshot.getTypeConfigurations().containsKey(type))
        System.out.println("类型" + type.getSimpleName() + "既被忽略又建了配置项,该配置不生效");
});
```

验证通过时还可以在getModel中查找没有被任何实体的关联引用指向的关联型,这类关联型通常来自重复配置的隐式关联块,开启结构映射时会照常参与建表与建索引:

```java
ObjectDataModel model = result.getModel();
Set<StructuralType> used = model.getTypes().stream()
        .filter(p -> p instanceof EntityType)
        .flatMap(p -> p.getElements().stream())
        .filter(p -> p instanceof AssociationReference)
        .map(p -> ((AssociationReference) p).getAssociationType())
        .collect(Collectors.toSet());

model.getTypes().stream()
        .filter(p -> p instanceof AssociationType && !used.contains(p))
        .forEach(p -> System.out.println("关联型" + p.getClrType().getSimpleName() + "没有被任何实体引用"));
```

ModelBuilder本身也提供同样的信息:createConfigurationSnapshot方法生成快照,getTypeConfigurations、getImplicitAssociationConfigurators、getIgnoredTypes、getConfigurationRegistrations四个只读访问器分别对应快照中的集合.

### 以JSON摘要输出验证结果

从6.6.0起,ValidationResult重写了toString方法,可以直接输出一段带缩进的JSON摘要,便于在单元测试日志或问题报告中附上验证结论.摘要只保留需要优先处理的内容,字段固定,任何情况下都不会抛出异常:

| 字段 | 内容 |
|---|---|
| isValid | 验证是否通过,与getIsValid相同 |
| message | 验证结果信息,与getMessage相同,但只保留首行;首行超过200个字符时截断,getMessage有多行时在末尾附加"…（共N行）" |
| model | 模型的规模统计,包含types(类型总数)、entityTypes、complexTypes、associationTypes、elements(所有类型元素的个数)与associationReferences(所有实体型关联引用的个数);验证未通过时整个model为null |
| configuration | 配置项快照的统计,包含typeConfigurations、registrations、implicitAssociationBlocks、duplicateImplicitAssociations(端标签重复的隐式关联块数)、ignoredTypes与ignoredAndConfigured(既被忽略又被配置的类型数) |
| issues | 需要优先处理的问题列表,无问题时为[] |

issues按处理优先级排序,依次是:完整性检查未通过(只报第一条错误)、同一类型重复登记、同一类型的配置入口混用、同一组关联端配置了多段隐式关联、类型既被ignore又被配置、未被任何实体型的关联引用使用的关联型.摘要只给出数量与标签,要定位到具体的类型或关联端,仍需按上一节的示例遍历getConfiguration与getModel.

以一个只包含班级和学生两个实体型的模型为例,验证通过时得到的摘要类似于以下内容:

```json
{
  "isValid": true,
  "message": "本模型共包含2个实体型. …（共20行）",
  "model": {
    "types": 2,
    "entityTypes": 2,
    "complexTypes": 0,
    "associationTypes": 0,
    "elements": 4,
    "associationReferences": 0
  },
  "configuration": {
    "typeConfigurations": 2,
    "registrations": 2,
    "implicitAssociationBlocks": 0,
    "duplicateImplicitAssociations": 0,
    "ignoredTypes": 0,
    "ignoredAndConfigured": 0
  },
  "issues": []
}
```

如果配置中既有重复登记,又有被Ignore又被配置的类型,验证本身仍然通过(这两类问题不会触发完整性检查),但摘要会把它们列在issues中:

```json
{
  "isValid": true,
  "message": "本模型共包含1个实体型. …（共11行）",
  "model": {
    "types": 1,
    "entityTypes": 1,
    "complexTypes": 0,
    "associationTypes": 0,
    "elements": 2,
    "associationReferences": 0
  },
  "configuration": {
    "typeConfigurations": 2,
    "registrations": 3,
    "implicitAssociationBlocks": 0,
    "duplicateImplicitAssociations": 0,
    "ignoredTypes": 1,
    "ignoredAndConfigured": 1
  },
  "issues": [
    "重复登记: Class 被登记 2 次",
    "配置被忽略覆盖: Student 既被ignore又被配置"
  ]
}
```

其中重复登记只体现在registrations的计数与issues中,TypeConfigurations与model里都只保留最后一次生效的结果.

## 注意事项

- 验证器建造模型时不会执行结构映射,所以不会在数据源中建表,需要在数据源中建表时请参考[Obase如何配置结构映射](./Obase如何配置结构映射_java.md).
- validate方法只会捕获完整性检查未通过的异常IntegrityCheckFailException,如果注册代码中存在其他问题(例如配置的类型无法反射构造等),这些异常会直接抛出.
- 从6.5.5起,上述这些不属于完整性检查的问题多数会抛出附带说明的IllegalArgumentException,便于直接看出是哪一项配置有误,例如把构造函数参数误绑到关联引用等引用元素上时,异常信息会指出该构造函数参数不能绑定到该元素,该属性的类型是已注册的结构化类型(实体型或关联型),属于导航或关联,不是可落库的简单属性,关系应改用AssociationEnd加HasMapping加AssociationReference配置;派生类型没有配置具体类型判别值时,则会抛出说明需要先调用hasConcreteTypeDiscriminator再调用hasConcreteTypeSign的异常.
- 验证器会在执行完createModel方法之后再强制开启完整性检查,所以即使注册代码中(例如与上下文配置提供器共用的注册代码)调用了hasIntegrityCheck(false)关闭了完整性检查,验证时依然会执行完整性检查.
- 验证器与上下文配置提供器使用的是同一个ModelBuilder,ignore方法在验证器中同样生效:被ignore的类型不会进入模型(其配置项会被剔除,registerType推断类型时也会跳过),因此共用注册代码中的ignore调用应当保留,不要为了让验证通过而删除它——删掉反而会使验证的模型与实际使用的模型不一致.
- 需要注意的是,被ignore的类型如果仍被某个已配置类型的属性引用,该属性会被静默丢弃(既不建列也不报错),验证器与配置提供器都是如此,所以完整性检查发现不了这类漏配,需要自行核对属性是否都被建模.
- 验证器不会像上下文配置提供器那样自动加载扩展构件(配置提供器会扫描io.obase.odm.annotation、io.obase.logical.deletion、io.obase.multi.tenant包中的IAddonRegister实现并注册到建模器),模型如果依赖这些扩展对建模管道的介入,验证时的模型会与上下文中的模型不同,此时可以在createModel中自行调用ModelBuilder的useTypeAnalyzer、useProxyTypeGenerator、useComplementConfigurator、useMemberAnalyzer方法注册所需的扩展构件.
