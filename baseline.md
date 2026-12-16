# PoC 基线记录（Baseline）

> 用途：固定本次 PoC 的代码、环境与初始化资料，作为后续构建、测试与验收的唯一参照。
> 规则：基线一旦确立，任何改动必须记入「五、基线偏离清单」，不得静默修改。
> 维护人：＿＿＿＿　　最后更新：2026-12-14

---

## 一、后端基线（✅ 已确认并落地）

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/YunaiV/ruoyi-vue-pro |
| 分支 | `master-jdk25` |
| 锚点 | tag `v2026.11(jdk25)` |
| commit | `3b63a50e37dc0b4f400fe9e5f72e1e442f7615d8` |
| commit 短号 | `3b63a50` |
| 本地分支 | `poc-baseline`（从上述 tag 切出） |
| 本地路径 | `D:\poc\yudao` |
| 获取方式 | 浅克隆 `--depth 1 --single-branch --branch master-jdk25`，再单独 fetch tag |
| 确认人 | （师傅姓名） |
| 确认时间 | 2026-12-14 |
| 确认凭据 | `docs/evidence/2026-12-14-导师确认后端基线.png` |

**依据说明**：PRD 仅指定分支 `master-jdk25`，未固定 commit；该分支持续变动。故选用该分支下正式发布
tag，以保证可复现。已与导师确认使用该 tag。

**实测输出（2026-12-14）**

```text
D:\poc\yudao> git rev-parse HEAD
3b63a50e37dc0b4f400fe9e5f72e1e442f7615d8

D:\poc\yudao> git branch --show-current
poc-baseline
```

**一致性旁证**：clone 完成后、切 tag 前，本地 `master-jdk25` HEAD 为
`2853ce8c5ee18237a565d9be093bc7cbabdff057`，与 GitHub 公开仓库该分支当时的最新提交一致，
说明代码来源未经篡改。

---

## 二、前端基线（🟡 仓库已定位，待确认是否内部改造版）

**核查过程**：后端仓库 `yudao-ui/` 目录只是**占位**——`yudao-ui/yudao-ui-admin-vue3/` 下仅含
`README.md`（190 B）与 `src/`，**无 `package.json`**。README 指向独立前端仓库：

> 基于 Vue3 + element-plus 实现的管理后台。
> Gitee：https://gitee.com/yudaocode/yudao-ui-admin-vue3
> GitHub：https://github.com/yudaocode/yudao-ui-admin-vue3

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/yudaocode/yudao-ui-admin-vue3 |
| 镜像 | https://gitee.com/yudaocode/yudao-ui-admin-vue3 |
| 默认分支 | `master` |
| **锚点 tag** | **`v2026.11`** |
| commit | `09932226b1a2350dabbbad4b2e9ea52855a1d86d` |
| 本地路径 | `D:\poc\yudao-ui-admin-vue3`（待 clone） |
| 许可证 | MIT |
| 私有 npm 源 | ⬜ 待确认 |

**版本配对关系**：后端 `v2026.11(jdk25)` ↔ 前端 `v2026.11`，属同一发行版本。

> 🟡 **关键待确认**：PRD 提到前端声明 `@supermap-scp/form-designer: ^1.2.201`，该包为私有包，
> 上游公开仓库通常不含。需核实：
> 1. 上游 `yudao-ui-admin-vue3@v2026.11` 的 `package.json` 使用的是哪个表单设计器包
>    （验证：`findstr /i "designer form-create" package.json`）；
> 2. 公司是否另有内部改造版前端仓库（若有，以上游版为基线将偏离内部实现）；
> 3. 若需私有 npm 源，源地址与账号从何处申请。

**核对结果（2026-12-14，`v2026.11` 实测）**

| 项 | 实测值 |
|---|---|
| `git rev-parse HEAD` | `09932226b1a2350dabbbad4b2e9ea52855a1d86d` ✅ 与 tag 一致 |
| `package.json` version | `2026.11-snapshot` ✅ 与 tag 版本号一致 |
| 表单设计器 | **`@form-create/designer ^3.4.0`** + `@form-create/element-ui ^3.2.38` |
| `@supermap-scp/form-designer` | ❌ **不存在** |

> 🔴 **R-001（重要差异，需决策）**：PRD 依据的前端是公司内部改造版（`@supermap-scp/form-designer`），
> 而公开上游 `v2026.11` 使用 `@form-create/designer`。两者**不是同一个组件**，表单设计器的
> 字段模型、公式能力、节点字段权限的 UI 表现可能不同。
> **影响**：若 PoC 用上游前端验证通过，结论不能直接套用到内部版；反之亦然。
> **决策点**：PoC 用上游前端还是内部前端？须由师傅/需求方明确，并写入基线。
> 若必须验证内部版，需取得内部仓库地址与私有 npm 源。
>
> **实测更新（2026-12-14）**：上游 @form-create/designer 在 v2026.11 下**可正常加载**——
> 流程表单 → 新增 → 设计器打开，左侧组件面板（输入框/多选框/日期/级联/富文本等）、
> 中间画布、右侧表单配置均正常，页面底部标注 "Powered by FormCreate"。
> 结论：上游版**具备表单设计能力**，可支撑本次 PoC 的表单设计验证；
> 但与内部 @supermap-scp 版的能力差异（尤其节点字段权限的界面表现）仍需需求方确认。

---

## 三、运行环境基线（⬜ 待填）

| 项 | 要求（来源） | 实际 | 缺口 |
|---|---|---|---|
| JDK | 25（根 pom `java.version`） | **Temurin 25.0.5.1**（`D:\tools\jdk-25`） | ✅ 已安装并验证 |
| Maven | 3.9+ | **3.9.16**（`D:\tools\apache-maven-3.9.16`），runtime 指向 JDK 25 | ✅ 已安装并验证 |
| Node | `^22.22.1 \|\| >=24.11.0`（前端 `engines`） | **v24.21.0**（`D:\tools\node`） | ✅ 已安装并验证 |
| pnpm | `>=10.28.0`（`packageManager: pnpm@10.28.0`） | **10.28.0**（`D:\tools\npm-global`） | ✅ 已安装并验证 |
| MySQL | 8.x（BPM 指南） | **MySQL 8.4.9**（`D:\MySQL`，服务 `MySQL84` 运行中，3306） | 🟡 已有实例；root 密码待确认；须新建独立 schema |
| Redis | 6/7 推荐 | **Redis 5.0.14.1**（`D:\tools\redis`，服务 `Redis` 运行中，6379，`PING`→`PONG`） | 🟡 低于 6，见 D-004 |
| Maven 依赖源 | 可访问 / 内网私服 | 已配阿里云镜像（`~/.m2/settings.xml`） | 🟡 依赖下载仍待实测 |
| npm 源 | 公共 / 内网私服 | 已配 `registry.npmmirror.com` | 🟡 若用内部表单设计器则需私有源 |

**PRD 声明 vs 实测（待验证项）**

| PRD 声明 | 验证方式 | 实测结果 |
|---|---|---|
| Java 25 | `mvn -v` | ⬜ |
| Spring Boot 4.1.2 | `mvn help:evaluate -Dexpression=spring.boot.version` | ⬜ |
| Flowable 8.0.0 | `mvn dependency:tree -Dincludes=org.flowable:*` | ⬜ |
| 根 POM 中 BPM 默认注释 | 查看 `pom.xml` | ✅ 已由公开 POM 核对确认 |
| `pnpm-lock.yaml` 校验和 | `Get-FileHash pnpm-lock.yaml -Algorithm SHA256` | ⬜ |

---

## 四、初始化资料清单（🟡 部分已定位）

**`sql/` 目录结构（tag `v2026.11(jdk25)` 实测）**

```
sql/
├── db2/
├── dm/
├── highgo/
├── kingbase/
├── mysql/          ← 本项目使用
│   ├── ruoyi-vue-pro.sql   （3,212,061 B ≈ 3.2 MB，全量建表 + 初始化数据）
│   └── quartz.sql          （41,718 B ≈ 41 KB，定时任务表）
├── oceanbase/
├── opengauss/
├── oracle/
├── postgresql/
├── sqlserver/
└── tools/
```

| 资料 | 位置 / 来源 | 状态 | 备注 |
|---|---|---|---|
| MySQL 初始化 SQL | `sql/mysql/ruoyi-vue-pro.sql` | ✅ 已导入 | 3.2 MB；导入后 `poc_yudao` 共 48 张表 |
| 定时任务表 | `sql/mysql/quartz.sql` | ✅ 已导入 | 11 张 `QRTZ_*` 表；导入后合计 **59 张** |
| **BPM 业务 SQL** | ❌ **仓库内无 MySQL 版可用 DDL** | 🔴 **阻塞** | 详见下方核查结论 |
| Flowable 引擎表 | 由引擎按配置自建 | ⬜ 待验证 | 需确认 `database-schema-update` 配置 |
| 部署/构建脚本 | `script/` 目录 | ⬜ 待核对 | |
| CBB 手册 | — | ❌ 当前不可访问 | 影响替代范围结论 |

> 🔴 **BPM DDL 核查结论（2026-12-14，已实测）**
>
> 1. 导入 `ruoyi-vue-pro.sql` + `quartz.sql` 后，`poc_yudao` 共 59 张表，
>    **`bpm%` = 0，`act%` = 0**——BPM 与 Flowable 表**完全不存在**。
>    原因：根 POM 默认注释了 `yudao-module-bpm`，官方 SQL 导出时该模块未参与。
> 2. 仓库内唯一的 BPM 建表脚本是
>    `yudao-module-bpm/src/test/resources/sql/create_tables.sql`（3.5 KB，**6 张表**）：
>    `bpm_user_group`、`bpm_category`、`bpm_form`、`bpm_process_expression`、
>    `bpm_process_listener`、`bpm_oa_leave`。
>    **该脚本为 H2 语法**（`"id" bigint GENERATED BY DEFAULT AS IDENTITY`、`bit`），
>    **不能直接用于 MySQL**，且只覆盖单元测试用到的子集。
> 3. 代码中实际引用的 `bpm_*` 表约 **14 张**（另有 Oracle 序列 `*_seq` 与常量 `BPM_PROCESS_ID` 需排除）：
>    `bpm_category`、`bpm_form`、`bpm_oa_leave`、`bpm_oa_type`、`bpm_process_definition_info`、
>    `bpm_process_expression`、`bpm_process_instance_approve`、`bpm_process_instance_copy`、
>    `bpm_process_instance_reject`、`bpm_process_listener`、`bpm_task_assigned`、
>    `bpm_task_timeout`、`bpm_user_group`、`bpm_comment_type`。
>    **其中 8 张在仓库内没有任何 DDL**（`bpm_process_definition_info`、`bpm_process_instance_approve`、
>    `bpm_process_instance_copy`、`bpm_process_instance_reject`、`bpm_task_assigned`、
>    `bpm_task_timeout`、`bpm_oa_type`、`bpm_comment_type`）。
> 4. **结论：PRD 的判断成立**——BPM 业务 SQL 需另行获取（官方文档/演示库导出/内部仓库），
>    这是 M0 的**硬阻塞**，不解决则 M1 无法开始。
>    `act_*`（Flowable 引擎表）通常由 Flowable 在启动时按 `database-schema-update` 自动创建，待验证。
>
> 5. **已定位来源（2026-12-14，依据官方《功能开启》文档）**
>    - 官方指南：https://doc.iocoder.cn/bpm/
>      （2026-12-15 起在线文档改用镜像：https://yudao-docs.zerodayai.dev/yudao-docs/）
>    - SQL 附件：`bpm-2025-10-04.sql.zip`，下载入口 https://t.zsxq.com/150EPtWgV
>    - 原文限制：「**该 SQL 仅芋道星球成员可使用和商用，否则视为侵权（索赔 100 万，永久追溯）【下载即视为同意】**」
>    - 官方同时说明：`ACT_` 与 `FLW_` 开头的表由 **Flowable 启动时自动创建**，无需导入
>    - 开启三步：①根 `pom.xml` 取消 bpm 模块注释 → ②`yudao-server/pom.xml` 取消 bpm 依赖注释
>      → ③导入 bpm SQL → 重启；成功标志为日志出现
>      `Property Source flowable-liquibase-override refreshed`
>    - 已知坑：MySQL `Specified key was too long`（需 `default-storage-engine=innodb`）；
>      Flowable `problem during schema upgrade`（MySQL 大小写敏感设置导致）
>
> 🔴 **R-002（合规风险，需上报）**：BPM SQL 为付费社群附件，附商用授权限制与侵权索赔条款。
> **不得**由个人自行下载用于公司项目。须由师傅/公司法务确认公司是否已获授权，或采用替代方案
> （如自研 DDL、向官方购买授权、使用其他工作流引擎）。
>
> 🟠 **R-003（版本错配风险）**：官方附件为 `bpm-2025-10-04`（2025-10-04），而代码基线为
> `v2026.11(jdk25)`（2026-11），相差约 13 个月。表结构可能缺少新版本所需字段/索引，
> 导入后需实测启动是否通过，不能假定兼容。

---

## 五、基线偏离清单（Deviations）

> 任何对上述基线的改动（含配置、依赖、SQL、代码）都必须登记。

| 编号 | 日期 | 改动内容 | 文件 / 位置 | 原因 | 影响 | 批准人 |
|---|---|---|---|---|---|---|
| D-001 | 2026-12-14 | 采用浅克隆获取代码 | 本地仓库 | GitHub 直连限速约 50–60 KB/s，全量 clone 失败（39 万对象） | 本地历史不完整；代码内容以 tag/commit 为准；AC-11 重建时需在可访问外网环境重做全量 clone 验证 | 待师傅确认 |
| D-002 | 2026-12-14 | 修改**系统** PATH：JDK 21 条目替换为 `D:\tools\jdk-25\bin` | 系统环境变量 `Path` | 用户 PATH 排在系统 PATH 之后，`java` 仍解析到 JDK 21；Maven 虽用 `JAVA_HOME` 但命令行 `java` 行为不一致 | JDK 21 仍保留在 `C:\Program Files\Eclipse Adoptium\`；备份见 `D:\tools\machine-path-backup-*.txt` | 本地开发环境（非项目代码） |
| D-003 | | 启用 BPM 模块（取消根 pom 注释） | `pom.xml` | PRD 要求启用 BPM | 构建产物增加 bpm 相关 jar | |
| D-004 | 2026-12-14 | Redis 使用 Windows 移植版 **5.0.14.1**（非 6/7） | `D:\tools\redis` | 本机虚拟化未开启（`HypervisorPresent=False`），Docker / WSL2 不可用；Redis 官方无 Windows 版本 | 版本低于常规推荐；基础命令（cache/session/lock）可用，需在 AC 用例中实测；正式环境应换 Linux 或容器版 Redis 6+ | 本地开发环境（非项目代码） |
| D-005 | 2026-12-14 | 复用本机已有 MySQL 8.4.9 实例（新建独立 schema） | 服务 `MySQL84`，3306 | 本机已装 MySQL，避免重复安装 | 与 NFR-01「独立环境」存在轻微偏离：实例共享、schema 隔离；须确保不写入任何非模拟数据 | 待确认 |

---

## 六、变更记录（Change Log）

| 日期 | 版本 | 变更内容 | 变更人 |
|---|---|---|---|
| 2026-12-14 | V1.0 | 建立后端基线；前端与环境项待补 | |
| 2026-12-14 | V1.1 | 后端基线落地（commit 核对通过）；定位前端在 `yudao-ui/`；定位 SQL 文件；登记 D-001 浅克隆偏差 | |
| 2026-12-14 | V1.2 | 纠正前端来源：`yudao-ui/` 仅为占位，真实前端为 `yudaocode/yudao-ui-admin-vue3@v2026.11`（commit `0993222`）已 clone 核对；发现表单设计器差异（R-001）；补 Node/pnpm 版本要求 | |
| 2026-12-14 | V1.3 | 安装并验证 JDK 25.0.5.1 / Maven 3.9.16 / Node 24.21.0 / pnpm 10.28.0（`D:\tools`）；配置 Maven 阿里云镜像与 npm npmmirror；登记 D-002（系统 PATH 切换 JDK 25） | |
| 2026-12-14 | V1.4 | 安装 Redis 5.0.14.1 并注册为 Windows 服务（`PING`→`PONG`）；确认本机已有 MySQL 8.4.9（服务 `MySQL84`）；登记 D-004（Redis 版本）、D-005（复用本机 MySQL） | |
| 2026-12-14 | V1.5 | 建库 `poc_yudao` 并建专用账号 `poc`；导入 `ruoyi-vue-pro.sql`（48 表）+ `quartz.sql`（11 表）共 59 表；**实测确认 BPM/Flowable 表为 0**，定位仓库内仅有 H2 版 6 表测试 DDL，缺 8 张核心表 DDL → 登记为 M0 阻塞项 | |

---

## 七、复现步骤（供他人/未来复现）

```powershell
# 1. 克隆（慢网可用浅克隆，需登记为偏离）
cd D:\poc
git clone --depth 1 --single-branch --branch master-jdk25 https://github.com/YunaiV/ruoyi-vue-pro.git yudao
cd yudao

# 2. 单独拉取目标 tag
git fetch --depth 1 origin refs/tags/v2026.11(jdk25):refs/tags/v2026.11(jdk25)

# 3. 切出基线分支
git checkout -b poc-baseline "v2026.11(jdk25)"

# 4. 校验
git rev-parse HEAD
# 期望：3b63a50e37dc0b4f400fe9e5f72e1e442f7615d8

# 5. 校验与上游一致（可选）
git ls-remote --tags https://github.com/YunaiV/ruoyi-vue-pro.git "v2026.11*"
```

**正常网络下的推荐做法**：去掉 `--depth 1 --single-branch`，做全量 clone，以便完整保留历史。
