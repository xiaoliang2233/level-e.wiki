我正在努力研究angular/material2的源码...里面angular的写法值得学习, 也有很多的干货

### angular/material2/cdk

* overlay
  * [overlay](https://github.com/xiaoliang2233/level-e/wiki/overlay) 一个portalHost, 提供大量配置(最重要的两个是滚动和定位配置)
  * [positionStrategy](https://github.com/xiaoliang2233/level-e/wiki/positionStrategy) 为overlay定位一个具体的位置
  * [ScrollStrategy](https://github.com/xiaoliang2233/level-e/wiki/ScrollStrategy) overlay出现时的滚动策略
  * [overlay position builder](https://github.com/xiaoliang2233/level-e/wiki/overlay-position-builder) 不太清楚怎么解释~
* portal
  * [portal](https://github.com/xiaoliang2233/level-e/wiki/portal) 动态加载组件或者模板
* scrolling
  * [scrolling](https://github.com/xiaoliang2233/level-e/wiki/scrolling) 用于全局的滚动事件处理
  * [ViewportRuler](https://github.com/xiaoliang2233/level-e/wiki/ViewportRuler) 缓存当前视口的大小
* platform
  * [platform](https://github.com/xiaoliang2233/level-e/wiki/platform) 判断环境是不是浏览器, 是什么浏览器
  * [features](https://github.com/xiaoliang2233/level-e/wiki/features) 查询当前环境中input支持的类型`input[type]`

### angular/material2/lib