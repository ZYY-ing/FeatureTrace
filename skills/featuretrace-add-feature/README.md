# 新增自己的特性

本 skill 帮助编码助手沿固定源码构建 FeatureTrace 图谱。它提供开发约定，不能自动保证调用链正确，也不等同于运行时分析器。

## 使用

在克隆的 FeatureTrace 仓库中，把下面的要求交给支持读取文件的编码助手：

```text
请读取 skills/featuretrace-add-feature/SKILL.md，并按该 skill 添加特性。
特性名称与 ID：<例如 KV Cache / kv-cache>
来源仓库与完整 SHA：<固定提交>
分析范围：<入口、主要阶段、终点>
模型/硬件/并行前提：<实际配置>
参考资料：<可选>
先给出可浏览预览，暂不发布。
```

使用 Codex 时，也可将此目录复制到个人 skills 目录，再以 `$featuretrace-add-feature` 调用。相对协议链接指向仓库文件；若安装后链接不在原位置，请在工作仓库中读取 `docs/adding-features.md`。

## 交付与检查

| 交付物 | 用途 |
| --- | --- |
| `features/<id>/` | 固定版本、模块原理、统一例子和关键调用链 |
| `generated/atlas.json` 与源码全文文件 | 前端展示与原始行号回溯 |
| `features/registry.json` 新条目 | 左上角特性选择 |
| 生成/校验/导出与 Action 接入 | 新特性可重复生成，EP 保持可用 |

完整字段与关系约定见 [开发协议](../../docs/adding-features.md)。当前前端支持多特性选择，生成器和离线导出仍默认 EP，新增特性需要补齐这部分接入。

预览能沿“入口圆点 → 模块 → 中间圆点 → 下一模块”连续阅读，且每一步能回到真实源码，才算完成核心内容。个人笔记不属于提交文件。
