# Discuz 应用启动

Discuz 插件入口不再使用独立的 `DiscuzApp` 类，统一使用：

```php
use kernel\Foundation\App;

$app = new App(Bootstrap::class);
```

appId 从装配类命名空间自动识别；安装 / 升级 / 卸载脚本没有装配类时，
从入口文件所在目录识别并去掉 `gstudio_` 前缀。

Discuz 与独立部署的差异由 `Runtime` 处理：

```php
use kernel\Foundation\Runtime\Runtime;

Runtime::isDiscuz();
$app->runtime()->storageRoot();
$app->runtime()->tableName("resources");
```

- 请求 URI：`DiscuzRuntime::prepareApplication()` 在 App 构造时写入；
- 数据目录：`data/plugindata/gstudio_{appId}`；
- 表名：`gstudio_{appId}_{裸表名}`；
- 入口：`plugin.php?id=gstudio_{appId}&uri=...`；
- 版本：`?fromversion=` → 插件设置。

`Runtime` 的实现与绑定见
[DiscuzRuntime](/php/api/discuzx/foundation/discuz-x-deployment)。

## 同目录

- [DiscuzController](/php/api/discuzx/foundation/discuz-x-controller)
- [DiscuzPath](/php/api/discuzx/foundation/discuz-x-path)
- [DiscuzResponse](/php/api/discuzx/foundation/discuz-x-response)
- [DiscuzRuntime](/php/api/discuzx/foundation/discuz-x-deployment)