# ThinkWoCMS · 客户端发行版

外贸独立站建站系统 **ThinkWoCMS** 的客户端安装包分发仓库。

> 本仓库**只存放客户端发行包**，不含开发源码、不含授权服务端（授权站）代码。

官网：<https://thinkwocms.com> ｜ 开发文档：<https://thinkwocms.com/static/docs/>

## 下载

| 版本 | 文件 | 大小 | 最低 PHP | 说明 |
|---|---|---|---|---|
| v1.0.103 | `ThinkWoCMS-v1.0.103-client.zip` | 4.0 MB | 8.1 | CSRF 防护 + 上传收紧 + SSL 校验 + 防 Getshell；修复升级后旧缓存导致后台 403 / 在线更新死锁。通用客户版，不含官网主题与插件 |

历史版本按版本号排列，取最新即可。

> 当前上架包为**明文版**（无需 ionCube Loader，可直接跑，模板可自由修改）。官网主题（thinkwo 等）与插件为独立包，需另行安装。

## 后台预览

![ThinkWo CMS 后台工作台](screenshots/dashboard.png)

## 案例站点

> www.jxpmf.com ｜ Quality Custom Parts, Delivered with Precision — From Prototype to Production ｜ JX Manufacturing

## 环境要求

| 项 | 要求 |
|---|---|
| PHP | 8.1+ |
| 扩展 | PDO、mbstring、fileinfo、curl、openssl、zip、gd |
| 数据库 | MySQL 5.7+ / MariaDB 10.3+ |
| Web 服务器 | Nginx 或 Apache，需支持伪静态（ThinkPHP 规则） |
| 其他 | 不需要 Redis、不需要 Node、不需要 Composer |

## 安装

1. 解压到站点根目录（保证 `index.php`、`app/`、`public/` 在同一层）
2. 配置站点根目录指向站点根（**不是** `public/`）
3. 浏览器访问站点，按向导填数据库信息，自动建表
4. 后台 `/admin.php` 登录，进「站点设置 → 授权」填授权码与授权站地址

## 升级

后台 →「系统更新」→ 检查更新 → 一键升级（RSA 验签、升级前自动备份、模板与配置不覆盖、出错可回滚、绝不跳级）。

## 授权说明

- 授权码与绑定域名一一对应，换域名需在授权站改绑
- 授权失效**不锁站**：站点照常运行，只限制在线更新与部分云端插件
- 云端插件由授权站下发，需授权站开通并在有效期内方可启用
