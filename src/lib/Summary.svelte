<script lang="ts">
	import TestGraph from './uian/TestGraph.svelte';

	let {
		temp = 28,
		sal = 34.5,
		ph = 7.5,
		tan = 0.15,
		critPh = 7,
		uian,
		uianThreshhold
	}: {
		temp?: number;
		sal?: number;
		ph?: number;
		tan?: number;
		critPh?: number;
		uian?: number;
		uianThreshhold?: number;
	} = $props();
</script>

<div class="my-6 block w-[500] w-full max-w-[40rem] rounded border border-yellow-400 p-2 pb-0">
	<div class="grid-container">
		<div class="grid-item">
			<section class="left-4 flex flex-col gap-4 pl-2 text-left leading-8.5">
				<p>
					At pH {ph.toFixed(2)} (NBS), TA-N {tan.toFixed(2)} mg/L, {temp.toFixed(1)}º C, and {sal.toFixed(
						1
					)}‰ ...
				</p>
				{#if uian != null && uianThreshhold != null && uian <= uianThreshhold}
					<p class="text-green-500">
						... estimated UIA-N is {uian?.toFixed(2)} µg/L
					</p>
				{:else}
					<p class="text-red-500">
						... estimated UIA-N is {uian?.toFixed(2)} µg/L
					</p>
				{/if}

				<p class="text-[#ffed29]">
					... maximum SAFE pH is {critPh.toFixed(2)} (NBS)
				</p>
			</section>
		</div>
		<div class="grid-item">
			<section class="m-2 flex flex-col items-center">
				<TestGraph {critPh} />
			</section>
		</div>
	</div>
</div>

<style>
	.grid-container {
		display: grid;
		gap: 0.5rem; /* Space between items */
	}

	/* Landscape mode: Two equal columns */
	@media (orientation: landscape) {
		.grid-container {
			grid-template-columns: repeat(2, 1fr);
			grid-template-rows: 1fr;
		}
	}

	/* Portrait mode: Two equal rows */
	@media (orientation: portrait) {
		.grid-container {
			grid-template-columns: 1fr;
			grid-template-rows: repeat(2, 1fr);
		}
	}

	/* Basic styling for visibility */
	.grid-item {
		/* background-color: #3b82f6; */
		color: white;
		display: flex;
		align-items: center;
		justify-content: center;
		font-family: sans-serif;
		font-size: 1.1rem;
	}
</style>
