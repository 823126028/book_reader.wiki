## spring mybatis读取流程:
1. DataSource 初始化。
2. SpringSessionFactoryBean 初始化，读取mybatis xml 文件，生成mapperFactoryBean。
3. MapperScan 类 读取指定包下面的mapper类，根据动态代理生成指定的mapper。实际调用的sqlSession invoke的代码。
4. 调用sql的method的key，其实是由namespace加action id组成的，所以namespace 要设置成mapper的key。

## spring 扫描原理。
1. spring 扫描指定的包，将beanName存储起来。然后执行autowire等一系列操作，默认beanName 是 类名小写。