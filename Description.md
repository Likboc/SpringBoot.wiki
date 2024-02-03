# IOC

IOC容器是Spring最核心的功能。实现了Bean的动态代理功能。

IOC核心接口是`BeanFactory` 实现了Bean的注册功能。 Spring使用`BeanDefinition`来描述一个Bean的信息，包含属性，构造函数，class类型等信息。同时提供`InstantiationStragety` 来确定实例化的方式，包括CGLIB,动态代理等。

# AOP

AOP 面向切片编程，使用动态代理和CGLIB等框架对类作修饰。

