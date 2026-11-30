# DiscuzSystemModel

`kernel\Discuz\Models\DiscuzSystemModel`  ·  class

源码：`gstudio_kernel/Discuz/Models/DiscuzSystemModel.php`

> Discuz 系统表模型基类

## 声明

```php
class DiscuzSystemModel extends Model
```

父类：[Model](/php/api/foundation/database/rdb/model)

## 概述

面向 Discuz 自带的数据表（`common_*`、`forum_*` 等），把系统表与业务表的两点差异
收敛到基类，子类只需声明**裸表名**：

1. **表名只补站点 `tablepre`，不拼应用 id**：构造完成后把表名重置为
`\DB::table` 的结果。
2. **默认不维护时间戳字段**：关闭 `created_at` / `updated_at` 的自动填充
（`Model::$timestamps` 与 `Model::$queryTimestamps` 一并关闭）。
Discuz 系统表用自身的时间字段命名（如 `dateline`），不遵循本框架的约定，
若开启会在写入时凭空插入不存在的列。

用法：
```php
class CommonMemberModel extends DiscuzSystemModel
{
public $tableName = "common_member";
protected $primaryKey = "uid";
}
```

⚠️ 主键不会自动识别：Discuz 系统表的主键多为 `uid` / `tid` / `fid` 等业务名，
与父类默认的 `id` 不同，需要子类自行声明 `$primaryKey`（见上例）。

⚠️ 本类依赖 Discuz 运行环境（`\DB::table` 要求 Discuz 的数据库对象已初始化）。
系统表本身也只在 Discuz 上下文中使用，故不做环境判定。

## 示例

```php
class CommonMemberModel extends DiscuzSystemModel
{
public $tableName = "common_member";
protected $primaryKey = "uid";
}
```

## 相关

- [Model](/php/api/foundation/database/rdb/model) 通用关系型模型基类

## 受保护 / 私有属性

| 属性 | 类型 | 可见性 | 说明 |
|---|---|---|---|
| `$timestamps` | `bool` | protected | 是否在 `Model::save` 时自动注入 created_at / updated_at |
| `$queryTimestamps` | `bool` | protected | 是否在 insert() / update() 等查询级写操作时自动注入 created_at / updated_at |

## 方法一览

| 方法 | 说明 |
|---|---|
| [`__construct()`](#__construct) | 系统表名只补站点前缀，不拼应用 id |

### __construct()

```php
public function __construct($tableName = null)
```

建立基础模型状态后，将表名重置为 `\DB::table($rawTableName)`。

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `$tableName` | `string|null` | `null` | 裸表名 |

## 同目录

- [Model](/php/api/foundation/database/rdb/model)

