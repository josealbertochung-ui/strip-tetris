# 脱衣俄罗斯方块 (Strip Tetris)

一款基于 HTML5 + Canvas + JavaScript 的脱衣俄罗斯方块游戏。

使用你提供的 5 张动漫女孩图片作为角色背景，每消除一行方块就脱掉一件衣服，直到完全裸体完成一关。

## 特性
- 5 关不同女孩（女仆、精灵、圣女、旗袍精灵、兔女郎）
- 每消除一行自动脱衣 + 飞衣动画 + 抖动效果
- 完整俄罗斯方块逻辑（方向键操作）
- CG 回忆画廊（解锁后可查看已完成关卡的图片）
- 美丽粉色动漫风 UI

## 如何玩
1. 下载游戏文件
2. 保持 6 个文件在同一目录
3. 用浏览器打开 `index.html`
4. 点击「开始游戏」
5. 使用方向键玩游戏

## 部署到 Vercel

这个项目是静态 HTML 游戏，非常适合 Vercel 部署。

### 方式一：GitHub + Vercel 自动部署（推荐）
1. Fork 或 Clone 这个仓库
2. 将 `index.html` 和 5 张 jpg 图片放入仓库根目录
3. `git add . && git commit -m "Initial game" && git push`
4. 登录 [Vercel](https://vercel.com) 并连接这个 GitHub 仓库
5. Vercel 会自动检测到 static site 并部署
6. 获得在线 URL ，可以分享给朋友玩了！

### 方式二：直接上传到 Vercel
1. 登录 Vercel Dashboard
2. 新建 Project
3. 上传整个文件夹（包含 index.html 和 5 张图）
4. 部署完成即可获得 URL

## 控制
- ← → : 移动方块
- ↑ : 旋转
- ↓ : 软降
- 空格 : 硬降
- P : 暂停

享受脱衣过程吧！
