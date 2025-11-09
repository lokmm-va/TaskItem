<template>
  <div class="task-card">
    <header>
      <div><b>{{ props.task.title }}</b></div>
    </header>
    <main>
      <div>{{ props.task.text }}</div>
    </main>
  </div>
</template>

<script setup lang="ts">

const props = defineProps<{
  task: { title: string; text: string };
}>();
</script>

<style>
.task-card {
  display: flex;
  gap: 4px;
  flex-direction: column;
  border: 1px solid #ccc;
  padding: 12px;
  border-radius: 8px;
}
</style>