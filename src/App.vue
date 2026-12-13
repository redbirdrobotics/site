<script setup>
import Teams from './components/Competitions.vue'
import Outreach from './components/Outreach.vue'
import Leadership from './components/Leadership.vue'
import About from './components/About.vue'
</script>

<template>
	<nav>
		<a href="#teams">Teams</a>
		<a href="#outreach">Outreach</a>
		<a href="#leadership">Leadership</a>
		<a href="#about">About</a>
	</nav>
	<header>
		<h1>Redbird Robotics</h1>
		<h1>Speed School of Engineering</h1>
	</header>

	<body>
		<Teams id="teams"/>
		<Outreach id="outreach"/>
		<Leadership id="leadership"/>
		<About id="about"/>
	</body>

	<footer>
		<a href="https://discord.gg/j6ruQrkeXN" target="_blank">Discord</a>
		<a href="https://www.instagram.com/redbirdrobotics/" target="_blank">Instagram</a>
	</footer>
</template>

<style scoped>
@import "tailwindcss";
:global(html) {
	scroll-padding-top: 60px;
}

nav {
	@apply flex sticky top-0 justify-center gap-4 bg-red-500 text-white py-2;
}
nav a {
	@apply text-white no-underline hover:underline;
}

header {
	@apply text-center my-8;
}
header h1 {
	@apply text-4xl font-bold;
}

footer {
	@apply flex justify-center gap-4 bg-gray-800 text-white py-2;
}
footer a {
	@apply text-white no-underline hover:underline;
}
</style>