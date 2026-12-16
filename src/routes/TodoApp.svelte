<script>
  import { onMount } from "svelte";

  let todoItem = $state("");
  let todoList = $state([]);
  let selectedEmoji = $state("🧘‍♂️");
  let showAddMenu = $state(false);
  let showPicker = $state(false);

  const emojis = [
    "🧘‍♂️", "🏃‍♂️‍➡️", "🚶‍♂️‍➡️", "🤳", "👨‍🏫", "👨‍👩‍👧‍👧", "⛹️‍♂️", "🐕",
    "☀️", "🚲", "🚗", "🏕️", "🕹️", "🧩", "🎲", "✏️", "👕", "📫", "🪛",
    "🔨", "🛠️", "📺", "📷", "🗓️", "💊", "📵", "🚫", "🖥️", "🔒", "🛁",
  ];

  onMount(() => {
    const storedList = localStorage.getItem("storedList");
    if (storedList) {
      todoList = JSON.parse(storedList);
    }
  });

  let activeItems = $derived(
    todoList
      .map((item, index) => ({ item, index }))
      .filter(({ item }) => !item.done),
  );
  let finishedItems = $derived(
    todoList
      .map((item, index) => ({ item, index }))
      .filter(({ item }) => item.done),
  );

  function updateStorage() {
    localStorage.setItem("storedList", JSON.stringify(todoList));
  }

  function addItem(event) {
    event.preventDefault();
    const text = todoItem.trim();
    if (!text) return;

    todoList = [...todoList, { text, done: false, emoji: selectedEmoji }];
    todoItem = "";
    showPicker = false;
    showAddMenu = false;
    updateStorage();
  }

  function toggleItem(index) {
    todoList = todoList.map((item, itemIndex) =>
      itemIndex === index ? { ...item, done: !item.done } : item,
    );
    updateStorage();
  }

  function removeItem(index) {
    todoList = todoList.filter((_, itemIndex) => itemIndex !== index);
    updateStorage();
  }

  function closeAddMenu() {
    showAddMenu = false;
    showPicker = false;
  }
</script>

<main class="todo-page">
  <section class="todo-sheet" aria-labelledby="page-title">
    <header class="greeting">
      <p>Hello, Dan here are your</p>
      <h1 id="page-title">Things To Do!</h1>
    </header>

    <section class="task-section" aria-labelledby="active-heading">
      <h2 id="active-heading">Things Still To Do:</h2>
      {#if activeItems.length}
        <ul class="task-list">
          {#each activeItems as { item, index } (index)}
            <li class="task-row">
              <span class="task-emoji" aria-hidden="true">{item.emoji}</span>
              <span class="task-text">{item.text}</span>
              <button
                type="button"
                class="task-action complete-action"
                aria-label="Complete {item.text}"
                onclick={() => toggleItem(index)}
              >
                <svg viewBox="0 0 24 24" aria-hidden="true">
                  <path d="m5 12 4.5 4.5L19 7" />
                </svg>
              </button>
            </li>
          {/each}
        </ul>
      {:else}
        <p class="empty-message">Nothing here yet. Tap + to add a thing to do!</p>
      {/if}
    </section>

    {#if finishedItems.length}
      <section class="task-section completed-section" aria-labelledby="completed-heading">
        <h2 id="completed-heading">Completed:</h2>
        <ul class="task-list">
          {#each finishedItems as { item, index } (index)}
            <li class="task-row completed-row">
              <span class="task-emoji" aria-hidden="true">{item.emoji ?? "🧘‍♂️"}</span>
              <span class="task-text">{item.text}</span>
              <button
                type="button"
                class="task-action delete-action"
                aria-label="Delete {item.text}"
                onclick={() => removeItem(index)}
              >
                <svg viewBox="0 0 24 24" aria-hidden="true">
                  <path d="M4 7h16M9 7V4h6v3m3 0-.8 13H6.8L6 7m4 3v7m4-7v7" />
                </svg>
              </button>
            </li>
          {/each}
        </ul>
      </section>
    {/if}
  </section>

  <button
    type="button"
    class="add-button"
    aria-label="Add a thing to do"
    onclick={() => (showAddMenu = true)}
  >
    <svg viewBox="0 0 48 48" aria-hidden="true">
      <path d="M24 7v34M7 24h34" />
    </svg>
  </button>
</main>

{#if showAddMenu}
  <div class="modal-backdrop">
    <dialog open class="add-dialog" aria-modal="true" aria-labelledby="dialog-title">
      <div class="dialog-heading">
        <h2 id="dialog-title">Add a Thing To Do</h2>
        <button
          type="button"
          class="close-button"
          aria-label="Close"
          onclick={closeAddMenu}
        >×</button>
      </div>

      <form onsubmit={addItem}>
        <label for="todo-item">What do you need to do?</label>
        <input
          type="text"
          name="todo-item"
          id="todo-item"
          bind:value={todoItem}
          placeholder="Type your thing to do"
          maxlength="120"
          required
        />
        <div class="form-actions">
          <div class="emoji-container">
            <button
              type="button"
              class="emoji-button"
              aria-expanded={showPicker}
              onclick={() => (showPicker = !showPicker)}
            >
              <span>{selectedEmoji}</span>
              <span>Choose emoji</span>
              <span aria-hidden="true">⌄</span>
            </button>
            {#if showPicker}
              <div class="emoji-picker">
                <p>Choose an emoji</p>
                <div class="emoji-grid">
                  {#each emojis as emoji}
                    <button
                      type="button"
                      class="emoji-option"
                      aria-label="Select {emoji}"
                      onclick={() => {
                        selectedEmoji = emoji;
                        showPicker = false;
                      }}
                    >{emoji}</button>
                  {/each}
                </div>
              </div>
            {/if}
          </div>
          <button type="submit" class="submit-button">Add Item</button>
        </div>
      </form>
    </dialog>
  </div>
{/if}
