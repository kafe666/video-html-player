# HTML5 视频播放器

这是一个无外部依赖的静态视频页面，可直接部署到 GitHub Pages、Netlify 或任意静态网站服务。

在线页面：<https://kafe666.github.io/video-html-player/>

## 文件结构

```text
video-html-player/
├─ index.html
├─ poster.jpg
└─ video.mp4
```

将视频命名为 `video.mp4`，与 `index.html` 放在同一目录即可。本页面使用同目录的 `poster.jpg` 作为封面；若没有封面，可移除页面 `<video>` 标签中的 `poster` 属性。页面不会自动播放，也不会在用户未操作时发出声音。

## 可复用的编辑器代码

以下片段使用 GitHub Pages 托管的视频和封面，可直接粘贴到支持 HTML 的编辑器中，无需另外上传本地文件：

```html
<video
  controls
  playsinline
  preload="metadata"
  poster="https://kafe666.github.io/video-html-player/poster.jpg"
  aria-label="视频播放器"
  style="width:100%;height:auto;background:#050609"
>
  <source src="https://kafe666.github.io/video-html-player/video.mp4" type="video/mp4">
  您的浏览器暂不支持 HTML5 视频。
</video>
```

- `controls` 使用浏览器原生、支持键盘和辅助技术的播放控件。
- `playsinline` 允许视频在手机页面内播放。
- `preload="metadata"` 只预读必要信息，减少首次打开时的流量消耗。
- 页面没有强制 `autoplay`。示例已使用 GitHub Pages 上的公开封面地址；替换视频时可同时替换 `poster` 和 `source` 的 URL。

## 本地预览

直接双击 `index.html` 即可预览。为模拟线上环境，也可以在目录中启动任意静态文件服务器。
