# Annota 宣传片 · 20 秒

| 文件 | 说明 |
| --- | --- |
| `annota-promo-20s.mp4` | 成片：1920×1080 / 30fps / 20.0s / H.264 + AAC 48kHz。响度 −16.2 LUFS；片尾含音乐署名 |
| `poster.jpg` | 封面（三设备同步那一屏） |
| `SCRIPT.md` | 动作脚本：时间结构、事实核验表、审片记录 |

## 这一版讲了什么
全片只有三件事，每件都来自 Annota 真实运行：

1. **框一块画面就能标注** —— 真实拖框 → 输入 `sunrise` / `日出` → 保存，标注框落到那一帧上
2. **换设备还是同一批标注** —— 笔记本 / iPhone 15 Pro / iPad Pro 三台设备并排（外壳用 CSS 绘制），同一处标注同源
3. **发给同学** —— 真实建组（CloudBase）→ 复制 `annota://join?host=hub&gid=…` → 「邀请链接已复制」

## 事实边界
- 产品画面全部是 **真实构建**（`dist/annotate.user.js` / `annotate.view.user.js`）在 Playwright 驱动下的真机运行，没有新建按钮、没有改数据。
- 邀请链接格式取自 `src/group.js` 的 `inviteLink()`；组是用 `VAGroup.createGroup({host:'hub'})` 真实创建后录的。
- 被标注的视频是自有拼装素材（Pexels 免费授权照片 + 慢推拉），不是第三方影视内容。
- 音乐：Kevin MacLeod《Inspired》(incompetech.com)，**CC BY 4.0**。署名已做进片尾字幕（bottom credit），
  无需再在发布页额外补。
- 音效 Pixabay Content License，字体 Noto Sans SC（OFL 1.1）。

## 复现
OpenMotion 工程：`Annota 20s v3 真实场景版`（5 个 composition + 原生 GSAP 时间线）。
逐镜时间锚点与素材清单见 `SCRIPT.md`。
