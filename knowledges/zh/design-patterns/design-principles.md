# 设计原则

## 常见设计原则简述

---

## [SOLID](https://en.wikipedia.org/wiki/SOLID)

- [单一职责原则（SRP，Single Responsibility Principle）](https://en.wikipedia.org/wiki/Single-responsibility_principle)：
  一个类应该只有一个职责，也就是说，软件规范中只有某一部分的变更才应该能够影响该类的规范。
- [开闭原则（OCP，Open/Closed Principle）](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)：
  “软件实体……应该对扩展开放，对修改关闭。”
- [里氏替换原则（LSP，Liskov Substitution Principle）](https://en.wikipedia.org/wiki/Liskov_substitution_principle)：
  “程序中的对象应该能够被其子类型的实例替换，而不改变该程序的正确性。”
- [接口隔离原则（ISP，Interface Segregation Principle）](https://en.wikipedia.org/wiki/Interface_segregation_principle)：
  “多个特定客户端的接口优于一个通用接口。”
- [依赖倒置原则（DIP，Dependency Inversion Principle）](https://en.wikipedia.org/wiki/Dependency_inversion_principle)：
  应该“依赖于抽象，而[非]具体实现。”

## [合成复用原则（CRP，Composite Reuse Principle）或组合优于继承](https://en.wikipedia.org/wiki/Composition_over_inheritance)

“类应当优先通过组合（包含实现所需功能的其他类的实例）而非从基类或父类继承来实现多态行为和代码复用”——Knoernschild, Kirk (2002). 《Java Design - Objects, UML, and Process》

## [DRY（Don’t Repeat Yourself，不要重复自己）](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)

“系统中的每一份知识都必须拥有单一、明确、权威的表示。”

## [KISS 原则（KISS principle）](https://en.wikipedia.org/wiki/KISS_principle)

大多数系统在保持简单时运作得最好，而不是变得复杂；因此，简洁应当成为设计的核心目标，应避免不必要的复杂性。

## [迪米特法则（LoD，Law of Demeter）](https://en.wikipedia.org/wiki/Law_of_Demeter)

按照“信息隐藏”的原则，一个给定对象应当对其他任何事物（包括其子组件）的结构或属性做尽可能少的假设。

## [契约式设计（DbC，Design by contract）](https://en.wikipedia.org/wiki/Design_by_contract)

软件设计者应当为软件组件定义形式化、精确且可验证的接口规范，通过前置条件、后置条件和不变量来扩展抽象数据类型的常规定义。

## [封装（Encapsulation）](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))

将数据与操作该数据的方法捆绑在一起，或限制对对象某些组件的直接访问。封装用于将结构化数据对象的值或状态隐藏在类内部，防止未经授权的外部直接访问它们。

## [命令查询分离（CQS，Command-Query-Separation）](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation)

“函数不应产生抽象副作用……只有命令（过程）才被允许产生副作用。”——Bertrand Meyer：《Object-Oriented Software Construction》

## [最少惊讶原则（POLA，Principle of least astonishment）](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)

系统中的组件应当按照大多数用户所期望的方式运行。其行为不应让用户感到惊讶或意外。

## 语言级模块化单元（Linguistic-Modular-Units）

“模块必须对应于所用语言中的语法单元。”——Bertrand Meyer：《Object-Oriented Software Construction》

## 自文档化（Self-Documentation）

“模块的设计者应当努力使关于该模块的所有信息都成为模块自身的一部分。”——Bertrand Meyer：《Object-Oriented Software Construction》

## 统一访问原则（Uniform-Access）

“模块提供的所有服务都应当通过统一的表示法来访问，而不暴露它们是通过存储还是通过计算来实现的。”——Bertrand Meyer：《Object-Oriented Software Construction》

## 单一选择原则（Single-Choice）

“每当一个软件系统必须支持一组可选项时，系统中应当有且仅有一个模块知道它们的完整列表。”——Bertrand Meyer：《Object-Oriented Software Construction》

## 持久化闭包（Persistence-Closure）

“每当存储机制存储一个对象时，它必须同时存储该对象的依赖项。每当检索机制检索一个先前存储的对象时，它也必须检索该对象尚未被检索的任何依赖项。”——Bertrand Meyer：《Object-Oriented Software Construction》
