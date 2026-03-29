# HMI 开发流程

本文档描述 HMI（人机界面）开发的完整流程，包括需求澄清、HMI Simulator 创建、开发、代码 Review、交付测试、HMI 交付及交付后 Bug 修复的所有阶段。

---

## 📋 目录

1. [流程概览](#流程概览)
2. [开发流程阶段](#开发流程阶段)
3. [交付后-bug-修复](#交付后-bug-修复)
4. [附录](#附录)

---

## 流程概览

### 完整流程图

```mermaid
graph TD
    A[项目启动] --> B[阶段1: 需求澄清]
    B --> B1[GT HMI Platform: 选择硬件变体]
    B1 --> B2[GT-Master: 确认需求]
    B2 --> C{两项确认完成?}
    C -->|否| B
    C -->|是| D[阶段2: HMI Simulator创建]
    D --> D1{需求一致性确认?}
    D1 -->|否| D
    D1 -->|是| D2[Jira创建HMI开发Ticket]
    D2 --> E[阶段3: HMI开发]
    E --> F[阶段4: 代码Review]
    F --> G{Review通过?}
    G -->|否| E
    G -->|是| H[阶段5: 交付测试 SE+AE]
    H --> I{所有可测项通过?}
    I -->|否| H
    I -->|是| K[阶段6: HMI交付]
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

### 工具与人员概览

| 阶段 | 主导 | 参与 | 主要工具 | 关键产出 |
|------|------|------|---------|----------|
| 1. 需求澄清 | Production Manager | HMI Platform | GT HMI Platform, GT-Master | 确认变体, 确认需求 |
| 2. HMI Simulator 创建 & 开发 Ticket | HMI Platform | PM | HMI Simulator, Jira | HMI Simulator, 开发 Ticket |
| 3. HMI 开发 | SE | HMI Platform | Jira, Git, HMI Simulator | 功能代码 |
| 4. 代码 Review | SE | Reviewer | Git PR, Teams | 审查通过代码 |
| 5. 交付测试 | SE + AE 联合 | - | HMI Simulator, 实际硬件, Jira | 测试报告, Jira comment |
| 6. HMI 交付 | SE + AE | PM（通知） | 交付检查清单, Teams | PR Release, HMI Release |
| 交付后 Bug 修复 | SE（修复）| AE（汇报/验证） | Teams Channel, Jira, Git | 修复验证 |

---

## 开发流程阶段

### 阶段 1：需求澄清

**参与者：**
- **主导：** Production Manager (PM)
- **协助：** HMI Platform 团队

**工具：**
- Teams：需求讨论和沟通
- GT HMI Platform：硬件变体选择
- GT-Master：需求确认

**主要工作：**

1. **联系 HMI Platform**
   - PM 联系 HMI Platform 启动需求澄清流程

2. **硬件变体选择（GT HMI Platform）**
   - 从 GT HMI Platform 中选择合适的硬件变体
   - 确认 MCU 接口能力

3. **需求确认（GT-Master）**
   - 从 GT-Master 中确定项目对应的需求
   - 确定 HMI 行为规范
   - 定义功能范围

4. **两项确认完成**
   - 硬件变体与需求列表均确认后，输出给 HMI Platform

**确认事项：**
- [ ] GT HMI Platform 硬件变体选择完成
- [ ] GT-Master 需求确认完成

**输入：** 项目需求
**输出：** 确认的硬件变体， 确认的需求列表

---

### 阶段 2：HMI Simulator 创建 & 开发 Ticket

**参与者：**
- **主导：** HMI Platform 团队
- **确认：** Production Manager (PM)

**工具：**
- HMI Simulator：需求模拟
- Jira：开发 Ticket 创建

**主要工作：**

1. **创建 HMI Simulator**
   - HMI Platform 基于确认的需求和硬件变体创建 HMI Simulator
   - Simulator 需覆盖项目当前所有已确认需求

2. **需求一致性确认**
   - PM 与 HMI Platform 共同确认 Simulator 与需求保持一致
   - 如有出入，调整 Simulator 直至对齐

3. **创建 Jira 开发 Ticket**
   - 需求一致性确认后，在 Jira 中创建 HMI 开发 Ticket
   - Ticket 需关联对应需求和 Simulator 版本信息

**确认事项：**
- [ ] HMI Simulator 创建完成并覆盖所有确认需求
- [ ] PM 确认 Simulator 与需求一致
- [ ] Jira 开发 Ticket 创建完成

**输入：** 确认的硬件变体, 确认的需求列表
**输出：** HMI Simulator, Jira 开发 Ticket

---

### 阶段 3：HMI 开发

**参与者：**
- **主导：** Software Engineer (SE)
- **支持：** HMI Platform 团队

**工具：**
- Jira：任务跟踪
- Git：代码管理
- HMI Simulator：开发与自测

**主要工作：**

1. **领取任务**
   - SE 在 Jira 中查看开发 Ticket
   - 将任务状态改为 "In Progress"

2. **创建功能分支**
   ```bash
   git checkout -b feature/功能名 develop
   ```

3. **功能开发**
   - 基于 HMI Simulator 开发功能
   - 遵循代码规范
   - 定期提交代码

4. **自测**
   - 在 HMI Simulator 上自测
   - 确保基本功能正常

**确认事项：**
- [ ] 功能实现完成
- [ ] 自测通过
- [ ] 代码已提交

**输入：** Jira 开发 Ticket, HMI Simulator
**输出：** 功能代码

---

### 阶段 4：代码 Review

**参与者：**
- **主导：** Software Engineer (SE)
- **参与：** Reviewer

**工具：**
- Git PR：代码审查
- Teams：审查讨论

**主要工作：**

1. **创建 Pull Request**
   - SE 在 Git 平台创建 PR
   - 使用清晰的标题和描述
   - 关联相关 Jira Ticket

2. **代码审查**
   - Reviewer 在 PR 中留下审查意见
   - SE 修改代码或回应评论
   - 必要时进行多轮审查

3. **合并代码**
   - 审查通过后合并到 develop 分支
   - 删除功能分支

**确认事项：**
- [ ] 代码审查通过
- [ ] 审查意见已处理
- [ ] 代码已合并

**代码审查清单：** 见 [代码审查清单](templates/CODE_REVIEW_checklist.md)

**输入：** 功能代码
**输出：** 审查通过的代码

---

### 阶段 5：交付测试

**参与者：**
- **联合主导：** Software Engineer (SE) + Application Engineer (AE)

**工具：**
- HMI Simulator + 实际硬件：测试环境
- 测试用例模板：测试记录
- Jira：记录未覆盖项的 comment

**主要工作：**

1. **联合测试**
   - SE + AE 共同执行完整交付测试
   - 在 HMI Simulator 和实际硬件上测试
   - 两者均需对测试结果达成共识

2. **记录测试用例**
   - 使用测试用例模板记录所有测试项及结果
   - 明确列出所有具体的测试用例

3. **记录未覆盖功能（Jira comment）**
   - 受限于当时测试条件而未能覆盖的功能，**必须记录至对应 Jira Ticket 的 comment**
   - 说明未覆盖原因及后续验证计划，确保后续跟进

4. **完成测试报告**
   - 记录测试通过率
   - SE 和 AE 双方确认对测试结论达成一致

**确认事项：**
- [ ] 所有 P0 测试用例通过
- [ ] P1 测试用例通过率 ≥ 95%
- [ ] 受限未覆盖功能已记录至 Jira Ticket comment
- [ ] SE 和 AE 双方确认测试结果一致
- [ ] 测试报告已完成

**输入：** 审查通过的代码
**输出：** 测试报告, Jira comment（未覆盖项）

**测试文档：** 见 [测试用例模板](templates/TEST_template.md)

---

### 阶段 6：HMI 交付

**参与者：**
- **确认：** Software Engineer (SE), Application Engineer (AE)
- **通知：** Production Manager (PM)

**工具：**
- 交付检查清单：发布前检查
- Teams：发布确认和通知

**主要工作：**

1. **交付前检查**
   - 使用交付检查清单确认所有项目
   - 确认所有 P0 测试用例通过
   - 确认测试文档完整

2. **双方确认**
   - SE 确认所有功能已完成
   - AE 确认所有测试通过
   - 双方在交付检查清单上签字

3. **执行交付**
   - 执行 PR Release
   - 执行 HMI Release
   - 通知 PM 及相关方

**确认事项：**
- [ ] SE + AE 双方签字确认完成
- [ ] PR Release 已执行
- [ ] HMI Release 已执行
- [ ] PM 及相关方已通知

**输入：** 测试通过的代码
**输出：** PR Release, HMI Release

**交付检查清单：** 见 [交付检查清单](templates/RELEASE_checklist.md)

---

## 交付后 Bug 修复

交付完成后，如发现 Bug，按以下流程处理：

**参与者：**
- **汇报：** Application Engineer (AE)
- **修复：** Software Engineer (SE)
- **验证：** Application Engineer (AE)

**工具：**
- Teams Bug Channel：Bug 汇报和跟踪
- Jira：Critical/High 级别 Bug 创建 Ticket
- Git：代码修复

**流程：**

1. **AE 汇报 Bug**
   - 在 Teams Bug Channel 按标准格式汇报
   - @ 相关 SE
   - 附带截图/录屏/日志

2. **SE 修复**
   - SE 确认问题并安排修复
   - 创建 bugfix 分支并修复
   - 自测通过后通知 AE

3. **AE 验证**
   - AE 在 Simulator/硬件上验证修复
   - 验证通过后在 Teams Channel 中确认关闭

**Bug 严重程度：**

| 级别 | 定义 | 处理方式 |
|------|------|---------|
| 🔴 Critical | 系统崩溃、核心功能完全不可用 | 立即修复 |
| 🟠 High | 主要功能受影响、无变通方案 | 尽快修复 |
| 🟡 Medium | 次要功能受影响、有变通方案 | 有空时修复 |
| 🟢 Low | 界面美观问题、非功能性瑕疵 | 有时间时修复 |

**Bug 汇报格式：** 见 [Team Channel Bug 汇报格式](templates/TEAM_CHANNEL_bug_report.md)

---

## 附录

### 角色职责矩阵

详见 [角色职责矩阵](docs/ROLES_responsibilities.md)

| 阶段 | PM | AE | SE | HMI Platform |
|------|:---:|:---:|:---:|:---:|
| 需求澄清 | 主导 | - | - | 协助 |
| HMI Simulator 创建 & 开发 Ticket | 确认 | - | - | 主导 |
| HMI 开发 | - | - | 主导 | 支持 |
| 代码 Review | - | - | 主导 | - |
| 交付测试 | - | 联合主导 | 联合主导 | - |
| HMI 交付 | 通知 | 确认 | 确认 | - |
| 交付后 Bug 修复 | - | 汇报/验证 | 修复 | 支持 |

### 工具使用指南

详见 [工具使用指南](docs/TOOLS_guide.md)

**主要工具：**
- **GT HMI Platform**：硬件变体选择
- **GT-Master**：需求确认
- **Jira**：开发 Ticket 与 Bug 管理
- **Teams**：沟通与 Bug 汇报
- **Git**：代码管理
- **HMI Simulator**：开发与测试

### 模板文档

**测试相关：**
- [测试用例模板](templates/TEST_template.md)

**质量保证：**
- [代码审查清单](templates/CODE_REVIEW_checklist.md)
- [Team Channel Bug 汇报格式](templates/TEAM_CHANNEL_bug_report.md)

**交付相关：**
- [交付检查清单](templates/RELEASE_checklist.md)
- [开发工作记录模板](templates/CHANGELOG_template.md)

**快速参考：**
- [快速参考卡片](templates/QUICK_REFERENCE.md)

### 重要提醒

⚠️ **每个项目仅有一次完整交付**
- 交付前需完成所有 P0 测试用例
- 受限条件下未覆盖的功能必须记录至 Jira Ticket comment
- SE 和 AE 双方必须对测试结果达成一致
- PR Release 和 HMI Release 均须执行

### 相关链接

- [文档索引](INDEX.md)
- [角色职责矩阵](docs/ROLES_responsibilities.md)
- [工具使用指南](docs/TOOLS_guide.md)
