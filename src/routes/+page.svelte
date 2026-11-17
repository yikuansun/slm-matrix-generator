<script>
    let matrix = $state([
        [1, 0, 0, 0],
        [0, 1, 0, 0],
        [0, 0, 1, 0],
        [0, 0, 0, 1],
    ]);

    let optionsModalOpen = $state(false);
</script>

<table id="matrixTable">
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

{#if optionsModalOpen}
    <!-- svelte-ignore a11y_click_events_have_key_events -->
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div class="greywall" onclick={() => { optionsModalOpen = false; }}></div>
    <div class="modal">
        {#each matrix as row, r}
            {#each row as cell, c}
                <input type="number" step="0.01" min={0} max={1} bind:value={matrix[r][c]}
                    style:width="4rem" style:border="2px solid #484848" style:padding="2px" />
            {/each}
            <br />
        {/each}
    </div>
{/if}

<svelte:window onkeydown={(e) => {
    if (e.key === 'f') {
        if (!document.fullscreenElement)
            document.body.requestFullscreen();
        else document.exitFullscreen();
    }
    else if (e.key === 'm' && !e.repeat) {
        optionsModalOpen = !optionsModalOpen;
    }
}} />

<style>
    :global(body) {
        margin: 0;
        width: 100vw;
        height: 100vh;
        background: black;
    }

    #matrixTable {
        width: 70vmin;
        height: 70vmin;
        table-layout: fixed;
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
    }

    .modal {
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background-color: #242424;
        color: #DDDDDD;
        padding: 20px;
        box-sizing: border-box;
    }

    .greywall {
        position: fixed;
        top: 0; left: 0; right: 0; bottom: 0;
        background-color: grey;
        opacity: 0.6;
    }
</style>