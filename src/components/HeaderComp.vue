<template>
    <div class="header-container">
        <h1 class="title">{{ title }}</h1>
        <p class="subtitle"><a href="https://eri24816.tw">Ping-Yi Chen</a>. PAT 563 Music and AI project, Fall 2026</p>
    </div>
</template>

<script setup lang="ts">
defineProps<{
    title: string
    description: string
}>()
</script>
<style scoped>
.header-container {
    text-align: center;
    padding: 60px 20px;
    background: linear-gradient(120deg, #1a365d, #5a2727);
    color: white;
}

.title {
    font-size: 36px;
    font-weight: 600;
    margin: 0 0 16px 0;
    color: rgba(255, 255, 255, 0.95);
}

.subtitle {
    font-size: 18px;
    color: rgba(255, 255, 255, 0.7);
    margin: 0 0 24px 0;
}

.links {
    display: flex;
    justify-content: center;
    gap: 16px;
}

.link {
    color: white;
    text-decoration: none;
    padding: 8px 16px;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 6px;
    font-size: 18px;
    transition: all 0.2s ease;
    background: #ffffff20;
}

.link:hover {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.5);
}
</style>


