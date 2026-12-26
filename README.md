# 2D 电车 v1.0

侧视 2D 电车进站对标游戏。JR 西日本 227 系 2 両（40 m）编成，六站运转，带移动闭塞信号、车次选择和新手教学。
纯静态站点，无需构建、无需后端。

## 目录

| 文件 | 说明 |
| --- | --- |
| `index.html` | 游戏本体（单文件 HTML + Canvas + WebAudio） |
| `assets/train_227.png` | 227 系两辆编成侧视图贴图 |
| `assets/snd/*.wav` | 电机 / 走行 / 开关门 / 鸣笛 实录音源（8 个） |
| `.nojekyll` | 让 GitHub Pages 原样发布，不跑 Jekyll |

## 上传到 GitHub Pages

1. 在 GitHub 新建一个 **Public** 仓库，例如 `2d-train`。
2. 把本文件夹里的东西全部传到仓库**根目录**（`index.html` 必须在根，`assets` 文件夹要一起传）。
   网页端：仓库页 → Add file → Upload files → 把 `index.html`、`assets`、`.nojekyll` 一起拖进去 → Commit。
   命令行：
   ```bash
   git init
   git add .
   git commit -m "2D电车 v1.0"
   git branch -M main
   git remote add origin https://github.com/<用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，Save。
4. 等 1～2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 即可。

> 以后改版本：把新的 `index.html` 覆盖进去再 Commit 就行，网址不变。

## 本地预览

直接双击 `index.html` 画面能看，但浏览器在 `file://` 下会拦掉 `fetch`，声音不会出来。想带声音测试就先起个本地服务：

```bash
python -m http.server 8000
```

然后打开 http://127.0.0.1:8000/ 。

## 操作

- 主控制器：向上拖 / `W`、`↑` = 制动侧加一档；向下拖 / `S`、`↓` = 加速侧加一档；`空格` 回 N。
- `D` 开 / 关车门（发车前先关门，到站停稳后开门判定），`H` 鸣笛，`P` 暂停，`R` 重开。
- 手机：直接拖动右侧手柄，按键条会隐藏。

## 说明

车辆贴图与音源仅作个人练习使用，请勿商用。
