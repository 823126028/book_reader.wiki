## spring mybatis读取流程:
1. DataSource 初始化。
2. SpringSessionFactoryBean 初始化，读取mybatis xml 文件，生成mapperFactoryBean。
3. MapperScan 类 读取指定包下面的mapper类，根据动态代理生成指定的mapper。实际调用的sqlSession invoke的代码。
4. 调用sql的method的key，其实是由namespace加action id组成的，所以namespace 要设置成mapper的key。

## spring 容器原理。

### IOC 
---

主要流程在 refresh:
key point:
1. invokeBeanFactroyPostProcessor 调用 各个processor 处理。

1. org.springframework.context.annotation.ConfigurationClassPostProcessor
2. 

### BeanFactoryPostProccessor:


