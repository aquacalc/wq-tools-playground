<script lang="ts">
	import { fade } from 'svelte/transition';

	import { tanStore } from '#lib/stores/TanStore.svelte.js';
	import { tempStore } from '#lib/stores/TempStore.svelte.js';
	import { phStore } from '#lib/stores/PhStore.svelte.js';
	import { salStore } from '#lib/stores/SalStore.svelte.js';

	import {
		percentNh3ForTemp,
		critPhFreeForTanMillero,
		phFreeToPhNbs,
		phNbsToPhFree
	} from '#lib/wq-brains/CarbCalcFunctions.js';

	// @ts-expect-error Svelte's generated declaration uses an arbitrary extension.
	import Rect from '#lib/uian/Rect.svelte';

	import SliderText from '#lib/SliderText.svelte';
	import Summary from '#lib/Summary.svelte';

	let uianThreshhold = $state(12.5);

	let currentUian = $derived.by(() => {
		// ∆ pH NBS to Free scale
		let phFree = phNbsToPhFree(
			phStore.value,
			salStore.value,
			tempStore.value + 273.15,
			0
		) as number;

		// UIA-N (µg/L) at the current pH, TA-N, temperature, and salinity
		let uian =
			(1000 *
				tanStore.value *
				percentNh3ForTemp(tempStore.value + 273.15, salStore.value, phFree)) /
			100;

		return {
			phFree,
			uian
		};
	});

	// Use $derived.by() for multi-step calculations
	let critPh = $derived.by(() => {
		let critPhFree = critPhFreeForTanMillero(
			tanStore.value * 1000, // [NB] mg/L -> µg/L
			uianThreshhold,
			tempStore.value + 273.15,
			salStore.value
		);

		// // [HACK] Like in UiaContent.js, critPh can NaN or +/-Inf
		// //        if TA-N is too low to produce the critical UIA-N
		critPhFree = isNaN(critPhFree) ? 12.0 : critPhFree;
		critPhFree = critPhFree === Infinity ? 12.0 : critPhFree;
		critPhFree = critPhFree === -Infinity ? 5.0 : critPhFree;

		// ∆ critPhFree to critPhNbs
		let critPhNbs = phFreeToPhNbs(critPhFree, salStore.value, tempStore.value + 273.15, 0);

		// console.log(`critPhNbs: ${critPhNbs.toFixed(2)} (${phStore.value})`);

		return {
			critPhNbs,
			critPhFree,
			msg: 'Proba!'
		};
	});

	let critTan = $derived.by((): number => {
		// ∆ current pH NBS to Free scale
		let phFree = phNbsToPhFree(
			phStore.value,
			salStore.value,
			tempStore.value + 273.15,
			0
		) as number;

		let percentNh3 = percentNh3ForTemp(tempStore.value + 273.15, salStore.value, phFree);

		// Solve UIA-N = 1000 × TAN × percent NH3 / 100 for TAN (mg/L).
		return uianThreshhold / (percentNh3 / 100) / 1000;
	});

	// $effect(() => {
	// 	console.log(critTan);
	// });

	// let max = 50;
	// Calculate percentage for the track fill
	// let percentage = $derived((uianThreshhold / max) * 100);

	//  ************** //

	const MIN = 0;
	const MAX = 50;
	const THUMB = 18; // px, must match the thumb width in the CSS below
	const markers = [12.5, 30];

	const frac = (v: number) => (v - MIN) / (MAX - MIN);
</script>

<div class="text-white-700 mt-6 mb-8 flex justify-center gap-3 text-2xl">
	{#if currentUian.uian >= uianThreshhold}
		<h1 class="text-red-500">Un-ionized Ammonia: {currentUian.uian.toFixed(2)} µg/L</h1>
		<img
			src="thumbs-down.png"
			alt="Thumbs down"
			height="42"
			width="42"
			in:fade={{ duration: 350 }}
		/>
	{:else}
		<h1 class="text-green-500">Un-ionized Ammonia: {currentUian.uian.toFixed(2)} µg/L</h1>
		<div class="rounded-full bg-white p-0">
			<img src="thumbs-up.png" alt="Thumbs up" height="42" width="42" in:fade={{ duration: 350 }} />
		</div>
	{/if}
</div>

<section class="flex flex-col items-center">
	<Rect x_pos={uianThreshhold} critUianPos={currentUian.uian} />

	<label class="range-input-label mt-4 w-[520px]" for="uian" style="text-align: left">
		<!-- <input
			id="uian"
			type="range"
			class="h-2 w-full cursor-pointer appearance-none rounded-lg bg-gray-200"
			style="background: linear-gradient(to right, #22c55e {percentage}%, #e5e7eb {percentage}%);"
			bind:value={uianThreshhold}
			min="0"
			max="50"
			step="0.1"
			list="uian-markers"
		/>

		<datalist id="uian-markers">
			<option value={12.5} label="12.5"></option>
			<option value={30} label="30"></option>
		</datalist> -->

		<div class="slider mt-0 mb-2 w-[520px]" style="--thumb: {THUMB}px">
			<input
				id="uian"
				type="range"
				bind:value={uianThreshhold}
				min={MIN}
				max={MAX}
				step="0.1"
				style="--p: {frac(uianThreshhold)}"
			/>

			<div class="ticks" aria-hidden="true">
				{#each markers as m (m)}
					<span class="tick" style="--p: {frac(m)}">
						<span class="mark"></span>
						<span class="label">{m}</span>
					</span>
				{/each}
			</div>
		</div>
	</label>

	<div class="mt-10 grid">
		<SliderText
			label="TA-N (mg/L)"
			id="tan"
			store={tanStore}
			max_scale={5}
			step={0.01}
			options={['0.5', '1', '1.5', '2.0', '3.0', '4.0', '5.0']}
		/>
		<SliderText
			label="pH (NBS scale)"
			id="ph"
			store={phStore}
			min_scale={6}
			max_scale={8}
			step={0.01}
			options={['6.5', '7', '7.5', '8']}
		/>
		<SliderText
			label="Temperature (ºC)"
			id="temp"
			store={tempStore}
			min_scale={15}
			max_scale={40}
			options={['20', '25', '30', '35']}
		/>
		<SliderText
			label="Salinity (‰)"
			id="sal"
			store={salStore}
			min_scale={0}
			max_scale={40}
			options={['10', '15', '25', '30']}
		/>
	</div>

	<Summary
		temp={tempStore.value}
		sal={salStore.value}
		ph={phStore.value}
		tan={tanStore.value}
		critPh={critPh.critPhNbs}
		{critTan}
		uian={currentUian?.uian}
		{uianThreshhold}
	/>
</section>

<style>
	/* Outer layout: two columns; four cells wrap into two rows */
	.grid {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 2rem;
	}

	.slider {
		position: relative;
		/* width: 100%; */
	}

	input[type='range'] {
		appearance: none;
		width: 100%;
		height: 0.5rem;
		border-radius: 0.5rem;
		cursor: pointer;
		/* the fill ends under the thumb's centre, not at a plain percentage */
		background: linear-gradient(
			to right,
			#22c55e calc(var(--thumb) / 2 + (100% - var(--thumb)) * var(--p)),
			#eb6c6c 0 /* #e5e7eb 0 */
		);
	}

	input[type='range']::-webkit-slider-thumb {
		appearance: none;
		width: var(--thumb);
		height: var(--thumb);
		border-radius: 50%;
		background: #ffed29;
		cursor: pointer;
	}
	input[type='range']::-moz-range-thumb {
		width: var(--thumb);
		height: var(--thumb);
		border: none;
		border-radius: 50%;
		background: #ffed29;
		cursor: pointer;
	}

	.ticks {
		position: absolute;
		inset-inline: 0;
		top: 100%;
		margin-top: 0.5rem;
		pointer-events: none;
	}
	.tick {
		position: absolute;
		left: calc(var(--thumb) / 2 + (100% - var(--thumb)) * var(--p));
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.mark {
		width: 2px;
		height: 6px;
		background: #6b7280;
	}
	.label {
		font-size: 0.75rem;
		color: #6b7280;
	}

	/* accent-color: #ffed29; */
	/* input[type='range'] {
		accent-color: #15b039;
		opacity: 0.85;
	} */

	/* Webkit browsers (Chrome, Safari, Edge) */
	/* input[type='range']::-webkit-slider-thumb {
		appearance: none;
		width: 18px;
		height: 18px;
		border-radius: 50%;
		background: #ffed29;
		cursor: pointer;
	} */

	/* Firefox */
	/* input[type='range']::-moz-range-thumb {
		width: 18px;
		height: 18px;
		border: none;
		border-radius: 50%;
		background: #ffed29;
		cursor: pointer;
	} */

	/* Breakpoint: below 40rem the outer grid collapses to a single column 
    of four cells. The 1:2 split inside each cell stays. If that is too tight 
    on phones, add .cell { grid-template-columns: 1fr; } inside the same 
    media query. */
	/* Responsive: stack the four cells in one column on narrow screens */
	@media (max-width: 40rem) {
		.grid {
			grid-template-columns: minmax(0, 1fr);
		}
	}
</style>
