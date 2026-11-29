# 播放画质增强（实验功能）

播放设置中新增「画质增强（锐化）」开关，默认关闭并保存选择。

## 当前实现说明
- 使用 MPV/FFmpeg `unsharp` 视频滤镜，尝试提升边缘局部清晰感。
- 通过 MPV 的 `vf` 属性动态启用/移除滤镜，切集后在开流时重新应用。
- 不改变视频源分辨率或码率，不是神经网络 AI 超分辨率（例如 Real-ESRGAN）；因此不会生成真实的高分辨率细节。
- 滤镜兼容性取决于 APK 内置 MPV/FFmpeg 的构建。若设备不支持该滤镜，播放仍可继续，日志会记录设置失败。
- 可能增加解码处理负载；效果不明显或出现卡顿时请关闭。

## ARM64 构建
仓库增加 GitHub Actions 手动工作流 `Build Android APK (ARM64)`：
进入 Actions → 选择该工作流 → Run workflow，完成后下载 `ApexDrama-enhanced-arm64-apk` artifact。
