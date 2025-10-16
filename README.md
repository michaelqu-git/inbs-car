### ！！！禁用IDEA内置终端，推荐Git Bash！！！
* IDEA内置的终端无法识别 . （包名，组名）
* IDEA内置终端无法识别 -DarchetypeArtifactId=
### 背景知识
* 原始文档：http://docs.weoa.com/docs/rJv8PqdD3gHR9VGv#anchor-YjuR
* 应用脚手架标准模块划分：http://docs.weoa.com/docs/vKXhvwwkPtK9rDxv
### 修改架构（创建者）
* 拉取代码：git@code.weoa.com:wekis/lunar-demo.git （lunar-demo-shaoqisun分支）
* 修改架构（目录，文件，配置文件等）
* 根目录下执行（lunar-demo）：
```
mvn clean install
mvn archetype:create-from-project
```
* 替换结构目录：lunar-demo\target\generated-sources\archetype\src\main\resources\META-INF\maven\archetype-metadata.xml
```
lunar-demo-web -> __artifactId__-web
lunar-demo-service -> __artifactId__-service
lunar-demo-db -> __artifactId__-db
lunar-demo-infra -> __artifactId__-infra
lunar-demo-batch -> __artifactId__-batch
lunar-demo-facility -> __artifactId__-facility
lunar-demo-common -> __artifactId__-common
```
* 在 target 目录执行：mvn install
```
cd target/generated-sources/archetype/
#本地部署
mvn install
mvn archetype:crawl
#远程部署
mvn deploy
```
### 生成架构（使用者）
* 创建脚手架项目：mvn archetype:generate
```
mvn archetype:generate \
-DarchetypeGroupId=cn.webank.cnc.lunar \
-DarchetypeArtifactId=lunar-demo-archetype \
-DarchetypeVersion=版本号 \
-DgroupId=cn.webank.cnc(默认) \
-DartifactId=应用名 \
-Dversion=版本号 \
-Dpackage=包名
-DinteractiveMode=false 非交互模式
```
**Demo：**
```
mvn archetype:generate -DarchetypeGroupId=cn.webank.cnc.lunar -DarchetypeArtifactId=lunar-demo-archetype -DarchetypeVersion=3.21.10-SNAPSHOT -DgroupId=cn.test.com -DartifactId=shaoqisun -Dpackage=com.nudt -Dversion=1.0-SNAPSHOT -DinteractiveMode=false
```