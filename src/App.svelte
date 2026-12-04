<script lang="ts">
  const notes = ['Welcome', 'Keyboard shortcuts', 'Ideas']
</script>

<svelte:head>
  <title>ViNote</title>
  <meta
    name="description"
    content="A keyboard-first space for notes."
  />
</svelte:head>

<div class="workspace">
  <aside class="sidebar" aria-label="Notes sidebar">
    <header class="brand">
      <span class="brand-mark" aria-hidden="true">v.</span>
      <span>ViNote</span>
    </header>

    <div class="sidebar-heading">
      <h1>NOTES</h1>
      <button class="icon-button" type="button" aria-label="Create note" title="Create note">
        +
      </button>
    </div>

    <nav aria-label="Notes">
      <ul class="note-list">
        {#each notes as note, index}
          <li>
            <button
              class:active={index === 0}
              class="note-item"
              type="button"
              aria-current={index === 0 ? 'page' : undefined}
            >
              <span class="note-dot" aria-hidden="true"></span>
              <span>{note}</span>
            </button>
          </li>
        {/each}
      </ul>
    </nav>

    <div class="sidebar-footer">
      <span class="storage-indicator" aria-hidden="true"></span>
      Local workspace
    </div>
  </aside>

  <main class="editor-shell">
    <header class="toolbar">
      <div class="breadcrumbs" aria-label="Current note">
        <span>Notes</span>
        <span class="breadcrumb-divider" aria-hidden="true">/</span>
        <span class="current-note">Welcome</span>
      </div>
      <button class="help-button" type="button" aria-label="Keyboard shortcuts help">
        <kbd>?</kbd>
        <span>Help</span>
      </button>
    </header>

    <section class="editor-placeholder" aria-labelledby="note-title">
      <div class="editor-meta">
        <span class="updated-label">A QUIET PLACE TO THINK</span>
        <span class="updated-date">LOCAL · PRIVATE</span>
      </div>
      <h2 id="note-title">Welcome to ViNote</h2>
      <p class="placeholder-copy">
        Your notes will live here. The keyboard-first editor is coming next.
      </p>
      <div class="starter-hint">
        <span class="hint-key">i</span>
        <span>enter insert mode</span>
        <span class="hint-separator">·</span>
        <span class="hint-key">?</span>
        <span>view shortcuts</span>
      </div>
    </section>

    <footer class="statusbar" aria-label="Editor status">
      <div class="status-left">
        <span class="mode-indicator">NORMAL</span>
        <span>ViNote</span>
      </div>
      <div class="status-right">
        <span>Ln 1, Col 1</span>
        <span class="status-divider" aria-hidden="true">|</span>
        <span>UTF-8</span>
      </div>
    </footer>
  </main>
</div>
