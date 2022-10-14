### 1. 【ios安全区问题】ios页面底部有一个黑色的横杠，会挡住操作区，怎么适配呢？
推荐使用苹果官方推出的css适配函数env()、constant()函数，在操作区加入间隔，示例如下：   
````
padding-bottom: constant(safe-area-inset-bottom); /*兼容 IOS<11.2*/
padding-bottom: env(safe-area-inset-bottom); /*兼容 IOS>11.2*/
````
另外需要将viewport设置为cover，env和constant才能生效
````
<meta name="viewport" content="width=device-width,initial-scale=1.0,viewport-fit=cover">
````
viewport-fit 默认有3个值：
* contain：可视窗口完全包含网页内容
* cover：网页内容完全覆盖可视窗口
* auto：默认值，此值不影响初始布局视图端口，并且整个web页面都是可查看的。

### 2. 【ios日期计算出错】
苹果手机不能识别2019-10-08的时间格式，需要改成2019/10/08这种格式
new Date() 会出错

### 3. 【ios Android都存在滚动穿透问题】
* 使用overflow: hidden，对ios某些低版本不好使，目前看是ios13.6之后是好使的。ios各个版本覆盖率查询官网https://developer.apple.com/support/app-store/
````css
.noscroll{
    // position: fixed; // 新版本不用了
    overflow: hidden;
}
````
````js
function showModel() {
  document.body.classList.add('noscroll')
}
function hideModel() {
  document.body.classList.remove('noscroll')
}
````
弹出层会有滚动不好使的问题，慢慢滚或者拖动，会导致滚不动的问题，
解决方案是将内容区动态高度，变为写死高度：max-height：70vh  --->  height：70vh

### 4. 【tabindex属性导致outline高亮问题】
给div赋tabindex属性时会默认带上浏览器的css样式，可以通过重置outline解决
````css
:focus {
    outline: -webkit-focus-ring-color auto 1px;
}
// 解决方案
:focus {
    outline: none;
}
````


