本文将引导您部署yggdrasil-backend.

下面将在Debian环境下, Tomcat作为Web容器, MySQL作为数据库, 进行演示.

## 安装Redis
执行`sudo apt-get install redis-server`.

执行`redis-cli config set notify-keyspace-events Ex`开启Redis对key过期通知的支持.
> 如果提示 (error) ERR Unsupported CONFIG parameter: notify-keyspace-events 则说明Redis版本过低, 可以自己编译安装.

## 配置MySQL
安装过程略, 这里将新建一个数据库和用户给yggdrasil-backend使用, 数据库名叫yggdrasil, 用户名为yggdrasil, 密码为123456. 执行SQL:
```sql
CREATE DATABASE yggdrasil;
CREATE USER 'yggdrasil'@'localhost' IDENTIFIED BY '123456';
GRANT Alter,Create,Delete,Drop,Index,Insert,References,Select,Update ON yggdrasil.* TO 'yggdrasil'@'localhost';
FLUSH PRIVILEGES;
```

## 构建authlib-agent
构建依赖: OpenSSL, Maven, jdk1.8以上

下载authlib-agent的源码, 然后编辑configure.sh, 按情况修改配置. 下面对一些配置项进行介绍:

|配置项名称         |备注|
|------------------|---|
|AGENT_API_ROOT    |即yggdrasil-backend的api root. 如我要把验证服务部署到`https://auth.example.com/`下, 那么就填`https://auth.example.com/`.|
|AGENT_SKIN_DOMAINS|可以参阅[Skins & Capes # authlib的材质白名单机制](https://github.com/to2mbn/authlib-agent/wiki/Skins-&-Capes#authlib%E7%9A%84%E6%9D%90%E8%B4%A8%E7%99%BD%E5%90%8D%E5%8D%95%E6%9C%BA%E5%88%B6).|

配置完后执行`./build.sh`进行构建. 如果构建顺利完成则会在当前目录下产生`authlibagent.jar`和`yggdrasil-backend.war`, 它们分别是加载到Minecraft Client/Server中的javaagent, 和yggdrasil后端.

## 配置tomcat并部署yggdrasil-backend
`yggdrasil-backend.war`需要运行在web容器中, 要求的jre最低版本为1.8. 下面以tomcat为例. 使用其它web容器的可以参阅相应的文档.

yggdrasil-backend需要使用jndi数据源. 首先修改`<tomcat目录>/conf/context.xml`. 在`<Context>...</Context>`间添加:
```xml
<Resource name="yggdrasilDataSource" auth="Container" type="javax.sql.DataSource" username="<数据库的用户名>" password="<数据库的密码>" driverClassName="<jdbc驱动的全限定名>" url="<数据库的url>"/
```
例如, 我使用MySQL, 用户名为`yggdrasil`, 密码为`123456`, 使用`yggdrasil`这个数据库, 并且MySQL部署在本机上, 那么我的jndi数据源应该如下配置:
```xml
<Resource name="yggdrasilDataSource" auth="Container" type="javax.sql.DataSource" username="yggdrasil" password="123456" driverClassName="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost/yggdrasil"/>
```
然后在`<tomcat目录>/lib`下放置对应的jdbc驱动. 以MySQL为例, MySQL的jdbc驱动可从[Maven](https://search.maven.org/#search|ga|1|g%3A%22mysql%22%20a%3A%22mysql-connector-java%22)上下载.

将`yggdrasil-backend.war`复制到`<tomcat目录>/webapps`下, 启动tomcat, 这时yggdrasil-backend应该已经在`/yggdrasil-backend`上运行了.

### 解决内存泄露
为了防止webapp反复热部署造成内存泄露, 编辑`<tomcat目录>/conf/server.xml`, 在`<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />`的`classesToInitialize`中添加`java.util.prefs.FileSystemPreferences`(如果使用MySQL则还需要添加`com.mysql.jdbc.Driver`, 多个类之间用`,`分隔).
```xml
<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" classesToInitialize="java.util.prefs.FileSystemPreferences" />
```

## 配置Apache/Nginx
由于yggdrasil-backend的没有对管理api没有进行访问控制, 所以强烈不建议直接把tomcat对外暴露. 举上文的例子, 如果AGENT_API_ROOT为`https://auth.example.com/`, 那么就可以在auth.example.com上配置虚拟目录反向代理, 将`/`反向代理到tomcat的`/yggdrasil-backend/yggdrasil/`.

### 防止XFF伪造
> 关于XFF头(X-Forwarded-For)和XFF头伪造相关内容可以参阅Jerry Qu的[博文](https://imququ.com/post/x-forwarded-for-header-in-http.html).

yggdrasil-backend会读取XFF头来获取客户端的真实ip, 以便进行[访问控制](https://github.com/to2mbn/authlib-agent/wiki/Manager-API#mc%E6%9C%8D%E5%8A%A1%E7%AB%AF%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6api). 但因为XFF头可以被伪造, 所以会造成安全隐患. 解决方法是在第一级反向代理上清除客户端请求中的XFF头.

#### 对于Apache
在apache配置文件中添加:
```
LoadModule headers_module modules/mod_headers.so
```
以及
```
RequestHeader unset X-Forwarded-For
```

#### 对于Nginx
```
proxy_set_header X-Forwarded-For $remote_addr;
```

## 无Forge环境下加载authlibagent
在无Forge的环境下, authlibagent需要通过javaagent来载入. 这适用于所有jvm语言编写的程序, 包括客户端, 服务端, 启动器等. 方法为: 启动时在JVM参数中加入`-javaagent:<authlibagent.jar路径>`; 或配置环境变量`JAVA_TOOL_OPTIONS`为`-javaagent:<authlibagent.jar路径>`.

### 对于BungeeCord
如果使用bungeecord, 那么在所有服务端上都需要加载authlibagent, 但只应有bungeecord打开online-mode, 其它服务端应关闭online-mode.

### authlibagent参数
authlibagent默认会监控所有类加载(白名单内的包除外), 对字节码中的字符串常量进行分析和替换. 一般来说, 这不会造成明显的性能损耗. 该功能可以提供在`-javaagent:<authlibagent.jar路径>`后添加`=-exhaustive`关闭(添加`=+exhaustive`则开启, 该功能默认开启). 此时, authlibagent只会监控authlib中及bungeecord中几个的类, 进行预设好的字节码替换.

## Forge环境下加载authlibagent
如果您使用forge, 只需要将authlibagent.jar放入mods文件夹即可. 当然, 通过javaagent加载也是可以的.
