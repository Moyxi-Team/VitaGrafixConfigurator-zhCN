# VitaGrafix Configurator v3.00 简体中文界面版

PS Vita 图形参数配置工具 **VitaGrafix Configurator v3.00** 的简体中文界面版（含美化资源）。

- 原版项目：https://github.com/Kirezar/VitaGrafixConfigurator （v3.00，lpp-vita 编写）
- 依赖插件：https://github.com/Electry/VitaGrafix （v5.0+）
- 补丁表：https://github.com/Electry/VitaGrafixPatchlist

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `VitaGrafixConfigurator_v3.00_zhCN.vpk` | 2,791,709 B | 简体中文界面 + 美化资源版（去掉「游戏帧数上限」选项，避免误设无效帧率补丁） |

## 汉化与改动方式

该工具是 lpp-vita（Lua）应用，界面文本在 VPK 内的 `index.lua` 与 `gamelist.txt`：

1. `index.lua` 界面文本替换为简体中文（选项名、按钮、提示、区域标签等）；
2. `gamelist.txt` 内的游戏条目注释同步中文化，保留 TitleID 与地区标记不变；
3. 附带美化资源（背景/字体配色），不影响功能；
4. 去掉「游戏帧数上限（FPS Cap）」选项——实测该配置项对绝大多数游戏的 patchlist 没有对应补丁，写入后不生效只会让配置更混乱；`config.txt` 中的 `ENABLED`、`OSD`、`IB` 仍可正常设置。

## 安装

1. VitaShell 安装本 VPK，TITLE_ID 为 `VGCF00001`（与原版一致，会覆盖）；
2. 首次启动会在 `ux0:/data/VitaGrafix/config.txt` 不存在时自动创建；
3. `patchlist.txt` 请保持为官方最新版（Electry/VitaGrafixPatchlist）。

## 使用要点

- 方向键上下选择，✕ 切换开关/输入分辨率（格式 `宽x高`，宽 1–960，高 1–544，写 `OFF` 可关闭）；
- △ 把带 `(Default:)` 的字段还原为插件默认值；
- L/R 快速切换游戏；
- 改完按「保存配置」。

## 署名

原版版权归 Kirezar，依赖 VitaGrafix（Electry）与 lpp-vita（Rinnegatamante）；本仓库仅做界面汉化与资源美化。
