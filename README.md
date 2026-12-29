# DalamudPlugins

个人维护并开发的一些 Dalamud 插件。

这个仓库用于维护自定义 Dalamud 插件源，方便通过卫月的额外仓库功能安装与更新这里发布的插件。

## 仓库地址

```text
https://raw.githubusercontent.com/endfish/DalamudPlugins/main/repo.json
```

## 使用说明

1. 在游戏内输入 `/xlsettings`
2. 打开 `Experimental`
3. 将上面的仓库地址添加到额外仓库列表
4. 打开插件安装器后，即可查看并安装这里维护的插件

**切换 Penumbra-CN 和 Glamourer-CN 前**，请先备份配置与设计，停用原版、其他汉化版和开发版。两个插件各自沿用原版的内部名称和配置，同一插件只启用一个版本。先启用 Penumbra-CN 或兼容的 Penumbra，再启用 Glamourer-CN。

## 插件列表

| 插件 | 正式版本 | 简介 | 发布源码 | 状态 |
| --- | --- | --- | --- | --- |
| Visland-CN | 1.0.5.0 | 无人岛采集与工坊排班工具。支持国服排班导入、下周委托规划和应用前的排班冲突检查。 | https://github.com/endfish/ffxiv_visland_cn/tree/master | 已发布 |
| HyperboreaCN | 1.0.1.5 | 为 GPose 加载和探索不同区域，提供副本导览、会话恢复和风险提示。任务版游末邦（863）仍可能导致游戏崩溃，请勿加载。 | https://github.com/endfish/Hyperborea-CN/tree/enhancements | 已发布 |
| Brio-CN | 1.0.13.0 | GPose 角色、姿势、表情、灯光与镜头工具。支持分区组合表情、按地图查找常驻 NPC、自动搭配手持道具、带姿势复制角色和 Glamourer 外观同步。 | https://github.com/endfish/Brio-CN/tree/zh-CN | 已发布 |
| AutoRetainer-CN | 4.6.2.30 | 自动收取并重新派遣雇员探险，管理部队潜水艇探索。支持调价 IPC v1 和互斥保护，不能与原版同时启用。 | https://github.com/endfish/AutoRetainer-CN/tree/master | 已发布 |
| RetainerRepricerCN | 1.0.0.0 | 根据游戏内实时行情批量调整所选雇员挂单，支持压价、限速、暂停和停止；需要 AutoRetainer-CN 4.6.2.0 或兼容的调价桥接。 | https://github.com/endfish/RetainerRepricerCN | 已发布 |
| GatherBuddy-CN | 3.8.11.3 | 查询采集物、鱼类、鱼饵和地点，追踪采集时间、天气与闹钟的简体中文与国服适配版；与上游原版不能同时启用。 | https://github.com/endfish/GatherBuddy-CN | 已发布 |
| CollectionGuard（已收藏提示） | 0.2.3.0 | 在收藏柜和幻化柜存入列表中标记已收藏的装备。按需读取本地状态，缺少收藏柜数据时提示先打开收藏柜。 | https://github.com/endfish/CollectionGuard | 已发布 |
| KeyboundTab（魔光键影 Tab 补全） | 1.0.1.0 | 手动按快捷键填入可见中文词条，支持前缀匹配、连续换选和读条加权。取消固定客户端日期限制，仍需玩家按 Enter 发送。 | https://github.com/endfish/KeyboundTab | 已发布 |
| Penumbra-CN | 1.7.2.1 | 管理模组、合集和角色分配，支持国服角色名、服务器识别和 Brio-CN 装备联动。 | https://github.com/endfish/Penumbra-CN | 已发布 |
| Glamourer-CN | 1.7.1.3 | 调整捏脸、装备与染色，保存外观设计并自动应用。需先启用兼容的 Penumbra。 | https://github.com/endfish/Glamourer-CN | 已发布 |
