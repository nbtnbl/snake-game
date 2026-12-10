# 小蛇散步 · 网页贪吃蛇

一个纯 HTML、CSS 和 JavaScript 编写的浏览器小游戏。无需安装依赖，也不需要服务器程序；把网页发布到静态托管服务后，就可以把链接发给朋友一起玩。

## 怎么玩

- 点击「开始游戏」开始。
- 使用键盘方向键或 `W`、`A`、`S`、`D` 控制小蛇。
- 也可以点击页面上的方向按钮；手机和平板上同样可以点按。
- 按空格键或点击「暂停」暂停，点击「继续」回来。
- 吃掉一颗果子得 10 分；撞到墙或自己时本局结束。
- 个人最佳分数保存在当前浏览器中。每位玩家的分数互不影响。
- 点击「复制游戏链接」即可复制当前网页地址，发送给其他人。

## 本地打开

下载或复制项目后，直接双击 `index.html` 即可在浏览器中玩。也可以用 VS Code 的 Live Server 等本地静态网页服务预览。

本地打开得到的 `file://` 地址只在自己的电脑上有效。要让其他人也能打开，请先按下面步骤发布到公网。

## 发布到 GitHub Pages

GitHub Pages 可以直接托管这个静态网页。最简单的做法是将 `index.html` 和 `README.md` 上传到一个 GitHub 仓库：

1. 在 GitHub 新建一个仓库，并把本项目文件（`index.html`、`README.md` 和 `.nojekyll`）上传到仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 `main` 分支和 `/(root)` 目录，点击 **Save**。
5. 等待发布完成。GitHub Pages 页面会显示可访问的网址，通常是 `https://你的用户名.github.io/仓库名/`。把这个网址发给朋友即可。

官方说明：[配置 GitHub Pages 发布来源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 绑定自己的域名（可选）

先按上面的步骤发布，再在仓库 **Settings → Pages → Custom domain** 输入你已经拥有的域名并保存；之后到域名服务商的 DNS 管理页添加记录。DNS 变更可能需要一段时间生效。

例如将 `www.example.com` 作为游戏网址时，添加一条 `CNAME`：

| 类型 | 主机记录 | 指向 |
| --- | --- | --- |
| CNAME | `www` | `你的 GitHub 用户名.github.io` |

若要直接使用根域名（例如 `example.com`），DNS 服务商需要支持 `A` 记录。GitHub Pages 当前给出的地址为：

| 类型 | 主机记录 | 指向 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

配置细节请以 [GitHub Pages 自定义域名文档](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) 和你的域名服务商说明为准。域名需要自行购买或已经持有；本项目不包含域名注册和 GitHub 账号。

## 项目文件

- `index.html`：游戏页面、样式和游戏逻辑都在此文件中。
- `README.md`：玩法和发布说明。
- `.nojekyll`：让 GitHub Pages 按静态文件方式发布。
