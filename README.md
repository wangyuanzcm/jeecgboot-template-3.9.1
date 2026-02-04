# JeecgBoot AI低代码平台模板项目

源码地址：https://github.com/jeecgboot/JeecgBoot

本项目采用jeecg-booot的3.9.1版本进行精简  
前端精简步骤参考：https://help.jeecg.com/ui/2dev/mini?_highlight=%E7%B2%BE%E7%AE%80

## 项目精简说明

本项目已对原 JeecgBoot 3.9.1 进行了精简，删除了以下模块和依赖：

### 已删除的模块
1. **微服务相关模块**
   - `jeecg-server-cloud` - 微服务模块
   - `jeecg-system-cloud-api` - 微服务 API 模块
   - `jeecg-boot-starter-cloud` - 微服务启动依赖
   - `jeecg-cloud-test-*` - 各种微服务测试模块

2. **演示模块**
   - `jeecg-module-demo` - 示例模块
   - `jeecg-boot-module-airag` - AI RAG 模块

3. **消息队列和分库分表模块**
   - `jeecg-boot-starter-rabbitmq` - RabbitMQ 消息队列
   - `jeecg-boot-starter-rocketmq` - RocketMQ 消息队列
   - `jeecg-boot-starter-shardingsphere` - 分库分表
   - `jeecg-boot-starter-shardingsphere-nacos` - 分库分表 Nacos 集成
   - `jeecg-boot-starter-mongon` - MongoDB 支持

### 已清理的配置
1. **Maven 依赖**
   - 移除了 Spring Cloud 相关依赖（spring-cloud-dependencies、spring-cloud-alibaba-dependencies）
   - 移除了 Nacos 版本配置
   - 移除了 Spring Cloud 版本配置
   - 移除了所有微服务相关的依赖声明

2. **POM 模块配置**
   - `jeecg-boot-module/pom.xml` - 清空了 modules 列表
   - `jeecg-module-system/jeecg-system-api/pom.xml` - 移除了 jeecg-system-cloud-api 模块
   - `jeecg-module-system/jeecg-system-start/pom.xml` - 移除了 jeecg-module-demo 依赖
   - 根 pom.xml - 移除了 SpringCloud profile 配置

3. **Profile 配置**
   - 移除了 SpringCloud 运行环境 profile

### 保留的核心模块
- `jeecg-boot-base-core` - 核心基础模块
- `jeecg-module-system` - 系统管理模块
- `jeecg-system-local-api` - 本地 API 模块
- `jeecg-system-biz` - 业务模块
- `jeecg-system-start` - 启动模块

# 开发环境

Node.js 18.x   
JDK17   
Maven   
Redis3.2+   
Mysql5.7+   

# 启动命令

server启动命令：

```
// 在server文件夹下执行
mvn clean install  
mvn spring-boot:run -pl jeecg-module-system\jeecg-system-start

```

web启动命令

```
pnpm install
pnpm run dev
pnpm run build
```

# 新建后端模块 
比如我要新建tongnian模块

第一步：
在jeecg-boot-module目录下执行

```
mvn archetype:generate ^
   -DgroupId=org.jeecgframework.boot3 ^
   -DartifactId=jeecg-module-tongnian ^
   -Dversion=3.8.3 ^
   -DarchetypeGroupId=org.jeecgframework.archetype ^
   -DarchetypeArtifactId=jeecg-boot-archetype ^
   -DarchetypeVersion=3.0
```

多行命令不生效的话，命令会依次提示填写：

- archetype： 默认选择7，直接回车即可
- groupId： 填写org.jeecgframework.boot3
- artifactId： 填写jeecg-module-tongnian
- version： 填写3.8.3
- package： 填写org.jeecgframework.boot3.tongnian

第二步：
修改jeecg-boot-module\pom.xml的配置，在<modules>标签下添加如下配置：

```
<module>jeecg-module-tongnian</module>
```
第三步：
在jeecg-system-start/pom.xml中添加新模块的依赖
```
 <dependency>
    <groupId>org.jeecgframework.boot3</groupId>
    <artifactId>jeecg-module-tongnian</artifactId>
    <version>${jeecgboot.version}</version>
</dependency>
```
注意需要补充模块依赖：

```
    <dependency>
      <groupId>org.jeecgframework.boot3</groupId>
      <artifactId>jeecg-boot-base-core</artifactId>
    </dependency>
```

最后运行：mvn clean install

# 自动生成代码配置

### 首先修改生成代码路径

主要参数说明：

    project_path：后端 Java 项目模块路径
    ui_project_path：前端 VUE3 项目路径
    bussi_package：业务包路径-这里与上述生成包路径是一致的

配置示例：   
```
project_path=D:\\github_repo\\tongnian_order\\server\\jeecg-boot-module\\jeecg-module-tongnian
ui_project_path=D:\\github_repo\\tongnian_order\\web
bussi_package=org.jeecg
```

默认情况下，代码生成器与平台共用同一个数据库。所以这里的数据库不需要修改

### 配置代码模板
默认情况下，代码生成器会使用jeecg-boot的默认代码模板。 默认代码模板路径为：
```
server\jeecg-module-system\jeecg-system-biz\src\main\resources\jeecg\code-template-online
```

如果需要自定义代码模板，需要修改jeecg_config.properties文件中的templatepath参数。

配置示例：
```
templatepath=/jeecg/code-template
```

注意对应的代码位置在：
```
server\jeecg-module-system\jeecg-system-start\config
```


### 在低代码-online表单开发中进行建表

这里涉及单表，主表，附表。需要先进行设计，确定好表之间的关系。

注意生成代码后，要手动执行sql脚本。