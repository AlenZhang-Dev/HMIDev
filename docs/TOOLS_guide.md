# HMI 开发工具使用指南

本文档提供 HMI 开发过程中使用的各种工具的操作指南。

---

## 目录

1. [Jira - 需求与任务管理](#jira---需求与任务管理)
2. [Teams - 项目沟通与 Bug 汇报](#teams---项目沟通与-bug-汇报)
3. [Git - 代码管理](#git---代码管理)
4. [HMI Simulator - 开发与测试](#hmi-simulator---开发与测试)

---

## Jira - 需求与任务管理

Jira 用于管理 HMI 项目的需求和开发任务。

### 需求管理

#### 创建需求 Ticket

**何时创建：**
- 项目启动时，由 PO 创建
- 需求变更时，由 PO 更新

**关键字段：**
| 字段 | 说明 | 示例 |
|------|------|------|
| **项目** | 项目代码 | XYZ-01 |
| **问题类型** | 需求类型 | Story / Task |
| **摘要** | 需求简短描述 | 实现工具切换功能 |
| **优先级** | 需求优先级 | Highest / High / Medium |
| **描述** | 详细需求说明 | 包含验收标准 |
| **需求ID** | 需求追溯编号 | REQ-HMI-001 |

**需求状态流转：**
```
To Do → In Progress → In Review → Done
```

#### 需求追溯

- **需求 ID 格式：** `REQ-HMI-{序号}`
- **追溯方式：** 在测试用例、代码注释中引用需求 ID
- **Jira 集成：** 所有需求都在 Jira 中管理，无需单独的追溯矩阵

---

### 任务跟踪

#### 领取任务

1. 在 Jira 中查看分配给自己的任务
2. 将任务状态从 "To Do" 改为 "In Progress"
3. 在 Teams 中通知团队开始工作

#### 更新进度

**建议频率：** 每日更新

**更新内容：**
- 完成的工作
- 遇到的问题
- 下一步计划
- 预计完成时间

#### 完成任务

1. 确保所有工作已完成
2. 代码已通过审查
3. 将任务状态改为 "Done"
4. 在 Teams 中通知团队

---

## Teams - 项目沟通与 Bug 汇报

Teams 是 HMI 开发的主要沟通工具。

### Bug 汇报

详见 [Team Channel Bug 汇报格式](../templates/TEAM_CHANNEL_bug_report.md)

**简要步骤：**
1. 在 HMI-Bugs Channel 中使用标准模板
2. @ 相关的 SE 和 AE
3. 等待 SE 确认和修复
4. 修复完成后由 AE 验证

### 项目沟通

#### 日常沟通

**Channel 使用：**
- **HMI-项目名称**：项目整体沟通
- **HMI-Bugs**：Bug 汇报和跟踪
- **HMI-技术讨论**：技术方案讨论

**沟通原则：**
- 重要信息使用 @ 提及
- 及时回复消息（建议 1 小时内）
- 保持沟通专业和简洁

#### 代码审查沟通

**沟通渠道：**
- Git PR 评论：代码细节讨论
- Teams Channel：整体审查讨论

**审查流程：**
1. SE 创建 Pull Request
2. 在相关 Teams Channel 通知
3. Reviewer 在 PR 中留下评论
4. SE 修改代码或回应评论
5. 审查通过后合并

#### 测试协调

**测试前：**
- 在 Teams Channel 约定测试时间
- 准备测试环境

**测试中：**
- 发现问题立即在 Channel 中沟通
- Critical/High 级别问题立即汇报

**测试后：**
- 在 Channel 中总结测试结果
- 记录测试报告位置

---

## Git - 代码管理

Git 用于 HMI 代码的版本管理。

### 分支策略

**主要分支：**
- `main`：稳定代码
- `develop`：开发主分支
- `feature/功能名`：功能开发分支
- `bugfix/问题描述`：Bug 修复分支

**分支工作流：**
```
1. 从 develop 创建功能分支
   git checkout -b feature/tool-selector develop

2. 开发并提交代码
   git add .
   git commit -m "feat: 实现工具选择功能"

3. 推送到远程
   git push origin feature/tool-selector

4. 创建 Pull Request 到 develop

5. 代码审查通过后合并

6. 删除功能分支
```

### 提交规范

**提交信息格式：**
```
<类型>: <简短描述>

<详细描述（可选）>

<关联 Ticket（可选）>
```

**类型：**
- `feat`：新功能
- `fix`：Bug 修复
- `docs`：文档更新
- `refactor`：代码重构
- `test`：测试相关
- `chore`：构建/工具相关

**示例：**
```
feat: 实现工具选择功能

- 添加工具选择界面
- 实现工具切换逻辑
- 更新 MCU 通信协议

Related: REQ-HMI-003
```

### Pull Request 流程

**创建 PR：**
1. 在 Git 平台（GitHub/GitLab）创建 PR
2. 使用清晰的标题和描述
3. 关联相关 Jira Ticket
4. @ 请求审查者

**PR 描述模板：**
```markdown
## 变更说明
[描述本次变更的内容]

## 测试情况
- [ ] 在模拟器上测试通过
- [ ] 代码审查已完成
- [ ] 单元测试已通过

## 相关链接
- Jira Ticket: XYZ-123
- 设计文档: [链接]
```

---

## HMI Simulator - 开发与测试

HMI Simulator 是 HMI 开发的核心工具。

### 启动和配置

**启动步骤：**
1. 打开模拟器应用
2. 选择项目配置
3. 加载 UI 资源
4. 连接 MCU（如果需要）

**配置选项：**
- 屏幕分辨率
- 触控方式（鼠标/触摸屏）
- MCU 连接方式
- 日志级别

### 开发使用

**实时预览：**
- 修改代码后重新加载界面
- 使用热重载功能（如果支持）
- 查看实时日志

**调试功能：**
- 查看界面元素属性
- 监控事件触发
- 检查 MCU 通信
- 性能分析

### 常见问题

**问题 1：模拟器无法启动**
- 检查配置文件是否正确
- 查看日志文件
- 确认端口未被占用

**问题 2：界面显示异常**
- 检查 UI 资源是否加载
- 清除缓存后重启
- 检查分辨率设置

**问题 3：MCU 通信失败**
- 确认 MCU 是否在线
- 检查通信配置
- 查看串口日志

---

## 工具集成示例

### 完整开发工作流

```
1. Jira: 领取任务
   ↓
2. Git: 创建功能分支
   ↓
3. 开发: 使用 HMI Simulator 开发和测试
   ↓
4. Git: 提交代码并创建 PR
   ↓
5. Teams: 通知团队进行代码审查
   ↓
6. Git: 审查通过后合并
   ↓
7. Jira: 更新任务状态为 Done
```

### Bug 修复工作流

```
1. Teams: 在 Bug Channel 发现/被通知 Bug
   ↓
2. Jira: (可选) 创建 Bug Ticket
   ↓
3. Git: 创建 bugfix 分支
   ↓
4. 开发: 修复并自测
   ↓
5. Teams: 在 Channel 通知修复完成
   ↓
6. AE: 验证修复
   ↓
7. Git: 验证通过后合并代码
   ↓
8. Teams: 在 Channel 确认关闭
```

---

## 相关链接

- [HMI 开发流程](../HmiDevProces.md)
- [角色职责矩阵](./ROLES_responsibilities.md)
- [Team Channel Bug 汇报格式](../templates/TEAM_CHANNEL_bug_report.md)
- [快速参考卡片](../templates/QUICK_REFERENCE.md)
