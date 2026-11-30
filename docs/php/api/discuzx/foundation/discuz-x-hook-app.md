# 钩子应用

`DiscuzHookApp` 已移除。

当前仓库内没有插件实例化钩子应用；入口统一使用
[kernel\Foundation\App](/php/api/foundation/app)。

如果后续确实需要钩子场景，应在 Runtime 启动准备阶段区分模式，
不要通过给 App 增加构造参数实现。

## 同目录

- [Discuz 应用启动](/php/api/discuzx/foundation/discuz-x-app)
- [DiscuzRuntime](/php/api/discuzx/foundation/discuz-x-deployment)