Welcome to the my-web wiki!

### 2023.5.6
现在我对SSR有了更深的理解，这个网站首页所需要的用户信息就是从服务器端获得的，首屏加载少了一次客户端的网络请求。但是依然有问题，比如服务端的状态管理等，很多细节经不起推敲，再深入下去还有缓存的问题。session的状态是存储在localStorage还是database以减少网络请求和数据库访问的次数，怎么做最好，这些答案都不清晰。

总之，服务端渲染的一些信息可以通过<script>标签赋值给window对象的属性，然后在客户端读取这个属性，实现了从服务端到客户端的信息传递。

---

### 关于服务端渲染
一开始使用的是react-dom/server的renderToString，后来在做代码分离的时候使用了React.lazy和Suspense，但是浏览器报错了，错误提示告诉我如果使用lazy和Suspense那么必须使用renderToPipeableStream。还好有详尽的[文档](https://github.com/reactwg/react-18/discussions/37)，看完之后我最大的感受是，外国“憨憨”又讲了很多很多额外的知识，真是收获很多，连为什么使用hydrate这个单词都做了解释，大概意思是：
> 服务器响应的html是"干"的，浏览器接收到之后把javascript事件处理程序给hydrate（水合）进去。

顺着示例代码成功的使用了lazy和Suspense，浏览器在加载的时候出现了Loading，表示起作用了，但是网页加载时间还是很长。看了下devTools，首页要加载的东西超过1M，webpack提示我有几个几百K上M的包，但是我整不来了，等以后积累了更多经验再来看吧。

我的网站就是一个缝合怪，是一个spa（单页应用）和ssr的混合物。虽然我用了ssr，首页和几个子页面是从服务器路由得到的html响应，但是网站数据依然是从客户端发送http请求得到的。也就是说，从服务器下载了html却没有包含数据，传了一个空壳html给客户端，客户端在渲染组件的时候再通过`useEffect` + `fetch`去请求服务器资源。这就是一个表面的ssr，并没有什么实质意义，因为并没有拥有ssr的优势。真正的ssr会把服务器数据和html一起传给客户端，这样就省去了客户端的一部分网络请求。这可能要涉及服务端的状态管理，又或者[服务端组件](https://reactjs.org/blog/2020/12/21/data-fetching-with-react-server-components.html)，以后再去看吧。

---

### esm & cjs
要问我整这个网站最头疼的是什么，答案是esm和cjs的处理。
我总结了一下，在esm里可以用import导入esm和cjs，而在cjs里只能用require导入cjs而*不能*导入esm。如果要在cjs里导入esm那只能用**import()**动态导入。
还有一个需要理清的就是default导出和named导出。记住：
1. import foo from './foo'这条语句是import { default as foo } from './foo'的另一种形式（语法糖）。
1. import * as foo from './foo'是把default和named组合包装成一个对象由foo引用。

---
