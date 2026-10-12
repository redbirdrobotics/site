<script setup>
import { ref } from 'vue'
import contentData from '../assets/content/leadership.json'

const content = ref(contentData)

const email = (address) => {
    return `mailto:${address}`
}

</script>

<template>
    <div>
        <h1 id="leadershipheader">Leadership</h1>
        <div class="person">
            <h1>President</h1>
            <p>{{content.president.name}}</p>
            <a v-bind:href=email(content.president.email)>{{content.president.email}}</a>
        </div>
        <div class="person">
            <h1>Vice President</h1>
            <p>{{content.vicePresident.name}}</p>
            <a v-bind:href=email(content.vicePresident.email)>{{content.vicePresident.email}}</a>
        </div>
        <div class="person">
            <h1>Secretary</h1>
            <p>{{content.secretary.name}}</p>
            <a v-bind:href=email(content.secretary.email)>{{content.secretary.email}}</a>
        </div>
        <div class="person">
            <h1>Treasurer</h1>
            <p>{{content.treasurer.name}}</p>
            <a v-bind:href=email(content.treasurer.email)>{{content.treasurer.email}}</a>
        </div>
        <div class="person" v-for="captain in content.captains" :key="captain.email">
            <h1>Captain</h1>
            <p>{{captain.name}}</p>
            <p>{{ captain.position }}</p>
            <a v-bind:href=email(captain.email)>{{captain.email}}</a>
        </div>
    </div>
</template>

<style scoped>
@import "tailwindcss";

#leadershipheader {
    @apply text-4xl font-bold my-4 text-center;
}
.person {
    @apply flex flex-col items-center bg-gray-100 p-4 m-4 rounded-lg shadow-md text-center;
}
</style>