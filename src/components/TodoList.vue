<script setup>
import { ref,defineProps,defineEmits } from 'vue'

const props = defineProps({
  todos:{
    type:Array,
    default:()=>[]
  },
})
const emit = defineEmits(['delTodo', 'pinTodo', 'updatePriority'])
const delTodo = (item) => {
  emit('delTodo', item)
}

const pinTodo = (item) => {
  emit('pinTodo', item)
}

const updatePriority = (item, priority) => {
  emit('updatePriority', item, priority)
}

// 格式化日期显示
const formatDate = (dateString) => {
  const date = new Date(dateString);
  return `${date.getFullYear()}-${(date.getMonth() + 1).toString().padStart(2, '0')}-${date.getDate().toString().padStart(2, '0')} ${date.getHours().toString().padStart(2, '0')}:${date.getMinutes().toString().padStart(2, '0')}`;
}

// 获取优先级显示文本
const getPriorityText = (priority) => {
  const priorityMap = {
    0: '普通',
    1: '重要',
    2: '紧急'
  };
  return priorityMap[priority] || '普通';
}

// 获取优先级颜色
const getPriorityColor = (priority) => {
  const colorMap = {
    0: '#666',
    1: '#ff9800',
    2: '#f44336'
  };
  return colorMap[priority] || '#666';
}
</script>

<template>
  <div class="tdContainer">
    <ul class="tdList">
      <li class="tdItem" v-for="item in todos" :key="item.id" :class="{pinned: item.isPinned}">
        <div class="tdItem-main">
          <input type="checkbox" v-model="item.completed"
                 class="tdToggle"/>
          <span class="tdTxt" :class="{completed:item.completed}">
            {{ item.txt }}
          </span>
        </div>
        <div class="tdItem-middle">
          <select v-model="item.priority" @change="updatePriority(item, parseInt(item.priority))" 
                  class="priority-select" :style="{color: getPriorityColor(item.priority)}">
            <option value="0">普通</option>
            <option value="1">重要</option>
            <option value="2">紧急</option>
          </select>
          <span class="tdDate" v-if="item.createdAt">
            {{ formatDate(item.createdAt) }}
          </span>
        </div>
        <div class="tdItem-acts">
          <a @click="pinTodo(item)" class="pin-btn" :class="{pinned: item.isPinned}">
            {{ item.isPinned ? '取消置顶' : '置顶' }}
          </a>
          <a @click="delTodo(item)">删除</a>
        </div>
      </li>
    </ul>
  </div>
</template>

<style scoped>

.tdList {
  list-style: none;
  padding: 0;
  text-align: left;
  background-color: #fff;
  border-radius: 10px;
}

.tdItem {
  padding: 10px 20px 10px 10px;
  border-bottom: 1px solid #ddd;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tdItem:last-child {
  border-bottom: 0;
}

.tdItem.pinned {
  background-color: #fff9e6;
  border-left: 4px solid #ffd700;
}

.tdToggle {
  cursor: pointer;
}

.tdItem-main {
  display: flex;
  align-items: center;
  flex: 1;
}

.tdTxt {
  padding-left: 10px;
}

.tdItem-middle {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-left: 10px;
  flex-shrink: 0;
}

.priority-select {
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 2px 6px;
  font-size: 12px;
  background-color: #fff;
  cursor: pointer;
  transition: all 0.2s ease;
  min-width: 60px;
}

.priority-select:hover {
  border-color: #999;
}

.priority-select:focus {
  outline: none;
  border-color: #1e90ff;
}

.tdDate {
  font-size: 12px;
  color: #888;
  white-space: nowrap;
}

.completed {
  text-decoration: line-through;
  color: #999;
}

.tdItem-acts {
  display: none;
  margin-left: 10px;
  gap: 10px;
}

.tdItem:hover .tdItem-acts {
  display: flex;
}

.pin-btn {
  color: #1e90ff; /* 蓝色 */
  cursor: pointer;
  transition: color 0.2s ease; /* 添加颜色过渡效果 */
  white-space: nowrap;
}

.pin-btn:hover {
  color: #0066cc; /* 鼠标悬停时变深的蓝色 */
}

.pin-btn.pinned {
  color: #1e90ff; /* 置顶状态保持蓝色 */
  font-weight: bold;
}

.pin-btn.pinned:hover {
  color: #0066cc; /* 置顶状态悬停时也变深 */
}

.tdItem-acts a {
  color: red;
  white-space: nowrap;
}

.tdItem-acts .pin-btn {
  color: #1e90ff; /* 确保置顶按钮是蓝色 */
}
</style>