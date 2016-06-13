
![](https://github.com/jianzhouf/note/blob/master/images/Chrysanthemum.jpg)

今天看到一个试题，实现如下语法的功能：
```javaScript 
var a = add(2)(3)(4); //9
```
这个就是一个高阶函数的应用，
分析： add(2) 会返回一个函数，
add(2)(3)也会返回一个函数，
最后add(2)(3)(4)返回一个数值。
实现：
```javaScript 
function add(num1){
   return function(num2){
       return function(num3){
           return num1+num2+num3;
       }
   }
}
add(2)(3)(4);//9
```
这个没有错的，可以完美解决问题。
优化：这里只讨论关于高阶函数的部分，对于更好的解决方案，可以实现无限这种调用，代码如下：
```javaScript 
//方法一
function add(a) {
  var temp = function(b) {
    return add(a + b);
  }
  temp.valueOf = temp.toString = function() {
    return a;
  };
  return temp;
}
add(2)(3)(4)(5);//14
//方法二、另看到一种很飘逸的写法（来自Gaubee）：
function add(num){
  num += ~~add;
  add.num = num;
  return add;
}
add.valueOf = add.toString = function(){return add.num};
var a= add(3)(4)(5)(6);  // 18
//方法二注释：其实就相当于,只不过对函数应用了自定义属性，用于存储值。
;(function(){
    var sum=0;
    function add(num){
        sum+=num;
        return add;
    }
    add.valueOf=add.toString=function(){return sum;}
    window.add=add;
})()
var a= add(3)(4)(5)(6);  // 18
```

[原博客](http://www.cnblogs.com/wengxuesong/p/5577683.html)

```JavaScript
var temp = function() {
}
temp.valueOf = function() {
	return 2;
}
temp.toString = function() {
	return 'hahh';
}

alert(temp);
console.log(2 * temp);
```
需要转换为字符串时，会调用toString，需要转换为数字时需要调用valueOf。
