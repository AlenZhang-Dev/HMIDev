# HMI 开发流程文档中心

本文档中心整合了 HMI 开发流程规范和标准模板套件，为开发团队提供完整的开发指南。

---

## 📚 文档概览

### 核心流程文档

**[HMI 开发流程](./HmiDevProces.md)**
- 完整的开发流程说明
- 6 个主要阶段：需求澄清、HMI Simulator 创建、HMI 开发、代码 Review、交付测试、HMI 交付
- 交付后 Bug 修复流程（持续）
- 每个阶段的参与者、工具、输入、输出、确认事项
- 完整流程图

**适用对象：** 所有参与 HMI 开发的人员

### 支持文档

**[角色职责矩阵](./docs/ROLES_responsibilities.md)**
- 定义各角色的职责和参与阶段
- Production Manager (PM)
- Application Engineer (AE)
- Software Engineer (SE)
- HMI Platform 团队
- 职责矩阵表格

**[工具使用指南](./docs/TOOLS_guide.md)**
- Jira：开发 Ticket 与 Bug 管理
- Teams：沟通与 Bug 汇报
- Git：代码管理
- HMI Simulator：开发与测试

---

## 👥 各阶段参与者速查

| 阶段 | Production Manager | Application Engineer | Software Engineer | HMI Platform |
|------|:---:|:---:|:---:|:---:|
| 1. 需求澄清 | **主导** | - | - | 协助 |
| 2. HMI Simulator 创建 & 开发 Ticket | 确认 | - | - | **主导** |
| 3. HMI 开发 | - | - | **主导** | 支持 |
| 4. 代码 Review | - | - | **主导** | - |
| 5. 交付测试 | - | **联合主导** | **联合主导** | - |
| 6. HMI 交付 | 通知 | 确认 | 确认 | - |
| 交付后 Bug 修复 | - | 汇报/验证 | 修复 | 支持 |

详细职责说明见 [角色职责矩阵](./docs/ROLES_responsibilities.md)

---

## 🚀 快速导航

### 按角色查找

**Production Manager (PM)**
- [HMI 开发流程 - 阶段 1：需求澄清](./HmiDevProces.md#阶段-1需求澄清)
- [HMI 开发流程 - 阶段 2：HMI Simulator 创建](./HmiDevProces.md#阶段-2hmi-simulator-创建--开发-ticket)
- [角色职责 - PM](./docs/ROLES_responsibilities.md#production-manager-pm---项目经理)

**Application Engineer (AE)**
- [HMI 开发流程 - 阶段 5：交付测试](./HmiDevProces.md#阶段-5交付测试)
- [HMI 开发流程 - 交付后 Bug 修复](./HmiDevProces.md#交付后-bug-修复)
- [角色职责 - AE](./docs/ROLES_responsibilities.md#application-engineer-ae---应用工程师)

**Software Engineer (SE)**
- [HMI 开发流程 - 阶段 3：HMI 开发](./HmiDevProces.md#阶段-3hmi-开发)
- [HMI 开发流程 - 阶段 4：代码 Review](./HmiDevProces.md#阶段-4代码-review)
- [角色职责 - SE](./docs/ROLES_responsibilities.md#software-engineer-se---软件工程师)

### 按任务查找

**Bug 汇报（交付后）**
- [Team Channel Bug 汇报格式](./templates/TEAM_CHANNEL_bug_report.md)
- [工具使用指南 - Teams](./docs/TOOLS_guide.md#teams---项目沟通与-bug-汇报)

**交付测试**
- [测试用例模板](./templates/TEST_template.md)
- [HMI 开发流程 - 阶段 5：交付测试](./HmiDevProces.md#阶段-5交付测试)

**代码 Review**
- [代码审查清单](./templates/CODE_REVIEW_checklist.md)
- [HMI 开发流程 - 阶段 4：代码 Review](./HmiDevProces.md#阶段-4代码-review)

**HMI 交付**
- [交付检查清单](./templates/RELEASE_checklist.md)
- [HMI 开发流程 - 阶段 6：HMI 交付](./HmiDevProces.md#阶段-6hmi-交付)

**快速查询**
- [快速参考卡片](./templates/QUICK_REFERENCE.md)

---

## 📋 模板套件 (templates/)

### 测试相关

#### [测试用例模板](./templates/TEST_template.md)
- **用途：** 标准化功能测试文档
- **命名规范：** `TEST_[项目代码]_[功能模块].md`
- **关键内容：**
  - 元数据记录
  - 测试范围定义
  - 详细测试用例
  - 缺陷清单
  - 测试总结与签字确认

### 质量保证

#### [代码审查清单](./templates/CODE_REVIEW_checklist.md)
- **用途：** 确保代码质量
- **关键检查项：**
  - 功能性
  - 代码质量
  - 性能
  - 安全性
  - 可维护性
  - 测试覆盖

#### [Team Channel Bug 汇报格式](./templates/TEAM_CHANNEL_bug_report.md)
- **用途：** Teams Channel 中的 Bug 汇报标准
- **关键内容：**
  - Bug 汇报模板
  - 严重程度判断指南
  - @ 提及规则
  - Bug 修复流程

### 交付相关

#### [交付检查清单](./templates/RELEASE_checklist.md)
- **用途：** 确保完整功能发布质量
- **检查项目：**
  - 文档检查
  - 代码质量检查
  - 功能测试检查
  - 硬件/固件依赖检查
  - 双方签字确认

#### [开发工作记录模板](./templates/CHANGELOG_template.md)
- **用途：** 项目开发过程追踪
- **记录内容：**
  - 按时间顺序的工作记录
  - 功能实现摘要
  - 问题修复记录
  - 工作量统计
  - 经验总结

### 快速参考

#### [快速参考卡片](./templates/QUICK_REFERENCE.md)
- **用途：** 常用信息速查
- **包含内容：**
  - 缺陷严重程度判断
  - Jira 快速参考
  - Teams Channel 快速参考
  - 工作阶段说明
  - 测试状态说明
  - 文件命名规范
  - 常用命令
  - 关键联系人

---

## 🚀 使用指南

### 日常开发工作

| 阶段 | 使用模板/工具 |
|------|--------------|
| 需求澄清 | GT HMI Platform 变体确认、GT-Master 需求确认 |
| HMI Simulator 创建 | HMI Simulator（HMI Platform 创建） |
| 开发完成 | 代码审查清单 |
| 交付测试 | 测试用例模板、Jira comment（未覆盖项） |
| 发现 Bug（交付后） | Team Channel Bug 汇报格式 |
| 准备交付 | 交付检查清单 |
| 项目进行中 | 开发工作记录模板 |

---

## 📊 完整流程图

```mermaid
graph TD
    A[项目启动] --> B[需求澄清\nProduction Manager]
    B --> B1[GT HMI Platform: 选择硬件变体]
    B1 --> B2[GT-Master: 确认需求]
    B2 --> C{两项确认完成?}
    C -->|否| B
    C -->|是| D[HMI Simulator创建\nHMI Platform]
    D --> D1{需求一致性确认?\nPM确认}
    D1 -->|否| D
    D1 -->|是| D2[Jira创建HMI开发Ticket]
    D2 --> E[HMI开发\nSE]
    E --> F[代码Review\nSE]
    F --> G{Review通过?}
    G -->|否| E
    G -->|是| H[交付测试\nSE + AE]
    H --> I{所有可测项通过?}
    I -->|否| H
    I -->|是| K[HMI交付\nSE + AE确认]
    K --> L[PR Release + HMI Release]
    L --> M{交付后发现Bug?}
    M -->|是| N[AE汇报Bug]
    N --> O[SE修复]
    O --> P[AE验证]
    P --> M

    style N fill:#ff9999
    style O fill:#ffcc99
    style P fill:#ccffcc
```

---

## 🔄 模板维护

### 模板版本
- **当前版本：** v3.0
- **最后更新：** 2026-03-29
- **维护者：** HMI Platform 团队
- **更新内容：** 流程重构：新增 HMI Simulator 独立阶段、PM 角色替换 PO、交付测试 SE+AE 联合主导、交付后 Bug 修复独立化

### 改进反馈
如发现模板问题或有改进建议，请联系 HMI 平台团队。

---

## 📞 支持联系

- **HMI Platform 团队**
- **Production Manager**
- **Application Engineer**

---

**文档版本：** v3.0
**最后更新：** 2026-03-29
