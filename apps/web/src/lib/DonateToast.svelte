<script lang="ts">
  import { fly } from "svelte/transition";
  import { prefersReducedMotion } from "svelte/motion";
  import ExternalLinkMark from "$lib/ui/ExternalLinkMark.svelte";
  import Icon from "$lib/ui/Icon.svelte";

  interface Props {
    /** Positioning classes; the editor and mobile page place it differently. */
    class?: string;
  }
  let { class: cls = "" }: Props = $props();

  const DISMISSED_KEY = "mw:donateDismissedAt";
  const HIDE_MS = 3 * 24 * 60 * 60 * 1000;
  const LINKS = [
    { label: "Ko-fi", icon: "heart", href: "https://ko-fi.com/lawsonhart" },
    { label: "Buy me a coffee", icon: "coffee", href: "https://buymeacoffee.com/lawsonhart" },
  ];

  function recentlyDismissed() {
    try {
      return Date.now() - Number(localStorage.getItem(DISMISSED_KEY)) < HIDE_MS;
    } catch {
      return false; // storage disabled
    }
  }
  let open = $state(!recentlyDismissed());

  function dismiss() {
    open = false;
    try {
      localStorage.setItem(DISMISSED_KEY, String(Date.now()));
    } catch {
      /* storage disabled; stays hidden until the next load */
    }
  }

  const focus = "focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-brand-400";
</script>

{#if open}
  <aside
    transition:fly={{ y: 8, duration: prefersReducedMotion.current ? 0 : 180 }}
    aria-label="Support Jamlog"
    class="font-mono-ui z-30 rounded-lg border border-border bg-card p-3 text-xs text-card-foreground shadow-lg {cls}"
  >
    <div class="flex items-start gap-3">
      <p class="min-w-0 flex-1 leading-relaxed">
        Last.fm
        <a
          href="https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030"
          target="_blank"
          rel="noopener noreferrer"
          class="text-brand-400 underline underline-offset-2 {focus}">now charges for API access<ExternalLinkMark /></a
        > so I pay them €5 a month to keep Jamlog running. I'm going to keep it up, but a donation would help a ton!
      </p>
      <button
        type="button"
        onclick={dismiss}
        aria-label="Dismiss"
        class="-m-1 grid size-8 shrink-0 place-items-center text-muted-foreground hover:text-foreground pointer-coarse:size-11 {focus}"
      >
        <Icon name="close" class="h-4 w-4" />
      </button>
    </div>
    <div class="mt-3 flex flex-wrap gap-2">
      {#each LINKS as link (link.href)}
        <a
          href={link.href}
          target="_blank"
          rel="noopener noreferrer"
          class="flex min-h-8 items-center gap-1.5 rounded-md border border-border px-2.5 underline-offset-2 hover:underline pointer-coarse:min-h-11 {focus}"
        >
          <Icon name={link.icon} class="h-3.5 w-3.5" />
          <span>{link.label}<ExternalLinkMark /></span>
        </a>
      {/each}
    </div>
  </aside>
{/if}
