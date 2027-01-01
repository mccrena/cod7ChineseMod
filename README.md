# 使命召唤 7：黑色行动 · 中文配音 v3.0-beta

《使命召唤 7：黑色行动》PC 单人战役的非官方 AI 中文配音 Mod。本次公测面向使用 **Japanese 语言槽中文汉化**的玩家。需要自备与安装器校验匹配的游戏文件。多人和僵尸模式不在本次范围内。

## 下载和安装

**想听完整的过场配音，请把两个 ZIP 都下载。** GitHub 自动生成的 Source code 不含配音补丁。

- [战役主包（217.7 MB）](https://github.com/mccrena/cod7ChineseMod/releases/download/v3.0-beta/BO1-Chinese-Dub-v3.0-beta.zip) 包含战役对白、常驻语音及任务内剧情混音。
- [过场扩展包（9.1 MB）](https://github.com/mccrena/cod7ChineseMod/releases/download/v3.0-beta/BO1-Chinese-Dub-v3.0-beta-Bink-Addon.zip) 包含 19 部影片的音轨补丁。
- [SHA-256 校验值](https://github.com/mccrena/cod7ChineseMod/releases/download/v3.0-beta/SHA256SUMS.txt)

1. 使用 Windows 10/11 x64、NTFS 游戏盘，预留至少 5 GB。已测试游侠汉化 Japanese 语言槽对应的游戏文件。其他版本可能无法安装。
2. 完全退出游戏。装过旧版的玩家请先用旧版自带的卸载器还原，先卸过场扩展，再卸主包。
3. 两包分别完整解压。先运行主包的 `INSTALL.bat`，输入或拖入包含 `BlackOps.exe` 的游戏根目录，按回车。再对过场扩展包重复此步骤。若提示 SHA-256 不匹配，请检查游戏版本和其他 Mod，勿强行覆盖。
4. 保留两个解压目录和游戏目录中的 `BO1-ZH-Backup-v3`。卸载时退出游戏，先运行扩展包、再运行主包的 `UNINSTALL.bat`，指定同一游戏目录。

## 这版更新了什么

- 重新制作战役对白，调整角色语气、断句与响度。单独喊人名、痛呼和部分环境喊话保留原声。
- 修复古巴街道逃亡后第二段审讯变回英文的问题。这个场景播放的是带对白的整段混音，已在游戏中复听确认中文。
- 补配任务中的剧情混音、审讯片段和加载影片，加入片头及片尾的中文数字广播试混。

## 测试范围

已实机确认开场至古巴第二段审讯的关键场景。后续战役尚未逐关实机通关。部分无字幕士兵喊话仍是原声，可能还有漏配、英文叠音、错读、语速过快或转场不同步。欢迎从自己当前的关卡开始测试，无需从头通关。

[提交测试反馈](https://github.com/mccrena/cod7ChineseMod/issues/new?template=campaign.md) 时请写明关卡、附近检查点、角色和字幕前几个字。遇到中英混播请注明使用耳机、立体声还是多声道。

本版对另外七章的 19 条任务内音频进行了复核，调整了其中 11 条。部分转场尾音略短。沃尔库塔催泪瓦斯过场中有约 4 秒保留原声，欢迎反馈是否仍能听到英文对白。

[公测发布页](https://github.com/mccrena/cod7ChineseMod/releases/tag/v3.0-beta) · [历史版本](https://github.com/mccrena/cod7ChineseMod/releases)
