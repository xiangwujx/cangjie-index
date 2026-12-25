# 福禄贝尔 gift-sequence 原始Skill删除记录

日期：2026-12-25  
仓库：`xiangwujx/cangjie-edu-skills`

## 删除决定

删除原始文件：

`skills/cangjie-m105-gift-sequence/SKILL.md`

删除提交：`836f7ed46dc109534e06069c13f8fd72cbedea2f`

## 删除依据

该Skill存在多项根本性来源和归属错误：

1. 将蒸馏文档中的模型、流程和概念表转述包装成《人的教育》“原文”，没有给出可核验的原著段落。
2. 将“发展阶段→恩物作业→游戏→母子之歌→自然观察”五步程序归给福禄贝尔，现有原著依据不成立。
3. 把后期恩物/作业体系及其编者整理，表述成《人的教育》已经确立的系统化、严格发展序列。
4. 将材料选择的一般性操作流程扩展为福禄贝尔专属方法，并进一步外推到培训物料、自学工具等场景。
5. 对蒙台梭利、行为主义与福禄贝尔之间的历史关系作出缺少证据的因果叙述。

以上问题直接影响该Skill的来源真实性、方法身份和历史叙述，属于严重问题，按审核标准删除，不以改写或补论证保留该卡。

## 依赖清理

同步清理了原始教育库中的失效引用：
- `skills/cangjie-m105-developmental-stages/SKILL.md`
- `skills/cangjie-m105-gardener-model/SKILL.md`
- `skills/cangjie-m105-play-as-work/SKILL.md`
- `skills/cangjie-m105-self-activity-audit/SKILL.md`
- `catalog.json`：m105条目由7张改为6张
- `README.md`：m105索引由7张改为6张
- `SKILL-INDEX.md`：m105计数及反向索引同步清理

审计库中对应候选稿此前已删除；其余候选稿的失效引用也已清理。

## 范围与限制

- 本次删除的是教育库原始Skill文件，不删除“恩物”这一历史教育主题，也不否认福禄贝尔确实设计过恩物。
- 删除判断针对当前这张Skill的来源归属和独立方法身份。
- 通用教具选择、材料排序可以由其他经过验证的方法论处理，不应继续挂在这张福禄贝尔专属卡名下。
