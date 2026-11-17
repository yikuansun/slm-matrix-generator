<script>
    let matrix = $state([
        [1, 0, 0, 0],
        [0, 1, 0, 0],
        [0, 0, 1, 0],
        [0, 0, 0, 1],
    ]);
</script>

<table>
    <tbody>
        {#each matrix as row}
            <tr>
                {#each row as cell}
                    <td style:background-color="hsl(0deg, 0%, {cell * 100}%)">

                    </td>
                {/each}
            </tr>
        {/each}
    </tbody>
</table>

<svelte:window onkeydown={(e) => {
    if (e.key === 'f') {
        if (!document.fullscreenElement)
            document.body.requestFullscreen();
        else document.exitFullscreen();
    }
}} />

<style>
    :global(body) {
        margin: 0;
        width: 100vw;
        height: 100vh;
    }

    table {
        width: 100%;
        height: 100%;
        table-layout: fixed;
    }
</style>