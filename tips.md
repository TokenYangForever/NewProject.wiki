* 1.IOS微信中的new Date（）不能兼容 xxxx-xx-xx格式 以及 xx/xx无年份的格式。

* 2.使用mediaquery写css样式兼容不同屏幕大小的手机。

* 3.:first-child与:first-of-type的区别<br>
`:first-child匹配第一个子元素，:first-of-type匹配第一个符合type类型的子元素。`

* 4.setTimeout(fn,0) 实际是实现插队操作，要求浏览器“尽可能快”的进行回调<br>
`document.querySelector('#one input').onkeydown = function() { 
 document.querySelector('#one span').innerHTML = this.value; 
}; 
document.querySelector('#second input').onkeydown = function() { 
 setTimeout(function() { 
  document.querySelector('#second span').innerHTML = document.querySelector('#second input').value; }, 0);
}; `

* 5.js文件加载阻塞dom问题(js文件引用一般放在底部)
async：使用async属性表示当前脚本不必等待其他脚本，也不必阻塞文档呈现，不能保证按照它们在页面中出现的顺序执行（异步脚本）
defer：使用defer属性可以让脚本在文档完全呈现之后再执行，延迟脚本总是按照它们的顺序执行（延迟脚本）
