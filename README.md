# Squad 44 军械库（GT730 Weapons）

## 在线访问

https://weapons.gt730.top

## 项目简介

Squad 44 军械库是一个纯静态的武器、弹药、载具、兵种数据库与曲线查看器，面向 Squad 44 玩家和服务器管理员。

| 内容 | 数量 |
|---|---:|
| 武器 | 346 |
| 弹药 | 433 |
| 载具 | 328 |
| 兵种 | 1525 |
| 弹道/数值曲线 | 361 |
| 装备 | 126 |

数据快照：build 21989442，生成日期 2026-12-19。

## 仓库内容

- index.html — 军械库主页面：武器、弹药、载具、兵种、装备、曲线
- roles.html — 兵种列表
- vehicles.html — 载具列表
- curves.html — 数值曲线查看器
- data/armory.json — 武器、弹药、载具、兵种、装备、曲线主数据
- data/roles.json — 兵种数据
- data/vehicles.json — 载具数据
- data/curves.json — 数值曲线数据

本仓库只包含运行该数据库所需的页面与数据，不包含内部文档、测试页和中间产物。

## 技术说明

- 纯静态站点：原生 HTML + CSS + JavaScript，无构建步骤、无 npm 依赖、无第三方前端框架
- 所有数据均为本地 JSON，页面不依赖外部 API，不加载 CDN 脚本或样式
- 可直接用任意静态文件服务器托管

本地预览：

    python -m http.server 8000

然后打开 http://localhost:8000/

游戏《Squad 44》的名称、商标及游戏内资料的相关权利归其各自权利人所有；本项目是非官方的玩家资料整理工具。
