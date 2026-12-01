<script>
    import { onMount } from 'svelte';

    let matrix = $state([
        [1, 0, 0, 0],
        [0, 1, 0, 0],
        [0, 0, 1, 0],
        [0, 0, 0, 1],
    ]);

    let optionsModalOpen = $state(false);
    let presetsModalOpen = $state(false);
    let presetName = $state('');
    let presets = $state([]);
    let frame = $state(null);
    let bounds = $state(null);
    let interaction = $state(null);
    const presetsKey = 'slm-matrix-generator-presets';
    const boundsKey = 'slm-matrix-generator-bounds';

    onMount(() => {
        try {
            const saved = JSON.parse(localStorage.getItem(boundsKey) ?? 'null');
            if (saved && ['x', 'y', 'width', 'height'].every((key) => Number.isFinite(saved[key])) && saved.width >= 40 && saved.height >= 40) {
                bounds = { x: saved.x, y: saved.y, width: saved.width, height: saved.height };
            }
        } catch {
            // Ignore malformed or unavailable saved bounds and keep the centered default.
        }
    });

    function saveBounds(nextBounds) {
        try {
            localStorage.setItem(boundsKey, JSON.stringify(nextBounds));
        } catch (error) {
            console.error('Could not save matrix position and size to localStorage.', error);
        }
    }

    function resizeMatrix(rows, columns) {
        const rowCount = Math.max(1, Math.min(128, Math.floor(rows)));
        const columnCount = Math.max(1, Math.min(128, Math.floor(columns)));
        matrix = Array.from({ length: rowCount }, (_, r) =>
            Array.from({ length: columnCount }, (_, c) => matrix[r]?.[c] ?? 0)
        );
    }

    function loadPresets() {
        try {
            const saved = JSON.parse(localStorage.getItem(presetsKey) ?? '[]');
            presets = Array.isArray(saved) ? saved.filter((preset) =>
                typeof preset.name === 'string' && Array.isArray(preset.matrix)
            ) : [];
        } catch {
            presets = [];
        }
    }

    function openPresets() {
        loadPresets();
        presetsModalOpen = true;
    }

    function savePreset() {
        const name = presetName.trim() || `Preset ${presets.length + 1}`;
        const preset = { id: crypto.randomUUID(), name, matrix: matrix.map((row) => row.map(Number)) };
        presets = [...presets, preset];
        try {
            localStorage.setItem(presetsKey, JSON.stringify(presets));
        } catch (error) {
            presets = presets.filter((item) => item.id !== preset.id);
            console.error('Could not save matrix preset to localStorage.', error);
            return;
        }
        presetName = '';
    }

    function selectPreset(preset) {
        matrix = preset.matrix.map((row) => row.map(Number));
        presetsModalOpen = false;
    }

    function deletePreset(event, id) {
        event.stopPropagation();
        presets = presets.filter((preset) => preset.id !== id);
        try {
            localStorage.setItem(presetsKey, JSON.stringify(presets));
        } catch (error) {
            console.error('Could not update matrix presets in localStorage.', error);
        }
    }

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
            const minSize = 40;
            let { x, y, width, height } = interaction;
            const edges = interaction.mode;

            if (edges.includes('e')) width = Math.max(minSize, interaction.width + dx);
            if (edges.includes('s')) height = Math.max(minSize, interaction.height + dy);
            if (edges.includes('w')) {
                width = Math.max(minSize, interaction.width - dx);
                x = interaction.x + interaction.width - width;
            }
            if (edges.includes('n')) {
                height = Math.max(minSize, interaction.height - dy);
                y = interaction.y + interaction.height - height;
            }
            bounds = { ...bounds, x, y, width, height };
        }
        saveBounds(bounds);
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
    {#each ['n', 's', 'e', 'w', 'nw', 'ne', 'sw', 'se'] as edge}
        <div
            class="resizeHandle {edge}"
            aria-label="Resize matrix from {edge} edge"
            onpointerdown={(event) => { event.stopPropagation(); startInteraction(event, edge); }}
        ></div>
    {/each}
</div>

{#if optionsModalOpen}
    <!-- svelte-ignore a11y_click_events_have_key_events -->
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div class="greywall" onclick={() => { optionsModalOpen = false; }}></div>
    <div class="modal">
        <header>
            <h2>Matrix options</h2>
            <button class="closeButton" aria-label="Close options" onclick={() => { optionsModalOpen = false; }}>×</button>
        </header>
        <div class="matrixDimensions">
            <label>Rows
                <button aria-label="Remove row" disabled={matrix.length <= 1} onclick={() => resizeMatrix(matrix.length - 1, matrix[0].length)}>−</button>
                <span>{matrix.length}</span>
                <button aria-label="Add row" disabled={matrix.length >= 128} onclick={() => resizeMatrix(matrix.length + 1, matrix[0].length)}>+</button>
            </label>
            <label>Columns
                <button aria-label="Remove column" disabled={matrix[0].length <= 1} onclick={() => resizeMatrix(matrix.length, matrix[0].length - 1)}>−</button>
                <span>{matrix[0].length}</span>
                <button aria-label="Add column" disabled={matrix[0].length >= 128} onclick={() => resizeMatrix(matrix.length, matrix[0].length + 1)}>+</button>
            </label>
        </div>
        {#each matrix as row, r}
            {#each row as cell, c}
                <input type="number" step="0.01" min={0} max={1} bind:value={matrix[r][c]}
                    style:width="4rem" style:border="1px solid #484848" style:padding="2px 4px"
                    style:border-top-width={r === 0 ? "2px" : null} style:border-bottom-width={r === matrix?.length - 1 ? "2px" : null}
                    style:border-left-width={c === 0 ? "2px" : null} style:border-right-width={c === matrix?.[0]?.length - 1 ? "2px" : null} />
            {/each}
            <br />
        {/each}
    </div>
{/if}

{#if presetsModalOpen}
    <!-- svelte-ignore a11y_click_events_have_key_events -->
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div class="greywall" onclick={() => { presetsModalOpen = false; }}></div>
    <section class="modal" aria-label="Matrix presets">
        <header>
            <h2>Matrix presets</h2>
            <button class="closeButton" onclick={() => { presetsModalOpen = false; }}>×</button>
        </header>
        <form onsubmit={(event) => { event.preventDefault(); savePreset(); }}>
            <input aria-label="Preset name" placeholder="Preset name (optional)" bind:value={presetName} />
            <button type="submit">Save current matrix</button>
        </form>
        <div class="presetList">
            {#each presets as preset (preset.id)}
                <div class="presetCard">
                    <button class="presetLoad" onclick={() => selectPreset(preset)} aria-label="Load {preset.name}">
                        <span class="thumbnail" aria-hidden="true">
                            {#each preset.matrix as row}
                                <span class="thumbnailRow">
                                    {#each row as cell}
                                        <span class="thumbnailCell" style:background-color="hsl(0deg, 0%, {Number(cell) * 100}%)"></span>
                                    {/each}
                                </span>
                            {/each}
                        </span>
                        <span class="presetName">{preset.name}</span>
                        <span class="presetSize">{preset.matrix.length} × {preset.matrix[0]?.length ?? 0}</span>
                    </button>
                    <button class="deletePreset" aria-label="Delete {preset.name}" onclick={(event) => deletePreset(event, preset.id)}>×</button>
                </div>
            {:else}
                <p class="emptyPresets">No saved presets yet.</p>
            {/each}
        </div>
    </section>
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
    else if (e.key.toLowerCase() === 's' && !e.repeat && !e.ctrlKey && !e.metaKey && !e.altKey) {
        if (e.target instanceof HTMLElement && (e.target.isContentEditable || ['INPUT', 'TEXTAREA', 'SELECT'].includes(e.target.tagName))) return;
        e.preventDefault();
        if (!presetsModalOpen) openPresets();
        else presetsModalOpen = false;
    }

    if (e.key.includes('Arrow')) {
        const rect = frame.getBoundingClientRect();
        if (!bounds) {
            bounds = { x: rect.left, y: rect.top, width: rect.width, height: rect.height };
        }
        if (e.key === 'ArrowDown') {
            bounds.y++;
        }
        if (e.key === 'ArrowUp') {
            bounds.y--;
        }
        if (e.key === 'ArrowLeft') {
            bounds.x--;
        }
        if (e.key === 'ArrowRight') {
            bounds.x++;
        }
        saveBounds(bounds);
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
        z-index: 1;
        touch-action: none;
        background: #4b9cff;
        box-sizing: border-box;
        opacity: 0;
        transition: opacity 120ms ease;
    }

    .resizeHandle:hover,
    .resizeHandle:focus-visible {
        opacity: 0.6;
    }

    .resizeHandle.n, .resizeHandle.s {
        left: 9px;
        right: 9px;
        height: 12px;
        cursor: ns-resize;
    }

    .resizeHandle.n { top: -6px; }
    .resizeHandle.s { bottom: -6px; }

    .resizeHandle.e, .resizeHandle.w {
        top: 9px;
        bottom: 9px;
        width: 12px;
        cursor: ew-resize;
    }

    .resizeHandle.e { right: -6px; }
    .resizeHandle.w { left: -6px; }

    .resizeHandle.nw, .resizeHandle.ne, .resizeHandle.sw, .resizeHandle.se {
        width: 18px;
        height: 18px;
    }

    .resizeHandle.nw { top: -9px; left: -9px; cursor: nwse-resize; }
    .resizeHandle.ne { top: -9px; right: -9px; cursor: nesw-resize; }
    .resizeHandle.sw { bottom: -9px; left: -9px; cursor: nesw-resize; }
    .resizeHandle.se { bottom: -9px; right: -9px; cursor: nwse-resize; }

    .modal {
        position: fixed;
        z-index: 2;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: min(540px, calc(100vw - 32px));
        max-height: min(80vh, 680px);
        overflow: auto;
        padding: 20px;
        box-sizing: border-box;
        background: #242424;
        color: #ddd;
        font: 14px system-ui, sans-serif;
        box-shadow: 0 12px 40px #0009;
    }

    .modal header, .modal form {
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .modal header { justify-content: space-between; margin-bottom: 16px; }
    .modal h2 { margin: 0; font-size: 18px; }
    .modal input { min-width: 0; padding: 9px; }
    .modal form input { flex: 1; }
    .modal button { color: #eee; background: #3b3b3b; border: 1px solid #606060; padding: 9px 12px; cursor: pointer; }
    .modal button:hover { background: #505050; }
    .modal button:disabled { opacity: 0.45; cursor: default; }
    .closeButton { font-size: 20px; line-height: 1; }

    .modal form {
        margin-bottom: 16px;
    }

    .matrixDimensions {
        display: flex;
        gap: 20px;
        margin-bottom: 16px;
        font: 14px system-ui, sans-serif;
    }

    .matrixDimensions label {
        display: flex;
        align-items: center;
        gap: 8px;
    }

    .matrixDimensions button {
        width: 28px;
        height: 28px;
        padding: 0;
    }

    .presetList { display: grid; grid-template-columns: repeat(auto-fill, minmax(145px, 1fr)); gap: 10px; margin-top: 18px; }
    .presetCard { position: relative; min-height: 132px; }
    .presetLoad { width: 100%; height: 100%; min-height: 132px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; }
    .thumbnail { display: flex; width: 64px; height: 64px; flex-direction: column; }
    .thumbnailRow { display: flex; flex: 1; }
    .thumbnailCell { flex: 1; border: 1px solid #666; }
    .presetName { max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .presetSize { color: #aaa; font-size: 11px; }
    .deletePreset { position: absolute; top: 2px; right: 2px; padding: 2px 7px; color: #bbb; font-size: 18px; cursor: pointer; }
    .emptyPresets { grid-column: 1 / -1; color: #aaa; text-align: center; }

    .greywall {
        position: fixed;
        top: 0; left: 0; right: 0; bottom: 0;
        background-color: grey;
        opacity: 0.6;
    }
</style>
