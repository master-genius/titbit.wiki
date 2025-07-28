box和service都是请求上下文中的两个属性，都是JS对象，二者看似作用一样，实际上有本质的不同。

box用于动态变化的事物，而service在初始化时指向app.service。app.service挂载的是各种需要在服务启动时就初始化的数据，可以是任何JS支持的数据。

## box

box默认是空的，在应用处理过程中，可以通过box存放下一层中间件要使用的数据，比如，会话权限验证通过后，在box中放入user信息，这之后的中间件都可以获取到。

``` JavaScript

const app = new titbit({
  debug: true
})

//权限验证中间件
app.use(async (c, next) => {
  let token = c.query.token

  //检测会话是否正确，checkToken是在服务初始化时挂载到app.service上的。
  let uinfo = c.service.checkToken()

  if (uinfo === false) {
    //权限错误返回
    c.status(403)
    return
  }
  //成功则unifo是解密后的用户信息
  c.box.user = uinfo

  //在此之后的中间件和核心应用都可以通过c.box.user获取到用户信息
  await next()

})

//这之后的核心功能的操作不需要关心用户是否登录并且token是否有效，因为无效的用户都已经请求失败了。

app.get('/user/setinfo', async c => {
    let id = c.box.user.id
    //更新信息的操作
    //...
    c.res.body = 'ok'
})

//...

app.run(1234)

```

## service

``` JavaScript

const app = new titbit()

app.service.imagePath = __dirname + '/images'

//...

app.run(1234)

```

这个其实并不难，通常是在app.js中，会把所有的需要初始化的服务都挂载到app.service中，在具体请求中可以访问到，在一个文件中这个优势根本体现不出来，真正的用途是在多个文件，相对复杂的应用中，比如使用titbit-loader自动加载时，大部分路由和对应的应用都在controller目录中，此时，在此编写代码，只需要通过c.service即可访问对应的属性，而不必重复导入模块。
