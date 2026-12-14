# Android 库支持信息

生成时间：2026-12-14 17:00 UTC

全量扫描三个包仓库的元数据，不执行配方、不编译。**本报告不等于编译通过清单。**

- vcpkg：按默认静态库、动态 CRT 的 Android triplet 计算顶层 supports；不求解依赖、默认 features 或 portfile 条件。
- Conan 2：Conan Center 是配方仓库，存在配方不代表支持 Android；Android 字符串可能表示支持或排除。每个配方目录单列，版本见上游 config.yml。
- xmake：Lua 安装回调、宿主条件及依赖需要运行时求解；Android 字符串仅作为人工核对入口。
- 待验证并不表示不支持。要确认可用，需指定版本、宿主、ABI、API、选项并在 Actions 编译。
- Android 目标 ABI：arm64-v8a、armeabi-v7a、x86_64、x86；宿主 Linux/macOS/Windows 的支持不能直接互换。

| 包管理器 | 扫描条目 | 元数据允许 | 检出 Android 信号 | 待验证 | 元数据排除 | 上游快照 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| [vcpkg](vcpkg.md) | 2938 | 2517 | 0 | 22 | 399 | [0170365f2ac2](https://github.com/microsoft/vcpkg/tree/0170365f2ac2048e9ef5ab5faffa4064d803867d) |
| [conan](conan.md) | 2040 | 0 | 119 | 1921 | 0 | [e873025979e0](https://github.com/conan-io/conan-center-index/tree/e873025979e04f62917166169ac84d007674650c) |
| [xmake](xmake.md) | 2049 | 0 | 386 | 1663 | 0 | [287f3883bdd5](https://github.com/xmake-io/xmake-repo/tree/287f3883bdd54c27ffafd44aba549dacd1dca795) |

## 实际编译结果

现有 Android C/C++ Libraries 与 Android Cross-Platform Build 工作流负责实际编译 xmake/Conan 库，详见各次运行的 Summary 与 dist artifact。
本报告尚不含 vcpkg 编译结果，也不将既有手工 manifest 视为全量支持清单。
