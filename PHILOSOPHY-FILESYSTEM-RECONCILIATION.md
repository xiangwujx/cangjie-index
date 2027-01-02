# 哲学库文件系统自动对账（第一轮）

- 日期：2027-01-02
- 来源仓库：`xiangwujx/cangjie-philosophy-skills`（`main`）
- Git Tree：`c9e2ffd4da7bc18f9046bdaad781722179e2112e`
- 书目主账：`xiangwujx/cangjie-index/PHILOSOPHY-MASTER-LEDGER.json`

## 统计结果

| 项目 | 数量 |
|---|---:|
| 主账书目记录 | 269 |
| 书目目录README | 272 |
| 实际 `SKILL.md` 文件 | 2836 |
| 直接位于书目 `skills/<skill>/SKILL.md` | 2566 |
| 直接位于书目 `cross-book/<skill>/SKILL.md` | 85 |
| 嵌套/其他路径中的 `SKILL.md` | 185 |
| 主账记录缺少对应书目README | 0 |
| README目录未进入主账 | 3 |

## 统计边界

本轮只统计Git Tree中的实际文件路径。直接位于 `skills/` 的文件不自动等同于作者方法Skill；部分项目存在项目工具、重建版本、旧卡或归档卡。跨书目卡单独统计。嵌套文件暂不自动判定为有效卡或归档卡。**本报告不构成方法质量验收，也不据此批量修改主账的作者方法Skill数量或项目状态。**

## README目录异常

- `books/p070-ren-lei-zhi-yan-jiu/`
- `books/p164-ren-lei-jie-lun/`
- `books/p173-ke-jian-de-yu-bu-jian/`

## 书目目录缺失

无

## 后续处理

1. 将嵌套路径按旧卡、重建稿、归档卡、有效方法卡等类别识别，不直接计入当前有效数量。
2. 批量读取书目级 `SKILL-INDEX.md` 与审计文件，对照直接Skill文件数量及项目工具数量。
3. 对README额外目录和主账映射异常作定点核查。
4. 完成分类后，再更新主账数量字段；更新后重新运行同一脚本复核。

逐书明细、文件路径及各书目索引数量见同目录JSON文件。
