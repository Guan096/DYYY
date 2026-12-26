# DYYY3

> 本仓库为 [huami1314/DYYY](https://github.com/huami1314/DYYY) 的适配分支，尊重原作，版权归原作者 huami 所有，遵循原仓库 MIT 许可证。
>
> 41.6.0 适配修复由小木（Muse）完成：保留原版全部功能，新增「隐藏暂停识别」，修复弹幕、清屏回调、分享提示、POI 氛围条、渐变遮罩、头像气泡、启动广告、搜索语音等失效功能，并修复全屏主页作品页错位。


基于 Theos / Logos 的抖音 UI 调整 Tweak，原版适配 **抖音 41.2.0**，本分支适配 **抖音 41.6.0**，当前版本 `3.1.30`。

> 仅供学习交流，禁止用于任何商业用途，请在下载后 24 小时内自行删除。

- 支持方案：rootless / roothide
- 系统要求：iOS 14.0+
- 进入设置：抖音内 **双指长按**，或在 **抖音「设置」页** 找到 DYYY 入口

## 更新日志（41.6.0 适配线）

### 3.1.30（fresh 1.30）
- 代码优化：删除未调用的死代码与整段注释掉的 hook，行为不变。

### 3.1.12 – 3.1.29（fresh 1.12 – 1.29）
- **推荐页直播预览错位修复**：直播专属底部栈 transform 被固定上移覆盖的原版遗留 bug 修复，上移量改差值，相关搜索条不再压底栏也不悬空。
- **新增「私信防已读」**：开启后已读回执不上报服务端，本地照常清未读，对方看不到已读（回复或他设备看过仍会暴露）。
- **新增消息页一键清除未读**：顶栏「消息」旁小清理图标，只清本地、不上报、不影响防已读，走原生一键已读入口落库，重启不回来。
- 代码优化：合并重复倍速/全屏逻辑，删除失效分支与高风险压制层，修复清理后重开卡死/闪退。

### 3.1.11（fresh 1.11）
- 删除 HDR 调试 Toast 标记，正式版发布。

### 3.1.2 – 3.1.10（fresh 1.2 – 1.10）
- **隐藏暂停识别收敛**：展示入口全部放行原生逻辑、只保留数据层单一闸门，避免遮罩状态机被掐断残留。
- **推荐过滤 HDR 修复**：判定补进列表阶段（init 阶段码流未填充会漏），安全取值覆盖全部码流。
- **新增「去除 HDR 效果」**：选流层剔除 HDR 码流改播 SDR、亮度偏移归零、EDR 闸门覆盖全部显示层（CALayer 基类），视频照常播放但不增亮。
- **布局死循环卡死修复**：崩溃日志定位交互层与评论列表 `viewDidLayoutSubviews` 递归，加重入守卫断递归、全屏高度幂等，解决画面在动但触摸失效、切后台被 watchdog 杀进程。
- **后台播放崩溃修复**：now-playing 拦截只在前台生效，进后台立即暂停全部播放器（未开后台播放开关时），不再后台继续播放几秒后崩溃。
- **图文错位/下沉闪修复**：图文帖交互层高度封顶、高度纠正改高阈值熔断 + 布局前预写，横滑第二张起底部不再错位或下沉闪。

### 3.1.1（fresh 1.1）
- 基于 huami1314 原版重做适配，保留全部原版功能（含悬浮按钮）；新增「隐藏暂停识别」；修复弹幕、清屏回调、分享提示、POI 氛围条、渐变遮罩、头像气泡、启动广告、搜索语音等失效功能；修复全屏主页作品页错位。

## 说明

41.x 之后抖音大量界面迁移到 Swift 模块，并改用新的播放架构，旧版本的不少功能因此失效。本版针对 41.2.0 重新适配，并将部分 UI 逻辑下沉到数据层，以提升稳定性与抗改版能力。

## 目录

- [构建与打包](#构建与打包)
- [远程配置](#远程配置)
- [解析下载接口](#解析下载接口)
- [许可证](#许可证)

## 构建与打包

需先配置 [Theos](https://github.com/roothide/theos)（roothide 分支）及对应 iOS SDK。

```bash
# roothide 方案打包
make package SCHEME=roothide FINALPACKAGE=1

# rootless 方案
make package SCHEME=rootless FINALPACKAGE=1

# 安装到设备（需配置 THEOS_DEVICE_IP）
make package INSTALL=1

# CI / 无人值守
GITHUB_ACTIONS=true make package
```

产物输出到 `packages/`。建议用 `Makefile.local` 覆盖 `THEOS_DEVICE_IP` 等本地配置，不要直接改主 `Makefile`。

## 远程配置

可通过远程 JSON 批量下发设置，默认地址见 `DYYYConstants.h` 的 `DYYY_REMOTE_CONFIG_URL`：

```json
{
  "mode": "DYYY_MODE_PATCH",
  "data": {
    "ExampleKey": true
  }
}
```

`mode` 可选 `DYYY_MODE_PATCH`（补丁，默认）或 `DYYY_MODE_REPLACE`（覆盖）。

## 解析下载接口

自定义下载接口返回 JSON 时，按以下字段解析视频、图片、音频与封面。

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "video_list": [
      { "url": "https://video.com/hd.mp4", "level": "高清" },
      { "url": "https://video.com/sd.mp4", "level": "标清" }
    ],
    "video_url": "https://video.com/main.mp4",
    "cover": "https://image.com/cover.jpg",
    "music": "https://audio.com/bgm.mp3",
    "images": [
      "https://image.com/photo1.jpg",
      "https://image.com/photo2.jpg"
    ]
  }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `video_list` | 对象数组 | 多清晰度选项，含 `url` 与 `level` |
| `videos` | 字符串数组 | 多个视频 URL |
| `video_url` | 字符串 | 单个视频 URL（优先） |
| `video` | 字符串 | 单个视频 URL（备用） |
| `url` | 字符串 | 通用资源 URL（视频优先） |
| `cover` | 字符串 | 封面图 URL（主） |
| `pics` | 字符串 | 封面图 URL（备用） |
| `music` | 字符串 | 背景音乐 URL（主） |
| `music_url` | 字符串 | 背景音乐 URL（备用） |
| `images` | 字符串数组 | 附加图片集合 |
| `img` | 字符串数组 | 附加图片集合（备用） |

## 许可证

详见 [`LICENSE`](LICENSE)。
