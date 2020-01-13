一、问题描述
===
    Chrome浏览器使用window.location.href指定跳转页面并传递参数时，若URL中含有中文，则解析URL中参数时出现会中文乱码。

二、原因分析
===
    在通过URL直接传入中文参数时，如果不进行任何编码操作，那么Chrome浏览器将会默认按照当前页面编码方式编码，如果是UTF8那么就会使用UTF8的URL编码，然后通过UTF-8 URL编码工具可以解码出来。所以通过JavaScript手动进行编码操作时，同样接收方也要使用对应的解码操作。例如：
1. escape和unescape
1. encodeURI和decodeURI
1. encodeURIComponent()和decodeURIComponent() 

三、解决方案
===
    使用encodeURI两次编码即可。
```
window.location.href=encodeURI(encodeURI("taskDetail.html?askId="+row.id+"&status="+status+"&keyword="+keyword+"&taskType="+taskType));
```

四、解码方法
===
```
getUrlParam: function (name) {
    let reg = new RegExp("(^|&)" + name + "=([^&]*)(&|$)"); //构造一个含有目标参数的正则表达式对象
    let r = window.location.search.substr(1).match(reg); //匹配目标参数
    if (r != null) return decodeURI(unescape(r[2]));
    return null; //返回参数值
},
```