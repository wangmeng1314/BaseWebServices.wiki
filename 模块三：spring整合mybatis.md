#### 为何选择mybatis？

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;我们都知道，mybatis是一款优秀的orm数据层框架，当然类似的框架还有很多，比如说经典的SSH搭配中的Hibernate,但是，mybatis让我们可以在sql的层面上对性能进行调优，我想，这正是它吸引我们的原因吧！

#### 如何整合？
1. 首先需要引入依赖的jar，在羡慕的pom.xml文件中均有列出。
2. 配置数据源，数据源的选用我们采取的是阿里巴巴开源的Druid数据源，据说这是最快也是监控功能最强大的数据源。
3. 配置mybatis配置文件，这个配置文件在配置sqlsession的时候需要引入。
4. 配置接口映射文件，在这个文件里面我们会写入具体sql。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;如此，即可实现spring整合mybatis框架。
#### druid数据源

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当然，还有非常值得一提的的一个点，那就是我们使用的数据源，我们使用的数据源
是阿里开源的druid数据源，有人问了，我们为何不采取spring自带的DriverManagerDataSource，道理很简单，它不支持数据库连接池。而且，druid为我们提供了强大的监控功能，可以监控sql、接口、甚至会话。甚至可以将这些信息保存起来，对于一个轻量级的系统来说，你知道的，那简直太nice
了，它的sql防护墙也让我们的数据库安全多了一层保障。那么，我们只是配置了监控sql监控。在数据源的配置中加上

`xml<!-- sql统计 -->'

'<property name="filters" value="stat" />'


即可。需要更多配置的同学可以去github上搜索druid，我想它的wiki足以解答你的所有问题。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当然，如何去查看监控的信息也是我们需要特别关注的一个点：看的方式很简单，阿里已经把监控的界面内置到了druid的界面中去，假设你的项目是在本地启动的，端口为tomcat默认端口8080.
那你需要访问的页面是：

`http://localhost:8080/druid/index.html`

#### 总结
暂无