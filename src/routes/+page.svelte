<script>
  // ─── State ────────────────────────────────────────────────────────────────
  let files       = [];
  let processing  = false;
  let dragover    = false;

  // Dossier cible sélectionné via File System Access API
  let targetDirHandle = null; // DirectoryHandle | null
  let targetDirName   = '';

  const MAX_SIZE_BYTES = 4 * 1024 * 1024;

  // L'API est dispo dans Chrome/Edge mais pas Firefox
  const FSA_SUPPORTED = typeof window !== 'undefined' && 'showDirectoryPicker' in window;

  // ─── Helpers ──────────────────────────────────────────────────────────────
  function formatSize(bytes) {
    if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(0) + ' Ko';
    return (bytes / (1024 * 1024)).toFixed(2) + ' Mo';
  }

  function savedPercent(original, final) {
    return Math.round(((original - final) / original) * 100);
  }

  // ─── Sélection du dossier cible ───────────────────────────────────────────
  async function pickTargetFolder() {
    try {
      const handle = await window.showDirectoryPicker({ mode: 'readwrite' });
      targetDirHandle = handle;
      targetDirName   = handle.name;
    } catch (e) {
      // L'utilisateur a annulé
    }
  }

  function clearFolder() {
    targetDirHandle = null;
    targetDirName   = '';
  }

  // ─── File handling ────────────────────────────────────────────────────────
  function handleDrop(e) {
    e.preventDefault();
    dragover = false;
    const dropped = Array.from(e.dataTransfer.files).filter(f => f.type.startsWith('image/'));
    addFiles(dropped);
  }

  function handleFileInput(e) {
    addFiles(Array.from(e.target.files));
    e.target.value = '';
  }

  function addFiles(newFiles) {
    const toAdd = newFiles.map(file => ({
      id:           Math.random().toString(36).slice(2),
      file,
      name:         file.name,
      originalSize: file.size,
      status:       'pending', // pending | processing | done | ok | saved | error
      result:       null,
      finalSize:    null,
      preview:      URL.createObjectURL(file),
      savedPath:    null,
    }));
    files = [...files, ...toAdd];
  }

  function removeFile(id) {
    files = files.filter(f => f.id !== id);
  }

  function reset() { files = []; }

  // ─── Compression ─────────────────────────────────────────────────────────
  async function compressOne(fileObj) {
    if (fileObj.file.size <= MAX_SIZE_BYTES) {
      return { ...fileObj, status: 'ok', result: fileObj.file, finalSize: fileObj.file.size };
    }

    return new Promise((resolve) => {
      const img = new Image();
      const url = URL.createObjectURL(fileObj.file);

      img.onload = () => {
        URL.revokeObjectURL(url);
        const canvas = document.createElement('canvas');

        const tryCompress = (quality, scale) => {
          canvas.width  = Math.round(img.width  * scale);
          canvas.height = Math.round(img.height * scale);
          canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);

          canvas.toBlob((blob) => {
            if (blob.size <= MAX_SIZE_BYTES || quality <= 0.15) {
              // Garde le nom original mais assure l'extension .jpg
              const outputName = fileObj.name.replace(/\.[^.]+$/, '.jpg');
              const resultFile = new File([blob], outputName, { type: 'image/jpeg' });
              resolve({ ...fileObj, status: 'done', result: resultFile, finalSize: blob.size });
            } else if (quality > 0.25) {
              tryCompress(quality - 0.1, scale);
            } else {
              tryCompress(0.2, Math.max(scale - 0.1, 0.2));
            }
          }, 'image/jpeg', quality);
        };

        tryCompress(0.85, 1);
      };

      img.src = url;
    });
  }

  // ─── Sauvegarde dans le dossier cible ────────────────────────────────────
  /**
   * Écrit fileObj.result dans targetDirHandle sous fileObj.result.name.
   * Si le fichier existe déjà, il est écrasé.
   */
  async function saveToFolder(fileObj) {
    if (!targetDirHandle || !fileObj.result) return fileObj;
    try {
      const fileHandle = await targetDirHandle.getFileHandle(fileObj.result.name, { create: true });
      const writable   = await fileHandle.createWritable();
      await writable.write(fileObj.result);
      await writable.close();
      return { ...fileObj, status: 'saved', savedPath: `${targetDirName}/${fileObj.result.name}` };
    } catch (err) {
      console.error('Erreur écriture fichier :', err);
      return { ...fileObj, status: 'error' };
    }
  }

  // ─── Pipeline principal ───────────────────────────────────────────────────
  async function compressAll() {
    processing = true;

    for (let i = 0; i < files.length; i++) {
      if (files[i].status !== 'pending') continue;

      // 1. Marquer "en cours"
      files[i] = { ...files[i], status: 'processing' };
      files = [...files];

      // 2. Compresser
      let result = await compressOne(files[i]);

      // 3. Sauvegarder dans le dossier cible si défini
      if (targetDirHandle && (result.status === 'done' || result.status === 'ok')) {
        result = await saveToFolder(result);
      }

      files[i] = result;
      files = [...files];
    }

    processing = false;
  }

  // ─── Fallback : téléchargement classique ─────────────────────────────────
  function downloadFile(f) {
    const url = URL.createObjectURL(f.result);
    const a   = document.createElement('a');
    a.href     = url;
    a.download = f.result.name ?? f.name;
    a.click();
    URL.revokeObjectURL(url);
  }

  function downloadAll() {
    files
      .filter(f => f.status === 'done' || f.status === 'ok')
      .forEach((f, i) => setTimeout(() => downloadFile(f), i * 80));
  }

  // ─── Derived ──────────────────────────────────────────────────────────────
  $: pendingCount = files.filter(f => f.status === 'pending').length;
  $: doneCount    = files.filter(f => ['done', 'ok', 'saved'].includes(f.status)).length;
  $: savedCount   = files.filter(f => f.status === 'saved').length;
  $: totalSaved   = files.reduce((acc, f) => {
    if (['done', 'saved'].includes(f.status) && f.finalSize)
      return acc + (f.originalSize - f.finalSize);
    return acc;
  }, 0);
</script>

<svelte:head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800;900&display=swap" rel="stylesheet" />
</svelte:head>

<div class="min-h-screen bg-stone-950 text-stone-100 font-mono">

  <!-- ── Header ── -->
  <header class="px-4 pt-8 pb-4 sm:px-8 sm:pt-12 max-w-3xl mx-auto">
    <div class="flex items-center gap-3 mb-1">
      <div class="w-9 h-9 rounded-lg bg-amber-500 flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 text-stone-950" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M1 5.25A2.25 2.25 0 013.25 3h13.5A2.25 2.25 0 0119 5.25v9.5A2.25 2.25 0 0116.75 17H3.25A2.25 2.25 0 011 14.75v-9.5zm1.5 5.81v3.69c0 .414.336.75.75.75h13.5a.75.75 0 00.75-.75v-2.69l-2.22-2.219a.75.75 0 00-1.06 0l-1.91 1.909-.48-.479a.75.75 0 00-1.06 0L6.53 11.06l-4.03-4.03v4.03zM5.25 7a1.75 1.75 0 100 3.5A1.75 1.75 0 005.25 7z" clip-rule="evenodd"/>
        </svg>
      </div>
      <h1 class="text-2xl sm:text-3xl font-black tracking-tight text-stone-50" style="font-family:'Syne',sans-serif">
        PhotoPress
      </h1>
    </div>
    <p class="text-xs text-stone-500 tracking-widest uppercase pl-12">
      Compression image · Cible &lt; 4 Mo
    </p>
  </header>

  <main class="px-4 pb-16 sm:px-8 max-w-3xl mx-auto space-y-4">

    <!-- ── Bandeau dossier cible ── -->
    {#if FSA_SUPPORTED}
      <div class="rounded-xl border transition-all duration-200
                  {targetDirHandle
                    ? 'bg-amber-950/30 border-amber-800/60'
                    : 'bg-stone-900 border-stone-800'}
                  px-4 py-3 flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">

        <div class="flex items-start gap-3">
          <!-- Icône dossier -->
          <div class="mt-0.5 w-8 h-8 rounded-lg flex items-center justify-center shrink-0
                      {targetDirHandle ? 'bg-amber-500/20 text-amber-400' : 'bg-stone-800 text-stone-500'}">
            <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round"
                    d="M3 7a2 2 0 012-2h4l2 2h8a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V7z"/>
            </svg>
          </div>

          <div>
            {#if targetDirHandle}
              <p class="text-sm font-bold text-amber-300" style="font-family:'Syne',sans-serif">
                Dossier cible : <span class="font-mono">{targetDirName}/</span>
              </p>
              <p class="text-xs text-amber-600 mt-0.5">
                Les fichiers compressés remplaceront les originaux dans ce dossier.
              </p>
            {:else}
              <p class="text-sm font-bold text-stone-300" style="font-family:'Syne',sans-serif">
                Dossier de sauvegarde
              </p>
              <p class="text-xs text-stone-500 mt-0.5">
                Sélectionnez le dossier où se trouvent vos photos — les fichiers compressés y seront écrits automatiquement.
              </p>
            {/if}
          </div>
        </div>

        <div class="flex gap-2 pl-11 sm:pl-0 shrink-0">
          {#if targetDirHandle}
            <button
              on:click={pickTargetFolder}
              class="text-xs text-amber-400 hover:text-amber-300 border border-amber-800/60
                     hover:border-amber-700 px-3 py-1.5 rounded-lg transition-colors"
            >
              Changer
            </button>
            <button
              on:click={clearFolder}
              class="text-xs text-stone-500 hover:text-red-400 border border-stone-800
                     hover:border-red-900/60 px-3 py-1.5 rounded-lg transition-colors"
            >
              Retirer
            </button>
          {:else}
            <button
              on:click={pickTargetFolder}
              class="flex items-center gap-1.5 text-xs font-bold
                     bg-stone-800 hover:bg-stone-700 text-stone-200
                     border border-stone-700 px-4 py-2 rounded-lg transition-colors"
            >
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round"
                      d="M3 7a2 2 0 012-2h4l2 2h8a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V7z"/>
              </svg>
              Choisir un dossier
            </button>
          {/if}
        </div>
      </div>
    {:else}
      <!-- Avertissement Firefox -->
      <div class="rounded-xl bg-stone-900 border border-stone-800 px-4 py-3 flex items-start gap-3">
        <svg class="w-4 h-4 text-amber-500 mt-0.5 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z"/>
        </svg>
        <p class="text-xs text-stone-500">
          <span class="text-amber-400 font-bold">Sauvegarde automatique non disponible</span> sur ce navigateur (Firefox).<br/>
          Utilisez Chrome ou Edge pour écrire directement dans un dossier. Le téléchargement classique reste disponible.
        </p>
      </div>
    {/if}

    <!-- ── Drop zone ── -->
    <!-- svelte-ignore a11y-no-static-element-interactions -->
    <div
      class="relative rounded-2xl border-2 border-dashed transition-all duration-200 cursor-pointer
             {dragover ? 'border-amber-400 bg-amber-950/30' : 'border-stone-700 bg-stone-900 hover:border-stone-500'}"
      on:dragover|preventDefault={() => dragover = true}
      on:dragleave={() => dragover = false}
      on:drop={handleDrop}
    >
      <label class="flex flex-col items-center gap-4 py-10 px-6 sm:py-12 cursor-pointer">
        <div class="w-14 h-14 rounded-full flex items-center justify-center transition-colors duration-200
                    {dragover ? 'bg-amber-900/50' : 'bg-stone-800'}">
          <svg class="w-7 h-7 transition-colors duration-200 {dragover ? 'text-amber-400' : 'text-stone-400'}"
               fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round"
                  d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5"/>
          </svg>
        </div>

        <div class="text-center">
          <p class="text-base sm:text-lg font-bold text-stone-200" style="font-family:'Syne',sans-serif">
            {dragover ? 'Relâchez pour ajouter' : 'Glissez vos photos ici'}
          </p>
          <p class="text-xs text-stone-500 mt-1">ou appuyez pour parcourir</p>
        </div>

        <span class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-400 active:bg-amber-600
                     text-stone-950 text-sm font-bold px-6 py-3 rounded-xl transition-colors duration-150 select-none">
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/>
          </svg>
          Ajouter des fichiers
        </span>

        <p class="text-xs text-stone-600 tracking-wider uppercase">JPEG · PNG · WEBP</p>
        <input type="file" accept="image/*" multiple on:change={handleFileInput} class="sr-only" />
      </label>
    </div>

    <!-- ── Toolbar ── -->
    {#if files.length > 0}
      <div class="rounded-xl bg-stone-900 px-4 py-3 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">

        <!-- Stats -->
        <div class="flex items-center flex-wrap gap-x-3 gap-y-1 text-xs text-stone-400">
          <span><span class="text-stone-200 font-bold">{files.length}</span> fichier{files.length > 1 ? 's' : ''}</span>
          {#if savedCount > 0}
            <span class="text-stone-700">·</span>
            <span class="text-amber-400 font-bold">{savedCount} remplacé{savedCount > 1 ? 's' : ''} ✓</span>
          {:else if doneCount > 0}
            <span class="text-stone-700">·</span>
            <span><span class="text-green-400 font-bold">{doneCount}</span> compressé{doneCount > 1 ? 's' : ''}</span>
          {/if}
          {#if totalSaved > 0}
            <span class="text-stone-700">·</span>
            <span class="text-green-400 font-bold">−{formatSize(totalSaved)} économisés</span>
          {/if}
        </div>

        <!-- Actions -->
        <div class="flex items-center gap-2 flex-wrap">
          <!-- Bouton télécharger tout (fallback sans dossier cible) -->
          {#if !targetDirHandle && doneCount > 0}
            <button
              on:click={downloadAll}
              class="flex items-center gap-1.5 text-xs bg-green-900/50 hover:bg-green-800/60
                     text-green-300 border border-green-800 px-3 py-2 rounded-lg transition-colors"
            >
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3"/>
              </svg>
              Tout télécharger ({doneCount})
            </button>
          {/if}

          {#if pendingCount > 0}
            <button
              on:click={compressAll}
              disabled={processing}
              class="flex items-center gap-1.5 text-xs font-bold bg-amber-500 hover:bg-amber-400
                     active:bg-amber-600 text-stone-950 px-4 py-2 rounded-lg transition-colors
                     disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {#if processing}
                <svg class="w-3.5 h-3.5 animate-spin" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"/>
                </svg>
                Compression…
              {:else}
                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 9V4.5M9 9H4.5M9 9L3.75 3.75M9 15v4.5M9 15H4.5M9 15l-5.25 5.25M15 9h4.5M15 9V4.5M15 9l5.25-5.25M15 15h4.5M15 15v4.5m0-4.5l5.25 5.25"/>
                </svg>
                {targetDirHandle ? `Compresser & remplacer (${pendingCount})` : `Compresser (${pendingCount})`}
              {/if}
            </button>
          {/if}

          <button
            on:click={reset}
            class="text-xs text-stone-500 hover:text-red-400 border border-stone-800
                   hover:border-red-900/60 px-3 py-2 rounded-lg transition-colors"
          >
            Vider
          </button>
        </div>
      </div>

      <!-- ── File list ── -->
      <ul class="space-y-2">
        {#each files as f (f.id)}
          <li class="flex items-center gap-3 bg-stone-900 rounded-xl p-3 transition-all duration-300
                     {f.status === 'saved'                       ? 'ring-1 ring-inset ring-amber-800/50' : ''}
                     {f.status === 'done' || f.status === 'ok'  ? 'ring-1 ring-inset ring-green-900/60' : ''}
                     {f.status === 'processing'                  ? 'ring-1 ring-inset ring-amber-900/60' : ''}
                     {f.status === 'error'                       ? 'ring-1 ring-inset ring-red-900/60'   : ''}">

            <!-- Thumbnail + badge -->
            <div class="relative shrink-0">
              <img src={f.preview} alt={f.name}
                   class="w-12 h-12 sm:w-14 sm:h-14 rounded-lg object-cover bg-stone-800" />

              {#if f.status === 'saved'}
                <span class="absolute -top-1.5 -right-1.5 w-5 h-5 bg-amber-500 rounded-full flex items-center justify-center">
                  <svg class="w-3 h-3 text-stone-950" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                  </svg>
                </span>
              {:else if f.status === 'done' || f.status === 'ok'}
                <span class="absolute -top-1.5 -right-1.5 w-5 h-5 bg-green-500 rounded-full flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                  </svg>
                </span>
              {:else if f.status === 'processing'}
                <span class="absolute -top-1.5 -right-1.5 w-5 h-5 bg-amber-500 rounded-full flex items-center justify-center">
                  <svg class="w-3 h-3 text-stone-950 animate-spin" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"/>
                  </svg>
                </span>
              {:else if f.status === 'error'}
                <span class="absolute -top-1.5 -right-1.5 w-5 h-5 bg-red-500 rounded-full flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                  </svg>
                </span>
              {/if}
            </div>

            <!-- Info -->
            <div class="flex-1 min-w-0">
              <p class="text-sm text-stone-200 truncate font-medium leading-snug">{f.name}</p>

              <div class="flex items-center flex-wrap gap-x-2 gap-y-1 mt-1">
                <span class="text-xs text-stone-500">{formatSize(f.originalSize)}</span>

                {#if f.status === 'saved'}
                  <svg class="w-3 h-3 text-stone-600 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                  <span class="text-xs font-bold text-amber-400">{formatSize(f.finalSize)}</span>
                  <span class="text-xs bg-amber-950 text-amber-400 border border-amber-800 px-1.5 py-0.5 rounded font-bold">
                    −{savedPercent(f.originalSize, f.finalSize)}%
                  </span>
                  <span class="text-xs text-amber-600/80">
                    remplacé dans <span class="font-mono">{targetDirName}/</span>
                  </span>

                {:else if f.status === 'done'}
                  <svg class="w-3 h-3 text-stone-600 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                  </svg>
                  <span class="text-xs font-bold {f.finalSize > MAX_SIZE_BYTES ? 'text-red-400' : 'text-green-400'}">
                    {formatSize(f.finalSize)}
                  </span>
                  {#if f.finalSize <= MAX_SIZE_BYTES}
                    <span class="text-xs bg-green-950 text-green-400 border border-green-900 px-1.5 py-0.5 rounded font-bold">
                      −{savedPercent(f.originalSize, f.finalSize)}%
                    </span>
                  {:else}
                    <span class="text-xs bg-red-950 text-red-400 border border-red-900 px-1.5 py-0.5 rounded">Encore &gt; 4 Mo</span>
                  {/if}

                {:else if f.status === 'ok'}
                  <span class="text-xs bg-blue-950 text-blue-400 border border-blue-900 px-1.5 py-0.5 rounded">
                    ✓ Déjà &lt; 4 Mo
                  </span>

                {:else if f.status === 'processing'}
                  <span class="text-xs text-amber-400 animate-pulse">En cours…</span>

                {:else if f.status === 'error'}
                  <span class="text-xs text-red-400">Erreur d'écriture</span>

                {:else}
                  {#if f.originalSize > MAX_SIZE_BYTES}
                    <span class="text-xs bg-amber-950 text-amber-400 border border-amber-900 px-1.5 py-0.5 rounded">⚠ À compresser</span>
                  {:else}
                    <span class="text-xs text-stone-600">✓ Conforme</span>
                  {/if}
                {/if}
              </div>
            </div>

            <!-- Boutons -->
            <div class="flex items-center gap-1.5 shrink-0">
              <!-- Télécharger (fallback si pas de dossier cible, ou en complément) -->
              {#if (f.status === 'done' || f.status === 'ok') && !targetDirHandle}
                <button
                  on:click={() => downloadFile(f)}
                  title="Télécharger"
                  class="w-9 h-9 flex items-center justify-center rounded-lg
                         bg-green-900/40 hover:bg-green-800/60 text-green-400
                         border border-green-900/60 transition-colors"
                >
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3"/>
                  </svg>
                </button>
              {/if}

              <!-- Télécharger aussi quand saved (pour avoir une copie) -->
              {#if f.status === 'saved'}
                <button
                  on:click={() => downloadFile(f)}
                  title="Télécharger une copie"
                  class="w-9 h-9 flex items-center justify-center rounded-lg
                         bg-stone-800 hover:bg-stone-700 text-stone-400
                         border border-stone-700 transition-colors"
                >
                  <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3"/>
                  </svg>
                </button>
              {/if}

              <button
                on:click={() => removeFile(f.id)}
                title="Retirer de la liste"
                class="w-9 h-9 flex items-center justify-center rounded-lg text-stone-600
                       hover:text-red-400 hover:bg-red-950/40 border border-stone-800
                       hover:border-red-900/60 transition-colors"
              >
                <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
              </button>
            </div>

          </li>
        {/each}
      </ul>
    {/if}

  </main>
</div>