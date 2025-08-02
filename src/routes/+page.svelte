<script lang="ts">
  import { animate, createTimeline, stagger, text } from "animejs";
  import { onMount } from "svelte";

  const colors = [
    "text-rose-400",
    "text-blue-400",
    "text-emerald-400",
    "text-amber-400",
    "text-purple-400",
  ];

  const bgColors = [
    "bg-rose-500",
    "bg-blue-500",
    "bg-emerald-500",
    "bg-amber-500",
    "bg-purple-500",
  ];

  let colorIndex = 0;

  onMount(() => {
    const { chars } = text.split("#logo", { chars: true });

    animate(chars, {
      y: [
        { to: "-10%" },
        { to: "0%" }
      ],
      duration: 500,
      ease: "out(4)",
      delay: stagger(100),
      loop: true,
      onLoop: () => {
        colorIndex = (colorIndex + 1) % colors.length;
      }
    });
  });
</script>

<main class="h-screen flex flex-col items-center p-8 gap-8">
  <div class="flex gap-4 items-center justify-center bg-zinc-900 text-zinc-200 py-32 font-black text-6xl w-full">
    <i class="text-5xl font-mono {colors[colorIndex]}">☁</i>
    <h1>yume_os</h1>
  </div>

  <div class="flex gap-4 items-center justify-center bg-zinc-900 text-zinc-200 py-32 font-black text-6xl w-full grid-background">
    <div id="logo" class="rounded-full {bgColors[colorIndex]} flex gap-4 items-center justify-center pr-7 pl-6 py-2 duration-100">
      <i class="text-5xl font-mono translate-y-0.5">☁</i>
      <h1>yume_os</h1>
    </div>
  </div>
</main>
