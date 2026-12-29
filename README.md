# 警校在线考试与试题练习系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52965) · [GitHub](https://github.com/ouyangxiaobai/police-exam-practice) · [Gitee](https://gitee.com/asdfasdasdfe/police-exam-practice)

QuestionController 维护试题，ExamPaperController 管理组卷，ExamController 处理考试流程。PracticeController 提供独立练习入口，便于分开验证练习和正式考试。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 考试入口

![考试入口](docs/1.png)

### 在线答题

![在线答题](docs/2.png)

### 练习列表

![练习列表](docs/3.png)

### 记录查询

![记录查询](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 19 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE policexam CHARACTER SET utf8mb4;
USE policexam;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven 3，在 pom.xml 所在目录运行 `mvn clean package`，将 target 下的 WAR 部署至 Tomcat 8.5，按实际上下文路径访问。 在 [根容器配置](src/main/webapp/WEB-INF/spring/root-context.xml) 填写本地数据库连接。运行前配置环境变量 `EXAM_AES_KEY`，使用独立的本地测试密钥。

请勿将本机数据库口令提交到仓库。

## 功能检查

录入两道选择题并组卷，使用测试学员提交一次答卷，核对得分和答题记录。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
