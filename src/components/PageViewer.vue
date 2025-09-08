<template>
    <div id="content" class="homePage container mt-5">
        <h1>{{ pages[activePage].pageTitle }}</h1>
        <p>{{ pages[activePage].content }}</p>
    </div>
</template>

<script>
export default {
    name: "PageViewer",
    props: {
        activePage: Number,
        pages: Array
    }
};
</script>

<style scoped>
#content {
    font-family: Verdana, Geneva, Tahoma, sans-serif;
    font-style: oblique;
    height: 50%;
    text-transform: inherit;
}
</style>
