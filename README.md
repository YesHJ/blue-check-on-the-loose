# 蓝勾成精 · Blue Check on the Loose

点一下 Ivar Quist 名字旁的蓝勾。它会长出腿，从名字旁跳进简介，踩着文字跑一圈，再弹回原位。把简介换成自己的文字，每次播放都会重新抽取落点。

![蓝勾跳进简介，沿着文字奔跑，最后弹回名字旁](demo.gif)

## 打开或复制

- [打开在线演示](https://yeshj.github.io/blue-check-on-the-loose/)，点蓝勾或「播放」。右上角的「复制 HTML」可以复制、手动选中或下载完整源码。
- 在 GitHub 打开 [index.html](index.html)，通过 **Raw** 复制源码，也可以下载仓库后双击 `index.html`。HTML、样式、动画和封面图都在同一个文件里，无需安装依赖或启动服务。
- 换自己的资料时可以改 `.name`、`.handle` 和 `#bio`。只想测试不同文案时，直接编辑页面上的简介框。

## 动画怎么做

1. 名字旁的 `#home` 一直占位。蓝勾绝对定位，离开时名字和简介都保持原位置。
2. 简介按字素拆分。用 `getBoundingClientRect()` 取落点，按阅读顺序分段抽样，途中偶尔折返。
3. Web Animations API 用抬高的中间帧生成弧线，CSS 让小腿交替摆动，最后用会超调的缓动弹回占位。可随时复位，页面改尺寸或编辑简介时会重新测量。

这个演示取材自 Ivar Quist 的 X 个人资料。封面夜景为本次演示生成。源码使用 [MIT 许可证](LICENSE)。

Inspired by Ivar Quist’s X bio. Click the check, edit the bio, or copy the standalone HTML. No build step or network request is needed to run the page.
