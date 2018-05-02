## spring mybatis读取流程:
1. DataSource 初始化。
2. SpringSessionFactoryBean 初始化，读取mybatis xml 文件，生成mapperFactoryBean。
3. MapperScan 类 读取指定包下面的mapper类，根据动态代理生成指定的mapper。实际调用的sqlSession invoke的代码。
4. 调用sql的method的key，其实是由namespace加action id组成的，所以namespace 要设置成mapper的key。

## spring 容器原理。

### IOC 
---
1. 如果是XmlClassPath 获取 xml里定义的bean。
2. 主要流程在 refresh:
   2.1. key point:  invokeBeanFactroyPostProcessor 调用 各个processor 处理。
      - 2.1.1 org.springframework.context.annotation.ConfigurationClassPostProcessor 处理进行注解扫包(Component, Service)
      - 2.1.2 org.mybatis.spring.mapper.MapperScannerConfigurer 进行扫描mybatis 包。


### BeanFactoryPostProccessor:


