# OpenFlux Multi-Brand RGB Sync Extension

> **OpenFlux Hub** 功能扩展包（Extension SDK v1）— 多品牌神光同步无限画布、屏幕取色与 WASAPI 音频律动

## 扩展元信息

| 字段 | 值 |
| :--- | :--- |
| 仓库 | `OpenFlux-Hub/feat-rgb-sync` |
| Extension ID | `feat-rgb-sync` |
| 类型 | `feature` |
| SDK API Version | `1` |
| 权限 | `storage`, `audioSpectrum`, `notify` |
| 依赖能力 | `cap:rgb.live-frame@1` |

## 架构说明

- 将跨品牌 2D 多图层无限画布神光同步工作台从主程序底座解耦为独立功能扩展。
- 支持多画布空间编排、屏幕取色同步与 WASAPI 回环音频频谱律动；未安装或停用时顶栏零入口、采集流与后台引擎零运行。
- 停用或卸载时强制停止推流、释放全部硬件租约并恢复外设板载灯光。

## 当前状态

> 仓库已完成初始化，待扩展源码从主仓拆分并验收后正式推送发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 官方扩展索引：[OpenFlux-Hub/extension-registry](https://github.com/OpenFlux-Hub/extension-registry)
- 开源协议：MIT License
