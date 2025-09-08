<template>
    <div id="app">
        <Navbar :darkMode="darkMode" :pages="pages" :activePage="activePage" @toggleDarkMode="darkMode = !darkMode"
            @update:activePage="activePage = $event" />

        <PageViewer :activePage="activePage" :pages="pages" />
    </div>
</template>

<script>
import Navbar from "./components/Navbar.vue";
import PageViewer from "./components/PageViewer.vue";

export default {
    name: "App",
    components: { Navbar, PageViewer },
    data() {
        return {
            darkMode: true,
            activePage: 0,
            pages: [
                {
                    link: { url: 'index.html' },
                    pageTitle: 'This is a vueApp',
                    content: `Welcome to the Official page of 'vueApp'`
                },
                {
                    link: { text: 'Home', url: 'home.html' },
                    pageTitle: 'Home Page',
                    content: 'This is an Home Page'
                },
                {
                    link: { text: 'About', url: 'about.html' },
                    pageTitle: 'About Us',
                    content: 'This is an About page'
                },
                {
                    link: { text: 'Contact', url: 'contact.html' },
                    pageTitle: 'Contact Us',
                    content: 'This is a Contact page'
                }
            ]
        };
    }
};
</script>
