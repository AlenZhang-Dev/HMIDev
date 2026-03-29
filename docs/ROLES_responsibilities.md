# HMI 开发角色职责矩阵

本文档定义 HMI 开发过程中各角色的职责和参与阶段。

---

## 目录

1. [角色定义](#角色定义)
2. [职责矩阵表格](#职责矩阵表格)
3. [各阶段详细说明](#各阶段详细说明)

---

## 角色定义

### Production Manager (PM) - 项目经理

**主要职责：**
- 需求澄清和确认
- 联系 HMI Platform 进行项目硬件变体选择
- 在 GT-Master 中确认项目对应需求
- 确认 HMI Simulator 与需求保持一致

**参与阶段：**
- 需求澄清阶段 [主导]
- HMI Simulator 创建阶段 [确认]
- HMI 交付阶段 [通知]

**关键产出：**
- 确认的硬件变体选择
- 确认的需求列表

---

### Application Engineer (AE) - 应用工程师

**主要职责：**
- 交付测试执行与确认
- 交付后 Bug 汇报
- Bug 修复验证

**参与阶段：**
- 交付测试阶段 [联合主导]
- HMI 交付阶段 [确认]
- 交付后 Bug 修复 [汇报/验证]

**关键产出：**
- 测试报告（联合出具）
- Bug 验证结果

---

### Software Engineer (SE) - 软件工程师

**主要职责：**
- HMI 功能开发
- 代码 Review
- 交付测试执行与确认
- 交付后 Bug 修复

**参与阶段：**
- HMI 开发阶段 [主导]
- 代码 Review 阶段 [主导]
- 交付测试阶段 [联合主导]
- HMI 交付阶段 [确认]
- 交付后 Bug 修复 [修复]

**关键产出：**
- 功能代码
- 审查通过的代码
- Bug 修复

---

### HMI Platform 团队

**主要职责：**
- 根据 PM 确认的需求和变体创建 HMI Simulator
- HMI 框架维护与技术支持
- 开发阶段技术咨询

**参与阶段：**
- 需求澄清阶段 [协助]
- HMI Simulator 创建阶段 [主导]
- HMI 开发阶段 [支持]
- 交付后 Bug 修复 [支持]

**关键产出：**
- HMI Simulator
- 开发 Ticket（协助创建）
- 技术文档

---

## 职责矩阵表格

| 阶段 | PM | AE | SE | HMI Platform |
|:-----|:---:|:---:|:---:|:------------:|
| **需求澄清** | 主导 | - | - | 协助 |
| **HMI Simulator 创建 & 开发 Ticket** | 确认 | - | - | 主导 |
| **HMI 开发** | - | - | 主导 | 支持 |
| **代码 Review** | - | - | 主导 | - |
| **交付测试** | - | 联合主导 | 联合主导 | - |
| **HMI 交付** | 通知 | 确认 | 确认 | - |
| **交付后 Bug 修复** | - | 汇报/验证 | 修复 | 支持 |

**图例：**
- **主导**：主要负责人，推动该阶段工作
- **联合主导**：共同推动，双方均需确认结果
- **确认**：最终决策和签字确认
- **通知**：接收结果通知
- **协助**：提供输入和支持
- **支持**：提供技术支持和咨询
- **汇报/验证**：负责发现并上报问题，以及验证修复结果
- **-**：不参与该阶段

---

## 各阶段详细说明

### 阶段 1：需求澄清

**参与者：**
- PM（主导）
- HMI Platform（协助）

**主要工作：**
1. **PM**：联系 HMI Platform 启动流程
2. **PM + HMI Platform**：从 GT HMI Platform 选择合适的硬件变体
3. **PM + HMI Platform**：从 GT-Master 确认项目对应的需求
4. **PM**：确认两项均完成，输出给 HMI Platform

**确认事项：**
- [ ] GT HMI Platform 硬件变体选择完成
- [ ] GT-Master 需求确认完成

**使用工具：**
- Teams：沟通
- GT HMI Platform：变体选择
- GT-Master：需求确认

---

### 阶段 2：HMI Simulator 创建 & 开发 Ticket

**参与者：**
- HMI Platform（主导）
- PM（确认）

**主要工作：**
1. **HMI Platform**：基于确认的需求和变体创建 HMI Simulator
2. **PM + HMI Platform**：确认 Simulator 与需求一致
3. **HMI Platform**：创建 Jira 开发 Ticket

**确认事项：**
- [ ] HMI Simulator 创建完成并覆盖所有确认需求
- [ ] PM 确认 Simulator 与需求一致
- [ ] Jira 开发 Ticket 创建完成

**使用工具：**
- HMI Simulator：需求模拟
- Jira：开发 Ticket 创建

---

### 阶段 3：HMI 开发

**参与者：**
- SE（主导）
- HMI Platform（支持）

**主要工作：**
1. **SE**：领取 Jira 开发 Ticket
2. **SE**：创建功能分支
3. **SE**：基于 HMI Simulator 开发功能
4. **SE**：在 Simulator 上自测
5. **HMI Platform**：提供技术咨询

**确认事项：**
- [ ] 功能实现完成
- [ ] 自测通过
- [ ] 代码已提交

**使用工具：**
- Jira：任务跟踪
- Git：代码管理
- HMI Simulator：开发和测试

---

### 阶段 4：代码 Review

**参与者：**
- SE（主导）
- Reviewer（参与）

**主要工作：**
1. **SE**：创建 Pull Request
2. **Reviewer**：在 PR 中留下审查意见
3. **SE**：修改代码或回应评论
4. **Reviewer**：审查通过后批准合并

**确认事项：**
- [ ] 代码审查通过
- [ ] 审查意见已处理
- [ ] 代码已合并

**使用工具：**
- Git PR：代码审查
- Teams：审查讨论

---

### 阶段 5：交付测试

**参与者：**
- SE（联合主导）
- AE（联合主导）

**主要工作：**
1. **SE + AE**：联合执行完整交付测试
2. **SE + AE**：记录测试用例和结果
3. **SE + AE**：将受限未覆盖功能记录至 Jira Ticket comment
4. **SE + AE**：对测试结论达成共识，完成测试报告

**确认事项：**
- [ ] 所有 P0 测试用例通过
- [ ] 受限未覆盖功能已记录至 Jira Ticket comment
- [ ] SE 和 AE 双方确认测试结果一致
- [ ] 测试报告已完成

**使用工具：**
- HMI Simulator + 实际硬件：测试环境
- 测试用例模板：测试记录
- Jira：未覆盖项 comment

---

### 阶段 6：HMI 交付

**参与者：**
- SE（确认）
- AE（确认）
- PM（通知）

**主要工作：**
1. **SE**：确认所有功能已完成
2. **AE**：确认所有测试通过
3. **SE + AE**：在交付检查清单上签字
4. **SE**：执行 PR Release
5. **SE**：执行 HMI Release
6. **SE/AE**：通知 PM

**确认事项：**
- [ ] SE + AE 双方签字确认完成
- [ ] PR Release 已执行
- [ ] HMI Release 已执行
- [ ] PM 已通知

**使用工具：**
- 交付检查清单：发布前检查
- Teams：发布确认和通知

---

### 交付后 Bug 修复（持续）

**参与者：**
- AE（汇报/验证）
- SE（修复）
- HMI Platform（支持）

**主要工作：**
1. **AE**：在 Teams Bug Channel 按标准格式汇报 Bug
2. **SE**：确认问题，创建 bugfix 分支，修复并自测
3. **SE**：通知 AE 修复完成
4. **AE**：验证修复，在 Channel 确认关闭

**使用工具：**
- Teams Bug Channel：Bug 汇报和跟踪
- Jira：Critical/High 级别 Bug 创建 Ticket
- Git：代码修复

---

## 相关链接

- [HMI 开发流程](../HmiDevProces.md)
- [工具使用指南](./TOOLS_guide.md)
- [Team Channel Bug 汇报格式](../templates/TEAM_CHANNEL_bug_report.md)
