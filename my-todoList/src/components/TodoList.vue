<script setup>
import { ref, watchEffect, computed } from 'vue'
import TodoItem from './TodoItem.vue'

// 从localStorage加载任务数据
const loadTodos = () => {
    const savedTodos = localStorage.getItem('todos')
    if (savedTodos) {
        return JSON.parse(savedTodos)
    }
    // 默认示例数据
    return [
        {
            id: 1,
            title: '示例任务1',
            description: '这是一个示例任务描述',
            completed: false,
            category: '工作',
            createdAt: new Date().toISOString()
        },
        {
            id: 2,
            title: '示例任务2',
            description: '完成Vue 3 TODO应用开发',
            completed: true,
            category: '学习',
            createdAt: new Date().toISOString()
        }
    ]
}

// 任务列表数据
const todos = ref(loadTodos())

// 任务分类选项
const categories = ['工作', '学习', '生活', '其他']

// 选中的分类筛选
const selectedCategory = ref('全部')

// 排序选项
const sortOptions = [
  { value: 'date-asc', label: '按创建日期（升序）' },
  { value: 'date-desc', label: '按创建日期（降序）' },
  { value: 'status', label: '按完成状态' },
  { value: 'category', label: '按分类' }
]

// 选中的排序方式
const selectedSort = ref('date-desc')

// 新任务表单数据
const newTodo = ref({
    title: '',
    description: '',
    category: '工作'
})

// 添加新任务
const addTodo = () => {
    if (newTodo.value.title.trim()) {
        const todo = {
            id: Date.now(),
            title: newTodo.value.title,
            description: newTodo.value.description,
            completed: false,
            category: newTodo.value.category,
            createdAt: new Date().toISOString()
        }
        todos.value.push(todo)
        // 重置表单
        newTodo.value = {
            title: '',
            description: '',
            category: '工作'
        }
    }
}

// 保存任务数据到localStorage
const saveTodos = () => {
    localStorage.setItem('todos', JSON.stringify(todos.value))
}

// 监听todos变化，自动保存
watchEffect(() => {
    saveTodos()
})

// 删除任务
const deleteTodo = (id) => {
    todos.value = todos.value.filter(todo => todo.id !== id)
}

// 切换任务完成状态
const toggleTodoStatus = (id) => {
    const todo = todos.value.find(todo => todo.id === id)
    if (todo) {
        todo.completed = !todo.completed
    }
}

// 计算属性：根据选中的分类筛选任务并排序
const filteredTodos = computed(() => {
  let filtered = todos.value
  
  // 筛选
  if (selectedCategory.value !== '全部') {
    filtered = filtered.filter(todo => todo.category === selectedCategory.value)
  }
  
  // 排序
  const sorted = [...filtered].sort((a, b) => {
    switch (selectedSort.value) {
      case 'date-asc':
        return new Date(a.createdAt) - new Date(b.createdAt)
      case 'date-desc':
        return new Date(b.createdAt) - new Date(a.createdAt)
      case 'status':
        // 未完成的任务排在前面
        if (a.completed !== b.completed) {
          return a.completed ? 1 : -1
        }
        // 状态相同则按日期排序
        return new Date(b.createdAt) - new Date(a.createdAt)
      case 'category':
        // 按预定义的分类顺序排序
        const categoryOrder = categories
        return categoryOrder.indexOf(a.category) - categoryOrder.indexOf(b.category)
      default:
        return 0
    }
  })
  
  return sorted
})
</script>

<template>
    <div class="todo-list">
        <!-- 添加任务表单 -->
        <div class="add-todo">
            <h2>添加新任务</h2>
            <input v-model="newTodo.title" type="text" placeholder="任务标题" class="todo-input" />
            <textarea v-model="newTodo.description" placeholder="任务描述（可选）" class="todo-textarea"></textarea>
            <div class="category-selector">
                <label for="category">选择分类：</label>
                <select v-model="newTodo.category" id="category" class="todo-select">
                    <option v-for="cat in categories" :key="cat" :value="cat">
                        {{ cat }}
                    </option>
                </select>
            </div>
            <button @click="addTodo" class="add-button">添加任务</button>
        </div>

        <!-- 任务列表 -->
        <div class="todo-items">
          <div class="list-header">
            <h2>任务列表</h2>
            <div style="display: flex; justify-content: center; align-items: center; gap: 40px; flex-wrap: wrap;">
              <!-- 筛选分类 -->
              <div style="display: flex; align-items: center; width: 280px;">
                <label for="category-filter" style="width: 100px; text-align: right; margin-right: 10px; font-weight: 500; font-size: 14px;">筛选分类：</label>
                <select v-model="selectedCategory" id="category-filter" style="width: 150px; height: 36px; padding: 8px 12px; border: 1px solid #ddd; border-radius: 4px; font-size: 14px;">
                  <option value="全部">全部</option>
                  <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
                </select>
              </div>
              <!-- 排序方式 -->
              <div style="display: flex; align-items: center; width: 280px;">
                <label for="sort-select" style="width: 100px; text-align: right; margin-right: 10px; font-weight: 500; font-size: 14px;">排序方式：</label>
                <select v-model="selectedSort" id="sort-select" style="width: 150px; height: 36px; padding: 8px 12px; border: 1px solid #ddd; border-radius: 4px; font-size: 14px;">
                  <option v-for="option in sortOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
                </select>
              </div>
            </div>
          </div>
      
      <!-- 计算筛选后的任务列表 -->
      <div v-if="filteredTodos.length === 0" class="empty-state">
        {{ selectedCategory === '全部' ? '暂无任务，请添加新任务' : `暂无${selectedCategory}分类的任务` }}
      </div>
      <transition-group name="todo-list" tag="div" class="todo-list-container">
        <TodoItem
          v-for="todo in filteredTodos"
          :key="todo.id"
          :todo="todo"
          @delete="deleteTodo"
          @toggle="toggleTodoStatus"
        />
      </transition-group>
    </div>
    </div>
</template>

<style scoped>
.todo-list {
    background: white;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.add-todo {
    margin-bottom: 30px;
}

.todo-input,
.todo-textarea,
.todo-select {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 16px;
}

.todo-textarea {
    min-height: 80px;
    resize: vertical;
}

.category-selector,
.filter-container {
    margin-bottom: 10px;
}

.category-selector label,
.filter-container label {
    display: block;
    margin-bottom: 5px;
    font-weight: 500;
    color: #333;
}

.add-button {
    background-color: #4CAF50;
    color: white;
    border: none;
    cursor: pointer;
    width: 100%;
    padding: 12px;
    font-size: 16px;
    border-radius: 4px;
    transition: background-color 0.3s;
}

.add-button:hover {
    background-color: #45a049;
}

.todo-items {
    margin-top: 20px;
}

.list-header {
  margin-bottom: 20px;
}

.list-header h2 {
  margin: 0 0 15px 0;
  text-align: center;
}

.sort-filter-container {
  display: flex;
  gap: 60px;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
}

.filter-container,
.sort-container {
  display: flex;
  align-items: center;
  width: 290px;
  padding: 10px;
  box-sizing: border-box;
}

.filter-container label,
.sort-container label {
  width: 100px;
  text-align: right;
  margin-right: 10px;
  white-space: nowrap;
  font-weight: 500;
  font-size: 14px;
  height: 20px;
  line-height: 20px;
}

.todo-select {
  width: 180px;
  height: 36px;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: #fff;
  font-size: 14px;
  box-sizing: border-box;
  display: block;
}

.empty-state {
  text-align: center;
  color: #888;
  padding: 40px 0;
}

/* 任务列表过渡动画 */
.todo-list-enter-active,
.todo-list-leave-active {
  transition: all 0.3s ease;
}

.todo-list-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.todo-list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.todo-list-move {
  transition: transform 0.3s ease;
}

.todo-list-container {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

/* 响应式设计 */
@media (max-width: 600px) {
  .sort-filter-container {
    flex-direction: column;
    gap: 15px;
  }
  
  .filter-container,
  .sort-container {
    min-width: 100%;
  }
  
  .todo-list-enter-from,
  .todo-list-leave-to {
    transform: translateX(-15px);
  }
}
</style>