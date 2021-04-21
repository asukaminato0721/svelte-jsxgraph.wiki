Welcome to the svelte-jsxgraph wiki!

这是帮助文档

---

依次介绍按钮作用

|      Button       |                   Usage                   |
| :---------------: | :---------------------------------------: |
| GitHub repository |            跳转到 GitHub 页面             |
|       Demo        |       用于快速测试，选用官网的 Demo       |
|       init        |            快速恢复至初始状态             |
|     load file     |       导入 download 的 HTML 文件        |
|   Day/Night Mod   |        切换夜间模式（程序员必备）         |
|    config 系列    | 保存/加载/清空 临时指令的设置（localStorage） |

---

中间分左右，左边是 临时指令 代码区

每条指令都可以修改，删除，插入至代码区

代码区会即时计算，并在右边渲染结果

右边是图形区

---

下面一栏是指令选择区

左边是指令模板，可以直接键盘输入选择，可以在上拉框选择

右边是从名字选择

add 按钮加至 临时指令

insert 插入代码区

---

最后一栏是文件保存区，默认名 file, 可以更改

下载为 html，则每次打开会联网加载 css/js 文件

下载为 zip 则自动打包

---

如果链接仅为 <https://wuyudi.github.io/svelte-jsxgraph/> 则一切照常

如果链接形如 <https://wuyudi.github.io/svelte-jsxgraph/?link=xxxxxxxxx>, 则 App 会把 xxxxxxxxx 网站的 text 作为作图区代码导入。比如

<https://wuyudi.github.io/svelte-jsxgraph/?link=https://raw.githubusercontent.com/wuyudi/fake-girlfriend/master/README.md>

用途：去中心化，分享作品.

---

Q: 这个工具有啥用？

A: 练习 Svelte 的，同时，曾经的我有大量在网页插几何图形的需求，用第三方（网络画板，GeoGebra）的问题是不可控，直接写这个 js 又缺乏补全。以及是满足一个自己造轮子的梦想。~~このジョルノ・ジョバァーナには夢がある~~

