 记一次闭包问题：
<body>
<ul>
    <li>test1</li>
    <li>test2</li>
    <li>test3</li>
    <li>test4</li>
    <li>test5</li>
    <li>test6</li>
    <li>test7</li>
    <li>test8</li>
    <li>test9</li>
    <li>test10</li>
</ul>
<script>
    var lis = document.querySelectorAll('ul li');
    for(var i = 0, len = lis.length; i < len; i++) {
        lis[i].addEventListener('click', function () {
            console.log(i);
        }, false);
    }
</script>
</body>
无论点击哪个列表，控制台输出的都是10.这是因为var 声明的变量时函数作用域的，而不是块级作用域的。也就是说，for循环10次，每次都是改变同一个i,所以它的值会从0一直加到10.还有个问题时闭包导致的，闭包保存的时外部变量的引用而不是值，也就是说，循环10次监听器创建了10个闭包
它们里面的i引用的是同一个，所以全部都指向了10。
解决的办法有两个：1---使用ES6中的let代替vai i=0; 2--使用立即执行函数切断闭包对外部变量的引用。
此外，对闭包不是很熟练，还可以通过事件委托来避开这个陷阱。

