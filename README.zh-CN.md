# REI-00 · The First Child

一块绫波丽主题的非官方、非商业双面 PCB 同人艺术板。正面用白色丝印和黑色阻焊留白刻画人物，背面以全沉金 EVA-00 线稿呈现驾驶员档案。

[English](README.md) · [制造入口](#制造入口) · [验收结果](#验收结果) · [发布说明](docs/release-v1.1.0.md)

![由最终 Gerber 回读生成的正面肖像和翻面后的背面档案](assets/rei-00-social-preview.jpg)

画面来自最终 Gerber 几何回读。**制造文件已通过设计阶段验收，首件实物待打样。**

## 设计与图层

| 正面 · 绫波丽肖像 | 背面 · 全沉金 EVA-00，翻面正读 |
| :---: | :---: |
| [![白墨肖像与沉金机械细节](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Front-Final-2080x3040.png)](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Front-Final-2080x3040.png) | [![驾驶员档案与全沉金 EVA-00 线稿](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Back-Final-2080x3040.png)](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Gerber-Back-Final-2080x3040.png) |

点击任一面查看 2080 × 3040 的 Gerber 回读预览。

成品设计规格为 **65 × 95 mm、R2 圆角、双层 1.6 mm FR-4**，电气网络、焊盘、过孔和钻孔均为 0。每面分为铜箔、阻焊开窗和丝印三层。铜箔与同面开窗的交集形成金色，白色来自丝印，黑色由阻焊和留白形成。低分辨率导入曾压缩铜岛间距，项目改用 **100 px/mm** 图形导入并微调外框局部几何，沿用原有 DRC 规则完成复检。[工程工作流](REI-00-Standalone-Starter/Rei-Ayanami/08-Docs/engineering-workflow.md)

## 制造入口

1. 下载完整仓库，保留同目录的工程依赖，在嘉立创 EDA 专业版打开 [原生目录工程](REI-00-Standalone-Starter/Rei-Ayanami/04-EDA-Project/Native-Final/REI-00-Phase1/REI-00-Phase1.eprj3)，或导入 [EPRO2 单文件归档](REI-00-Standalone-Starter/Rei-Ayanami/04-EDA-Project/Native-Final/REI-00-Native-Final.epro2)。验收记录使用 V4.1.78。
2. 使用 [最终 Gerber ZIP](REI-00-Standalone-Starter/Rei-Ayanami/05-Manufacturing/Native-Final/REI-00-Native-Final-Gerber.zip) 做独立 CAM 预览。[SHA-256 清单](docs/SHA256SUMS)涵盖 Gerber 包和 EPRO2 归档。
3. 下单前按[制造规范](REI-00-Standalone-Starter/Rei-Ayanami/05-Manufacturing/Order-Specification.md)核对双面图案、板框、工艺、钻孔状态和工厂客编位置。使用优惠券时，另行确认正式成品的抵扣资格。

## 验收结果

| 已记录的检查 | 最终结果 |
| --- | --- |
| 原生工程重开后严格 DRC | 0 错误、0 警告 |
| 正／背最小铜间距 | 0.1506／0.1387 mm |
| 正／背丝印距开窗最小净距 | 0.1821／0.1916 mm |
| 无铜开窗、丝印压开窗 | 各为 0 mm² |
| 双面沉金面积 | 1,041.432 mm²，占双面总面积 8.437% |

背面细铜尖角和正面白墨覆盖效果留待首件核对。查看[完整验收报告](REI-00-Standalone-Starter/Rei-Ayanami/06-Validation/Native-Final/Final-Acceptance.md)和[版本记录](REI-00-Standalone-Starter/Rei-Ayanami/CHANGELOG.md)。

## PCB Art Studio

| 关联作品 | |
| --- | --- |
| <a href="https://github.com/daiz95526-lang/cassell-college-pcb-card"><img src="https://raw.githubusercontent.com/daiz95526-lang/cassell-college-pcb-card/main/images/social-preview.jpg" width="320" alt="卡塞尔学院黑金校园卡正反面"></a> | **[Cassell College PCB Card](https://github.com/daiz95526-lang/cassell-college-pcb-card)**<br>以《龙族》为灵感的双面黑金沉金校园卡，正面为世界树徽章，背面呈现龙族线稿和哥特学院。 |

## 权利说明

本项目是基于《新世纪福音战士》的非官方、非商业同人作品。相关角色、世界观、名称和视觉元素的权利归各自权利人。项目未获官方背书或授权，仓库未为第三方艺术素材授予许可。
