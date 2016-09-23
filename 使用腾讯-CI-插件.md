主要步骤和[使用腾讯 COS 插件](https://github.com/7sDream/rikka/wiki/%E4%BD%BF%E7%94%A8%E8%85%BE%E8%AE%AF-COS-%E6%8F%92%E4%BB%B6)中的步骤类似，请先看此文档。

不同之处请往下看：

## 创建 CI 图片空间

CI 空间的创建点[这里](https://www.qcloud.com/product/ci.html)，名称随意，不过不要太复杂了，后面启动参数里要填。

建好以后的图片空间列表里会有项目 ID，再点左边的的项目设置，里面有 SecretID 和 SecretKey。

## 设置环境变量

和[使用腾讯 COS 插件](https://github.com/7sDream/rikka/wiki/%E4%BD%BF%E7%94%A8%E8%85%BE%E8%AE%AF-COS-%E6%8F%92%E4%BB%B6)中的步骤一模一样。

## 设置启动参数

启动参数改为：`-plugin tcci -bname <bucket_name>`，Bucket name 就是你新建的时候填的空间名字咯。

当然了，如果你要设置上传密码的话可以使用：`-pwd <your-password>` 来设置。

如果想要设定传到 Bucket 里的某个文件夹的话，可以用 `-bpath <path>` 参数设定。比如 `-bpath rikka/multilevel`，图像就会储存在 `rikka/multilevel/filename.png` 这样的地方。

## 注意事项

CI 是没有文件管理功能的，要注意，上传上去之后在控制面板里是看不到的……也没有列出所有文件之类的 API。所以上传上去就是永久的咯……要删也比较麻烦我就不写了……

（PS：没 Demo，没赞助养不起这么多 Demo……