### 问题是什么？（以 dribbble.com 为例）

我经常使用 dribbble.com 这个网站，这是一个非常好的获取各种设计灵感和设计资源的网站。

dribbble 的收藏夹（Buckets）功能很赞，操作简洁功能健全，是一种很好的分类收藏夹体验。

![](http://img.teamkn.com/i/SpfhqwZz.png)

然而，dribbble 在页面上引用了 ajax.googleapis.com 上的 jQuery 库。<br/>
而由于种种原因，在我国 ajax.googleapis.com 是几乎无法访问的。<br/>
这也就意味着，即使 dribbble 本身访问正常，而他引用的 jQuery 无法访问，他自身的许多 js 又依赖 jQuery, 所以很不幸地，他自身的 js 就工作不正常。像 like, Buckets 这样的功能就不能正常使用。

当 Buckets 不能正常使用时，点击页面上的

![](http://img.teamkn.com/i/CuTB1FaO.png)

并不会出现浮动框，而是显示这样的页面

![](http://img.teamkn.com/i/Zht58sdg.png@300h)

这显然是不符合预期的。

也就是说，类似 dribbble.com 这样的网站，一旦他使用了 googleapis 上的 js，就肯定无法正常工作了。

-----------------------

### 如何解决

如果有一种方法，能够让浏览器在尝试请求
```
https://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js
```
这样的地址时，自动去请求可以工作的另一个地址，那么这个问题就可以解决了。

之前有人提出了一种方法，是自己在本地用 nginx 架一个 server，在相同的路径下放上对应文件，然后修改 hosts ，让 ajax.googleapis.com 指向本地 ip 这样来解决。

这样一来繁琐，二来像 MINDPIN 这样的远程团队，要给在全国各地的每个人解决问题，每个人都去修改 hosts 实在是工作量不小的（况且有人用 mac，有人用 windows，有人用 linux）

**所以我想也许可以通过 chrome 插件来解决。**可能的思路有两个：

1. 在加载 dribbble.com 页面时，把页面上的 js 引用修改为可用的引用
2. 让 chrome 访问 googleapis.com 时，把原本的请求阻挡并“重定向”到一个可用的地址

我花了一下午的时间做了尝试，结论是，第一种方法应该是不可行的。chrome 插件没有办法做到在页面 dom 加载之前就去修改 dom 内容。

最后实现的是第二种方法，感谢 StackOverflow 上的这个帖子：

http://stackoverflow.com/questions/12065029/chrome-redirect-extension

他所说明的正是第二种方法如何在 chrome extension 中实现的完整思路.

-------------------------

### 最终实现

我写了一个最简单的 chrome 插件，就两个文件。

第一个文件是 manifest.json

```js
{
  "manifest_version": 2,
  "name": "dribbble jquery fix",
  "version": "0.0.1",
  "description": "修改 dribbble 的 jquery 引用，解决被墙问题",

  "background": {
    "scripts": [
      "background.js"
    ]
  },

  "permissions": [
    "webRequest", 
    "<all_urls>",
    "webRequestBlocking"
  ]
}
```

加上了一些必要的声明，引用 background.js 作为后台脚本，声明 webRequest, webRequestBlocking 的权限，针对所有网站

第二个文件是 background.js

```js
chrome.webRequest.onBeforeRequest.addListener(
  function(details) {
    return {
      redirectUrl: 'https://code.jquery.com/jquery-1.8.3.min.js'
    };
  },
  {
    urls: [
      "https://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js"
    ],
    types: ["script"]
  },
  ["blocking"]
);
```

代码很容易理解，在 onBeforeRequest 添加回调事件，只要浏览器试图在 `<script>` 标签上访问 `https://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js` 就阻挡他并让他转而访问 `https://code.jquery.com/jquery-1.8.3.min.js`

后一个地址是 jquery 自己提供的 cdn，国内是可以正常访问的。值得注意的是，由于 dribbble.com 对原 js 的引用是通过 `https://` 的协议，所以更改后也必须是 `https://` 的地址。否则是违背 chrome 安全机制的。

两个文件写好后，随便创建一个文件夹放进去，在 chrome 的扩展设置中通过开发者模式加载文件夹，就可以让他生效了

![](http://img.teamkn.com/i/Yc4OA1WC.png)

之后，访问 dribbble.com 就一切正常了。再不会有 jQuery 无法加载的问题。

利用这个思路，如果花些信息，完全可以写出一个更通用的插件，把所有 googleapis 上的 js 引用，都指向其他的可以正常访问的地址。
