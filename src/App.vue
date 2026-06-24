<script setup lang="ts">
import { ref, computed } from "vue";

const firstName = ref("");
const lastName = ref("");

const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});
</script>

<template>
  <p>Computed FullName :{{ fullName }}</p>

  <input v-model="firstName" placeholder="first Name" />
  <input v-model="lastName" placeholder="Last Name" />
</template>

<style scoped></style>
