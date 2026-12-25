# static-games

FragranceHUST 的静态小游戏集合，发布在 GitHub Pages：

- 首页：<https://fragrancehust.github.io/static-games/>
- 《问竹 · 每日一签》：<https://fragrancehust.github.io/static-games/games/daily-fortune/>

## 目录结构

```
static-games/
├── index.html                      # 首页：游戏列表
├── README.md                       # 本说明（可选上传）
└── games/
    └── daily-fortune/
        └── index.html              # 问竹 · 每日一签
```

每个游戏一个子目录，目录里放 `index.html`，就能得到 `.../games/<名字>/` 这样干净的地址。所有页面由同一个仓库、同一次 Pages 部署托管，仓库名固定为 `static-games`。

## 首次发布（网页手动上传，不用命令行、不走 SSH）

仓库 `FragranceHUST/static-games` 已经建好且为空，按下面做：

1. 打开 <https://github.com/FragranceHUST/static-games>，点 **Add file → Upload files**。
2. 把本目录里的 `index.html`、`README.md` 和整个 `games` 文件夹一起拖进上传框（官方上限一次 100 个文件），点 **Commit changes**。
   - 如果拖文件夹没有保留目录结构：先 **Add file → Create new file**，文件名填 `games/daily-fortune/.keep` 并提交，目录就建好了；再进入 `games/daily-fortune/`，用 **Upload files** 上传 `index.html`。
3. 打开仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 **main**，目录选 **/ (root)**，点 **Save**。
4. 等 1–2 分钟，访问 <https://fragrancehust.github.io/static-games/>；也可在仓库 **Actions** 里看 `pages build and deployment` 是否完成。

## 以后加新游戏

1. 在 `games/` 下建新目录，例如 `games/2048/index.html`（资源用相对路径）。
2. 在根 `index.html` 的 `<div class="games">` 里加一张卡片：

   ```html
   <a class="card" href="./games/2048/">
     <span class="tag">数字</span>
     <h2>2048</h2>
     <p>一句话介绍。</p>
     <span class="go">开始游戏</span>
   </a>
   ```

3. 把新目录拖进 GitHub 仓库并提交，Pages 会自动重新部署。

## 注意

- 免费账号的 Pages 要求仓库为 **Public**。
- 所有页面同源，`localStorage` / `cookie` 共享；各游戏的存储键请带上游戏前缀（如 `fortune:state`），避免互相覆盖。
- 以 `_` 或 `.` 开头的文件/目录会被 Jekyll 忽略；若游戏里要用，需在根目录放一个空的 `.nojekyll`。
- 中国大陆网络访问 `*.github.io` 可能不稳定，建议用手机流量（不挂代理）实测。
- 纯静态托管，没有后端；抽签记录等只保存在访客浏览器本地。
