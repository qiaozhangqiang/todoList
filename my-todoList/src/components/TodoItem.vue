<script setup>
import { computed } from 'vue'

// 接收任务数据作为props
const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

// 定义事件
const emit = defineEmits(['delete', 'toggle'])

// 计算属性：格式化创建时间
const formattedDate = computed(() => {
  const date = new Date(props.todo.createdAt)
  return date.toLocaleString('zh-CN')
})

// 处理删除任务
const handleDelete = () => {
  emit('delete', props.todo.id)
}

// 处理切换完成状态
const handleToggle = () => {
  emit('toggle', props.todo.id)
}
</script>

<template>
  <div class="todo-item" :class="{ completed: todo.completed }">
    <div class="todo-content">
      <input
        type="checkbox"
        :checked="todo.completed"
        @change="handleToggle"
        class="todo-checkbox"
      />
      <div class="todo-details">
        <div class="todo-header">
          <h3 class="todo-title">{{ todo.title }}</h3>
          <span class="todo-category" :title="todo.category">{{ todo.category }}</span>
        </div>
        <p v-if="todo.description" class="todo-description">
          {{ todo.description }}
        </p>
        <div class="todo-meta">
          <span class="todo-date">{{ formattedDate }}</span>
        </div>
      </div>
    </div>
    <button @click="handleDelete" class="delete-button">删除</button>
  </div>
</template>

<style scoped>
.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 15px;
  margin-bottom: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background-color: #f9f9f9;
  transition: all 0.3s ease;
  gap: 15px;
}

.todo-item:hover {
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.todo-item.completed {
  background-color: #e8f5e9;
}

.todo-content {
  display: flex;
  align-items: flex-start;
  flex: 1;
}

.todo-checkbox {
  margin-right: 15px;
  margin-top: 5px;
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.todo-details {
  flex: 1;
}

.todo-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 5px;
}

.todo-title {
  margin: 0;
  font-size: 18px;
  font-weight: 500;
  flex-grow: 1;
  margin-right: 10px;
}

.todo-item.completed .todo-title {
  text-decoration: line-through;
  color: #888;
}

.todo-category {
  background-color: #e6f7ff;
  color: #1890ff;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
  flex-shrink: 0;
}

/* 根据不同分类显示不同颜色 */
.todo-category[title="工作"] {
  background-color: #e6f7ff;
  color: #1890ff;
}

.todo-category[title="学习"] {
  background-color: #f6ffed;
  color: #52c41a;
}

.todo-category[title="生活"] {
  background-color: #fff7e6;
  color: #fa8c16;
}

.todo-category[title="其他"] {
  background-color: #f5f5f5;
  color: #666;
}

.todo-description {
  margin: 0 0 10px 0;
  color: #666;
  font-size: 14px;
}

.todo-item.completed .todo-description {
  color: #999;
}

.todo-meta {
  display: flex;
  gap: 15px;
  font-size: 12px;
  color: #888;
}

.delete-button {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  flex-shrink: 0;
}

.delete-button:hover {
  background-color: #d32f2f;
}

.todo-item.completed .todo-category {
  opacity: 0.6;
}

/* 响应式设计 */
@media (max-width: 600px) {
  .todo-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
  }
  
  .todo-category {
    align-self: flex-start;
  }
  
  .todo-item {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }
  
  .delete-button {
    align-self: flex-end;
  }
}
</style>