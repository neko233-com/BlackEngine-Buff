# BlackEngine-Buff

[English](README.md) | **中文**

BlackEngine 增益/减益运行时：Buff 定义、叠层模式（refresh/stack/extend/ignore）、持续时间与周期跳数、按层数缩放的固定/百分比属性修正、按类别驱散、强制移除、事件与 JSON 配置。

属于 `BlackEngine-*` 游戏引擎专属库家族。JSON 解析与资源校验依赖 `wang-json`（`WangJson`）。

## 特性

- Buff 定义：`StackMode`、`MaxStacks`、`DurationMs`、`TickMs`、`Dispelable`、分类与属性修正（`AddBuffDef`、`AddModifier`）
- `Apply` / `Remove(force)` / `Clear` / `DispelCategory` / `HasBuff` / `GetStacks` / `InstanceCount`
- `Update(dtMs)`：到期移除、推进周期 tick，返回本次到期移除的实例数（事件通过 `DrainEvents` 获取）
- `SumModifier(stat)`：按层数汇总所有激活的固定与百分比属性修正
- `DrainEvents` 事件日志与 `LoadConfig` JSON 加载
- 默认资源位于 `src/resources/`，测试夹具位于 `tests/resources/`

## 目录结构

```
BlackEngine-Buff/
├── wang.toml
├── LICENSE
├── README.md
├── README-CN.md
├── src/
│   ├── Lib.wang          # 运行时 API（入口）
│   ├── Resources.wang    # manifest/config 校验（WangJson）
│   └── resources/        # 库自带的默认资源
│       ├── manifest.json
│       └── default-buffs.json
└── tests/
    ├── Buff.test.wang
    ├── Resources.test.wang
    ├── Fixture.test.wang
    └── resources/        # 仅测试用夹具（不随默认资源发布）
        └── sample-buffs.json
```

## API 概览

- `New`, `AddModifier`, `AddBuffDef`, `FindDef`, `FindInstance`
- `Apply`, `Remove`, `Clear`, `DispelCategory`, `HasBuff`, `GetStacks`, `InstanceCount`
- `Update`, `SumModifier`, `DrainEvents`, `LoadConfig(box, json)`

## 资源与测试

- 默认资源：`src/resources/manifest.json`、`src/resources/default-buffs.json`；测试夹具：`tests/resources/sample-buffs.json`
- 测试：`Buff.test.wang`（2）、`Resources.test.wang`（1）、`Fixture.test.wang`（1）
- 在库根目录执行：

```bash
wang test tests/Buff.test.wang
wang test --native tests/Buff.test.wang
```

## 许可证

见 `LICENSE`。

## Wang / BlackEngine 兼容范围

要求 Wang **1.0.11**，声明 BlackEngine **>=0.5.0**。以 `wang-toolchain.toml`、`blackengine-module.toml` 和不可变 v3 `wang.lock` 为准；`WangJson` 固定提交 `773cb30ac82968053c8108b3193bffce6f522b84`，不得隐式更新锁文件。

官方 Wang v1.0.11 Mac ARM64（`CWANG=0`）实测：严格所有权检查通过；Source VM、WBC、Native 各 **4/4**，覆盖 `Buff.test.wang`、`Fixture.test.wang`、`Resources.test.wang`。这是本库的定向验证，并不代表未来引擎版本或其它目标已验证。
