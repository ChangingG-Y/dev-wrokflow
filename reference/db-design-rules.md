# 数据库设计规范入口

## 主规范来源（直接读取）

执行数据库设计时，必须先读取公司 git 仓的源规范文件：

```
ai-coding/skills/mysql-design/SKILL.md
ai-coding/skills/mysql-design/references/templates/template.sql
ai-coding/skills/mysql-design/references/templates/news.sql
ai-coding/skills/mysql-design/references/templates/stats.sql
```

上述文件是数据库设计的权威来源，包含：命名规范、字段类型选择、审计字段规则、建表语法要求、模板使用方式、性能约束等完整规则。**不要靠记忆，每次设计前必须读取。**

## dev-workflow 补充规则

以下规则在 `ai-coding/skills/mysql-design/SKILL.md` 基础上补充，如有冲突以本规则为准：

### 1. 与方案文档联动

数据库设计结果必须同步到：

- `开发工作流记忆.md` → `方案与决策` 中记录表名、关键字段、索引决策
- `项目需求逻辑梳理.md` → `第6节：数据库与字段说明` 中维护完整表字段说明

### 2. DDL 输出位置

- DDL 文件输出到项目根目录，命名规则：`{模块名}.sql`（如 `news.sql`、`order.sql`）
- 若已有存量 SQL 文件，在同一文件中追加新表，不要另起文件
- 不需要 docs/ 子目录，直接放根目录

### 3. 设计完成后进入接口设计

完成 DDL 后，直接衔接接口设计阶段，将表结构作为接口设计的输入。
