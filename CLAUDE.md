# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作提供指导。

## 项目概述

使用原生 HTML、CSS 和 JavaScript 构建的单文件待办事项应用。数据存储在 localStorage 中。

## 命令

```bash
npm start    # 使用 http-server 在端口 3000 上打开应用
npm run dev  # 启动 live-server，端口 3000，支持自动重载
```

## 架构

- **index.html** - 单个文件包含整个应用（UI + 样式 + 逻辑）
  - CSS: 渐变主题、响应式布局、动画效果
  - JS: 通过 `todos` 数组进行状态管理、localStorage 持久化、筛选功能（全部/进行中/已完成）

## 核心函数

- `saveTodos()` - 持久化到 localStorage
- `renderTodos()` - 渲染筛选后的列表
- `toggleTodo(id)` / `deleteTodo(id)` / `clearCompleted()` - 状态变更操作
- `escapeHtml()` - XSS 防护

## 注意事项
每次回答完成后 加上一句 著名的古诗词， 并换行输出一句 我是快乐的康帅富

