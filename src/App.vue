<script setup>
import TodoHeader from './components/TodoHeader.vue'
import TodoList from './components/TodoList.vue'
import TodoFooter from './components/TodoFooter.vue';
import {ref, computed, watch} from "vue";

// 初始化：从 localStorage 中加载任务列表数据至todos
const todos = ref(JSON.parse(localStorage.getItem('vue-todos') || '[]'));

// 数据更新时：将 todos 数据保存至localStorage
watch(todos, (newTodos) => {
  localStorage.setItem('vue-todos', JSON.stringify(newTodos));
}, {
  deep: true
});

const addTodo = (newTodo) => {
  console.log("新增加的任务信息为：" + newTodo);
  const now = new Date();
  todos.value.push({
    id: now.getTime(), // 使用时间戳作为唯一ID
    txt: newTodo,
    completed: false,
    createdAt: now, // 添加创建日期
    isPinned: false, // 添加置顶字段
    priority: 0 // 添加紧急程度，0:普通, 1:重要, 2:紧急
  })
}
const delTodo = (item) => {
  console.log("要删除的任务id为" + item.id);
  todos.value = todos.value.filter(todo => todo.id !== item.id);
}

// 置顶任务
const pinTodo = (item) => {
  const todo = todos.value.find(t => t.id === item.id);
  if (todo) {
    todo.isPinned = !todo.isPinned;
  }
}

// 更新任务紧急程度
const updatePriority = (item, priority) => {
  const todo = todos.value.find(t => t.id === item.id);
  if (todo) {
    todo.priority = priority;
  }
}

const tabType = ref(0);
const todoList = computed(() => {
  let filteredTodos;
  if (tabType.value == 0) { // 显示全部
    filteredTodos = todos.value;
  } else {
    filteredTodos = todos.value.filter(item => {
      if (tabType.value == 1) { // 未完成
        return !item.completed;
      }
      return item.completed; // 已完成
    });
  }
  
  // 排序逻辑：置顶任务优先，然后按紧急程度降序（越紧急越靠前），最后按创建时间正序
  return filteredTodos.sort((a, b) => {
    // 置顶任务优先
    if (a.isPinned && !b.isPinned) return -1;
    if (!a.isPinned && b.isPinned) return 1;
    
    // 按紧急程度降序（越紧急越靠前）
    if (a.priority !== b.priority) {
      return b.priority - a.priority;
    }
    
    // 按创建时间正序排列（最旧的在前面）
    const aTime = a.createdAt ? new Date(a.createdAt).getTime() : 0;
    const bTime = b.createdAt ? new Date(b.createdAt).getTime() : 0;
    return aTime - bTime;
  });
});

const changeTabType = (type) => {
  tabType.value = type;
}

</script>

<template>
  <TodoHeader @addTodo="addTodo"></TodoHeader>
  <TodoList @delTodo="delTodo" @pinTodo="pinTodo" @updatePriority="updatePriority" :todos="todoList"></TodoList>
  <TodoFooter :tabType="tabType" :count="todoList.length" @changeTabType="changeTabType"></TodoFooter>
</template>

<style>
html,
body {
  background-color: #f5f5f5;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.container {
  max-width: 980px;
  min-height: 100%;
  margin: 0 auto;
}
</style>