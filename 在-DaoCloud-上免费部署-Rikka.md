## 注册帐号

打开 [DaoCloud](http://www.daocloud.io/) 注册一个帐号。

免费的 DaoCloud 帐号可以用 `2x` 的算力，相当于 256MB 内存或 20G 硬盘。

我们这里把它拆开来用，也就是 128MB 内存和 10G 硬盘，来搭建 Rikka 应用。

## 创建数据盘

注册完登录之后会看到这个界面：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-046448248)

点击 「Volume」 图标，然后在新页面里点 「创建 Volume」 按钮。

volume 名称随便，我这里用 `rikkafiles`。容量选 10G，其他默认就好。

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-464396832)

## 选择镜像

创建完 volume 之后点击左边的应用列表图标：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-900723455)

之后点击「创建应用」按钮来到镜像仓库页面：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-424052306)

点击「DockerHub 镜像」，搜索 `rikka`:

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-076756873)

点击 「部署」按钮，然后点击「版本」选项卡：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-355780436)

点击 「latest」版本右边的绿色播放按钮，开始部署。

## 部署应用

应用名随便起，我这里写的是 `rikka-demo`。运行环境选 `1x-128M`。数据中心默认，然后点「基础设置」按钮转到下一页。

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-842496675)

根据上图，先点击之前创建的 Volume，然后输入挂载地址 `/go/src/github.com/7sDream/rikka/files`， 点击确定。

```text
注意：现在挂载地址请填 `/data` 不要填上面的了。
```

然后点击高级设置转到下一页。

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-099108262)

首先把启动后部署关了，因为貌似这样出错的机率小。

容器个数只能一个，我们的算力就剩 `1x` 了。

启动命令里填 `-pwd yourpassword` 我这里密码用的是 `rikka`，你根据自己的想法设置就好。

```text
注意：启动命令现在请换填 `-dir /data -pwd yourpassword`。
```

最后点击「立即部署」按钮

## 启动镜像

之后会进入一个这样的页面：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-708404941)

耐心等就好了，这步因为需要初始化环境，拉取镜像什么的，需要的时间比较长。大概需要等个 5-6 分钟吧。如果这一步出错了上面那个取消按钮会变红，点一下就可以重试。

这步完成之后：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-247009224)

点击绿色的启动按钮，等待应用启动。这部也有可能出错，同上，出错了再点启动，多试几次就好。

等看到下面这样 `Rikka started` 的日志就说明已经创建成功了：

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-952704647)

```text
注意：因为版本原因，你看到的日志可能和上面的不一样，但是只要最后不是 `Fatal` 的 log 基本就是启动成功了。
```

接下来访问页面上方给你的访问地址，比如我这里是 `http://7sdream-rikka-demo.daoapp.io` 测试一下就可以了。

![](http://7sdream-rikka-demo.daoapp.io/files/2016-09-02-544100677)

---

PS：本文所有图片均由 Rikka 储存。
