---
title: "数据库系统概论（第5版）· 第三章：关系数据库标准语言 SQL 复习笔记"
description: "按教材节次系统梳理 SQL：概述与组成、数据定义（模式/表/索引）、数据查询（单表、连接、嵌套、集合、派生表）、数据更新、空值处理与视图；含语法要点、例题、失分点与自测。"
pubDate: 2026-11-27
category: "学习与研究"
tags:
 - 数据库系统
 - 数据库原理
 - SQL
 - 数据查询
 - 视图
featured: false
draft: false
demo: false
---

> **教材**：《数据库系统概论（第 5 版）》，王珊、萨师煊，高等教育出版社，ISBN **978-7-04-040664-1**。
> **覆盖范围**：第三章「关系数据库标准语言 SQL」：3.1 概述、3.2 学生-课程数据库、3.3 数据定义、3.4 数据查询、3.5 数据更新、3.6 空值的处理、3.7 视图。
> **笔记归属**：[Whalica · 个人技术博客](https://whalica.github.io)
> **相关练习**：[作业3 · SQL](/blog/sql-3/)（35 题可作为本章自测；其中 3 道题的题库答案与教材冲突，笔记末尾会点名）。
> **阅读方式**：先记「六子句 + 执行顺序」，再按 定义 → 单表 → 多表 → 嵌套 → 集合 → 更新 → 视图 的顺序推进。

<!--
Whalica 博客发布配置（与仓库 src/content.config.ts 匹配）：
站点：https://whalica.github.io
仓库：https://github.com/Whalica/whalica.github.io
技术栈：Astro + Markdown + KaTeX
文章建议路径：src/content/posts/db-ch-3.md
本文 frontmatter 已包含 title、description、pubDate、category、tags、featured、draft、demo。
正式发布：draft: false、demo: false，pubDate 为实际发布日期。
站点本身的 SITE_URL 默认为 https://whalica.github.io，BASE_PATH 默认为 /；
它们是站点/Actions 配置，不要随意加进本文 frontmatter。
-->

# 第三章：关系数据库标准语言 SQL

## 0. 考前速览

### 0.1 本章究竟解决什么问题？

第二章把关系代数讲成「理论运算」，第三章要做的是把它**工程化**：用一套统一的语言完成建表、查询、更新、授权、建视图。本章要解决三件事：

1. **语言骨架**：SQL 的六子句，以及**书写顺序 ≠ 执行顺序**带来的限制；
2. **关系代数的 SQL 写法**：σ→`WHERE`、π→`SELECT`、×→`FROM 多表`、⋈→`JOIN … ON`；
3. **SQL 特有的语义坑**：空值三值逻辑、投影去重与 `DISTINCT` 的差别、内连接与外连接的差别。

SQL 的地位可以用一句话说明：**它是关系模型与用户之间的唯一标准接口**，也是数据库课程里分值最重、实践最多的一章。

### 0.2 重点与考查形式

| 内容 | 要求 | 重要程度 |
|---|---|---|
| SQL 的五个特点 | 能对应教材表述 | ★★★☆☆ |
| SQL 的组成（DDL/DML/DCL） | 会归类、会排除 | ★★★★★ |
| 模式/表/索引的定义与删除 | 语法正确、约束完整 | ★★★★☆ |
| 单表查询与 WHERE 各种谓词 | 会写会读，含 `LIKE`、`IS NULL` | ★★★★★ |
| 聚集函数与分组 | `GROUP BY`/`HAVING` 分工 | ★★★★★ |
| 连接查询（含自身、外连接） | 会判表数、会判类型 | ★★★★★ |
| 嵌套查询（`IN`/`ANY`/`ALL`/`EXISTS`） | 会写相关子查询 | ★★★★☆ |
| 集合查询 | `UNION` 去重、前提条件 | ★★★☆☆ |
| 数据更新 | 与约束结合（`NOT NULL`） | ★★★★★ |
| 空值处理 | 三值逻辑、`IS NULL` | ★★★★★ |
| 视图 | 虚表、可更新条件、四作用 | ★★★★☆ |

**定义 → 查询 → 更新 → 视图**

---

## 1. 3.1 SQL 概述

### 1.1 产生与发展

SQL（Structured Query Language，结构化查询语言）源于 IBM 的 SEQUEL，1986 年成为 ANSI 标准，1987 年成为 ISO 标准，此后有 SQL-89、SQL-92（SQL2）、SQL-99（SQL3）等版本。现在的主流 DBMS（Oracle、MySQL、SQL Server、PostgreSQL）都以 SQL 为核心，并各有方言扩展。

**关键点**：SQL 是**标准**，但各家实现有差异（比如 `TOP` 是 SQL Server 方言，`LIMIT` 是 MySQL/PostgreSQL 方言，标准里用 `FETCH FIRST`）。考试与移植代码时，**优先记标准写法**。

### 1.2 SQL 的五个特点

教材归纳五条，逐条理解比死记有用：

| # | 特点 | 含义 | 推论 |
|---|---|---|---|
| 1 | **综合统一** | 集 DDL、DML、DCL 于一体，语言风格统一 | 不必像早期系统那样用多种语言分工 |
| 2 | **高度非过程化** | 只说明「做什么」，不说明「怎么做」 | 存取路径由 DBMS 优化器决定（第 9 章） |
| 3 | **面向集合的操作方式** | 操作对象与结果都是**元组的集合** | 查询结果是表（可用于子查询、视图） |
| 4 | **以同一种语法结构提供多种使用方式** | 既可**自含式**（交互），也可**嵌入式**（宿主语言） | 前者直接提交，后者嵌入 C/Java 等 |
| 5 | **语言简洁、易学易用** | 核心动词只有 9 个 | `CREATE/DROP/ALTER/SELECT/INSERT/UPDATE/DELETE/GRANT/REVOKE` |

第 3 条有一个重要推论，叫做 **SQL 的封闭性**：

**查询结果仍是关系（表） ⇒ 可嵌套、可建视图、可插入**

这也是「视图是虚表」「子查询是临时表」能够成立的根本原因。

### 1.3 SQL 的组成：三类语言

| 类别 | 全称 | 动词 | 作用对象 |
|---|---|---|---|
| **DDL** | 数据定义语言 | `CREATE / ALTER / DROP` | 模式、表、视图、索引 |
| **DML** | 数据操纵语言 | `INSERT / UPDATE / DELETE / SELECT` | 数据（元组与属性值） |
| **DCL** | 数据控制语言 | `GRANT / REVOKE` | 权限、事务 |

**判定口诀**：**动结构 → DDL；动数据 → DML；动权限 → DCL。**

> **一个常见的口径问题**：有些资料单列「DQL（数据查询语言）」作为第四类。但教材的分类只有 **DDL/DML/DCL** 三类，**查询被归入 DML**。所以「SQL 不包括 DQL」这种说法在考试里按「正确」处理，理解上则要知道：**SQL 当然能查询，DQL 只是习惯叫法，不是官方独立类别**。

### 1.4 SQL 与三级模式

SQL 是三级模式结构的**具体落地**：

| 三级模式 | SQL 中的对象 | 说明 |
|---|---|---|
| 外模式 | **视图（VIEW）** | 用户视图，虚表 |
| 模式 | **基本表（TABLE）** | 实际存储数据的表 |
| 内模式 | **存储文件 + 索引** | 物理组织与存取路径 |

所以：`CREATE TABLE` 建模式层对象，`CREATE VIEW` 建外模式层对象，`CREATE INDEX` 动内模式层对象。三级模式一变，对应的 SQL 语句也就确定了。

---

## 2. 3.2 学生-课程数据库

教材全章使用同一个示例库，记住它，后面所有例子都能对上：

```sql
Student(Sno, Sname, Ssex, Sage, Sdept)
 -- 学号、姓名、性别、年龄、所在系

Course(Cno, Cname, Cpno, Ccredit)
 -- 课程号、课程名、先修课号、学分

SC(Sno, Cno, Grade)
 -- 学号、课程号、成绩
```

**三条语义约束**：

- `Sno → Sname, Ssex, Sage, Sdept`（学号决定学生）；
- `Cno → Cname, Cpno, Ccredit`（课程号决定课程）；
- `(Sno, Cno) → Grade`（一人一课一成绩）；
- `SC.Sno` 参照 `Student.Sno`，`SC.Cno` 参照 `Course.Cno`（参照完整性）。

---

## 3. 3.3 数据定义

### 3.1 模式的定义与删除

```sql
CREATE SCHEMA "S-T" AUTHORIZATION ZhangSan; -- 建模式并指定属主
DROP SCHEMA "S-T" CASCADE; -- 级联删除（连同其中对象）
DROP SCHEMA "S-T" RESTRICT; -- 限制删除（有对象则拒绝）
```

`CASCADE` 与 `RESTRICT` 这一对在 SQL 里反复出现（删表、删列、删模式），规则统一：

- **`RESTRICT`**：有依赖对象就**拒绝**；
- **`CASCADE`**：**级联**删除依赖对象。

### 3.2 基本表的定义、删除与修改

**（1）建表**

```sql
CREATE TABLE Student (
 Sno CHAR(9) PRIMARY KEY, -- 主码
 Sname CHAR(20) NOT NULL,
 Ssex CHAR(2) CHECK (Ssex IN ('男','女')), -- 用户定义完整性
 Sage SMALLINT,
 Sdept CHAR(20),
 UNIQUE (Sname) -- 表级约束示例
);
```

**（2）两类约束**

| 类别 | 写法 | 例 |
|---|---|---|
| **列级约束** | 直接写在列定义后 | `Sno CHAR(9) PRIMARY KEY` |
| **表级约束** | 写在所有列之后 | `PRIMARY KEY (Sno, Cno)`、`FOREIGN KEY (Sno) REFERENCES Student(Sno)` |

**复合主码只能写成表级约束**，因为涉及多列：

```sql
CREATE TABLE SC (
 Sno CHAR(9),
 Cno CHAR(3),
 Grade SMALLINT,
 PRIMARY KEY (Sno, Cno),
 FOREIGN KEY (Sno) REFERENCES Student(Sno),
 FOREIGN KEY (Cno) REFERENCES Course(Cno)
);
```

**（3）常用约束速查**

| 约束 | 作用 | 完整性类别 | 可空？ |
|---|---|---|---|
| `NOT NULL` | 禁止空值 | 用户定义（域） | 否 |
| `UNIQUE` | 取值唯一 | 用户定义 | **可空**（多数 DBMS 允许多个 NULL） |
| `PRIMARY KEY` | 唯一 + 非空 | **实体完整性** | 否 |
| `FOREIGN KEY … REFERENCES` | 外码参照 | **参照完整性** | 可空（除非是主码组成部分） |
| `CHECK` | 条件校验 | 用户定义 | — |
| `DEFAULT` | 默认值 | 用户定义 | — |

**（4）修改表结构**

```sql
ALTER TABLE Student ADD COLUMN Sbirth DATE; -- 加列
ALTER TABLE Student DROP COLUMN Sage; -- 删列（COLUMN 可省）
ALTER TABLE Student MODIFY COLUMN Sage SMALLINT; -- 改列类型（部分 DBMS 用 ALTER COLUMN）
ALTER TABLE SC ADD CONSTRAINT FK_SC_SNO
 FOREIGN KEY (Sno) REFERENCES Student(Sno); -- 加约束
ALTER TABLE SC DROP CONSTRAINT FK_SC_SNO; -- 删约束
```

> 关键区分：**`ALTER` 改结构，`UPDATE` 改数据**。看到「修改表结构」，答案只能是 `ALTER TABLE`。

**（5）删除表**

```sql
DROP TABLE SC CASCADE; -- 删除表，并删掉依赖它的对象
DROP TABLE SC RESTRICT; -- 若有视图/约束依赖它，则拒绝
```

**删除的范围**：`DROP TABLE` 删的是**表结构 + 数据 + 索引 + 触发器 + 依赖约束**，整张表消失；而 `DELETE FROM` 只删**行**，表结构保留。

| 目的 | 语句 |
|---|---|
| 删除部分/全部行 | `DELETE FROM 表 [WHERE …]` |
| 清空全部行（不可回滚、快） | `TRUNCATE TABLE 表` |
| **删除整张表** | **`DROP TABLE 表`** |
| 删除某列 | `ALTER TABLE 表 DROP COLUMN 列` |

> **一个必须点名的错误**：`DELETE TABLE 表名` **不是 SQL 语句**，任何 DBMS 都会报语法错误。撤销/删除表只有一条路——`DROP TABLE`。

### 3.3 索引

```sql
CREATE [UNIQUE] [CLUSTER] INDEX 索引名 ON 表名 (列名 [ASC|DESC], …);
DROP INDEX 索引名;
```

- 索引属**内模式**，用于加速存取；
- **`UNIQUE`** 表示此列值唯一；
- **`CLUSTER`** 表示聚簇索引（表中元组按此列物理排序，一个表最多一个）；
- 索引**不改变**关系模式语义，也不改变查询结果，只影响性能。

**代价**：索引加速查询，但拖慢插入/更新/删除（要维护索引），且占空间。所以不是越多越好。

### 3.4 数据字典

数据字典是 DBMS 内部的一组**系统表**，记录：模式、表、视图、索引、约束、用户权限等定义信息。用户通过系统视图查询，例如：

```sql
SELECT * FROM INFORMATION_SCHEMA.TABLES; -- 标准写法
```

---

## 4. 3.4 数据查询

### 4.1 单表查询

**（1）一般格式**

```sql
SELECT [ALL | DISTINCT] 目标列表达式 [AS 别名], …
FROM 表或视图
[WHERE 条件]
[GROUP BY 列 [HAVING 条件]]
[ORDER BY 列 [ASC | DESC]];
```

**书写顺序 vs 执行顺序**（本章最重要的一个知识点）：

| 阶段 | 子句 | 作用 |
|---|---|---|
| ① | `FROM` | 取表；多表则形成**笛卡儿积** |
| ② | `WHERE` | 对**行**筛选（不可用聚集函数） |
| ③ | `GROUP BY` | 分组 |
| ④ | `HAVING` | 对**组**筛选（可用聚集函数） |
| ⑤ | `SELECT` | 投影取列、`DISTINCT` 去重 |
| ⑥ | `ORDER BY` | 输出排序 |

由此可以直接推出两条限制：

- **`WHERE` 中不能出现聚集函数**（此时还没分组）；
- **`SELECT` 列表中的非聚集列必须出现在 `GROUP BY` 中**。

**（2）SELECT 子句的写法**

```sql
SELECT Sname, 2026 - Sage AS 出生年份 FROM Student; -- 表达式 + 别名
SELECT DISTINCT Sdept FROM Student; -- 去重
SELECT * FROM Student; -- 全部列
```

- **`DISTINCT`**：去掉结果中的重复行，作用对象是**整行**（多列时是组合值）；
- **`*`**：等价于按定义顺序列出所有列；
- **别名**：`列 AS 别名` 或 `列 别名`，用于结果列重命名与表达式列。

**（3）WHERE 的谓词**

| 谓词 | 语法 | 说明 | 例 |
|---|---|---|---|
| 比较 | `= > < >= <= != <>` | 基本比较 | `Sage > 20` |
| 确定范围 | `BETWEEN a AND b` | **闭区间** | `Sage BETWEEN 18 AND 25` |
| 确定集合 | `IN (值列表)` | 等价多个 `=` 的 `OR` | `Sdept IN ('CS','MA')` |
| 字符匹配 | `LIKE '模式'` | 见下 | `Sname LIKE '刘%'` |
| 空值 | **`IS NULL` / `IS NOT NULL`** | **不能用 `=`** | `Grade IS NULL` |
| 多重条件 | `AND / OR / NOT` | `AND` 优先于 `OR`，建议加括号 | `Ssex='男' AND Sage>20` |

**（4）LIKE 与通配符**

| 符号 | 含义 | 例 |
|---|---|---|
| `%` | 任意长度（**含 0 个**）字符 | `'张%'` → 张、张三、张某某 |
| `_` | **恰好 1 个**字符 | `'张_'` → 张三；`'张__'` → 张某某 |
| `[ ]` | 指定范围 1 个字符（SQL Server 扩展） | `'[张王]%'` |
| `ESCAPE` | 转义字符，匹配 `%`、`_` 本身 | `LIKE '%\%%' ESCAPE '\'` |

> **考场上唯一要数的东西**：`_` 的个数。目标串有几个字（不含通配符本身），就写几个 `_`。例：「张某某」是 3 个字，精确写法是 `'张__'`；`'张____'`（4 个下划线）要求 5 个字，匹配不上。

**（5）排序**

```sql
SELECT * FROM Student ORDER BY Sage DESC, Sname ASC;
```

- `ORDER BY 列 [ASC|DESC]`，**省略默认为 ASC（升序）**；
- 多列排序时每列可分别指定方向，先按第一列排，相等再按第二列排；
- `ORDER BY` 只影响**输出次序**，不改变结果集合的语义。

**（6）聚集函数**

| 函数 | 作用 | 是否忽略 NULL |
|---|---|---|
| `COUNT(*)` | 统计元组个数 | **不忽略**（含 NULL 行） |
| `COUNT(列)` | 统计该列非空值的个数 | **忽略 NULL** |
| `SUM(列)` | 求和（数值列） | 忽略 |
| `AVG(列)` | 平均（数值列） | 忽略 |
| `MAX(列)` / `MIN(列)` | 最大/最小 | 忽略 |

**（7）分组与 HAVING**

```sql
SELECT Cno, COUNT(*) AS 人数, AVG(Grade) AS 平均分
FROM SC
GROUP BY Cno
HAVING AVG(Grade) >= 80;
```

- `GROUP BY` 把元组按列值分组，**每组产生一行**；
- `HAVING` 对**组**筛选，可含聚集函数；
- `WHERE` 与 `HAVING` 的分工：**先 `WHERE` 筛行，再 `GROUP BY` 分组，最后 `HAVING` 筛组**。

> 单表查询的常见错误是「用 `WHERE` 筛聚集结果」，例如 `WHERE COUNT(*) > 2`——语法上不成立，必须改成 `HAVING`。

### 4.2 连接查询

**（1）等值连接与自然连接**

```sql
-- 等值连接（保留重复列）
SELECT Student.*, SC.*
FROM Student, SC
WHERE Student.Sno = SC.Sno;

-- 自然连接（去掉重复列）
SELECT Sno, Sname, Cno, Grade
FROM Student NATURAL JOIN SC;
```

**（2）自身连接**

同一张表与自己连接，**必须起别名**区分两次引用：

```sql
-- 查询每门课的间接先修课
SELECT FIRST.Cno, SECOND.Cpno
FROM Course FIRST, Course SECOND
WHERE FIRST.Cpno = SECOND.Cno;
```

**（3）外连接**

```sql
-- 左外：保留所有学生，没选课的也列出
SELECT Student.Sno, Sname, Cno, Grade
FROM Student LEFT OUTER JOIN SC ON Student.Sno = SC.Sno;
```

| 类型 | 保留谁 | 不匹配时 |
|---|---|---|
| `LEFT OUTER JOIN` | 左表全部 | 右侧补 `NULL` |
| `RIGHT OUTER JOIN` | 右表全部 | 左侧补 `NULL` |
| `FULL OUTER JOIN` | 两侧全部 | 各自补 `NULL` |

> 判定信号：「**不满足连接条件的元组也要输出**」= **外连接**；「只输出两边都匹配的」= **内连接**。

**（4）多表连接**

「要的字段跨几个表，就得连几个表」。例：查选修「数据库」课程的女生姓名，需要 `Student`（姓名、性别）、`Course`（课程名）、`SC`（选课事实）三张表：

```sql
SELECT S.Sname
FROM Student S, SC, Course C
WHERE S.Sno = SC.Sno AND SC.Cno = C.Cno
 AND C.Cname = '数据库' AND S.Ssex = '女';
```

**（5）`FROM` 多表没有条件会怎样**

```sql
SELECT * FROM Student, SC; -- 笛卡儿积：|Student| × |SC| 行
```

系统先做**笛卡儿积**，再由 `WHERE` 筛成连接。所以**漏写连接条件是初学者最严重的性能事故**——结果会按规模相乘爆炸。

### 4.3 嵌套查询

把一个 `SELECT` 的结果作为另一个查询的条件，即**子查询**。

| 类型 | 特征 | 执行方式 |
|---|---|---|
| **不相关子查询** | 子查询与父查询无关 | 子查询**先**执行一次，结果供父查询用 |
| **相关子查询** | 子查询引用了父查询的元组 | 父查询每取一行，子查询**执行一次** |

**（1）`IN` 谓词**

```sql
SELECT Sname FROM Student
WHERE Sno IN (SELECT Sno FROM SC WHERE Cno = '1');
```

**（2）比较运算符 + `ANY` / `ALL`**

```sql
SELECT Sname FROM Student
WHERE Sage > ANY (SELECT Sage FROM Student WHERE Sdept = 'CS');
```

**`ANY`/`ALL` 与聚集函数的等价关系（必背）**：

| 谓词 | 等价写法 | 直觉 |
|---|---|---|
| `> ANY` | `> MIN` | 大于「某一个」→ 打败最弱者即可 |
| `>= ANY` | `>= MIN` | — |
| `< ANY` | `< MAX` | — |
| `<= ANY` | `<= MAX` | — |
| `> ALL` | `> MAX` | 大于「所有」→ 必须打败最强者 |
| `>= ALL` | `>= MAX` | — |
| `< ALL` | `< MIN` | — |
| `<= ALL` | `<= MIN` | — |
| `= ANY` | `IN` | — |
| `<> ALL` | `NOT IN` | — |

> 注意 `>ANY` 与 `>=MIN` **不等价**：当取值恰好等于最小值时，前者为假、后者为真。

**（3）`EXISTS` 谓词**

`EXISTS` 只判断子查询结果**是否非空**，返回真/假，且**几乎总与相关子查询搭配**：

```sql
-- 选修了 1 号课程的学生
SELECT Sname FROM Student S
WHERE EXISTS (SELECT * FROM SC WHERE SC.Sno = S.Sno AND SC.Cno = '1');
```

**用 `EXISTS` 表达「全部」**（双重否定）——这是全章最难也最经典的写法：

```sql
-- 选修了全部课程的学生
SELECT Sname FROM Student S
WHERE NOT EXISTS (
 SELECT * FROM Course C
 WHERE NOT EXISTS (
 SELECT * FROM SC
 WHERE SC.Sno = S.Sno AND SC.Cno = C.Cno));
```

读法：「不存在一门课，他不存在选课记录」=「所有课他都选了」。

### 4.4 集合查询

```sql
(SELECT Sno FROM SC WHERE Cno = '1')
UNION
(SELECT Sno FROM SC WHERE Cno = '2');
```

| 运算 | 含义 | 是否去重 |
|---|---|---|
| `UNION` | 并 | **去重** |
| `UNION ALL` | 并 | **保留重复** |
| `INTERSECT` | 交 | 去重 |
| `EXCEPT`（Oracle 用 `MINUS`） | 差 | 去重 |

**前提**：参与运算的两个查询**列数相同、对应列的数据类型相容**（对应第二章集合运算的「同构」要求）。

### 4.5 基于派生表的查询

子查询出现在 `FROM` 中，相当于一张**临时表**：

```sql
SELECT Sdept, 平均年龄
FROM (SELECT Sdept, AVG(Sage) AS 平均年龄 FROM Student GROUP BY Sdept) AS T
WHERE 平均年龄 > 20;
```

要求：派生表**必须起别名**（多数 DBMS 强制），且其中的列可被外层引用。

### 4.6 SELECT 语句的完整结构

```sql
SELECT [ALL|DISTINCT] <目标列表达式> [别名], …
FROM <表名或视图名> [别名], … | (<SELECT 语句>) [AS 别名]
[WHERE <条件表达式>]
[GROUP BY <列名> [HAVING <条件表达式>]]
[ORDER BY <列名> [ASC|DESC]];
```

---

## 5. 3.5 数据更新

### 5.1 插入

```sql
-- 插入一个元组（按定义顺序给全部列）
INSERT INTO Student VALUES ('98030101','张三','男',20,'CS');

-- 插入部分列
INSERT INTO Student (Sno, Sname) VALUES ('98030102','李四');

-- 插入子查询结果（批量）
INSERT INTO DeptAge (Sdept, AvgAge)
SELECT Sdept, AVG(Sage) FROM Student GROUP BY Sdept;
```

**插入失败的三大原因**：

1. **违反 `NOT NULL`**：给非空列插 `NULL`；
2. **字符串没加单引号**：`VALUES(…, 必修)` 中 `必修` 是标识符，不是常量；
3. **值的个数/顺序与表定义不匹配**（未写列名时必须按定义顺序给全）。

### 5.2 修改

```sql
UPDATE Student SET Sage = Sage + 1; -- 全表
UPDATE Student SET Sage = 22 WHERE Sno = '98030101'; -- 按条件
UPDATE SC SET Grade = Grade + 5
WHERE Cno IN (SELECT Cno FROM Course WHERE Cname = '数据库');
```

`WHERE` 省略 = **全表更新**，这是最危险的操作之一。

### 5.3 删除

```sql
DELETE FROM Student WHERE Sno = '98030101';
DELETE FROM SC WHERE Grade < 60;
DELETE FROM SC; -- 删除所有行（表还在）
```

注意与 `DROP TABLE` 的区别：`DELETE` 删**行**，表结构与约束保留；`TRUNCATE` 也是删全部行，但更快且多数 DBMS 不可回滚。

---

## 6. 3.6 空值的处理

**三值逻辑**：SQL 的比较结果有三种——**TRUE / FALSE / UNKNOWN**。涉及 `NULL` 的比较与算术结果都是 `UNKNOWN`。

**四条规则**：

1. **判断空值只能用 `IS NULL` / `IS NOT NULL`**；`= NULL`、`<> NULL` 恒为 `UNKNOWN`，筛不出任何行；
2. **空值参与算术运算**，结果仍为 `NULL`；
3. **`NOT` 作用于 `UNKNOWN` 仍是 `UNKNOWN`**，所以 `NOT (A = NULL)` 也筛不出行（要用 `A IS NOT NULL`）；
4. **聚集函数**：`COUNT(*)` 含空值行，`COUNT(列)`、`SUM`、`AVG`、`MAX`、`MIN` **忽略空值**。

**语义提醒**：`NULL ≠ 0`，`NULL ≠ ''`（空串），`NULL` 表示「未知/不适用」。

```sql
-- 成绩为空（尚未登记）的学生
SELECT Sno FROM SC WHERE Grade IS NULL;
```

**插入时的空值**：未在 `INSERT` 中出现的列，若没有默认值，则被置为 `NULL`；但 `NOT NULL` 列不允许，会报错。

---

## 7. 3.7 视图

### 7.1 定义与删除

```sql
CREATE VIEW CS_Student (Sno, Sname, Sage) AS
SELECT Sno, Sname, Sage FROM Student WHERE Sdept = 'CS';

DROP VIEW CS_Student;
```

- 视图是**虚表**：数据库中只存**视图的定义**，不存对应数据；数据仍在基本表中；
- 视图可以基于一个或多个基本表，也可以基于其他视图（视图套视图）；
- 视图的属性列名可自定义（如上面的 `(Sno, Sname, Sage)`），但列数必须与子查询一致。

### 7.2 视图的作用（四条，教材原文口径）

| 作用 | 说明 |
|---|---|
| **简化用户操作** | 把多表连接、复杂条件封装，用户只写 `SELECT * FROM 视图` |
| **使用户能以多种角度看待同一数据** | 同一基本表可建多个视图，反映不同视角 |
| **对重构数据库提供一定程度的逻辑独立性** | 基本表拆分/合并时，用视图保持原有外部接口 |
| **能够对机密数据提供安全保护** | 只把允许的列/行暴露在视图里，并配合授权 |

**必须澄清的一条**：视图**能加快编写**，但**不能加快执行**。因为查询视图时 DBMS 要把视图**展开**成对基本表的查询再执行，可能更慢（除非是物化视图/索引视图，那是另一机制）。

### 7.3 视图的可更新性

**可更新视图**（一般指行列子集视图）：由**单个基本表**导出、且只去掉某些行与列，通常可做 `INSERT/UPDATE/DELETE`。

**不可更新的情形**（导致视图不能唯一有意义地映射回基本表）：

- 视图由**多个基本表**连接得到；
- 含**聚集函数**、`GROUP BY`、`HAVING`；
- 含 `DISTINCT`；
- 含**表达式**列（如 `Sage+1`）；
- 含子查询，且子查询涉及外层表。

---

## 8. 例题精讲

### 例 1：单表查询五连问

基于 `Student(Sno,Sname,Ssex,Sage,Sdept)`，写出：

1. 查询 CS 系年龄小于 22 的学生姓名与年龄；
2. 查询姓「刘」的第三个字为「伟」的学生（姓名共 3 字）；
3. 查询各系人数，只列出人数大于 2 的系；
4. 查询年龄不在 18–22 之间的学生；
5. 查询没有成绩记录的学号（`SC` 中 `Grade IS NULL`）。

<details>
<summary>参考答案</summary>

```sql
-- 1
SELECT Sname, Sage FROM Student WHERE Sdept='CS' AND Sage<22;

-- 2 姓名 3 字：刘 + 1 个任意字 + 伟
SELECT Sname FROM Student WHERE Sname LIKE '刘_伟';

-- 3
SELECT Sdept, COUNT(*) FROM Student GROUP BY Sdept HAVING COUNT(*) > 2;

-- 4
SELECT Sname FROM Student WHERE Sage NOT BETWEEN 18 AND 22;

-- 5
SELECT Sno FROM SC WHERE Grade IS NULL;
```

</details>

### 例 2：多表查询

查询「选修了『数据库』课程且成绩 90 分以上」的学生姓名与成绩。

<details>
<summary>参考答案</summary>

```sql
SELECT S.Sname, SC.Grade
FROM Student S, SC, Course C
WHERE S.Sno = SC.Sno AND SC.Cno = C.Cno
 AND C.Cname = '数据库' AND SC.Grade > 90;
```

要点：三张表（姓名在 `S`、课程名在 `C`、成绩在 `SC`），两个等值条件把外键对上主键。

</details>

### 例 3：连接类型的选择

「列出所有学生及其选课门数，没选课的学生也要出现，门数记 0」，怎么写？

<details>
<summary>参考答案</summary>

```sql
SELECT S.Sno, S.Sname, COUNT(SC.Cno) AS 门数
FROM Student S LEFT OUTER JOIN SC ON S.Sno = SC.Sno
GROUP BY S.Sno, S.Sname;
```

要点：**左外连接**保留所有学生；`COUNT(SC.Cno)` 而非 `COUNT(*)`，这样没选课的学生计数为 0。

</details>

### 例 4：`EXISTS` 表达「全部」

用 `EXISTS` 写「选修了全部课程的学生姓名」。

<details>
<summary>参考答案</summary>

```sql
SELECT Sname FROM Student S
WHERE NOT EXISTS (
 SELECT * FROM Course C
 WHERE NOT EXISTS (
 SELECT * FROM SC
 WHERE SC.Sno = S.Sno AND SC.Cno = C.Cno));
```

读法：**不存在一门课，该学生没有选**。这是「全程量词」的标准 SQL 写法。

</details>

### 例 5：视图与授权

1. 建一个只含 CS 系学生学号与姓名的视图；
2. 把该视图的查询权限授予用户 `U1`；
3. 该视图能否执行 `INSERT`？

<details>
<summary>参考答案</summary>

```sql
CREATE VIEW CS_S AS SELECT Sno, Sname FROM Student WHERE Sdept='CS';
GRANT SELECT ON CS_S TO U1;
```

3. **一般可以**（行列子集视图）；但插入时若新元组 `Sdept` 不是 `CS`，就会「插进去却查不到」，所以多数 DBMS 要求插入能满足视图定义条件（`WITH CHECK OPTION` 可强制检查）。

</details>

---

## 9. 常见失分点与纠正

| 容易犯的错误 | 正确理解 |
|---|---|
| 用 `DROP` 删数据、用 `DELETE` 删表 | `DELETE` 删**行**，`DROP` 删**表** |
| 写 `DELETE TABLE 表` | 不存在；删表用 `DROP TABLE` |
| 认为 `ORDER BY` 省略为降序 | **省略为升序 ASC** |
| 用 `TOP N` / `LIMIT` 去重 | 去重只有 `DISTINCT`，`TOP/LIMIT` 是限行 |
| 用 `= NULL` 判空 | 只能用 `IS NULL` / `IS NOT NULL` |
| 在 `WHERE` 里用聚集函数 | 聚集函数只能出现在 `SELECT`、`HAVING`、`ORDER BY` |
| 把 `HAVING` 当行过滤 | `WHERE` 筛行，`HAVING` 筛**组** |
| 认为 `INNER JOIN` 会保留不匹配行 | 保留要 `OUTER JOIN` |
| 自身连接不起别名 | 必须 `FROM SC S1, SC S2` |
| 把 `LIKE '张_'` 当作「张某某」 | `_` 只匹配 1 个字符，3 字姓名要 `'张__'` |
| 认为 `SELECT 列` 等价于关系代数投影 | 投影**必去重**，SQL 默认**不去重** |
| 认为视图能加快查询执行 | 视图只加快**编写**，执行时还要展开 |
| 认为 `FROM A,B` 会自动等值连接 | 无条件是**笛卡儿积**，会导致结果爆炸 |
| 认为 `COUNT(*)` 与 `COUNT(列)` 一样 | 后者**忽略空值** |

**另有三道「题库答案与教材冲突」的经典题，值得单独记一句：**

| 题目问法 | 题库常见错答 | 教材口径 |
|---|---|---|
| 「撤销数据库中的表」 | `DELETE TABLE` | **`DROP TABLE`**（§3.3.2） |
| 「输出无重复记录用哪个保留字」 | `TOP N PERCENT` | **`DISTINCT`**（§3.4.1） |
| 「不满足连接条件的元组也输出」 | `INNER JOIN` | **`OUTER JOIN`**（§2.4.2） |

---

## 10. 自测题

### 题 1：语法纠错

找出并改正错误：

1. `SELECT Sname, Sage FROM Student WHERE Sage >= 18 ORDER BY Sage;`
2. `SELECT Sname FROM Student WHERE Sdept = 'CS' AND COUNT(*) > 2;`
3. `SELECT Sname FROM Student WHERE Sage = NULL;`
4. `DELETE TABLE Student WHERE Sno = '001';`

<details>
<summary>参考答案</summary>

1. **没错**（`ORDER BY` 省略方向默认 ASC）。
2. **错**：`WHERE` 不能含聚集函数。若意图是「人数大于 2 的系」，应 `GROUP BY Sdept HAVING COUNT(*) > 2`。
3. **错**：应为 `Sage IS NULL`。
4. **错**：应为 `DELETE FROM Student WHERE …` 或 `DROP TABLE Student`。

</details>

### 题 2：分组与聚集

写一句 SQL，输出平均成绩大于 80 的课程号与平均分。

<details>
<summary>参考答案</summary>

```sql
SELECT Cno, AVG(Grade) AS 平均分
FROM SC
GROUP BY Cno
HAVING AVG(Grade) > 80;
```

</details>

### 题 3：`ANY` 与聚集

`WHERE Sage > ANY (SELECT Sage FROM Student WHERE Sdept='CS')` 等价于哪种写法？

<details>
<summary>参考答案</summary>

```sql
WHERE Sage > (SELECT MIN(Sage) FROM Student WHERE Sdept='CS')
```

记忆：`> ANY` ⟺ `> MIN`；`> ALL` ⟺ `> MAX`。

</details>

### 题 4：多表与投影

`S(Sno,Sname,Ssex)`、`C(Cno,Cname)`、`SC(Sno,Cno,Grade)`，写「选修『数据库』的女生姓名」。

<details>
<summary>参考答案</summary>

```sql
SELECT S.Sname
FROM S, SC, C
WHERE S.Sno = SC.Sno AND SC.Cno = C.Cno
 AND C.Cname = '数据库' AND S.Ssex = '女';
```

</details>

### 题 5：视图

判断题：

1. 视图是虚表，只存定义不存数据。
2. 视图一定能更新。
3. 视图能加快查询执行速度。
4. `GRANT SELECT ON 视图 TO 用户` 可以对视图授权。

<details>
<summary>参考答案</summary>

1. **对**。
2. **错**。含聚集、`GROUP BY`、`DISTINCT`、多表连接等的视图通常不可更新。
3. **错**。视图只加快**编写**，执行时展开为基表查询，可能更慢。
4. **对**。视图可作为授权单位，这是「视图提供安全保护」的体现。

</details>

---

## 11. 考前最后一页：速记与答题模板

### 11.1 必背速查

**（1）六子句**

```
书写：SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
执行：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

**（2）关系代数 ↔ SQL**

| 代数 | SQL |
|---|---|
| π | `SELECT 列`（去重要 `DISTINCT`） |
| σ | `WHERE` |
| × | `FROM 多表`（无条件） |
| ⋈ | `JOIN … ON` / `WHERE 等值` |
| ∪ / ∩ / − | `UNION` / `INTERSECT` / `EXCEPT` |
| 分组 | `GROUP BY` + `HAVING` |
| 除 | `NOT EXISTS` 双重否定 |

**（3）三类语言**

```
DDL：CREATE / ALTER / DROP
DML：INSERT / UPDATE / DELETE / SELECT
DCL：GRANT / REVOKE
```

**（4）四组「别混」**

| 别混 | 区别 |
|---|---|
| `DELETE` vs `DROP` vs `TRUNCATE` | 删行 / 删表 / 清空行 |
| `WHERE` vs `HAVING` | 筛行（不可用聚集） vs 筛组（可用聚集） |
| `INNER` vs `OUTER` | 只留匹配行 vs 保留不匹配行并补 NULL |
| `COUNT(*)` vs `COUNT(列)` | 含空值 vs 忽略空值 |

### 11.2 五类题型的固定答法

**A. 语法/归属题**

先问「动的是结构还是数据」：结构 → `CREATE/ALTER/DROP`；数据 → `INSERT/UPDATE/DELETE`；权限 → `GRANT/REVOKE`。

**B. 单表查询题**

确定输出列 → 写 `WHERE` 条件（注意 `LIKE`/`IS NULL`）→ 判定是否要分组（有「每/各/平均/人数」就大概率要 `GROUP BY`）。

**C. 多表查询题**

列输出列 → 定位每列在哪个表 → 表数即连接数 → 写等值条件（外键对主键）→ 补筛选 → 只投影需要的列。

**D. 「全部/所有」类查询**

两种写法：`NOT EXISTS` 双重否定（通用），或除法（`SC ÷ C` 的关系代数表达）。

**E. 错题辨析题**

重点查五处：`= NULL`、`ORDER BY` 默认方向、`_` 的个数、`INNER/OUTER`、`WHERE` 里的聚集函数。

### 11.3 推荐复习顺序

1. **第一轮（骨架）**：六子句 → 执行顺序 → 三类语言；
2. **第二轮（定义）**：建表与约束 → `ALTER` → `DROP` → 索引；
3. **第三轮（查询）**：单表 → 连接 → 嵌套 → 集合 → 派生表；
4. **第四轮（写改）**：`INSERT/UPDATE/DELETE` + `NOT NULL` 场景 + 空值；
5. **第五轮（视图与反查）**：视图四作用与可更新性；再用[作业3](/blog/sql-3/) 盲测，重点核对 §9 末尾的三道错答案题。

> **最终核心句**：SQL 的难点从来不是语法，而是**执行顺序决定了「谁能写在哪里」**（`WHERE` 不能写聚集、`SELECT` 才能去重）与**集合语义决定了「结果长什么样」**（行/列/组、内/外连接、去重/不去重）。抓住这两条，绝大多数题都能一眼看出答案。

---

*本笔记依据教材第三章涉及的理论自行组织为复习材料，例题和解释为教学性改写，并非教材正文逐字摘录。*
