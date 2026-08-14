# 日报/周报生成器

一个**单文件**的日报/周报生成工具：输入工作事项后调用 DeepSeek 大模型自动整理成报告，可在页面中直接编辑，并导出为 PDF。

- 纯 HTML + CSS + JavaScript，无框架、无构建、无后端。
- 无需 Node.js，无需安装任何依赖。
- 双击 `index.html` 即可在浏览器中运行。

## 快速开始

### 方式一：本地直接打开

1. 下载或克隆本仓库：
   ```bash
   git clone <你的仓库地址>
   ```
2. 双击 `index.html`，用浏览器打开即可使用。

> 需要联网：PDF 组件（jsPDF）走 CDN 加载，报告生成走 DeepSeek API。

### 方式二：GitHub Pages 在线使用

1. 把本仓库推送到 GitHub。
2. 打开仓库 **Settings → Pages**，将 **Source** 选为 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存。
3. 稍等片刻，访问 `https://<你的用户名>.github.io/<仓库名>/` 即可。

## 使用说明

1. 在上方选择报告类型：**日报 / 周报**。
2. 选择详细程度：**丰富**（对事项做合理扩充）/ **简洁**（精炼整理）。
3. 填入你的 **DeepSeek API 密钥**（勾选「记住密钥」会保存在本机浏览器 localStorage，仅本机可见）。
4. 添加一条或多条工作事项（事项名称、完成情况、耗时、备注）。
5. 点击 **生成报告**，稍候报告显示在下方的可编辑区域，可直接修改文字。
6. 点击 **导出为 PDF** 下载报告，文件名自动带上日期（如 `日报_2025-04-01.pdf`）。

## 配置说明

- 默认调用 DeepSeek 官方接口 `https://api.deepseek.com/chat/completions`，模型 `deepseek-v4-flash`。
- 如需改用其他兼容服务（代理、第三方托管等），展开页面中的 **高级设置**，修改「接口地址」与「模型名称」即可。
- API 密钥只保存在使用者的浏览器中，**不会写入代码，也不会提交到仓库**。

## 环境要求

- 任意现代浏览器（Chrome / Edge / Safari / Firefox）。
- 需要联网（PDF 组件走 CDN，报告生成走 DeepSeek API）。
- 不需要 Node.js、不需要安装依赖、不需要构建步骤。

## 技术栈

- 纯 HTML + CSS + JavaScript（全部内联在一个 `index.html` 中）。
- 浏览器 `fetch` 调用 OpenAI 兼容的 Chat Completions 接口。
- jsPDF（CDN 引入）用于导出 PDF（无 iframe，兼容 `file://` 本地打开）。

## 隐私提示

- API 密钥保存在浏览器 `localStorage` 中，以明文形式存储于本机；请勿在公共或共享电脑上勾选「记住密钥」。
- 本仓库不包含任何密钥或敏感信息，克隆到本地即可安全使用。
