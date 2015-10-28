###0. 前言
- [强制]CSS 文件使用无 BOM 的 UTF-8 编码
- [强制]

###1. 命名规范

####1.1 文件命名
- [强制]统一采用中划线命名法   如: act-one.css

####1.2 代码命名
- 

###2. 字体规范

####2.1 字体font-family
- [强制]font-family按[西文字体在前,中文字体在后]、[效果佳的字体在前,效果一般的在后]的顺序编写,最后必须指定通用字体簇sans-serif.
- [强制]font-family不区分大小写,但是在同一个项目中,同样的Family Name大小写必须统一。
- 常见字体列表:

- 比较好的处理方式:
    ```
        body{font-family: "Helvetica Neue", Arial, "Hiragino Sans GB", "WenQuanYi Micro Hei","Microsoft YaHei", sans-serif; }
    ```
- 未完待续...

####2.2 字号font-size
- [强制] 需要在 Windows 平台显示的中文内容，其字号应不小于 12px

####2.3 字重font-weight
- [建议] font-weight 使用normal或者bold即可。

说明: CSS 的字重分 100 – 900 共九档，但目前受字体本身质量和浏览器的限制，实际上支持 400 和 700 两档，分别等价于关键词 normal 和 bold。
浏览器本身使用一系列启发式规则来进行匹配，在 <700 时一般匹配字体的 Regular 字重，>=700 时匹配 Bold 字重

####2.4 行高line-height
- [建议] line-height 在定义文本段落时，应使用数值。


###3. 颜色
- [强制] RGB颜色值必须使用十六进制记号形式 #rrggbb。不允许使用 rgb()
- [强制] 颜色值可以缩写时，必须使用缩写形式,颜色值必须使用#000这样的形式,不允许使用red这样的形式。
- [强制] 颜色值中的英文字符必须采用小写
```
.info{
    box-shadow:0 0 2px rgba(0, 128, 0, .3);
    border-color:#080;
    color: #aca;
}
```

###4. 文本
- [强制] 长度为 0 时须省略单位。 (也只有长度单位可省)

    ```
        body{padding: 0 5px;} div{margin:0 auto;}
    ```
-

###5. 属性
####5.1 属性书写顺序
[强烈建议]属性书写顺序应按照Formatting Model(布局) - Box Model(尺寸) - Typographic(文本) - visual(视觉)的顺序进行书写
说明:
    - Formatting Model相关属性: position / top / right / bottom / left / float/ display / overflow等
    - Box Model 相关属性: margin / border /padding / width / height 等
    - Typographic 相关属性: font / line-height / text-align / word-wrap 等
    - Visual 相关属性: background / color / transition / list-style 等

    ```
    .sidebar {
        /* formatting model: positioning schemes / offsets / z-indexes / display / ...  */
        position: absolute;
        top: 50px;
        left: 0;
        overflow-x: hidden;

        /* box model: sizes / margins / paddings / borders / ...  */
        width: 200px;
        padding: 5px;
        border: 1px solid #ddd;

        /* typographic: font / aligns / text styles / ... */
        font-size: 14px;
        line-height: 20px;

        /* visual: colors / shadows / gradients / ... */
        background: #f5f5f5;
        color: #333;
        -webkit-transition: color 1s;
           -moz-transition: color 1s;
                transition: color 1s;
    }
    ```

####5.2 属性缩写
- [建议] 在可以使用缩写的情况下，尽量使用属性缩写。

比如: font 和 font-family、font-size、line-height

####5.3 清理浮动
