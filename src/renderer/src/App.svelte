<script lang="ts">
    import Versions from "./routes/Versions.svelte";
    import Information from "./routes/Information.svelte";
    import Home from "./routes/Home.svelte";
    import Binder from "./routes/Binder.svelte";
    import Router, { link } from "svelte-spa-router"

    const routes = {
        "/": Home,
        "/version": Versions,
        "/information": Information,
        "/binder/:id": Binder
    }
</script>

<main>
    <nav class="flex flex-row gap-2">
        <a class="text-white" href="#/">Home</a>
        <a class="text-white" href="/version" use:link>Version</a>
        <a class="text-white" href="/information" use:link>Information</a>
        <a class="text-white" href="/binder/10" use:link>Binder 10</a>
        <a class="text-white" href="/binder/20" use:link>Binder 20</a>
        <a class="text-white" href="/binder/30" use:link>Binder 30</a>
    </nav>
    <Router {routes}/>
</main>
