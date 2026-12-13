<script setup>
import { ref } from 'vue'
import contentData from '../assets/content/outreach.json'

const content = ref(contentData)
</script>
<template>
    <section id="outreach">
        <div>
            <h1 id="outreachheader">Outreach</h1>
            <div>
                <h1>Workshops</h1>
                <div v-for="workshop in content.workshops" :key="workshop.name" class="workshops">
                    <h2>{{ workshop.name }}</h2>
                    <p>{{ workshop.description }}</p>
                    <p>Dates: {{ workshop.dates.join(', ') }}</p>
                </div>
            </div>
            <div>
                <h1>Projects</h1>
                <div v-for="project in content.projects" :key="project.name" class="projects">
                    <h2>{{ project.name }}</h2>
                    <p>{{ project.description }}</p>
                    <p>{{ project.contact }}</p>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
@import "tailwindcss";
#outreachheader {
    @apply text-4xl font-bold my-4 text-center;
}

h1 {
    @apply text-2xl font-bold my-4 text-center;
}

.workshops {
    @apply flex flex-col items-center bg-gray-100 p-4 m-4 rounded-lg shadow-md text-center;
}
.projects {
    @apply flex flex-col items-center bg-gray-100 p-4 m-4 rounded-lg shadow-md text-center;
}
</style>