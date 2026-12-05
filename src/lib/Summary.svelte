<script lang="ts">
	// import TestGraph from './uian/TestGraph.svelte';

	import TanVsPh from '#lib/uian/TanVsPh.svelte';

	import {
		percentNh3ForTemp,
		critPhFreeForTanMillero,
		phFreeToPhNbs,
		phNbsToPhFree
	} from '#lib/wq-brains/CarbCalcFunctions.js';

	let {
		temp = 28,
		sal = 34.5,
		ph = 7.5,
		tan = 0.15,
		critPh = 7,
		critTan = 1,
		uian,
		uianThreshhold
	}: {
		temp?: number;
		sal?: number;
		ph?: number;
		tan?: number;
		critPh?: number;
		critTan?: number;
		uian?: number;
		uianThreshhold?: number;
	} = $props();

	const range = (start: number, stop: number, step: number): number[] =>
		Array.from(
			{ length: Math.floor((stop - start) / step) + 1 },
			(_, i): number => start + i * step
		);

	const phRange = range(6.0, 10, 0.1);

	let critTanArray = $derived.by(() =>
		phRange.map((ph) => {
			const phFreeResult: unknown = phNbsToPhFree(ph, sal, temp + 273.15, 0);
			const phFree = typeof phFreeResult === 'number' ? phFreeResult : Number.NaN;

			let posto = percentNh3ForTemp(temp + 273.15, sal, phFree);

			return {
				ph,
				tan: uianThreshhold / (posto / 100) / 1000,
				posto
			};
		})
	);

	// $effect(() => {
	// 	console.log('critTan', critTan);
	// });
</script>

<div class="my-6 block w-[500] w-full max-w-[40rem] rounded border border-yellow-400 p-2 pb-0">
	<!-- Grid for additional content -->
	<div class="grid-container">
		<div class="row-1 text-center">
			<p>
				At pH {ph.toFixed(2)} (NBS), TA-N {tan.toFixed(2)} mg/L, {temp.toFixed(1)}º C, and {sal.toFixed(
					1
				)}‰ ...
			</p>
		</div>
		<div class="row-2-col-1">
			<section
				class="flex h-full flex-col items-center justify-center gap-2.5 pl-2 text-left leading-12.5"
			>
				<!-- <section class="flex flex-col items-center gap-2 pl-2 text-left leading-10.5"> -->
				{#if uian != null && uianThreshhold != null && uian <= uianThreshhold}
					<p class="p-ellipsis text-green-500">
						... estimated UIA-N <span class="text-2xl">≈</span>
						{uian?.toFixed(2)} µg/L
					</p>
				{:else}
					<p class="p-ellipsis text-red-500">
						... estimated UIA-N <span class="text-2xl">≈</span>
						{uian?.toFixed(2)} µg/L
					</p>
				{/if}

				<p class="p-ellipsis text-[#ffed29]">
					... max SAFE pH <span class="text-2xl">≈</span>
					{critPh.toFixed(2)} (NBS)
				</p>

				<p class="p-ellipsis text-[#ffed29]">
					... max SAFE TA-N <span class="text-2xl">≈</span>
					{critTan.toFixed(2)} mg/L
				</p>
			</section>
		</div>
		<div class="row-2-col-2">
			<section class="m-1 flex flex-col items-center">
				<TanVsPh {critPh} {critTan} {critTanArray} />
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
			/* grid-template-rows: repeat(2, 1fr); */
		}
		.grid-item {
			margin-top: 0.8rem;
		}
		.p-ellipsis {
			margin-left: 20%;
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

	/* New grid */
	.grid-container {
		display: grid;
		grid-template-rows: auto auto;
		grid-template-columns: 1fr 1fr;
		gap: 10px; /* Optional spacing */
	}

	.row-1 {
		grid-column: 1 / span 2; /* Makes the first item span both columns */
		font-size: 1.25rem;
	}
</style>
