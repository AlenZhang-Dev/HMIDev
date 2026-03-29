# HMI 开发流程模板套件

本文档提供 HMI 开发流程中的关键模板，用于标准化操作、提升质量和可追溯性。

---

## 📋 模板清单

1. **测试用例模板** - 标准化功能测试文档
2. **代码审查清单** - 确保代码质量
3. **交付检查清单** - 确保完整功能发布质量
4. **开发工作记录模板** - 项目开发过程追踪
5. **Team Channel Bug 汇报格式** - Teams Channel 中的 Bug 汇报标准
6. **快速参考卡片** - 常用信息速查

---

## 🚀 快速开始

### 使用模板

1. **复制模板**：从 `templates/` 目录复制需要的模板文件
2. **重命名文件**：按照文件命名规范重命名（见快速参考卡片）
3. **填写内容**：根据实际情况填写模板内容
4. **保存到项目**：将填写好的文档保存到相应项目的文档目录

### 推荐目录结构

```
项目目录/
├── docs/
│   ├── test/               # 测试文档
│   │   ├── TEST_XYZ01_HomeScreen.md
│   │   └── TEST_XYZ01_ToolSelection.md
│   ├── review/             # 代码审查文档
│   │   └── CODE_REVIEW_XYZ01_20260329.md
│   ├── delivery/           # 交付文档
│   │   ├── DELIVERY_XYZ01_20260329.md
│   │   └── WORKLOG_XYZ01.md
│   └── bugs/               # Bug 记录（可选）
│       └── BUG_SUMMARY_XYZ01.md
└── src/                    # 源代码
```

---

## 📝 模板使用频率

| 模板 | 使用频率 | 使用时机 |
|------|---------|---------|
| 测试用例模板 | 每次测试 | 功能测试阶段 |
| 代码审查清单 | 每次 PR | 代码提交前 |
| Team Channel Bug 汇报 | 每个 Bug | 发现 Bug 时在 Teams 中使用 |
| 交付检查清单 | 每个项目 | 完整功能发布前必须使用 |
| 开发工作记录模板 | 持续更新 | 项目各阶段更新 |
| 快速参考卡片 | 随时查阅 | 需要时查询 |

---

## 🛠️ 工具使用

### 主要工具

| 工具 | 用途 | 相关文档 |
|------|------|---------|
| **Jira** | 需求管理、任务跟踪、Bug Ticket | [工具使用指南](../docs/TOOLS_guide.md#jira---需求与任务管理) |
| **Teams** | 项目沟通、Bug 汇报、代码审查 | [工具使用指南](../docs/TOOLS_guide.md#teams---项目沟通与-bug-汇报) |
| **Git** | 代码管理、版本控制 | [工具使用指南](../docs/TOOLS_guide.md#git---代码管理) |
| **HMI Simulator** | 开发、测试 | [工具使用指南](../docs/TOOLS_guide.md#hmi-simulator---开发与测试) |

### Bug 汇报工具

**主要渠道：** Teams Channel

- **Bug 汇报格式**：见 [Team Channel Bug 汇报格式](./TEAM_CHANNEL_bug_report.md)
- **Jira Ticket**：Critical/High 级别建议创建，Medium/Low 仅在 Channel 跟踪

### 需求追溯工具

**主要工具：** Jira

- 所有需求在 Jira 中管理
- 需求 ID 格式：`REQ-HMI-{序号}`
- 无需单独的追溯矩阵模板

---

## 📊 模板关系图

```mermaid
graph TD
    A[需求澄清] --> B[开发阶段]
    B --> C[代码审查]
    C --> D[功能测试]
    D --> E[Bug 修复]
    E --> D
    D --> F[交付确认]
    F --> G[PR Release & HMI Release]

    H[开发工作记录] -.-> B
    H -.-> D
    H -.-> F

    I[Bug 汇报] -.-> E
```

---

## 🔄 持续改进

### 模板回顾
- **频率**: 每季度
- **参与者**: 全体开发团队
- **目标**: 提升模板有效性和易用性

### 改进建议收集
- 团队反馈
- 使用数据分析
- 最佳实践总结

### 版本历史
- 当前版本: v2.0
- 最后更新: 2026-03-29
- 维护者: HMI 平台团队
- 更新内容: 整合 Jira 需求追溯、Teams Channel Bug 汇报流程

---

## 📞 支持与反馈

如有问题或建议，请联系：
- **HMI 平台团队**
- **项目负责人**

---

## 📚 相关文档

- [HMI 开发流程](../HmiDevProces.md)
- [角色职责矩阵](../docs/ROLES_responsibilities.md)
- [工具使用指南](../docs/TOOLS_guide.md)
- [文档索引](../INDEX.md)

---

**版本**: v2.0
**最后更新**: 2026-03-29
**维护者**: HMI 平台团队
