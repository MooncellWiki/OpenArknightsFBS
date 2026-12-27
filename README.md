# OpenArknightsFBS

本仓库维护明日方舟不同区服的 FlatBuffers Schema。国服自 2.0.01 起使用这一格式。

## 选择区服

从仓库根目录的 [regions.json](regions.json) 读取 `regions[区服]`，再按 `profiles[名称].directory` 定位完整的 FBS 目录。每套目录可独立使用。客户端版本按 Android 热更新接口的原始字符串记录。

| 区服 | 目录 | 已验证客户端 | 带类型标识的表 | 结构来源 |
| --- | --- | --- | ---: | --- |
| CN | [FBS](FBS) | 2.8.01 | 57 | 国服主线 |
| TW | [regions/TW/FBS](regions/TW/FBS) | 37.7.41 | 56 | 本仓库 `6121fa9`，2.7.41 |
| KR、JP、EN | [regions/Yostar/FBS](regions/Yostar/FBS) | 38.7.61 | 57 | 本仓库 `fdeb291`，2.7.61 |

`sourceCommit` 记录区服结构的基础版本。Yostar 在 `fdeb291` 的基础上，按韩、日、英服客户端的类型声明补齐了 `skin_table.fbs` 中的 `SpDynIllustInfo.spDynEntranceId`。五服均已对照各自的 Windows 客户端结构，并用 Torappu 验证了 Android 版整套 gamedata 的解码结果。客户端版本号不表示区服之间的结构兼容性。

`tableHashes` 的键是资源索引里的表路径前缀，值是六位类型标识。二者拼接后应在 `assetToBundleList` 中找到同名资源。例如英文服的 `gamedata/excel/item_table` 加 `601a65` 对应 `gamedata/excel/item_table601a65`。用 `item_table.fbs` 解析，输出文件名不带类型标识。关卡与烘焙数据按加载器的固定规则选择 Schema。

### 更新区服结构

1. 对比新资源索引的表路径和类型标识，检查对应客户端的类型声明及字段顺序。相同区服组的结构若有分歧，创建独立目录并调整 `regions` 映射。
2. 更新对应的 FBS 文件和 `regions.json`，为每个受影响的区服运行完整解码。不要仅改类型标识来消除报错。
3. 核对解码后的表字段和各区服本地化文本，确认关卡和剧情文件完整。

目前所有 Schema 定义均为从游戏内部结构解析生成。

### 共建指南

感谢您为 OpenArknightsFBS 贡献内容，在您编写或修改对应的 FBS 文件前，请阅读以下的共建指南。

- 1.请阅读[FlatBuffers: Grammer of the schema language](https://flatbuffers.dev/flatbuffers_grammar.html)，学习如何编写正确的 FBS 文件。
- 2.在对 FBS 完成编写后，请使用 [FlatBuffers Compiler](https://github.com/google/flatbuffers/releases) `flatc` 对当前版本的最新数据文件使用来验证您编写的 FBS。
```bash
.\flatc.exe --json --raw-binary ".\FBS\chapter_table.fbs" -- .\chapter_table.json --strict-json --natural-utf8
```
- 3.请验证您编写的 FBS 中的字段名和数量是否与官方 JSON 一致。`JsonPropertyAttribute` `JsonIgnoreAttribute`

目前版本(CN 2.0.40)有以下数据文件使用 FlatBuffers 格式：

**/**
- buff_table

**/excel/**
- activity_table
- building_data
- campaign_table
- chapter_table
- char_meta_table
- char_patch_table
- character_table
- charm_table
- charword_table
- checkin_table
- climb_tower_table
- enemy_handbook_table
- favor_table
- gacha_table
- gamedata_const
- handbook_info_table
- item_table
- medal_table
- mission_table
- open_server_table
- replicate_table
- retro_table
- roguelike_topic_table
- sandbox_table
- shop_client_table
- skill_table
- skin_table
- stage_table
- story_review_meta_table
- story_review_table
- story_table
- token_table
- uniequip_table
- zone_table

**/levels/enemydata/**
- enemy_database

**/battle/**
- ep_breakbuff_table
- extra_battlelog_table

**/levels/**
- \*
