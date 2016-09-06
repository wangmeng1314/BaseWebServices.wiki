#### 为何选择mybatis？

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;我们都知道，mybatis是一款优秀的orm数据层框架，当然类似的框架还有很多，比如说经典的SSH搭配中的Hibernate,但是，mybatis让我们可以在sql的层面上对性能进行调优，我想，这正是它吸引我们的原因吧！

#### 如何整合？
1. 首先需要引入依赖的jar，在羡慕的pom.xml文件中均有列出。
2. 配置数据源，数据源的选用我们采取的是阿里巴巴开源的Druid数据源，据说这是最快也是监控功能最强大的数据源。
3. 配置mybatis配置文件，这个配置文件在配置sqlsession的时候需要引入。
4. 配置接口映射文件，在这个文件里面我们会写入具体sql。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;如此，即可实现spring整合mybatis框架。

#### 总结
暂无