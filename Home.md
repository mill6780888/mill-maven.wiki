### 说明
@作者:刘剑
@email:563084506@qq.com
> 这是我的一个私有maven仓库。准备一些自己常用的项目代码在这里面存储

### 添加仓库
```
<repositories>
     <repository>
         <id>haoch-maven-release-repository</id>
         <name>haoch-maven-release-repository</name>
         <url>https://raw.github.com/mill6780888/mill-maven/release/</url>
     </repository>
 </repositories>
```
### 一个父pom项目
> 用于初级阶段的一些常用jar包
```
<dependencies>
     <dependency>
        <groupId>priv.mill</groupId>
	<artifactId>parent-base</artifactId>
	<version>0.0.1-SNAPSHOT</version>
     </dependency>
 </dependencies>
```
> 如果你也想要发布maven项目，可以执行如下命令将你的项目打包到本地，然后再上传
```
mvn deploy -DaltDeploymentRepository=hengyunabc-mvn-repo::default::file:/home/hengyunabc/code
```