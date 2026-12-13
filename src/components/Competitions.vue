<script setup>
import { ref } from 'vue'
import contentData from '../assets/content/competitions.json'
import { compileTemplate } from 'vue/compiler-sfc';

const competitions = ref(contentData.competitions)
</script>

<template>
    <section id="teams">
        <h1 id="competitionsheader">Competition Teams</h1>
        <div class="teams">
            <div class="competition" v-for="competition in competitions" :key="competition.name">
                <h2>{{ competition.name }}</h2>
                <p>{{ competition.description }}</p>
                <p>{{ competition.dates }}</p>
                <p>{{ competition.captain }}</p>
            </div>
        </div>
    </section>
</template>

<style scoped>
@import "tailwindcss";
#competitionsheader {
    @apply text-4xl font-bold my-4 text-center;
}
.teams {
    @apply flex flex-col items-center;
}
.competition {
    @apply flex flex-col items-center bg-gray-100 p-4 m-4 rounded-lg shadow-md text-center;
}
</style>