<template>
    <nav class="navbar navbar-expand-lg" :class="modes">
        <div class="container-fluid">
            <a class="navbar-brand" href="index.html">vueApp</a>
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                <li v-for="(page, index) in pages" class="nav-item" :key="index">
                    <a class="nav-link" :class="{ active: activePage === index }" aria-current="page"
                        :href="page.link.url" :title="`This link goes to ${page.link.text} page`"
                        @click.prevent="$emit('update:activePage', index)">
                        {{ page.link.text }}
                    </a>
                </li>
            </ul>

            <form class="d-flex">
                <button class="btn custom-btn" @click.prevent="$emit('toggleDarkMode')">
                    {{ darkMode ? '☼' : '☽' }}
                </button>
            </form>
        </div>
    </nav>
</template>

<script>
export default {
    name: "AppNavbar",
    props: {
        darkMode: Boolean,
        pages: Array,
        activePage: Number
    },
    computed: {
        modes() {
            return {
                'navbar-dark': this.darkMode,
                'bg-dark': this.darkMode,
                'navbar-light': !this.darkMode,
                'bg-light': !this.darkMode
            }
        }
    }
};
</script>

<style scoped>
.navbar-brand {
    transition: 0.3s ease;
}

.navbar-brand:hover {
    color: rgb(92, 252, 238) !important;
}

.nav-link:hover {
    color: aquamarine !important;
}

.custom-btn {
    background-color: dimgray;
    margin: 5px;
    border-radius: 3px;
    transition: 0.3s ease;
}

.custom-btn:hover {
    background-color: gray;
}
</style>
