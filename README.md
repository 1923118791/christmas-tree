# christmas-tree · v17.6

一棵会呼吸的圣诞树：雪夜星空、彩灯、挂饰、顶端星，还有一段用 WebAudio 现场合成的《铃儿响叮当》。
整站只有一个 `index.html`，无构建步骤、无外部依赖、无网络请求。

## 在线预览

https://1923118791.github.io/christmas-tree/

## 本地打开

直接双击 `index.html`，或在仓库目录执行：

```bash
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 交互

| 操作 | 效果 |
| --- | --- |
| 移动鼠标 / 触摸拖动 | 圣诞树轻微视差倾斜 |
| 点击任意位置 | 火花迸发 + 树身轻晃 |
| 底部「落雪」 | 开关雪花 |
| 底部「彩灯」 | 开关灯串与挂饰闪烁 |
| 底部「铃儿响叮当」 | 开关背景音乐（首次点击才开始播放） |

支持 `prefers-reduced-motion`：系统开启「减弱动态效果」时，自动关闭晃动与闪烁动画。

## 部署

推送到 `main` 后，GitHub Actions（`.github/workflows/pages.yml`）会自动发布到 GitHub Pages。
若仓库首次启用 Pages，`actions/configure-pages` 会以 `enablement: true` 自动完成开通。

## 版本

- `v17.6` — 当前版本：分层树枝、40 枚挂饰、72 盏彩灯、双层辉光星、canvas 雪景与视差交互。
