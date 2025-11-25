<script setup lang="ts"></script>

<template>
  <el-input v-for="i in 500" :key="i" />
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
