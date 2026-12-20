# 冬夜来信 · A Letter from Winter

在互动相册里点亮圣诞树、穿过星海、翻照片和拆祝福信。

## 下载并打开

1. 从 [Releases](https://github.com/keqiangxiao520/Christmas-Album/releases/latest) 下载 **Christmas-Album.zip**，在 Windows 上完整解压。
2. 用 Edge 或 Chrome 打开 `index.html`，读完信后点「开始」。压缩包内有 10 张示例照片。
3. 添加、替换或重命名素材后，双击 `Open-Album.cmd` 更新本地索引并打开相册。

## 添加素材

| 内容 | 位置与格式 |
| --- | --- |
| 照片 | 放进 `photos/`，推荐 JPG、PNG 或 WebP。移走同编号示例图，再按 `01` 到 `10` 命名。前五页每页左右各一张，第六页自动汇总。 |
| 配文 | 写在 `captions/01.txt` 至 `captions/10.txt`，与照片编号对应，使用 UTF-8。 |
| 音频 | 放进 `music/`，支持 MP3、FLAC、WAV、M4A 和 ALAC，实际播放取决于浏览器。 |
| 歌词 | 和歌曲放在一起，文件名相同，扩展名用 `.lrc`，例如 `01 冬夜.flac` 和 `01 冬夜.lrc`。使用 UTF-8，歌词不超过 256 KB。 |
| 信封祝福 | 写在根目录 `wishes.txt`，每行一句，最多 18 句。 |

## 手势与操作

张掌切景，松手后再做下一次手势。星海竖拇指开启，按 B 或 Esc 退出。相册竖拇指或按 B 开合，左右挥掌翻页，比 1 查看照片和配文。信封可以点击、右滑或比耶拆开。更多操作见包内《使用手册》。

手势需要网络加载模型和摄像头授权，画面由浏览器在本机识别。也可以用鼠标、键盘或触屏。若素材没有更新，检查放置路径和编号，再运行一次 `Open-Album.cmd`。

反馈可发至 [xkq711592@gmail.com](mailto:xkq711592@gmail.com)，请附设备、浏览器和复现步骤。
