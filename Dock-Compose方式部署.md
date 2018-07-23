在官方版本0.11.0的基础上对配置文件进行修改，以满足Docker-Compose方式进行部署，主要以下修改点：

* 通过Docker部署ConfigServer&AdminServer官方有相关资料，这里使用在注册到Eureka时指定特定IP地址，通过环境变量方式进行指定
eureka.instance.ip-address: ${instance_ip},这样主要解决了apollo-client无法访问Docker的VIP；ConfigServer&AdminServer都需要修改

* 修改apollo-portal中的meta_server只能通过配置文件配置或者Java 启动参数获取，无法直接通过环境变量，所以通过容器部署时无法通过环境变量获取正常meta_server，默认meta_server=localhost:8080;有两种方式1：修改源码使支持环境变量；2：修改启动脚本，通过环境变量获取启动参数从而正确获取meta_server地址。本文采取第二种方式

以下是通过Docker-compose 部署脚本

***
Dock-Compose方式部署

`version: '2'`

`services:`
  `apollo-config:`
    `image: apollo-configservice`
    `container_name: apollo-configservice-test`
    `ports:`
      `- "8080:8080"`
    `environment:`
      `- spring_datasource_url=jdbc:mysql://x.x.x.x:3306/ApolloPortalDB?characterEncoding=utf8&useSSL=false`
      `- spring_datasource_username=***`
      `- spring_datasource_password=***`
      `- dev_meta=http://192.168.60.60:8080`
      `- fat_meta=http://192.168.60.60:8080`
      `- uat_meta=http://192.168.60.60:8080`
      `- lpt_meta=http://192.168.60.60:8080`
      `- pro_meta=http://192.168.60.60:8080`
      `- apollo_profile=github`
      `- registry_ip=192.168.60.60`
    `volumes:`
      `- /tmp/logs:/opt/logs`
  `apollo-admin:`
    `image: apollo-adminservice`
    `container_name: apollo-adminservice-test`
    `ports:`
      `- "8090:8090"`
    `volumes:`
      `- /tmp/logs:/opt/logs`
    `environment:`
      `- spring_datasource_url=jdbc:mysql://x.x.x.x:3306/ApolloPortalDB?characterEncoding=utf8&useSSL=false`
      `- spring_datasource_username=***`
      `- spring_datasource_password=***`
      `- dev_meta=http://192.168.60.60:8080`
      `- fat_meta=http://192.168.60.60:8080`
      `- uat_meta=http://192.168.60.60:8080`
      `- lpt_meta=http://192.168.60.60:8080`
      `- pro_meta=http://192.168.60.60:8080`
      `- apollo_profile=github`
      `- registry_ip=192.168.60.60`
  `apollo-portal:`
    `image: apollo-portal`
    `container_name: apollo-portal-test`
    `ports:`
      `- "8081:8080"`
    `environment:`
      `- spring_datasource_url=jdbc:mysql://x.x.x.x:3306/ApolloPortalDB?characterEncoding=utf8&useSSL=false`
      `- spring_datasource_username=***`
      `- spring_datasource_password=***`
      `- dev_meta=http://192.168.60.60:8080`
      `- uat_meta=http://192.168.60.60:8080`
      `- fat_meta=http://192.168.60.60:8080`
      `- lpt_meta=http://192.168.60.60:8080`
      `- pro_meta=http://192.168.60.60:8080`
      `- apollo_profile=github,auth`
    `volumes:`
      `- /tmp/logs:/opt/logs`

以上所有修改都能正常运行并测试通过