SVG 转换注意点：
- 1.svg 区分大小写， 如 viewBox 与 viewbox, minify 压缩会导致 viewBox 变成小写
- 2.stroke-width 属性指定了当前对象的轮廓的宽度。它的默认值是 1。如果使用了一个 <percentage>，这个值代表当前视口的百分比。如果使用了 0 值，则将不绘制轮廓。viewBox 变更 stroke-width 也需要变更。

[compose 插件分发器](https://github.com/convertSvg/convertPath/wiki/compose-%E6%8F%92%E4%BB%B6%E5%88%86%E5%8F%91%E5%99%A8)

[SVG 图标渐变](https://github.com/convertSvg/convertPath/wiki/SVG-%E5%9B%BE%E6%A0%87%E6%B8%90%E5%8F%98)

[svg的使用：defs, use, symbol元素](https://github.com/convertSvg/convertPath/wiki/svg%E7%9A%84%E4%BD%BF%E7%94%A8%EF%BC%9Adefs,-use,-symbol%E5%85%83%E7%B4%A0)
