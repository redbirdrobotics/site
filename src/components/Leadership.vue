<script setup>
import { devtools, ref } from 'vue'
import contentData from '../assets/content/leadership.json'

const content = ref(contentData)

const email = (address) => {
    return `mailto:${address}`
}

</script>

<!-- This page may need to be renamed to like e-suite or something depending on the how we reference it -->

<template>
    <section id="leadership">
        <h1 id="leadershipheader">Leadership</h1>
        <div class="mx-50">
            <div class="person" v-if="content.president">
                <div class="person-info">
                    <h1>President</h1>
                    <p>{{content.president.name}}</p>
                    <p>{{ content.president.major }}</p>
                    <p>{{ content.president.year }}</p>
                    <a v-bind:href=email(content.president.email)>{{content.president.email}}</a>
                </div>
                <div class="person-photo">
                    <img v-bind:src="`/src/assets/images/${content.president.photo}`" alt="President Photo" class="object-cover">
                </div>
            </div>

            <div class="person" v-if="content.vicePresident">
                <div class="person-info">
                    <h1>Vice President</h1>
                    <p>{{content.vicePresident.name}}</p>
                    <p>{{ content.vicePresident.major }}</p>
                    <p>{{ content.vicePresident.year }}</p>
                    <a v-bind:href=email(content.vicePresident.email)>{{content.vicePresident.email}}</a>
                </div>
                <div class="person-photo">
                    <img v-bind:src="`/src/assets/images/${content.vicePresident.photo}`" alt="Vice President Photo" class="object-cover">
                </div>
            </div>

            <div class="person" v-if="content.secretary">
                <div class="person-info">
                    <h1>Secretary</h1>
                    <p>{{content.secretary.name}}</p>
                    <p>{{ content.secretary.major }}</p>
                    <p>{{ content.secretary.year }}</p>
                    <a v-bind:href=email(content.secretary.email)>{{content.secretary.email}}</a>
                </div>
                <div class="person-photo">
                    <img v-bind:src="`/src/assets/images/${content.secretary.photo}`" alt="Secretary Photo" class="object-cover">
                </div>
            </div>

            <div class="person" v-if="content.treasurer">
                <div class="person-info">
                    <h1>Treasurer</h1>
                    <p>{{content.treasurer.name}}</p>
                    <p>{{ content.treasurer.major }}</p>
                    <p>{{ content.treasurer.year }}</p>
                    <a v-bind:href=email(content.treasurer.email)>{{content.treasurer.email}}</a>
                </div>
                <div class="person-photo">
                    <img v-bind:src="`/src/assets/images/${content.treasurer.photo}`" alt="Treasurer Photo" class="object-cover">
                </div>
            </div>

            <div class="person" v-for="captain in content.captains" :key="captain.email">
                <div class="person-info">
                    <h1>Captain</h1>
                    <p>{{captain.name}}</p>
                    <p>{{ captain.position }}</p>
                    <p>{{ captain.major }}</p>
                    <p>{{ captain.year }}</p>
                    <a v-bind:href=email(captain.email)>{{captain.email}}</a>
                </div>
                <div class="person-photo">
                    <img v-bind:src="`/src/assets/images/${captain.photo}`" alt="Captain Photo" class="object-cover">
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
@import "tailwindcss";

#leadershipheader {
    @apply text-4xl font-bold my-4 text-center;
}
.person {
    @apply flex bg-gray-100 m-4;
}
.person-info {
    @apply flex-1 items-center m-4 text-center;
}
.person-photo {
    @apply flex-1;
}
</style>