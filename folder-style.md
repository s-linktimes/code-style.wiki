###前端目录开发规范

####文件目录
所有的前端代码都是放在webapp下面,日常开发Demo页面,静态资源应按照如下的方式进行排列
- static/js/
- static/css/
- static/fonts/
- static/img/

jsp文件:
- WEB-INF/view/
	- index.html
	- activity/
		- act-one.html
		- act-list.html
	- about/
		- aboutus.html
		- joinus.html
	- login.html
	- register.html

####文件引入
静态资源引入的时候,应当遵循如下的引入规范

```
<script src="static/js/xxx.js"></script>
<style rel="stylesheet" href="static/css/xxx.css"></style>
background: url(static/images/index/logo.png);
```

####文件压缩
利用gulp工具进行压缩、测试、部署

####文件部署
