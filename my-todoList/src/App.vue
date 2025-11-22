<script setup>
import { ref, onMounted } from 'vue'
import TodoList from './components/TodoList.vue'

// 当前年份
const currentYear = new Date().getFullYear()
</script>

<template>
    <div class="app">
        <header class="app-header">
            <h1>TODO List 应用</h1>
            <p class="app-subtitle">高效管理您的日常任务</p>
        </header>
        <main class="app-main">
            <TodoList />
        </main>
        <footer class="app-footer">
            <p>&copy; {{ currentYear }} TODO List 应用 - 让生活更有序</p>
        </footer>
    </div>
</template>

<style>
/* 全局样式 */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #333;
    line-height: 1.6;
    min-height: 100vh;
}
</style>

<style scoped>
.app {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    width: 100%;
}


.app-header {
    text-align: center;
    margin-bottom: 30px;
    padding: 20px 0;
    animation: fadeIn 0.8s ease-out;
}

.app-header h1 {
    color: #fff;
    font-size: 2.5rem;
    margin-bottom: 10px;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.app-subtitle {
    color: rgba(255, 255, 255, 0.9);
    font-size: 1.1rem;
}

.app-main {
    background-color: #fff;
    border-radius: 12px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
    padding: 30px;
    margin: 0 auto 30px;
    max-width: 800px;
    animation: slideUp 0.6s ease-out;
    position: relative;
    overflow: hidden;
}

.app-main::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 5px;
    background: linear-gradient(90deg, #667eea, #764ba2);
}

.app-footer {
    text-align: center;
    padding: 20px 0;
    color: rgba(255, 255, 255, 0.8);
    font-size: 0.9rem;
    margin-top: 30px;
}

/* 动画效果 */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(-20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(40px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* 响应式设计 */
@media (max-width: 768px) {
    .app {
        padding: 15px;
    }

    .app-header h1 {
        font-size: 2rem;
    }

    .app-main {
        padding: 20px;
    }
}

@media (max-width: 480px) {
    .app-header h1 {
        font-size: 1.8rem;
    }

    .app-main {
        padding: 15px;
        border-radius: 8px;
    }
}
</style>