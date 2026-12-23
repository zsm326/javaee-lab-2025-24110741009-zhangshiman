# 书单分享系统（读书笔记分享平台）

Java EE 及高级开发课程实验仓库

- **学号**：24110741009
- **姓名**：张诗嫚
- **正式选题**：书单分享（读书笔记分享系统）
- **仓库规范**：`javaee-lab-2025-学号姓名`（因 GitHub 不允许中文，姓名用拼音 `zhangshiman`）

## 一、项目与目标

基于 Struts 2.5 + JSP + 原生 JDBC 的读书笔记分享平台，支持用户注册登录、书籍投稿与审核、封面上传与审核、书单管理、笔记互动（收藏/评论）。核心目标是实现「创建书单并发布到书单广场（含可见性流转）」的完整业务闭环，并落实四条真实业务规则。

## 二、技术栈与运行环境

| 分类 | 技术 |
| --- | --- |
| 后端 | Java EE 8（`javax.servlet.*`）、Struts 2.5.30、原生 JDBC |
| 前端 | JSP 2.3、JSTL、Bootstrap 3 |
| 数据库 | MySQL 8.0（utf8mb4） |
| 构建 | Maven 3.8+ |
| 运行环境 | JDK 8、Apache Tomcat 9.0.x（禁止 Tomcat 10+ / `jakarta.*`） |

本项目严格使用 Java EE 8 技术基线（`javax.*`），未引入 Jakarta EE、`jakarta.*` 或 Spring Boot 3 依赖。

## 三、目录结构（对照实验仓库规范）

| 目录/文件 | 作用 |
| --- | --- |
| `README.md` | 项目与目标说明、运行环境、数据库初始化说明、功能与接口使用 |
| `docs/需求/` | 需求规格说明、用例与业务规则、选题确认（含 AI 使用声明） |
| `docs/设计/` | 架构设计、数据库设计、接口清单 |
| `docs/测试/` | 测试用例、测试报告、缺陷记录与截图证据归档 |
| `docs/实验报告/` | 实验一～实验八完整报告（DOCX，含截图证据与搭档部署证明） |
| `src/` | 完整源代码（`src/main/java`、`src/main/resources`、`src/main/webapp`）与 `pom.xml` |
| `db/` | SQL 脚本、数据字典与数据库配置模板 |
| `DEPLOY.md` | 可从零复现的部署手册 |
| `deploy/` | 独立 Tomcat 启停脚本与一键验证脚本 |
| `AI_Log.md` | AI 辅助记录：提示词、输出摘要、采纳/拒绝及理由 |
| `.gitignore` | 排除编译产物、IDE 配置、数据库本地凭据 |

## 四、数据库初始化

1. 导入 `db/reading_share.sql`（自动创建 `reading_share` 库，utf8mb4，建表并写入演示数据）：

```bash
mysql -uroot -p --default-character-set=utf8mb4 < db/reading_share.sql
```

2. 配置数据库连接（二选一，**不要提交明文密码**）：
   - 复制 `db/db.properties.template` 到 `src/main/resources/db.properties`，按本机环境填写；
   - 或设置环境变量 `READING_DB_URL` / `READING_DB_USER` / `READING_DB_PASSWORD` 覆盖，无需重新打包 WAR。

## 五、构建与运行

```bash
mvn clean package -DskipTests
```

将 `target/JavaEEwork.war` 部署到 Tomcat 9，应用上下文 `/JavaEEwork`，访问 `http://localhost:8080/JavaEEwork/`。完整可复现步骤、故障分支与交付检查清单见 [DEPLOY.md](DEPLOY.md)。

预设演示账号见 `db/数据字典.md`。

## 六、功能与接口

五大功能模块与 Struts2 Action 接口清单见 `docs/设计/接口清单.md`；业务规则与验收标准见 `docs/需求/业务规则与验收标准.md`。

## 七、分支策略

- `main`：可运行主干
- `dev`：集成分支
- `feature-XXX`：功能模块分支（完成后经自测合入 `dev`）
