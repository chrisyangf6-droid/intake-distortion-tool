# 进气道畸变快速评估工具静态网站

这个目录就是完整静态网站。

入口文件：

```text
index.html
```

## 本地预览

在本目录上级运行：

```powershell
python -m http.server 8766 --directory outputs\intake-distortion-static-site
```

然后打开：

```text
http://127.0.0.1:8766/
```

也可以直接双击 `index.html` 打开。

## 部署方式

可直接把本目录上传到任何静态网站托管环境：

- Nginx / Apache 静态目录
- GitHub Pages
- Gitee Pages
- 内网文件服务器
- 对象存储静态网站托管

该版本不依赖后端服务，也不依赖外部 JS/CSS/CDN。
