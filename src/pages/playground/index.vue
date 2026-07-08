<template>
    <section class="playground-page">
        <button @click="count++">{{ message}}</button>
        <p v-if="tipText">{{ tipText }}</p>
        <div v-for="item in cards" :key="item" class="card">{{ item }}</div>
    </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';

const count = ref(0);
const cards = ref(['Vue', 'Router', 'Pinia', 'Composition API']);
const message = computed(() => `你点击了 ${count.value} 次`);

const tipText = computed(() =>{
    if(count.value >=6) return '~哇，你已经点了很多次了';
    if (count.value > 3) return `~你已经点击了 ${count.value} 次了`;
    return '欢迎来到Vue 3';
});
</script>

<style scoped>
.card {
    margin-top: 12px;
    padding: 12px;
    border: 1px solid #ddd;
}
</style>