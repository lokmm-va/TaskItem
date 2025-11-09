<template>
  <div>
    <h1>Список дел</h1>

    <div class="tasks">
      <TaskItem 
        v-for="task in tasks" 
        :task="task"
       >
      </TaskItem>
    </div>
    <p v-if="tasks.length === 0">Дел нет</p>
  </div>
</template>


<script setup lang="ts">
import TaskItem from "./TaskItem.vue";

const tasks = [
  { id: "1", title: "Помыть посуду",text: "Посуда"},
  { id: "2", title: "Убрать в комнате",text: "Комната" },
  { id: "3", title: "Приготовить пирог",text: "Пирог" },
  { id: "4", title: "Погулять с собакой",text: "Собака" },
   { id:"5", title: "Поесть",text: "Еда" },
];
</script>

<style>
.tasks {
  display: flex;
  gap: 16px;
  flex-direction: column;
  width: 200px;
}
</style>