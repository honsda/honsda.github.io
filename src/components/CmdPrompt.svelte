<script>
  import { onMount } from 'svelte';
  import content from '../data/content.json';

  const options = Object.keys(content);
  const jumbleChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*<>?/';

  let selectedIndex = 0;
  let typedTitle = '';
  let typedBody = '';
  let contentOpacity = 1;
  let typingId = 0;

  $: selected = options[selectedIndex];

  function scramble(text, progress) {
    return text
      .split('')
      .map((c, i) => {
        if (c === ' ') return ' ';
        const charProgress = i / text.length;
        return progress > charProgress * 0.7 + 0.1 ? c : jumbleChars[Math.floor(Math.random() * jumbleChars.length)];
      })
      .join('');
  }

  async function typeContent(option) {
    const id = ++typingId;
    const { title, body } = content[option];

    contentOpacity = 0;
    await new Promise((r) => setTimeout(r, 400));
    if (id !== typingId) return;

    typedTitle = '';
    typedBody = '';
    contentOpacity = 1;

    const iterations = 30;
    for (let i = 0; i <= iterations; i++) {
      await new Promise((r) => setTimeout(r, 20));
      if (id !== typingId) return;

      const progress = i / iterations;
      typedTitle = scramble(title, progress);
      typedBody = scramble(body, progress);
    }

    typedTitle = title;
    typedBody = body;
  }

  $: if (selected) typeContent(selected);

  function handleKeydown(event) {
    if (event.key === 'ArrowDown') {
      event.preventDefault();
      selectedIndex = (selectedIndex + 1) % options.length;
    } else if (event.key === 'ArrowUp') {
      event.preventDefault();
      selectedIndex = (selectedIndex - 1 + options.length) % options.length;
    }
  }

  onMount(() => {
    window.addEventListener('keydown', handleKeydown);
    return () => window.removeEventListener('keydown', handleKeydown);
  });
</script>

<div class="mt-12 w-full max-w-5xl grid grid-cols-1 md:grid-cols-[minmax(0,0.9fr)_minmax(0,1.1fr)] gap-10 md:gap-16 items-start animate-fade-up" style="animation-delay: 0.5s;">
  <!-- Terminal -->
  <div class="relative border border-white/5 bg-ink-deep/80 backdrop-blur-sm">
    <div class="flex items-center justify-between border-b border-white/5 px-5 py-3">
      <div class="flex gap-1.5">
        <span class="w-2 h-2 rounded-full bg-paper/15"></span>
        <span class="w-2 h-2 rounded-full bg-paper/15"></span>
        <span class="w-2 h-2 rounded-full bg-paper/15"></span>
      </div>
      <span class="font-mono text-[8px] uppercase tracking-[0.25em] text-paper-ghost">honsdaOS v1.0</span>
    </div>

    <div class="p-6 md:p-8 font-mono">
      <div class="flex items-center gap-2 text-[13px] md:text-sm">
        <span class="text-indigo">guest@honsda:~$</span>
        <span class="text-paper/90">cd</span>
      </div>

      <div class="mt-6 flex flex-col">
        {#each options as option, i}
          <button
            type="button"
            onclick={() => (selectedIndex = i)}
            aria-current={i === selectedIndex}
            class="group flex items-center gap-3 border-l-2 py-2.5 pl-4 pr-3 text-left text-[12px] uppercase tracking-[0.2em] transition-all duration-300
              {i === selectedIndex
                ? 'border-indigo bg-white/[0.03] text-paper'
                : 'border-transparent text-paper-ghost hover:border-white/10 hover:text-paper-dim'}"
          >
            <span class="text-[9px] text-indigo-muted">{String(i + 1).padStart(2, '0')}</span>
            <span>{option}</span>
            {#if i === selectedIndex}
              <span class="ml-auto inline-block h-3.5 w-1.5 animate-fast-blink bg-indigo"></span>
            {/if}
          </button>
        {/each}
      </div>
    </div>
  </div>

  <!-- Content -->
  <div class="relative min-h-[280px] md:pt-2">
    <div class="space-y-6 transition-opacity duration-300" style="opacity: {contentOpacity}">
      <span class="font-mono text-[9px] uppercase tracking-[0.35em] text-indigo/70 block">// {selected}</span>
      <h2 class="min-h-[1.2em] font-display text-4xl md:text-5xl font-bold lowercase text-paper">
        {typedTitle}
      </h2>
      <p class="min-h-[6.5em] max-w-lg border-l border-indigo/30 pl-6 font-mono text-[11px] leading-[1.9] text-[#bbbbbb]">
        {typedBody}
      </p>
    </div>

    <div class="mt-8 flex items-center gap-3 font-mono text-[9px] uppercase tracking-[0.25em] text-paper-ghost">
      <div class="flex gap-1.5">
        <span class="flex h-6 w-6 items-center justify-center border border-white/10 text-paper-muted">↑</span>
        <span class="flex h-6 w-6 items-center justify-center border border-white/10 text-paper-muted">↓</span>
      </div>
      <span>navigate to explore</span>
    </div>
  </div>
</div>
