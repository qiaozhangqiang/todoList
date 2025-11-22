<script setup>
import { ref, watchEffect } from 'vue'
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
</script>

<template>
  <div class="todo-list">
    <!-- 添加任务表单 -->
    <div class="add-todo">
      <h2>添加新任务</h2>
      <input
        v-model="newTodo.title"
        type="text"
        placeholder="任务标题"
        class="todo-input"
      />
      <textarea
        v-model="newTodo.description"
        placeholder="任务描述（可选）"
        class="todo-textarea"
      ></textarea>
      <button @click="addTodo" class="add-button">添加任务</button>
    </div>

    <!-- 任务列表 -->
    <div class="todo-items">
      <h2>任务列表</h2>
      <div v-if="todos.length === 0" class="empty-state">
        暂无任务，请添加新任务
      </div>
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @delete="deleteTodo"
        @toggle="toggleTodoStatus"
      />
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
.todo-textarea {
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

.add-button {
  background-color: #4CAF50;
  color: white;
  border: none;
  cursor: pointer;
}

.add-button:hover {
  background-color: #45a049;
}

.todo-items {
  margin-top: 20px;
}

.empty-state {
  text-align: center;
  color: #888;
  padding: 40px 0;
}
</style>