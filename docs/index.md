# 文档索引

> 每份进 `source\` 的文档在此登记；`text\` 为转换后可检索的 Markdown。

## 已入库

| 文档 | 原件 | 文本 | 版本 | 状态 |
|---|---|---|---|---|
| PRD（芋道 OA 流程表单与权限能力验证） | `source\PRD-V0.1.docx` (14.5 KB) | `text\PRD-V0.1.md` (7,284 字) | V0.1 | ✅ 已入库 |

## 在线文档入口（2026-12-15 起以此为准）

| 项 | 地址 |
|---|---|
| **芋道在线文档（镜像，优先）** | https://yudao-docs.zerodayai.dev/yudao-docs/ |
| 原站（备用） | https://doc.iocoder.cn/ |

> 规则：后续查芋道文档一律使用镜像地址；原站仅作为备用。
> 本文件下文中的 `doc.iocoder.cn` 链接是此前记录的历史引用，保留不动。
>
> ✅ 2026-12-15 15:58 实测：镜像返回 HTTP 200，可用。
> 注意：镜像路径结构与原站不同，页面在 `网页/` 下（`网页/bpm.html`）；
> 详细路径对照见 `references\在线文档入口.md`。
> 12-15 上午试过的 `yudao-docs-1.zerodayai.dev` 返回 525，已废弃。

## PRD 内提取到的链接（原文为超链接，纯文本粘贴会丢失）

| 链接文字 | URL | 用途 |
|---|---|---|
| BPM 开启指南 | https://doc.iocoder.cn/bpm/ | **BPM SQL 的获取入口（已核实）** |
| 芋道 BPMN 设计器文档 | https://doc.iocoder.cn/bpm/model-designer-bpmn/ | 设计器能力边界 |
| 芋道依赖 POM | https://raw.githubusercontent.com/YunaiV/ruoyi-vue-pro/master-jdk25/yudao-dependencies/pom.xml | Flowable 版本声明 |
| 根 POM | https://raw.githubusercontent.com/YunaiV/ruoyi-vue-pro/master-jdk25/pom.xml | 模块与 JDK 版本 |

## 待入库（已知缺口）

| 文档 | 用途 | 获取途径 |
|---|---|---|
| **BPM 建表 SQL（`bpm-2025-10-04.sql.zip`）** | M0 阻塞项，缺 14 张 `bpm_` 表 DDL | 🔴 芋道星球附件 + 商用授权限制，须法务/师傅确认 |
| CBB 能力清单 / 手册 | 替代范围评估 | 当前不可访问，待师傅提供 |
| 投标授权字段与审批链定义 | 主线业务规则（现为模拟） | 业务负责人 |
| 芋道《审批接入（流程表单）》/（业务表单） | 节点字段权限、表单能力边界 | doc.iocoder.cn/bpm/use-bpm-form/ |

## 已确认结论

| 结论 | 来源 | 证据位置 |
|---|---|---|
| 根 POM 默认注释 bpm 模块 | 代码 | `D:\poc\yudao\pom.xml` |
| 官方 SQL 不含 bpm_/act_ 表（实测 59 表，bpm=0） | 实测 | `baseline.md` 第四章 |
| BPM SQL 需单独下载，且限星球成员商用 | 官方文档 | https://doc.iocoder.cn/bpm/ |
| ACT_/FLW_ 表由 Flowable 自动创建 | 官方文档 | 同上 |
| 上游前端用 @form-create/designer，非 @supermap-scp | 代码 | `yudao-ui-admin-vue3/package.json` |

## 参考资料（references\）

| 文档 | 用途 |
|---|---|
| `references\前期问题预留与排查手册.md` | 20 个已遇/预见问题的现象、原因、排查命令、结论与状态 |
| `references\AI使用方法及核对.md` | 每步登记：做了什么 / 怎么做 / 可检验点 / 我的核查结果 |
| `验证手册.md` | 8 类验证配方：命令 + 期望值 + 不一致说明 |
| `AI协作-提问模板.md` | 让 AI 产出可检查结果的六段式模板与反模式 |
| `references\在线文档入口.md` | 芋道在线文档镜像地址（2026-12-15 起优先使用）及可用性记录 |