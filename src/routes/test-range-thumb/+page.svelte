<script>
	const MIN = 0;
	const MAX = 50;
	const THUMB = 18; // px, must match the thumb width in the CSS below
	const markers = [12.5, 30];

	let uianThreshhold = $state(12.5);
	/** @param {number} v */
	const frac = (v) => (v - MIN) / (MAX - MIN);
</script>

<section class="flex flex-col items-center">
	<h1 class="text-3xl text-yellow-500">UIAN Threshold</h1>

	<div class="slider mt-4 w-[520px]" style="--thumb: {THUMB}px">
		<input
			id="uian"
			type="range"
			bind:value={uianThreshhold}
			min={MIN}
			max={MAX}
			step="0.1"
			style="--p: {frac(uianThreshhold)}"
		/>

		<!-- hand-drawn ticks, decorative only -->
		<div class="ticks" aria-hidden="true">
			{#each markers as m (m)}
				<span class="tick" style="--p: {frac(m)}">
					<span class="mark"></span>
					<span class="label">{m}</span>
				</span>
			{/each}
		</div>
	</div>
</section>

<style>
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
			#e5e7eb 0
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
</style>
