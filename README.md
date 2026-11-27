# PMO 项目同步管理平台

一个用于把公司所有项目统一同步管理的 PC 端 Web 应用，联动 **需求文档（Confluence）/ Jira / 运维（DevOps）**，供产品经理、开发、测试、超管使用。

## 在线预览

直接用浏览器打开 `index.html` 即可运行（纯前端，无需后端）。

> 如需他人通过链接访问，请使用静态托管（GitCode Pages / Gitee Pages / GitHub Pages / Netlify 等）部署本仓库，入口文件为 `index.html`。

## 功能概览

- **项目管理**：项目列表、项目详情、状态流转（产品需求 → 开发 → 测试 → 已完成）
- **状态流转门槛**：需求→开发需「需求文档 + UI 设计稿」；开发→测试需「Jira 提测任务单」；测试→完成需「DevOps 单」
- **需求文档管理**：按「产品 / 模块」自动在 Confluence 创建文档，地址回填；同步创建 Jira 需求 Issue
- **Jira 联动**：产品配置 Jira 项目链接；需求 / 提测任务 Issue 创建人为登录者本人
- **UI 设计稿**：需求阶段可添加设计稿链接
- **产品 & Jira 配置**：表格展示产品 / 模块 / Jira 链接，支持按产品搜索
- **人员配置**：域账号 + 密码登录（仅人员列表内账号可登录），超管配置身份
- **Skill 质量门禁**：上传 Skill（关联适用环节 + .md 附件），在每个项目环节执行，通过 / 未通过及原因展示在过程线上
- **数据持久化**：localStorage + IndexedDB 双备份、自动恢复、JSON 导出 / 导入、自动保存到本地文件

## 目录结构

```
├── index.html            # 单文件应用（含全部 HTML / CSS / JS）
├── 需求文档.md            # 完整需求文档（PRD），供开发据此开发
├── skill上传配置.png      # 原型图：Skill 上传配置
├── 产品与jira配置.png     # 原型图：产品与 Jira 配置
├── 人员配置.png           # 原型图：人员配置
└── README.md
```

## 技术栈

- 原生 HTML + CSS + JavaScript（单文件，无构建依赖）
- 浏览器存储：localStorage + IndexedDB
- 文件能力：File System Access API（自动保存到本地文件）
- 演示数据为模拟联动（生成真实格式的 URL / Key）

## 演示默认账号

| 域账号 | 密码 | 身份 |
|---|---|---|
| admin | admin123 | 超级管理员 |
| liushu | 123456 | 产品经理 |
| zhangwei | 123456 | 开发 |
| wangfang | 123456 | 测试 |

> 正式环境请对接公司 LDAP / SSO，不要把账号密码提交进仓库。

## 联合开发

详细需求见 [`需求文档.md`](./需求文档.md)，包含角色权限、业务流程、功能详述、数据模型、接口对接建议（Jira / Confluence / DevOps）与验收标准。
