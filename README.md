# Vinyl Nebula Portfolio

一个以黑胶唱片、星云和项目轨迹为核心的单页动态作品集模板。

每张唱片代表一个项目。访客可以进入项目世界，查看项目介绍、设计过程、当前进度、下一步安排与最终成果，也可以通过点击播放项目主题音。

## 在线体验

GitHub Pages 部署完成后：

https://muruo2616.github.io/vinyl-nebula-portfolio/

## 特点

- 横向项目星系与黑胶唱片导航
- 鼠标视差、空间拖拽和漂浮粒子
- 项目介绍、过程、进度、下一步和成果五个交互板块
- 每个项目拥有独立霓虹主题色
- 点击后生成的示例合成器主题音
- 单文件 HTML，无构建工具、数据库或账号系统
- 桌面端和移动端响应式布局

## 本地使用

直接双击 `index.html`，或使用任意静态服务器：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 自定义项目

打开 `index.html`，搜索 `.project p1`、`.project p2` 等项目节点，修改：

- `data-name`：项目名称
- `data-palette`：进入项目后的背景主题
- `--label`：唱片中心的霓虹渐变
- `.label` 内的项目名称、类型与进度

项目详情文案位于 `#focus` 内，可以修改项目介绍、过程节点、进度、下一步和成果按钮。

## 自定义封面和音乐

模板默认不附带图片或音乐，也不会自动播放音频。示例音乐由浏览器 Web Audio API 在用户点击后生成。

如需使用自己的素材：

1. 将图片或音频放入 `assets/`。
2. 在 `index.html` 中把封面背景或音频逻辑指向对应相对路径。
3. 发布前确认你拥有素材版权或使用许可。

## 部署到 GitHub Pages

1. Fork 或下载本仓库。
2. 把修改后的文件推送到 GitHub。
3. 打开仓库 `Settings → Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择 `main` 与 `/ (root)`，保存并等待部署。

## 隐私

模板完全运行在浏览器前端，默认不收集、不上传访客数据，也不包含 API key 或第三方分析脚本。

## 贡献

欢迎通过 Issues 报告问题或提出建议。提交公开内容前，请勿附带私人项目素材、访问令牌或未授权音乐。

## License

[MIT](LICENSE) © 2026 [muruo2616](https://github.com/muruo2616)

