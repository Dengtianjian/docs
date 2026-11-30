# 安装 / 升级 / 卸载

## 目录约定

每个应用根目录下有一个 `Deployment/`：

```
gstudio_download/Deployment/
├── Migrations/               版本迁移（按 id 升序执行）
│   └── 202611260001_init.php
└── Provisioner.php           可选：应用私有安装 / 卸载步骤
```

`Provisioner.php` 只有需要建业务表、写种子、创建私有目录的应用才提供，
例如 super_app 与 download。

## 入口

部署挂在 App 下，延迟构建：

```php
$app = new App(Bootstrap::class);

$app->deployment()->install();
$app->deployment()->upgrade();
$app->deployment()->uninstall();
```

安装 / 升级 / 卸载脚本没有装配类，可以省略 appId：

```php
$app = new App();

$app->deployment()->install();
```

appId 优先从装配类命名空间推导；没有装配类时取入口文件所在目录，
并去掉 `gstudio_` 前缀。项目名统一不带 `gstudio_`。

## `Deployment`

`kernel\Foundation\Deployment\Deployment` 负责：

| 方法 | 说明 |
|---|---|
| `install()` | 建数据 / 存储目录、应用安装、迁移基线、版本记录 |
| `upgrade()` | 按版本基线执行迁移并持久化版本 |
| `rollback()` | 回滚指定版本或最后一个 batch |
| `uninstall()` | 应用卸载、迁移记录清理、运行时数据清理 |
| `pending()` | 待执行迁移 ID |
| `status()` | 部署状态快照 |

前后台的差异由 `Runtime` 收敛，`Deployment` 不判断 Discuz：

| 环境 | 已安装版本 | 升级后 |
|---|---|---|
| 独立部署 | `{data}/.version` | 写回 `.version` |
| Discuz | `?fromversion=` → 插件设置 | 由 Discuz 插件管理器维护 |

## 应用私有步骤

实现 `kernel\Foundation\Deployment\AppProvisioner`，放在
`{appId}\Deployment\Provisioner`：

```php
namespace gstudio_download\Deployment;

use gstudio_download\Deployment\Install\Install;
use kernel\Foundation\Application\Application;
use kernel\Foundation\Deployment\AppProvisioner;

class Provisioner implements AppProvisioner
{
  public function install(Application $app): void
  {
    new Install();
  }

  public function uninstall(Application $app): void
  {
    // 删表、删私有文件
  }
}
```

## 迁移文件

迁移是普通 PHP 文件，`return` 一个实现 `kernel\Foundation\Builtin\Migration` 的对象：

```php
use kernel\Foundation\Builtin\Migration;

return new class implements Migration
{
  public function id()      { return "202611260001_add_user_profile"; }
  public function version() { return "1.3.3"; }
  public function up()      { /* 加字段、迁数据、建索引 */ }
  public function down()    { /* 回滚 */ }
};
```

- 执行顺序由 `id()` 升序决定；
- 执行状态写入 `{data}/migrations.json`；
- 首次升级没有记录文件时，按已安装版本把历史迁移标记为已执行；
- 新装环境由 `install()` 把当前全部迁移直接标记为已执行。

## CLI

```bash
php kernel/console upgrade --app=download
php kernel/console upgrade --app=download --to=1.3.3
php kernel/console migrate --app=download
```

`migrate` 与 `upgrade` 是同一个操作的两个入口名；`Migrator` 只是内部执行器，
不再作为独立业务概念。

## 卸载顺序

1. `Provisioner::uninstall()`：应用删自己的业务表与私有数据；
2. 删除迁移记录 `migrations.json`；
3. 运行时清理：独立部署删除 `.version`；Discuz 删除站点
   `data/plugindata/{appId}`（目录名带 `gstudio_`）。

卸载不会删除插件源码目录。