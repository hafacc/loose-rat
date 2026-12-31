<script lang="ts">
  import type { SvelteSet } from "svelte/reactivity";
  import { ALL_DIALECTS, DIALECT_GROUPS } from "../lib/dialect-groups.ts";
  import DialectGroup from "./dialect-group.svelte";
  import DialectItem from "./dialect-item.svelte";

  let {
    open = $bindable(),
    selected,
  }: {
    open: boolean;
    selected: SvelteSet<string>;
  } = $props();

  let dialog = $state<HTMLDialogElement>();
  $effect(() => {
    if (open) {
      dialog?.showModal();
    } else {
      dialog?.close();
    }
  });

  let typed = $state("");
  const filter = $derived(typed.trim().toLowerCase());

  function close(): void {
    open = false;
  }
</script>

<dialog
  bind:this={dialog}
  class="bg-sheet text-foreground backdrop:bg-backdrop/50 top-auto bottom-0 m-0 mx-auto h-[88%] max-h-none w-full max-w-lg translate-y-full rounded-t-3xl transition-[translate,display,overlay] transition-discrete duration-300 open:translate-y-0 starting:open:translate-y-full"
  onclose={close}
>
  <div class="flex h-full flex-col gap-y-3 p-4 pt-2">
    <div class="bg-foreground/30 h-1.5 w-11 self-center rounded-full"></div>
    <header class="flex items-center gap-x-2">
      <h1 class="grow text-2xl font-extrabold">Dialect Choices</h1>
      <button
        type="button"
        class="bg-primary text-primary-foreground rounded-full px-4 py-1 font-bold"
        onclick={close}
      >
        Close
      </button>
    </header>
    <input
      class="border-foreground placeholder:text-muted-foreground rounded-full border-2 bg-transparent px-4 py-2 focus:outline-2 focus:outline-offset-2"
      bind:value={typed}
      placeholder="filter dialects..."
    >
    <div
      class="flex grow [scrollbar-gutter:stable] flex-col gap-y-2.5 overflow-y-auto overscroll-contain pr-2"
    >
      {#if filter === ""}
        <div>
          <DialectItem
            dialects={ALL_DIALECTS}
            {selected}
            name="All Dialects"
            heading
          />
        </div>
      {/if}
      {#each DIALECT_GROUPS as [name, dialects] (name)}
        <DialectGroup {name} {dialects} {selected} {filter} />
      {/each}
    </div>
  </div>
</dialog>
