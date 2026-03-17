<script lang="ts">
    export let params: { id: number };
    $: id = params.id
</script>

<div>
    Binder {id}
</div>