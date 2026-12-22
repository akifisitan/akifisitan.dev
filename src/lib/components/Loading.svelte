<script lang="ts">
	import { onMount } from "svelte";

	let p = $state(0);
	let visible = $state(false);

	onMount(() => {
		visible = true;
		let timeout: ReturnType<typeof setTimeout>;
		function next() {
			p += 0.1;
			const remaining = 1 - p;
			if (remaining > 0.15) timeout = setTimeout(next, 500 / remaining);
		}
		timeout = setTimeout(next, 250);
		return () => clearTimeout(timeout);
	});
</script>

{#if visible}
	<div class="progress-container">
		<div class="progress" style="width: {p * 100}%"></div>
	</div>
{/if}

{#if p >= 0.4}
	<div class="fade"></div>
{/if}

<style>
	.progress-container {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 1.5px;
		z-index: 999;
	}

	.progress {
		position: absolute;
		left: 0;
		top: 0;
		height: 100%;
		background-color: gray;
		transition: width 0.4s;
	}

	.fade {
		position: fixed;
		width: 100%;
		height: 100%;
		background-color: rgba(255, 255, 255, 0.3);
		pointer-events: none;
		z-index: 998;
		animation: fade 0.4s;
	}

	@keyframes fade {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}
</style>
