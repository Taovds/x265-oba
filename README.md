# x265-oba 运行版

这是 x265 OBA/显著性编码器的运行版仓库，只包含编解码使用文件，不包含源码。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `x265.exe` | OBA 版 x265 编码器 |
| `libx265.dll` | 运行所需 DLL，必须和 `x265.exe` 放在同一目录 |
| `bbox.txt` | 示例显著性/目标框文件 |
| `CHECKSUMS.txt` | 文件 SHA256 校验值 |
| `COPYING` | x265 许可文件 |

## 1. 准备输入视频

x265 直接读取 YUV 更稳定。若你手里是 MP4，先用 ffmpeg 转为 YUV：

```powershell
ffmpeg -y -i .\ship.mp4 -pix_fmt yuv420p .\ship.yuv
```

下面示例默认输入为：

```text
ship.yuv, 1920x1080, 30fps
```

如果你的视频分辨率或帧率不同，请同步修改 `--input-res` 和 `--fps`。

## 2. 原始 x265 baseline

不加入 `--oba-content` 时，使用原始 x265 编码流程：

```powershell
.\x265.exe --input .\ship.yuv --input-res 1920x1080 --fps 30 --bitrate 200 --pools "24" -o base_200k.hevc
```

## 3. OBA + bbox 显著性编码，推荐模式

最常用命令，只需要指定 `bbox.txt`：

```powershell
.\x265.exe --input .\ship.yuv --input-res 1920x1080 --fps 30 --bitrate 200 --pools "24" -o oba_200k.hevc --oba-content --saliency-file .\bbox.txt
```

该模式会自动选择内部参数，不需要手动设置 `--saliency-strength`、`--saliency-clip`、`--aq-mode`、`--aq-strength`。

## 4. 显著区域更清晰模式

如果你希望 bbox 区域肉眼更清晰，使用 `--demo 1`：

```powershell
.\x265.exe --input .\ship.yuv --input-res 1920x1080 --fps 30 --bitrate 200 --pools "24" -o oba_200k_demo1.hevc --oba-content --saliency-file .\bbox.txt --demo 1
```

## 5. 无 bbox 的全局 OBA

只加 `--oba-content`，不指定显著性文件，编码器会使用全局 OBA 参数优化整体 PSNR：

```powershell
.\x265.exe --input .\ship.yuv --input-res 1920x1080 --fps 30 --bitrate 200 --pools "24" -o oba_global_200k.hevc --oba-content
```

## 6. 快速 OBA 模式

需要更快速度时使用 `--fast`：

```powershell
.\x265.exe --input .\ship.yuv --input-res 1920x1080 --fps 30 --bitrate 200 --pools "24" -o oba_fast_200k.hevc --fast --saliency-file .\bbox.txt
```

## 7. bbox.txt 格式

支持如下目标框格式：

```text
Frame_1 {
0 0.261156 0.475793 0.344609 0.291291
0 0.590067 0.724026 0.084667 0.082292
}
Frame_2 {
...
}
```

每一行含义：

```text
class cx cy w h
```

其中 `cx cy w h` 是归一化坐标，范围通常为 0 到 1。缺失帧或空框帧会自动按无显著区域处理。

## 8. HEVC 转 MP4

`x265.exe` 输出的是 HEVC 裸码流，建议先输出 `.hevc`，再用 ffmpeg 转成 MP4：

```powershell
ffmpeg -y -i .\oba_200k.hevc -c:v libx264 oba_200k.mp4
```

如果只想封装而不转码，可根据播放器兼容性尝试：

```powershell
ffmpeg -y -i .\oba_200k.hevc -c copy oba_200k.mp4
```

## 9. 常见问题

- 运行时报缺少 DLL：确认 `libx265.dll` 和 `x265.exe` 在同一目录。
- 画面尺寸不对：确认 `--input-res` 与 YUV 文件真实分辨率一致。
- 码率想改成 100kbps：把 `--bitrate 200` 改成 `--bitrate 100`。
- 不想用显著性：去掉 `--saliency-file`，只保留 `--oba-content` 即为全局 OBA。
- 想完全回到原始 x265：不要加 `--oba-content`、`--fast`、`--saliency-file`。
