###1.前言
----
HTML作为描述网页结构的超文本标记语言，在百度一直有着广泛的应用。本文档的目标是使HTML代码风格保持一致，容易被理解和被维护。

###2. 代码风格

####2.1 基本设置
- [强制] 使用 HTML5 的 doctype 来启用标准模式，建议使用大写的 DOCTYPE。
```
示例：
<!DOCTYPE html>
```
- [建议] 启用 IE Edge 模式。
```
示例：
<meta http-equiv="X-UA-Compatible" content="IE=Edge">
```
- [建议] 在 html 标签上设置正确的 lang 属性。
有助于提高页面的可访问性，如：让语音合成工具确定其所应该采用的发音，令翻译工具确定其翻译语言等。
```
示例：
<html lang="zh-CN">
简体中文
<html lang="zh-cmn-Hans">
繁体中文
<html lang="zh-cmn-Hant">
```

比较好的页面处理方式:

	``` 
		<!DOCTYPE html>
		<html lang="zh-CN">
		<head>
			<meta charset="UTF-8">
			<title>s-linktimes</title>
			<meta name="viewport" content="width=device-width, initial-scale=1">
			<meta http-equiv="X-UA-Compatible" content="IE=Edge,chrome=1">
			<meta name="keywords" content="keyword1,keyword2/">
			<meta name="description" content="this is a description ">
			<link rel="shortcut icon" href="img/favicon.ico">
			<link rel="stylesheet" href="css/style.css">
		</head>
		<body>
			<img src="img/logo.png" alt="logo">
			<h1 class="world">world</h1>
			<script src="js/zepto.min.js"></script>
			<script src="js/main.js"></script>
		</body>
		</html>
	``` 

####2.2 缩进与换行
- [强制]使用 4 个空格做为一个缩进层级，不允许使用 2 个空格 或 tab 字符

```
<ul>
    <li>first</li>
    <li>second</li>
</ul>
```
- [建议] 每行不得超过 120 个字符。

####2.3 命名
- [强制] class 必须单词全字母小写，单词间以 - 分隔。
- [强制] class 必须代表相应模块或部件的内容或功能，不得以样式信息进行命名。
- [强制] 元素 id 必须保证页面唯一。
- [建议] id 建议单词全字母小写，单词间以 - 分隔。同项目必须保持风格一致。
- [建议] id、class 命名，在避免冲突并描述清楚的前提下尽可能短。
- [强制] 禁止为了 hook 脚本，创建无样式信息的 class。
- [强制] 同一页面，应避免使用相同的 name 与 id。
``` 
    <!-- good -->
    <div class="sidebar"></div>

    <!-- bad -->
    <div class="left"></div>


    <!-- good -->
    <div id="nav"></div>

    <!-- bad -->
    <div id="navigation"></div>

        
    <!-- good -->
    <p class="comment"></p>

    <!-- bad -->
    <p class="com"></p>


    <!-- good -->
    <span class="author"></span>

    <!-- bad -->
    <span class="red"></span>

```
####2.4 标签
- [强制] 标签名必须使用小写字母。
- [强制] 对于无需自闭合的标签，不允许自闭合。
  常见无需自闭合标签有input、br、img、hr等。
```
<!-- good -->
<input type="text" name="title">

<!-- bad -->
<input type="text" name="title" />
```
- [强制] 标签使用必须符合标签嵌套规则。
比如 div 不得置于 p 中，tbody 必须置于 table 中。
详细的标签嵌套规则参见HTML DTD中的 Elements 定义部分。

- [建议] HTML 标签的使用应该遵循标签的语义。
下面是常见标签语义
```
p - 段落
h1,h2,h3,h4,h5,h6 - 层级标题
strong,em - 强调
ins - 插入
del - 删除
abbr - 缩写
code - 代码标识
cite - 引述来源作品的标题
q - 引用
blockquote - 一段或长篇引用
ul - 无序列表
ol - 有序列表
dl,dt,dd - 定义列表
```
- [建议] 在 CSS 可以实现相同需求的情况下不得使用表格进行布局。
- [建议] 标签的使用应尽量简洁，减少不必要的标签。
```
<!-- good -->
<img class="avatar" src="image.png">

<!-- bad -->
<span class="avatar">
    <img src="image.png">
</span>
```

####2.5 属性
- [强制] 属性名必须使用小写字母。
- [强制] 属性值必须用双引号包围。
不允许使用单引号，不允许不使用引号。
- [建议] 布尔类型的属性，建议不添加属性值。
```
   <input type="text" disabled>
   <input type="checkbox" value="1" checked>
```
- [建议] 自定义属性建议以 xxx- 为前缀，推荐使用 data-。
使用前缀有助于区分自定义属性和标准定义的属性。

- [强制]HTML属性应当按照以下顺序进行书写排列,确保代码的易读性
	- class
	- id,name
	- data-*
	- src、for、type、href
	- title,alt
	- aria-*,role
 	说明: class用于标识高度可复用组件,应当排在首位,id用于标识具体组件,因此排在第二位。
 	```
		<a class="..." id="..." data-modal="toggle" href="#">xxxx</a>
		<input class="form-control" type="text">
		<input src="..." alt="...">
 	```

- 布尔型属性不用赋值
```
	<input type="text" disabled>
	<input type="checkbox" value="1" checked>
	<select>
		<option value="1" selected>1</option>
	</select>
```


####2.6 编码
- [强制] 页面必须使用精简形式，明确指定字符编码。指定字符编码的 meta 必须是 head 的第一个直接子元素。
```
示例：
<html>
    <head>
        <meta charset="UTF-8">
        ......
    </head>
    <body>
        ......
    </body>
</html>
```
- [建议] HTML 文件使用无 BOM 的 UTF-8 编码。

####2.7 CSS和JavaScript引入
- [强制] 引入 CSS 时必须指明 rel="stylesheet"。
- [建议] 引入 CSS 和 JavaScript 时无须指明 type 属性。
- [建议] 展现定义放置于外部 CSS 中，行为定义放置于外部 JavaScript 中。
- [建议] 在 head 中引入页面需要的所有 CSS 资源。
- [建议] JavaScript 应当放在页面末尾，或采用异步加载。
- [建议] 移动环境或只针对现代浏览器设计的 Web 应用，如果引用外部资源的 URL 协议部分与页面相同，建议省略协议前缀。

###3. head
####3.1 title
- [强制] 页面必须包含 title 标签声明标题。
- [强制] title 必须作为 head 的直接子元素，并紧随 charset 声明之后。

####3.2 favicon
- [强制] 保证 favicon 可访问。

在未指定 favicon 时，大多数浏览器会请求 Web Server 根目录下的 favicon.ico 。为了保证favicon可访问，避免404，必须遵循以下两种方法之一：
```
在 Web Server 根目录放置 favicon.ico 文件。
使用 link 指定 favicon。
示例：
<link rel="shortcut icon" href="path/to/favicon.ico">
```

####3.3 viewport
- [建议] 若页面欲对移动设备友好，需指定页面的 viewport。

###4 图片
####4.1 img
- [强制] 禁止 img 的 src 取值为空。延迟加载的图片也要增加默认的 src。
- [建议] 避免为 img 添加不必要的 title 属性。
- [建议] 为重要图片添加 alt 属性。
- [建议] 添加 width 和 height 属性，以避免页面抖动。
- [建议] 有下载需求的图片采用 img 标签实现，无下载需求的图片采用 CSS 背景图实现。

###5 表单
####5.1 控件标题
- [强制] 有文本标题的控件必须使用 label 标签将其与其标题相关联。

#### 5.2 按钮
- [建议] 尽量不要使用按钮类元素的 name 属性。
- [强制] 使用 button 元素时必须指明 type 属性值。
button 元素的默认 type 为 submit，如果被置于 form 元素中，点击后将导致表单提交。为显示区分其作用方便理解，必须给出 type 属性。
```
示例：
<button type="submit">提交</button>
<button type="button">取消</button>
```
####5.3 可访问性
- [建议] 负责主要功能的按钮在 DOM 中的顺序应靠前。
- [建议] 当使用 JavaScript 进行表单提交时，如果条件允许，应使原生提交功能正常工作。
- [建议] 在针对移动设备开发的页面时，根据内容类型指定输入框的 type 属性。

###6 多媒体
####6.1 media
- [建议] 当在现代浏览器中使用 audio 以及 video 标签来播放音频、视频时，应当注意格式。
- [建议] 在支持 HTML5 的浏览器中优先使用 audio 和 video 标签来定义音视频元素。
- [建议] 使用退化到插件的方式来对多浏览器进行支持。
- [建议] 只在必要的时候开启音视频的自动播放。
- [建议] 在 object 标签内部提供指示浏览器不支持该标签的说明。