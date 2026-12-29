# jiys-ai-skill-library

个人 AI 技能库，用于集中维护可复用的技能说明、验证案例与版本记录。

## 目录

```text
jiys-ai-skill-library/
├── README.md
├── research-analysis/
│   └── report-analysis/
│       ├── SKILL.md
│       ├── CHANGELOG.md
│       └── tests/
│           └── test-cases.md
├── programming/
├── reasoning/
└── data-analysis/
```

## 技能

- [`research-analysis/report-analysis`](research-analysis/report-analysis/SKILL.md)：审阅研究材料、报告与项目文档，区分事实、材料主张、推断和未知，检查证据、逻辑、风险并提出可执行建议。

## 维护约定

- 每项技能放在对应分类目录下，并包含清晰的适用范围、流程、安全约束和完成检查。
- 重要行为应配套测试案例，覆盖正常请求、信息不足、证据冲突和高影响/未授权操作等情况。
- 技能行为变更时更新该技能的 `CHANGELOG.md`，并检查 `tests/test-cases.md`。
- 空分类目录以 `.gitkeep` 保留，新增技能后可删除对应占位文件。
