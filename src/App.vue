<script setup lang="ts">
import { ref, computed } from "vue";

const list = ref<string[]>([]);
const editingIndex = ref<number | null>(null);

const input = ref("");

function buttonSave() {
  const value = input.value.trim();

  if (!value) {
    return;
  }

  list.value.push(value);
  input.value = "";
}

function deletebtn(index: number) {
  list.value.splice(index, 1);
}
function EditBtn(index: number) {
  const value = list.value[index] ?? "";

  input.value = value;
}
</script>

<template>
  <input v-model="input" placeholder="enter to do" @keyup.enter="buttonSave" />

  <button @click="buttonSave">Save</button>

  <ul>
    <li v-for="(value, index) in list" :key="`${value}-${index}`">
      {{ value }}
      <button @click="deletebtn(index)">delete</button>
      <button @click="EditBtn(index)">edit</button>
    </li>
  </ul>
</template>

<style scoped></style>
