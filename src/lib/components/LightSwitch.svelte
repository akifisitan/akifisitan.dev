<script lang="ts">
	import Sun from "@lucide/svelte/icons/sun";
	import Moon from "@lucide/svelte/icons/moon";
	import { toggleMode } from "mode-watcher";
</script>

<button
	onclick={toggleMode}
	class="inline-flex size-5 items-center justify-center p-0 whitespace-nowrap hover:text-accent-foreground"
>
	<Sun
		class="size-5 scale-100 rotate-0 transition duration-200 dark:scale-0 dark:-rotate-90"
	/>
	<Moon
		class="absolute size-5 scale-0 rotate-90 transition duration-200 dark:scale-100 dark:rotate-0"
	/>
	<span class="sr-only">Toggle theme</span>
</button>
