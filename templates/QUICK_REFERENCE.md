# 快速参考卡片 (Quick Reference Card)

HMI 开发常用信息速查

---

## 缺陷严重程度快速判断

```
🔴 Critical (立即修复)
├─ 系统崩溃/死机/重启
├─ 安全漏洞
├─ 数据丢失/损坏
└─ 核心功能完全不可用

🟠 High (当前阶段修复)
├─ 主要功能异常
├─ 无合理变通方案
└─ 严重影响用户体验

🟡 Medium (有空修复)
├─ 次要功能异常
├─ 有变通方案
└─ 影响部分用户

🟢 Low (有时间时修复)
├─ 界面美观问题
├─ 文档问题
└─ 非功能性瑕疵
```

---

## Jira 快速参考

### 需求 Ticket
- **创建时机**：项目启动时由 PO 创建
- **需求 ID 格式**：REQ-HMI-{序号}
- **状态流转**：To Do → In Progress → In Review → Done

### Bug Ticket
- **创建时机**：Critical/High 级别 Bug 建议创建
- **Medium/Low**：仅在 Teams Channel 跟踪
- **状态流转**：Open → In Progress → Fixed → Verified → Closed

### 常用操作
```
领取任务：将状态从 To Do 改为 In Progress
更新进度：在 Comment 中更新工作内容
完成任务：将状态改为 Done，关联代码
```

---

## Teams Channel 快速参考

### Bug 汇报流程
```
发现问题 → HMI-Bugs Channel 按模板汇报
         → @SE @AE
         → SE 确认并修复
         → AE 验证
         → Channel 中确认关闭
```

### Channel 使用规范

| Channel | 用途 | 何时使用 |
|---------|------|---------|
| **HMI-项目名** | 项目整体沟通 | 日常沟通、协调 |
| **HMI-Bugs** | Bug 汇报和跟踪 | 发现/修复/验证 Bug |
| **HMI-技术讨论** | 技术方案讨论 | 技术问题、方案讨论 |

### @ 提及规则
- **Bug 汇报**：必须 @ SE 和 AE
- **修复完成**：SE @ AE 请求验证
- **验证通过**：AE @ SE 确认关闭

---

## 工作阶段快速判断

```
需求澄清阶段
├─ 硬件平台选择
├─ 功能特性确定
└─ UI/UX 设计与模拟

开发阶段
├─ 基于 HMI Simulator 开发
├─ 代码编写与自测
└─ 代码审查

测试阶段
├─ 完整功能测试
├─ 记录测试范围和用例
└─ 缺陷发现与修复

发布阶段
├─ 双方确认（SE + AE）
├─ PR Release 执行
└─ HMI Release 执行
```

---

## 测试状态说明

```
✅ Pass - 完全符合预期
⚠️ Partial - 部分符合预期，有问题但不阻塞
❌ Fail - 不符合预期，需要修复
⏭️ Skip - 跳过（环境不具备等）
🔄 Pending - 待测试
```

---

## 测试用例优先级

```
P0 (必须有) - 阻塞发布
├─ 核心功能
├─ 安全相关
└─ 用户体验关键路径

P1 (重要) - 强烈建议
├─ 主要功能
├─ 常用场景
└─ 性能相关

P2 (一般) - 建议
├─ 次要功能
├─ 边界情况
└─ 异常处理

P3 (可选) - 时间允许时
├─ 罕见场景
├─ 美观问题
└─ 优化项
```

---

## 文件命名规范

```
测试用例: TEST_[项目代码]_[功能模块].md
示例: TEST_XYZ01_HomeScreen.md

代码审查: CODE_REVIEW_[项目代码]_[日期].md
示例: CODE_REVIEW_XYZ01_20260329.md

交付记录: DELIVERY_[项目代码]_[日期].md
示例: DELIVERY_XYZ01_20260329.md

开发工作记录: WORKLOG_[项目代码].md
示例: WORKLOG_XYZ01.md
```

---

## 常用命令

### Git 代码管理
```bash
# 更新代码
git pull origin develop

# 创建功能分支
git checkout -b feature/功能名 develop

# 提交代码
git add .
git commit -m "feat: 描述功能"
git push origin feature/功能名
```

### 构建与测试
```bash
# 清理构建
make clean

# 完整构建
make all

# 运行测试
make test

# 在模拟器上运行
./run_simulator.sh
```

---

## 完整功能发布前必须完成

1. ✅ 前置条件满足（硬件资源就位、MCU 功能冻结、模拟器就绪）
2. ✅ 所有 P0 测试用例通过
3. ✅ 代码审查已完成
4. ✅ 开发工作记录已更新
5. ✅ 在模拟器和实际硬件上都测试通过
6. ✅ 双方签字确认（SE + AE）

---

## HMI 开发原则

- ⚠️ 每个项目仅有一次完整功能发布
- ⚠️ 必须在测试阶段记录测试范围和测试用例
- ⚠️ 必须记录时间内无法覆盖的用例
- ⚠️ ETD32 不负责部分发布（Partial Release）
- ⚠️ Bug 在 Teams Channel 汇报，Critical/High 创建 Jira Ticket
- ⚠️ 需求追溯在 Jira 中管理

---

## 缺陷修复流程

```
1. 开发修复
2. 自测验证
3. Teams Channel 通知修复完成
4. AE 验证
5. Channel 中确认关闭
```

---

## 代码审查重点

1. **功能性** - 是否符合需求
2. **代码质量** - 可读性、可维护性
3. **性能** - 无明显瓶颈
4. **安全性** - 输入验证、错误处理
5. **测试** - 测试覆盖是否充分

---

## 关键联系人

| 角色 | 职责 | 主要参与阶段 |
|------|------|-------------|
| **Product Owner (PO)** | 需求确认、优先级决策 | 需求澄清、发布确认 |
| **Application Engineer (AE)** | 技术评估、验收测试、Bug 验证 | 需求澄清、测试、Bug 修复、发布 |
| **Software Engineer (SE)** | 功能开发、代码审查、Bug 修复 | 开发、测试、Bug 修复、发布 |
| **HMI 平台团队** | 框架维护、模拟器支持 | 需求澄清、开发支持 |

---

## 相关文档链接

- [HMI 开发流程](../HmiDevProces.md)
- [角色职责矩阵](../docs/ROLES_responsibilities.md)
- [工具使用指南](../docs/TOOLS_guide.md)
- [Team Channel Bug 汇报格式](./TEAM_CHANNEL_bug_report.md)
- [测试用例模板](./TEST_template.md)
- [代码审查清单](./CODE_REVIEW_checklist.md)
- [交付检查清单](./RELEASE_checklist.md)
