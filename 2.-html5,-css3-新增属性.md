## HTML 5

### 一. HTML

1. 发展历史

- 1993年，HTML⾸次以互联⽹草案的形式发布，之后到1999年一直发布了4个版本
- 2004年⼀⼩组⼈在2004年成⽴了WHATWG（Web Hypertext Application Technology Working Group, Web超⽂本应⽤技术⼯作组）创⽴了HTML5规范

2. 谁在开发html5

- WHATWG：由Apple、Mozilla、Google、Opera等浏览器开发者组成，成⽴于2004年。WHATWG开发HTML和Web应⽤API，同时为各浏览器⼚商以及其他有意向的组织提供开放式合作。
- W3C：W3C下辖的HTML⼯作组⽬前负责发布HTML5规范。
- IETF（Internet Engineering Task Force，因特⽹⼯程任务组）：这个任务组下辖HTTP等负责Internet协议的团队（WebSocket 协议）。

http://www.chinaw3c.org/

https://www.w3.org/

### 二. 浏览器浏览器如何渲染 HTML & CSS

DOM

CSSOM

[浏览器浏览器如何渲染 HTML & CSS](http://layout.imweb.io/article/how-to-render.html)

Caniuse 

[查询浏览器支持情况](https://caniuse.com/)

```
npm install -g caniuse-cmd

caniuse elementname
```

### 三. HTML5

HTML5 是一个很宽广的概念，是对html规范和大量新web API 规范的总称，并不单单指html文档。

在此基础上，浏览器开发厂商，根据制定的规范去进行开发和支持规范。

##### 1. html文档与之前的版本区别：

```html
// html4 前缀
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
```

```html
// html5 前缀
<!DOCTYPE html>
```

`HTML5` 之前的版本，浏览器必须要从 `W3C` 官网上获取规范文件，才能解析文档，之前的 `HTML` 是 `SGML` 规范的一种实现。

而 `HTML5` 文档可以被浏览器直接识别，也就是有自己的规范，所以html5并不是html4的升级，而是一种新的标准，诞生于html4。

######优点：

- 更加语义化
- 新特性应该基于HTML、CSS、DOM和JavaScript

- 减少了对外部插件的需求（如Flash）
- ⽤于绘画的canvas元素
- 对本地离线存储的更好的⽀持

##### 2. 新增标签：

| 类型     | 标签         | 描述                                                         |
| -------- | :----------- | ------------------------------------------------------------ |
| 章节     | <section>    | 定义文档中的一个章节。                                       |
| --       | <nav>        | 定义只包含导航链接的章节。                                   |
| --       | <article>    | 定义可以独立于内容其余部分的完整独立内容块。                 |
| --       | <aside>      | 定义和页面内容关联度较低的内容——如果被删除，剩下的内容仍然很合理。 |
| --       | <header>     | 定义页面或章节的头部。它经常包含 logo、页面标题和导航性的目录。 |
| --       | <footer>     | 定义页面或章节的尾部。它经常包含版权信息、法律信息链接和反馈建议用的地址。 |
| --       | <main>       | 定义文档中主要或重要的内容。                                 |
| 组织内容 | <figure>     | 代表一个和文档有关的图例。                                   |
| --       | <figcaption> | 代表一个图例的说明。                                         |
| 文字形式 | <data>       | 关联一个内容的机器可读的等价形式 （该元素只在 WHATWG 版本的 HTML 标准中，不在 W3C 版本的 HTML5 标准中）。 |
| --       | <time>       | 代表日期 和时间 值；机器可读的等价形式通过 datetime 属性指定。 |
| --       | <mark>       | 代表一段需要被高亮的引用 文字。                              |
| --       | <ruby>       | 代表被ruby 注释 标记的文本，如中文汉字和它的拼音。           |
| --       | <rt>         | 代表ruby 注释 ，如中文拼音。                                 |
| --       | <rp>         | 代表 ruby 注释两边的额外插入文本 ，用于在不支持 ruby 注释显示的浏览器中提供友好的注释显示。 |
| --       | <bdi>        | 代表需要脱离 父元素文本方向的一段文本。它允许嵌入一段不同或未知文本方向格式的文本。 |
| --       | <wbr>        | 代表建议换行 (Word Break Opportunity) ，当文本太长需要换行时将会在此处添加换行符。 |
| 嵌入内容 | <embed>      | 代表一个嵌入 的外部资源，如应用程序或交互内容。              |
| --       | <video>      | 代表一段视频 及其视频文件和字幕，并提供了播放视频的用户界面。 |
| --       | <audio>      | 代表一段声音 ，或音频流 。                                   |
| --       | <source>     | 为 `` 或 `` 这类媒体元素指定媒体源 。                        |
| --       | <track>      | 为 `` 或 `` 这类媒体元素指定文本轨道（字幕） 。              |
| --       | <canvas>     | 代表位图区域 ，可以通过脚本在它上面实时呈现图形，如图表、游戏绘图等。 |
| --       | <svg>        | 定义一个嵌入式矢量图 。                                      |
| --       | <math>       | 定义一段数学公式 。                                          |
| 表单     | <datalist>   | 代表提供给其他控件的一组预定义选项 。                        |
| --       | <keygen>     | 代表一个密钥对生成器 控件。                                  |
| --       | <output>     | 代表计算值 。                                                |
| --       | <progress>   | 代表进度条 。                                                |
| --       | <meter>      | 代表滑动条 。                                                |
| 交互元素 | <details>    | 代表一个用户可以(点击)获取额外信息或控件的小部件 。          |
| --       | <summary>    | 代表 `` 元素的综述 或标题 。                                 |
| --       | <menuitem>   | 代表一个用户可以点击的菜单项。                               |
| --       | <menu>       | 代表菜单。                                                   |

- 结构清晰，便于开发维护
- 便于搜索引擎搜索，提高排名（有多大作用不太清楚）

![WechatIMG239](https://user-images.githubusercontent.com/20203157/58189042-4697f280-7cec-11e9-8d03-691868ecaa1e.jpeg)

##### 3. 新增web Api

- Web Storage：sessionStorage和localStorage。

  - sessionStorage：

    将数据保存在session对象中。关闭之后就删除了。

  - localStorage：

    将数据保存在客户端本地的硬件设备中，即使浏览器被关闭了，该数据仍然存在，下次打开浏览器访问⽹站时仍然可以继续使⽤（可以使用clear或removeItem方法删除）。

    ```js
    localStorage.setItem('xxx', 'xxx');
    
    const xxx = localStorage.getItem('xxx');
    
    localStorage.removeItem('xxx');
    
    localStorage.clear();
    ```

  - 本地数据库(web sql)：

    Web SQL数据库是存储和访问数据的另⼀种⽅式。这是⼀个真正的数据库，可以查询和加⼊结果。

- webSocket API

  最大特点就是，服务器可以主动向客户端推送信息，客户端也可以主动向服务器发送信息，是真正的双向平等对话

- SVG绘图

- 视频和音频

- 拖拽

  在HTML5标准中，为了使元素可拖动，把draggable属性设置为true。
  文本、图片和链接是默认可以拖放的，它们的draggable属性自动被设置成了true。
  图片和链接按住鼠标左键选中，就可以拖放。
  文本只有在被选中的情况下才能拖放。如果显示设置文本的draggable属性为true，按住鼠标左键也可以直接拖放。

- canvas

  canvas 元素使得 Web 开发人员在无须借助任何第三方插件（如 Flash，Silverlight）的情况下，可以直接使用 JavaScript 脚本在 Web 页面进行绘图。

- WebGL 3D

  基于Canvas的3D框架，主要用来做 3D 展示、动画、游戏。

- 获取地理位置信息（Geolocation API）

- Performance（可以获取到当前页面中与性能相关的信息）



## css3 部分新增

#### 1. 变量

[语法](https://www.ruanyifeng.com/blog/2017/05/css-variables.html)

```css
--height: 20px;

height: var(--height);
```

#### 2. 计算

```css
calc(100% - 20%);
```

#### 3. 定位

1.1 相对定位（relative）

1.2 绝对定位（absolute）

1.3 固定定位（fixed）

1.4 sticky 定位（粘性布局 新增）

​		设置`position: sticky`会让元素在页面滚动时如同在正常流中，但当其滚动到相对于视口的某个特定位置时就会固定在屏幕上，如同fixed一般。

#### 4. 动画（animation）

```
// 语法
animation：动画名称，一个周期花费时间，运动曲线（默认ease），动画延迟（默认0），播放次数（默认1），是否反向播放动画（默认normal），是否暂停动画（默认running）

@keyframes 定义动画

animation-fill-mode
```

#### 5. 弹性盒子（flexbox）

[语法](https://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)

#### 6. 媒体查询


前端闯关
https://www.w3cschool.cn/codecamp/