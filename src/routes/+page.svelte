<script>
    let matrix = $state([
        [1, 0, 0, 0],
        [0, 1, 0, 0],
        [0, 0, 1, 0],
        [0, 0, 0, 1],
    ]);

    let optionsModalOpen = $state(false);
    let frame = $state(null);
    let bounds = $state(null);
    let interaction = $state(null);

    function startInteraction(event, mode) {
        if (event.button !== 0) return;
        const rect = frame.getBoundingClientRect();
        if (!bounds) {
            bounds = { x: rect.left, y: rect.top, width: rect.width, height: rect.height };
        }
        interaction = {
            mode,
            pointerX: event.clientX,
            pointerY: event.clientY,
            x: rect.left,
            y: rect.top,
            width: rect.width,
            height: rect.height,
        };
        event.currentTarget.setPointerCapture(event.pointerId);
        event.preventDefault();
    }

    function moveInteraction(event) {
        if (!interaction) return;
        const dx = event.clientX - interaction.pointerX;
        const dy = event.clientY - interaction.pointerY;
        if (interaction.mode === 'drag') {
            bounds = { ...bounds, x: interaction.x + dx, y: interaction.y + dy };
        } else {
            bounds = {
                ...bounds,
                width: Math.max(40, interaction.width + dx),
                height: Math.max(40, interaction.height + dy),
            };
        }
    }
</script>

<div
    class="matrixFrame"
    bind:this={frame}
    style:left={bounds ? `${bounds.x}px` : undefined}
    style:top={bounds ? `${bounds.y}px` : undefined}
    style:width={bounds ? `${bounds.width}px` : undefined}
    style:height={bounds ? `${bounds.height}px` : undefined}
    style:transform={bounds ? 'none' : undefined}
    onpointermove={moveInteraction}
    onpointerup={() => interaction = null}
    onpointercancel={() => interaction = null}
>
    <table id="matrixTable" onpointerdown={(event) => startInteraction(event, 'drag')}>
        <tbody>
            {#each matrix as row}
                <tr>
                    {#each row as cell}
                        <td style:background-color="hsl(0deg, 0%, {cell * 100}%)"></td>
                    {/each}
                </tr>
            {/each}
        </tbody>
    </table>
    <div class="resizeHandle" aria-label="Resize matrix" onpointerdown={(event) => { event.stopPropagation(); startInteraction(event, 'resize'); }}></div>
</div>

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

    .matrixFrame {
        width: 70vmin;
        height: 70vmin;
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        touch-action: none;
        user-select: none;
    }

    #matrixTable {
        width: 100%;
        height: 100%;
        table-layout: fixed;
        border-collapse: collapse;
        cursor: move;
    }

    #matrixTable td {
        padding: 0;
    }

    .resizeHandle {
        position: absolute;
        right: 0;
        bottom: 0;
        width: 18px;
        height: 18px;
        cursor: nwse-resize;
        touch-action: none;
        background: #4b9cff;
        border: 2px solid white;
        box-sizing: border-box;
        opacity: 0;
        transition: opacity 120ms ease;
    }

    .matrixFrame:hover .resizeHandle,
    .resizeHandle:focus-visible {
        opacity: 1;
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
