# sql_senior

MySQL 进阶实战仓库：**不只写 SQL，还要知道 SQL 跑得快不快、卡在哪、为什么卡**。内容集中在四个方向——索引与执行计划、查询优化与日志分析、表锁与行锁实验、连接与复杂查询复盘，全部在 MySQL 8.0 的 `crashcourse` 示例库上验证。

## 主题清单

| 方向 | 文件 | 内容 |
| --- | --- | --- |
| 查询基础 | `ch1_join.sql` | 多表连接与聚合的进阶写法复盘 |
| **索引与执行计划** | `ch2_index_explain.sql` | 索引是什么、B+ 树结构、`EXPLAIN` 各列含义解读 |
| | `ch3_index_optimize.sql` | 索引优化：联合索引、最左前缀、覆盖索引、索引下推 |
| | `ch4_index_invalid.sql` | 索引失效场景复现：函数包裹列、隐式类型转换、`%` 前导模糊、`OR` 与范围条件 |
| **查询优化** | `ch5_query_optimize.sql` | 慢 SQL 改写、`ORDER BY` / `GROUP BY` 走索引、`LIMIT` 深分页 |
| **日志与诊断** | `ch6_slow_query_log.sql` | 慢查询日志：开启、阈值设置、用 `mysqldumpslow` 定位 Top SQL |
| | `ch7_show_profile.sql` | `SET profiling=1` → `SHOW PROFILES` → `SHOW PROFILE FOR QUERY n` 逐阶段耗时 |
| | `ch8_general_log.sql` | 通用日志：记录全部 SQL 用于排查，注意开销与日志膨胀 |
| **锁机制** | `ch9_lock1_table.sql` / `ch9_lock2_table.sql` | 表锁：读锁与写锁的阻塞关系实验 |
| | `ch10_lock1_row.sql` / `ch10_lock2_row.sql` | 行锁：`InnoDB` 行锁、间隙锁、`SELECT ... FOR UPDATE` 阻塞验证 |

## 环境

- MySQL 8.0，示例库 `crashcourse`（连接端口示例脚本用的是 `3307`，按自己的实例改）
- 造数脚本：

```sql
SOURCE create.sql;    -- 建表
SOURCE populate.sql;  -- 灌入示例数据
```

## 使用提示

- **ch9 / ch10 的锁实验必须开两个会话**：一个窗口加锁并停住（不 `COMMIT`），另一个窗口执行被阻塞的语句，才能观察到锁等待；两个文件分别对应两个会话的操作。
- `ch2` ~ `ch5` 建议每条查询后面都挂一个 `EXPLAIN` 看执行计划，`type`、`key`、`rows`、`Extra` 四个字段是本仓库的重点观察对象。
- `ch6` ~ `ch8` 涉及服务器参数（`slow_query_log`、`long_query_time`、`general_log`），属于全局设置，练完记得关掉通用日志，避免日志文件和性能开销持续增长。
- `ch2_index_explain.sql` 等文件里带大量中文注释，是笔记式写法：先写概念，再写验证 SQL。

## 目录结构

```text
sql_senior/
├── ch1_join.sql ~ ch10_lock2_row.sql   # 分主题练习脚本
├── create.sql / populate.sql           # 示例库建表与造数
├── books/                               # 参考书（《高性能MySQL 第4版》《MySQL必知必会》《MySQL是怎样运行的》）
└── 笔记图片/                            # 笔记配图
```

## 配套仓库

| 仓库 | 内容 |
| --- | --- |
| [sql_practice](https://github.com/Charles12377/sql_practice) | SQL 基础到进阶语法，21 章逐章练习 |
| [sql_senior](https://github.com/Charles12377/sql_senior) | 本仓库，索引、优化、日志、锁与事务 |

## 参考

- 《高性能 MySQL（第 4 版）》
- 《MySQL 必知必会》
- 《MySQL 是怎样运行的：从根儿上理解 MySQL》