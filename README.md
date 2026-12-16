# 疯狂单词 · 官方宣传网页

可直接上传到静态主机 / 对象存储 / GitHub Pages / 你自己的服务器。

## 目录

```
crazywords-site/
├── index.html          # 宣传首页
├── guide.html          # 使用指南
├── history.html        # 发展历史与媒体评价
├── serve.py            # 本地预览（支持视频 Range）
├── assets/             # 压缩后的图片与预览视频
└── README.md
```

## 上传方式

1. 把整个 `crazywords-site` 文件夹上传到网站根目录，或子目录如 `/words/`。
2. 确保 `index.html` 与 `assets/` 的相对路径不变，且 `assets/preview.mp4` 一并上传。
3. 浏览器打开对应地址即可。

推荐域名示例：

- `https://wainsoft.com/`
- `https://wainsoft.com/words/`

## 本地预览

请用带 Range 支持的服务（Safari / Chrome 播 MP4 需要）：

```bash
cd marketing/crazywords-site
python3 serve.py --port 8088
# 打开 http://127.0.0.1:8088/
```

不要用 `python3 -m http.server` 测视频——它不支持分段请求，预览片常会播不了。

## 说明

- App Store 链接：`https://apps.apple.com/cn/app/id1467348990`
- 预览视频约 2.7MB，H.264 + AAC 配乐，适合网页加载
- SEO：首页已含 keywords / Open Graph / JSON-LD；`canonical` 与 `og:image` 默认按 `https://wainsoft.com/`。若实际上传到子目录，请改成真实绝对地址。
