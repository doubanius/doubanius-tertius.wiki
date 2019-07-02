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