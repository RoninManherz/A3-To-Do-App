<script>
  import { onMount } from "svelte";
  let todoItem = $state("");
  let todoList = $state([]);
  let storedList;

  onMount(() => {
    storedList = localStorage.getItem("storedList");
    if (storedList) {
      todoList = JSON.parse(storedList);
    }
  });

  function updateStorage() {
    return (storedList = localStorage.setItem(
      "storedList",
      JSON.stringify(todoList),
    ));
  }

  function addItem(event) {
    event.preventDefault();

    todoList = [
      ...todoList,
      {
        text: todoItem,
        done: false,
        emoji: selectedEmoji,
      },
    ];

    todoItem = "";
    updateStorage();
  }

  let finishedList = $derived(todoList.filter((item) => item.done));

  function removeItem(index) {
    todoList.splice(index, 1);
    updateStorage();
  }

  function removeDone() {
    todoList = todoList.filter((item) => !item.done);
    updateStorage();
  }

  let selectedEmoji = $state("🧘‍♂️");
  let showPicker = $state(false);

  const emojis = [
    "🧘‍♂️",
    "🏃‍♂️‍➡️",
    "🚶‍♂️‍➡️",
    "🤳",
    "👨‍🏫",
    "👨‍👩‍👧‍👧",
    "⛹️‍♂️",
    "🐕",
    "☀️",
    "🚲",
    "🚗",
    "🏕️",
    "🕹️",
    "🧩",
    "🎲",
    "✏️",
    "👕",
    "📫",
    "🪛",
    "🔨",
    "🛠️",
    "📺",
    "📷",
    "🗓️",
    "💊",
    "📵",
    "🚫",
    "🖥️",
    "🔒",
    "🛁",
  ];

  function selectEmoji(emoji) {
    selectedEmoji = emoji;
    showPicker = false;
  }
</script>

<div class="todoInput">
  <form onsubmit={addItem}>
    <div class="emoji-container">
      <button
        type="button"
        class="emoji-box"
        onclick={() => (showPicker = true)}
      >
        {selectedEmoji}
      </button>

      {#if showPicker}
        <div class="emoji-picker">
          <div class="picker-header">
            <p>Choose an emoji</p>
            <button type="button" onclick={() => (showPicker = false)}>
              ✕
            </button>
          </div>

          <div class="emoji-grid">
            {#each emojis as emoji}
              <button
                type="button"
                //God the "type = 'button'" thing was such a pain in the butt.
                // If my friend who is a CS grad didn't help me with troubleshooting all of this I would have never known about sveltes default setting of "submit"
                //Not sure if I need to submit disclosure that I got help from a friend but I will just leave this here so you can see it.

                class="emoji-option"
                onclick={() => selectEmoji(emoji)}
              >
                {emoji}
              </button>
            {/each}
          </div>
        </div>
      {/if}
    </div>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem} />
    <button type="submit">Add Item</button>
  </form>
</div>
<div class="todo-list">
  <ul>
    {#each todoList as item, index}
      {#if !item.done}
        <li>
          <input
            type="checkbox"
            bind:checked={item.done}
            onchange={updateStorage}
          />
          <span>{item.emoji}</span>
          <span class:done={item.done}>{item.text}</span>
          <button type="button" onclick={() => removeItem(index)}>x</button>
        </li>
      {/if}
    {/each}
  </ul>
</div>

{#if finishedList.length > 0}
  <div class="done-list">
    <h2>Finished Items</h2>
    <ul>
      {#each finishedList as item, index}
        <li>
          <span>{item.emoji ?? "🧘‍♂️"}</span>
          <span>{item.text}</span>
        </li>
      {/each}
    </ul>
    <button type="button" onclick={removeDone}>Remove Finished</button>
  </div>
{/if}

<style>
  ul {
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .done {
    color: grey;
    text-decoration: line-through;
  }
</style>
