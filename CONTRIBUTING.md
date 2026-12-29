# 元理战队协作与贡献指南

欢迎参与 **NUIST RoboMaster · 元理战队** 的工程开发与文档沉淀。本指南适用于组织下的所有代码、仿真与文档仓库。

## 开工前，先完成这四件事

1. **读懂规则**：把当年的比赛规则手册过一遍，清楚自己所负责兵种的红线与限制。
2. **熟悉规范**：把《机器人制作规范手册》对应章节读透，尺寸、功率、接口一律按手册执行。
3. **吃透开源**：找到并跑通本兵种/方向的参考开源，能讲清楚它为什么这么设计，而不仅仅存一个链接。
4. **列出材料**：统计完成任务所需的材料（型号、数量、供货周期），形成清单上报运维组进入采购表。

## Git 协作规范

### 分支管理
- `main`：稳定主分支，原则上只通过 Pull Request 合并，不直接 force push。
- 功能开发请从 `main` 拉取新分支，建议命名格式：
  - `feat/<模块>-<简述>`（例如：`feat/gimbal-yaw-pid`）
  - `fix/<模块>-<简述>`（例如：`fix/vision-camera-exposure`）
  - `docs/<主题>`（例如：`docs/supercap-notes`）

### Commit 信息
推荐使用简洁的 Conventional Commits 风格：
- `feat: 新增步兵底盘功率限制模块`
- `fix: 修复裁判系统串口粘包问题`
- `docs: 补充超电调试踩坑记录`
- `chore: 更新 .gitignore 与编译脚本`

### 大文件注意
- **请勿将大型 CAD 源文件、模型权重、数据集、编译产物直接提交到普通 Git 历史中。**
- 务必配置好 `.gitignore`；确需版本管理的二进制资产请使用 Git LFS 或存放在队内统一网盘/物料库中，并在文档里登记链接。

## Issue 与 Pull Request

- 发现代码或实车问题：使用 **Bug 反馈** 或 **硬件 / 结构 / 物料问题** 模板提交 Issue。
- 提出新功能或开源方案适配：使用 **功能与方案提案** 模板提交 Issue。
- 提交代码变更：发起 Pull Request 并按模板填写验证方式，邀请对应小组组长 Review 后合并。

## 相关规范与配置模板

- [安全与信息保密规范](https://github.com/NUIST-Robomaster/.github/blob/main/SECURITY.md)（严禁提交项与误提交处理）
- [团队协作与行为准则](https://github.com/NUIST-Robomaster/.github/blob/main/CODE_OF_CONDUCT.md)
- [可复用配置模板](https://github.com/NUIST-Robomaster/.github/tree/main/templates)（`.clang-format`、嵌入式与 ROS 2 `.gitignore`）
