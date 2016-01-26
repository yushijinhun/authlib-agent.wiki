# 配置
打开`configure.sh`文件, 会看到一些配置项, 根据注释和自己的需要修改即可.

(略)

# 构建
构建依赖:
 * bash
 * OpenSSL
 * Maven
 * jdk(1.8或更高)

在项目目录下执行`./build.sh`即可. 构建完成后会在当前目录找到`authlibagent.jar`和`yggdrasil-backend.war`两个文件. 它们分别是用于修改authlib的javaagent, 和yggdrasil后端.

# 部署
## authlibagent
authlibagent支持所有使用authlib进行正版验证的java程序, 包括Minecraft(Server)1.7+, MinecraftLauncher, CraftBukkit, Spigot等. authlibagent要求的jre最低版本为1.7. 在jvm的启动参数中加入`-javaagent:"<authlibagent.jar的路径>"`即可.

## yggdrasil-backend
`yggdrasil-backend.war`需要运行在web容器中, 要求的jre最低版本为1.8. 下面以tomcat为例. 使用其它web容器的可以参阅相应的文档.

yggdrasil-backend需要使用jndi数据源. 首先修改`<tomcat目录>/conf/context.xml`. 在`<Context>...</Context>`间添加:
```xml
<Resource name="yggdrasilDataSource" auth="Container" type="javax.sql.DataSource" username="<数据库的用户名>" password="<数据库的密码>" driverClassName="<jdbc驱动的全限定名>" url="<数据库的url>"/
```
例如, 我使用MySQL, 用户名为`yggdrasil`, 密码为`authlibagent_yggdrasil_backend`, 使用`yggdrasil`这个数据库, 并且MySQL部署在本机上, 那么我的jndi数据源应该如下配置:
```xml
<Resource name="yggdrasilDataSource" auth="Container" type="javax.sql.DataSource" username="yggdrasil" password="authlibagent_yggdrasil_backend" driverClassName="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost/yggdrasil"/>
```
然后在`<tomcat目录>/lib`下放置对应的jdbc驱动. 以MySQL为例, MySQL的jdbc驱动可从[Maven](https://search.maven.org/#search|ga|1|g%3A%22mysql%22%20a%3A%22mysql-connector-java%22)上下载.

**(此步可选)** 为了防止webapp反复热部署造成内存泄露, 编辑`<tomcat目录>/conf/server.xml`, 在`<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />`的`classesToInitialize`中添加`java.util.prefs.FileSystemPreferences`(如果使用MySQL则还需要添加`com.mysql.jdbc.Driver`, 多个类之间用`,`分隔).
```xml
<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" classesToInitialize="java.util.prefs.FileSystemPreferences" />
```
然后就可以打开tomcat, 将`yggdrasil-backend.war`复制到`<tomcat目录>/webapps`下, 如果webapp顺利deploy, 这时yggdrasil-backend应该已经在`http://<host>:<port>/yggdrasil-backend/`上运行了. (提示: 如果想让yggdrasil-backend运行在`http://<host>:<port>/`, 即`/`下, 将`yggdrasil-backend.war`命名为`ROOT.war`即可.

**注意:** 因为yggdrasil-backend的管理api没有进行访问控制, 所以强烈不建议直接把tomcat对外暴露. 推荐的做法是在apache或nginx上配置虚拟目录反向代理, 对外暴露`/yggdrasil`目录, `/api`则留给内部访问.