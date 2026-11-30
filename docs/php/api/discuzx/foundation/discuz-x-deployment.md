# DiscuzRuntime

`kernel\Discuz\Runtime\DiscuzRuntime`  ·  class

源码：`gstudio_kernel/Discuz/Runtime/DiscuzRuntime.php`

> Discuz 运行时兼容

## 职责

`Runtime` 门面在 Discuz 下把与应用相关的差异转发到这里：

- 插件目录：`gstudio_` + 项目名；
- 数据目录：`data/plugindata/{插件目录}`；
- 表名：`gstudio_{项目名}_{裸表名}`；
- 入口：`plugin.php?id={插件目录}&uri=...`；
- 认证中间件；
- 插件版本：`?fromversion=` → 插件设置；
- 卸载时删除插件数据目录；
- 启动时写入请求 URI。

独立部署的逻辑留在 `AppRuntime`，不经过本类。

## 绑定

`kernel\Discuz\Foundation\DiscuzAutoload.php` 就绪后调用：

```php
\kernel\Discuz\Runtime\Bootstrap::register();
```

把 DiscuzRuntime 工厂注册给 `Runtime`。

## 相关

- 部署使用见[安装 / 升级 / 卸载](/php/ops/deploy)
- 运行时门面见 `kernel\Foundation\Runtime\Runtime`

## 同目录

- [DiscuzController](/php/api/discuzx/foundation/discuz-x-controller)
- [DiscuzPath](/php/api/discuzx/foundation/discuz-x-path)
- [DiscuzResponse](/php/api/discuzx/foundation/discuz-x-response)