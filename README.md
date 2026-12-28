# Obase框架相关文档
本项目为Obase框架的相关文档,Obase是一款存储抽象层框架中间件,分别在dotNet和Java两种语言平台发布软件包,旨在为开发者提供一个统一的存储抽象层,使得开发者可以更专注于业务逻辑的实现,而不必过多关注底层存储的细节.

Obase框架是开源的并且使用GitHub Action发布软件包,以下为开源仓库地址:
- [Obase框架在dotNet平台的实现](https://github.com/lechengruangong/Obase4DotNet)
- [Obase框架在Java平台的实现](https://github.com/lechengruangong/Obase4Java)

## 目录结构
本文档相关的目录结构如下:
- Obase入门:此目录下是Obase的入门知识,为初次使用Obase的用户提供入门引导.
- Obase基础知识:此目录下为Obase基础知识,主要是概念性的内容,如果在阅读其他文档中遇到相关概念可以阅读这些文档.
- Obase进阶使用:此目录下为Obase的进阶使用文档,包含解决特定问题而开发的功能文档,特殊的配置示例和Obase可以二次开发的扩展点.
  
由于不同的语言平台中大部分Api的命名规则,参数等不一致,故大部分文档是区分具体的语言的,阅读时需根据自己所使用的语言进行选择,结尾是_dotNet的为dotNet平台的文档,结尾是_java的为java平台文档.

## 学习路径

推荐按照以下顺序学习Obase的使用.

1. 阅读Obase入门文件夹内的文档,按照[Obase入门目录](./Obase入门/README.md)阅读入门内容.
2. 遇到某些特定的问题想要解决,阅读[Obase进阶目录](./Obase进阶使用/README.md)寻找可以解决问题的文档并阅读相应的内容.
3. 在阅读文档时,遇到某些没有遇到过而是由Obase提出的概念,阅读[Obase基础目录](./Obase基础知识/README.md)寻找相应的文档阅读其中的内容.

## ObaseSkill

[ObaseSkill](https://github.com/lechengruangong/ObaseSkill) 是面向 AI 编码助手的 Obase 对象数据模型(ODM)配置技能包,目前适用于 Obase 6.5+ 的 .NET 平台,支持 ODM 配置的编写、审阅与修复,Java 平台暂未覆盖.安装与使用说明见仓库 README.
