# 星空守卫 · Sky Guardian 3D

一个无需安装的浏览器 3D 飞机大战。打开在线页面即可游玩；本仓库同时保留网页源码和所需的 3D 模型资源。

## 在线游玩

GitHub Pages 首次部署完成后，可从仓库的 **Settings → Pages** 查看游戏网址。以后推送到 main 分支时会自动更新网页。

## 本地运行

可直接打开 index.html，或在项目目录运行：

    python -m http.server 8000

再访问 http://localhost:8000。游戏加载 Three.js 时需要联网；assets/ 中的飞机与陨石模型随项目提供。

## 操作

- A / D 或 ← / →：左右移动
- W / S 或 ↑ / ↓：前后移动
- 空格：单发射击；拾取金色武器补给可增加弹幕数量
- 拾取绿色补给可恢复生命，特殊补给可清除屏幕敌机
- P：暂停

## 敌机与首领

- 截击侦察机高速穿插，追猎者会跟随玩家横移。
- 双联炮突击机从左右炮口同时发射两枚追踪弹；重装轰炸机发射三路弹幕。
- 超过 3000 分后，使用全新 Executioner 模型的脉冲连射机加入敌机池，每轮连续发射三枚子弹。
- 分数超过 2500、5000、7500 时，依次出现虚空收割者、帝国无畏舰和天顶级母舰。首领拥有独立生命条与扇形、多炮口或宽幅弹幕。
- 第一种侦察机为 1 点血，双联炮突击机与脉冲连射机为 2 点血；第一个 BOSS 为 48 点血，第二个为 72 点血。
- 击败首领会掉落武器升级包和治疗包；拾取清屏包可消灭当前画面内的敌机。

## 素材与许可

assets/ 中的三个 GLB 模型来自 [Touhid-HZ/shooter-asset-library](https://github.com/Touhid-HZ/shooter-asset-library) 所收录的 Kenney 与 Quaternius CC0 模型：

- hero.glb：Quaternius q-ships-spaceship.glb
- enemy.glb：Quaternius q-ships-spaceship2.glb
- meteor.glb：Kenney Space k-space-meteor.glb

来源项目的完整授权说明见 [ATTRIBUTION.md](https://github.com/Touhid-HZ/shooter-asset-library/blob/main/ATTRIBUTION.md)。

新增敌机与首领的 OBJ 模型（包括 Executioner）来自 GitHub 上的 [Quaternius Ultimate Spaceships](https://github.com/yolanother/QuaterniusUltimateSpaceships) 素材仓库，原作者页面将此素材包标记为 [CC0](https://quaternius.com/packs/ultimatespaceships.html)。模型在游戏中直接着色使用；项目不包含单独的贴图文件。

## 文件

- index.html：完整的网页游戏
- assets/：游戏所需 3D 模型
- assets/ships/：新增敌机和首领的 Quaternius 飞船模型（OBJ/MTL）
- .github/workflows/pages.yml：推送到 main 后自动部署到 GitHub Pages

