要在一个Mastodon站上面加功能，需要修改以下的内容：
# 后端
# API
# Ruby前端
# Javascript前端
## Router
相当于功能的总目录了

features/ui/index.js 两处：

首先是把每个component给import进来
```import {
  Compose,                         
  Status,   
...
} from './util/async-components';
```

然后是router本身：
```    return (
      <ColumnsAreaContainer ref={this.setRef} singleColumn={singleColumn}>
        <WrappedSwitch>
          {redirect}
          <WrappedRoute path='/getting-started' component={GettingStarted} content={children} />
...
```

刚刚那里不是直接调用的具体的组件，而是走了一个另外的文件过了一下：
features/ui/util/async-components.js
```export function Compose () {
  return import(/* webpackChunkName: "features/compose" */'../../compose');
}
```
等等

据说是为了分开打一个webpack，load得快

## 组件本身
比如GettingStarted就在features/getting_started/

具体的参考各自的index.js