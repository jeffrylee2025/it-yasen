# Day1 核查结果（自动生成）

执行时间：2026-12-14 14:07:43

| 检查项 | 期望 | 实际 | 结果 |
|---|---|---|---|
| A1 后端 commit | 3b63a50e37dc0b4f400fe9e5f72e1e442f7615d8 | 3b63a50e37dc0b4f400fe9e5f72e1e442f7615d8 | 通过 |
| A2 后端分支 | poc-baseline | poc-baseline | 通过 |
| A3 仅两处改动(BPM启用) | 2 个文件: pom.xml + yudao-server/pom.xml | M pom.xml / M yudao-server/pom.xml | 通过 |
| A4 前端 commit | 09932226b1a2350dabbbad4b2e9ea52855a1d86d | 09932226b1a2350dabbbad4b2e9ea52855a1d86d | 通过 |
| A5 前端 tag | v2026.11 | v2026.11 | 通过 |
| A6 根 POM 已启用 bpm | <module>yudao-module-bpm</module> 且未注释 | module=True; commented=False | 通过 |
| A7 server POM 已启用 bpm | 该行不含 <!-- | <artifactId>yudao-module-bpm</artifactId> | 通过 |
| B1 where java | D:\tools\jdk-25\bin\java.exe | D:\tools\jdk-25\bin\java.exe | 通过 |
| B3 maven 版本 | Apache Maven 3.9.16 | Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5) | 通过 |
| B4 maven 使用的 JDK | Java version: 25 | Java version: 25.0.5.1, vendor: Eclipse Adoptium, runtime: D:\tools\jdk-25 | 通过 |
| B5 node 版本 | v24.21.0 | v24.21.0 | 通过 |
| B6 pnpm 版本 | 10.28.0 | 10.28.0 | 通过 |
| B7 redis 连通 | PONG | PONG | 通过 |
| B8 redis 服务 | Running | Running | 通过 |
| B9 mysql 服务 | Running | Running | 通过 |
| C1 表总数 | 67 | 67 | 通过 |
| C2 bpm 表数 | 8 | 8 | 通过 |
| C3 quartz 表数 | 11 | 11 | 通过 |
| C4 用户数 | 28 | 28 | 通过 |
| C5 菜单数 | 3507 | 3507 | 通过 |
| C6 bpm_form 列数 | 11 | 11 | 通过 |
| D 文件 baseline.md | 存在 | 存在 | 通过 |
| D 文件 第二周周一交付-2026-12-14.docx | 存在 | 存在 | 通过 |
| D 文件 BPM-SQL获取条件说明-2026-12-14.docx | 存在 | 存在 | 通过 |
| D 文件 给师傅-BPM-SQL请示-可复制.txt | 存在 | 存在 | 通过 |
| D 文件 2026-12-14-doc.iocoder.cn-bpm.html | 存在 | 存在 | 通过 |
| D 文件 AI使用方法及核对.md | 存在 | 存在 | 通过 |
| D 文件 前期问题预留与排查手册.md | 存在 | 存在 | 通过 |
| D 文件 验证手册.md | 存在 | 存在 | 通过 |
| D 文件 AI协作-提问模板.md | 存在 | 存在 | 通过 |
| D 文件 核查清单-Day1.md | 存在 | 存在 | 通过 |

**汇总：共 31 项，通过 31，不通过 0**
