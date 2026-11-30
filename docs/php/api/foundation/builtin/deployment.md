# Deployment

`kernel\Foundation\Deployment\Deployment`  ·  class

源码：`gstudio_kernel/Foundation/Deployment/Deployment.php`

> 应用部署：安装 / 升级 / 卸载 / 回滚

## 声明

```php
class Deployment
{
  public function __construct($app = null);
}
```

`$app` 可传应用实例或项目名；不传取当前应用。

## 使用

App 下延迟构建：

```php
$app->deployment()->install();
$app->deployment()->upgrade();
$app->deployment()->uninstall();
```

CLI / 无 App 入口可以直接构造：

```php
(new \kernel\Foundation\Deployment\Deployment("download"))->upgrade();
```

## 方法

| 方法 | 签名 | 说明 |
|---|---|---|
| `install()` | `install()` | 建目录、应用私有安装、迁移基线、版本记录 |
| `upgrade()` | `upgrade($targetVersion = null)` | 执行待执行迁移并持久化版本 |
| `rollback()` | `rollback($targetVersion = null)` | 回滚指定版本或最后一个 batch |
| `uninstall()` | `uninstall()` | 应用卸载、迁移记录与运行时数据清理 |
| `pending()` | `pending($targetVersion = null): array` | 待执行迁移 ID |
| `status()` | `status(): array` | 部署状态快照 |
| `appId()` | `appId(): string` | 项目名 |
| `runtime()` | `runtime(): AppRuntime` | 应用运行时 |

## 依赖

| 依赖 | 职责 |
|---|---|
| `AppProvisioner` | 应用私有安装 / 卸载 |
| `Builtin\Migrator` | 迁移文件执行与记录 |
| `Runtime` / `AppRuntime` | 路径、表名、版本来源、卸载数据 |

平台差异不再通过契约层展开；Discuz 兼容集中在
`kernel\Discuz\Runtime\DiscuzRuntime`。

完整使用方式见[安装 / 升级 / 卸载](/php/ops/deploy)。

## 同目录

- [Cache](/php/api/foundation/builtin/cache)
- [Config](/php/api/foundation/builtin/config)
- [Event](/php/api/foundation/builtin/event)
- [Lifecycle](/php/api/foundation/builtin/lifecycle)
- [Log](/php/api/foundation/builtin/log)