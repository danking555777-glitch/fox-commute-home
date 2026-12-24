# 🦊 小狐狸下班啦

一个单文件 HTML5 Canvas 小游戏：18:00 准点下班，穿过晚霞街道、霓虹天桥与 24H 便利店，躲开加班消息，收集 5 件回家小物，回到温暖的 302 出租屋。

## 在线游玩

👉 https://danking555777-glitch.github.io/fox-commute-home/

手机、平板、电脑浏览器均可直接打开，无需安装。

## 操作

| 操作 | 按键 |
| --- | --- |
| 移动 | `A` / `D` 或 `←` / `→` |
| 跳跃（可二段跳，长按滑翔） | `Space` / `W` / `↑` |
| 小冲刺 | `Shift` / `K` |
| 触屏/鼠标 | 屏幕下方 ◀ ▶ 跳 ⚡ 按钮 |
| 音乐开关 / 重玩 | 右上角按钮 |

## 技术说明

- 纯静态单文件 `index.html`，CSS、JavaScript、Canvas 绘制与 Web Audio 全部内联，**无任何外部依赖和网络请求**。
- 无需构建，直接把 `index.html` 放到任意静态托管即可。
- 支持 HiDPI 与移动端触控。

## 本地运行

```powershell
# 任意静态服务器均可，例如
python -m http.server 8080
# 然后打开 http://localhost:8080/
```

或者直接双击 `index.html`。

## 部署

已通过 GitHub Pages 发布（`main` 分支根目录）。更新游戏只需替换 `index.html` 并推送：

```powershell
git add index.html
git commit -m "update game"
git push
```
