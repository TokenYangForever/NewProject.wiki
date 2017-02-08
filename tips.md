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

