# 古文学习助手

这是一个帮助学生学习古文的React单页应用。通过这个应用，用户可以选择不同年级的语文课本，学习其中的古文诗词，包括查看原文、拼音注释、现代文翻译和深度剖析等内容。

## 功能特性

- 选择不同年级的语文课本（初中、高中）
- 查看课本中的古文诗词列表
- 阅读古文原文，支持逐字查看拼音和解释
- 支持普通话和粤语朗读功能
- 提供现代文翻译和深度剖析
- 浏览著名古文诗词
- 支持明暗主题切换
- 完全响应式设计，适配手机和桌面设备

## 技术栈

- React 18+
- TypeScript
- Tailwind CSS
- React Router
- Vite

## 项目结构

```
src/
├── components/        # 可复用组件
├── contexts/          # React Context
├── data/              # 模拟数据
├── hooks/             # 自定义 hooks
├── lib/               # 工具函数
├── pages/             # 页面组件
├── types/             # TypeScript 类型定义
├── App.tsx            # 应用主组件
├── index.css          # 全局样式
└── main.tsx           # 入口文件
```

## 开始使用

### 安装依赖

```bash
npm install
# 或者
pnpm install
```

### 开发模式

```bash
npm run dev
# 或者
pnpm dev
```

### 构建项目

```bash
npm run build
# 或者
pnpm build
```

## 数据说明

- 课本数据：`src/data/textbooks.ts`
- 文章数据：`src/data/articles.ts`

目前包含的内容有：
- 初中一年级：《论语》十二章、《爱莲说》、《水调歌头·明月几时有》、《望岳》、《观沧海》
- 初中二年级：《黄鹤楼》
- 其他内容将陆续添加

## 许可证

MIT