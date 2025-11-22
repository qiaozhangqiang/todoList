# TODO List 应用

一个基于 Vue 3 的 TODO 列表应用，提供任务管理、分类、排序等功能。

## 功能特性

### 核心功能
- ✅ 添加待办事项（包含标题和可选的描述）
- ✅ 删除待办事项
- ✅ 标记待办事项已完成/未完成
- ✅ 查看待办事项列表

### 扩展功能
- ✅ 数据持久化（使用 localStorage）
- ✅ 任务分类（工作/学习/生活/其他）
- ✅ 任务排序（按创建日期/完成状态/分类）
- ✅ 任务筛选（按分类）
- ✅ 响应式设计
- ✅ 动画效果

## 技术栈

- **前端框架**：Vue 3
- **构建工具**：Vite
- **样式**：CSS3
- **数据存储**：localStorage

## 快速开始

### 环境要求

- Node.js >= 14
- npm >= 6 或 yarn >= 1.22

### 安装步骤

1. 克隆项目

```bash
git clone <repository-url>
cd my-todoList
```

2. 安装依赖

```bash
npm install
# 或
yarn install
```

3. 启动开发服务器

```bash
npm run dev
# 或
yarn dev
```

4. 打开浏览器访问

默认地址：[http://localhost:5173](http://localhost:5173)

### 构建生产版本

```bash
npm run build
# 或
yarn build
```

构建后的文件将位于 `dist` 目录中。

### 预览生产版本

```bash
npm run preview
# 或
yarn preview
```

## 项目结构

```
my-todoList/
├── public/             # 静态资源
├── src/
│   ├── components/     # 组件目录
│   │   ├── TodoList.vue  # TODO列表主组件
│   │   └── TodoItem.vue  # 单个任务项组件
│   ├── App.vue         # 根组件
│   ├── main.js         # 入口文件
│   └── style.css       # 全局样式
├── index.html          # HTML模板
├── package.json        # 项目配置
├── vite.config.js      # Vite配置
└── README.md           # 项目说明文档
```

## 使用说明

1. **添加任务**：在页面顶部的表单中输入任务标题和可选的描述，选择分类后点击"添加任务"按钮。

2. **标记完成/未完成**：点击任务左侧的复选框可以切换任务的完成状态。

3. **删除任务**：点击任务右侧的"删除"按钮可以删除该任务。

4. **筛选任务**：使用"筛选分类"下拉菜单可以按分类筛选任务。

5. **排序任务**：使用"排序方式"下拉菜单可以按不同方式排序任务。

## 数据持久化

应用使用浏览器的 localStorage 来保存任务数据，即使关闭浏览器后再次打开，之前的数据也不会丢失。

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目。

## 许可证

MIT
