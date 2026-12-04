<script>
	// see: Tom Février's https://github.com/TomFevrier/svelte-d3-demo/blob/master/src/ScatterPlot.svelte

	// D3 is used declaratively here: the scale (d3-scale) supplies the math (tick values, tick
	// labels, positions) and Svelte renders the axis as markup. Nothing selects or mutates the
	// DOM, so d3-selection and d3-axis are not needed, and the axis can be server-rendered.

	/** @type {{ title: { text: string, x: number, y: number, rotate: number }, width: number, height: number, margin: { left: number, top: number, right: number, bottom: number }, position: 'top' | 'none' | 'bottom' | 'left' | 'right', scale: ((value: number) => number) & { range: () => number[], domain: () => number[], ticks?: (count: number) => number[], tickFormat?: (count: number) => (value: number) => string } }} */

	let {
		width,
		height,
		margin,
		position,
		scale,
		title = { text: 'yadda', x: width / 2, y: 33, rotate: 0 }
	} = $props();

	// The d3-axis defaults, so the output matches what axisBottom() etc. drew.
	const TICK_SIZE = 6;
	const TICK_PADDING = 3;
	const OFFSET = 0.5; // d3-axis uses 0 on high-DPI screens; fixed here so server and client markup agree

	// Per-side geometry: k flips ticks to the outside of the plot; `dy` centres the label text
	const SIDES = {
		top: { k: -1, vertical: false, anchor: 'middle', dy: '0em' },
		none: { k: -1, vertical: true, anchor: 'middle', dy: '0em' },
		bottom: { k: 1, vertical: false, anchor: 'middle', dy: '0.71em' },
		left: { k: -1, vertical: true, anchor: 'end', dy: '0.32em' },
		right: { k: 1, vertical: true, anchor: 'start', dy: '0.32em' }
	};

	// Where the axis sits, how many ticks it gets, and its title
	let config = $derived.by(() => {
		switch (position) {
			case 'bottom':
				return {
					count: 7,
					transform: `translate(${margin.left}, ${height + margin.top})`,
					title
					// title: { text: 'Dissolved Inorganic Carbon [mmol/kg]', x: width / 2, y: 33, rotate: 0 }
				};

			case 'left':
				return {
					count: 7,
					transform: `translate(${margin.left}, ${margin.top})`,
					// title: { text: 'Alkalinity [meq/kg]', x: -140, y: height / 20 - 50, rotate: -90 }
					title
				};

			case 'right':
				return {
					count: 12,
					transform: `translate(${width - margin.right}, ${margin.top})`,
					// title: { text: 'Alkalinity [ppm]', x: -140, y: 45, rotate: -90 }
					title
				};

			case 'none':
				return {
					count: 0,
					transform: `translate(${width - margin.right}, ${margin.top})`,
					title
				};

			// [NB] Firefox won't display outline/border of 'invisible' <rect>,
			//      so the WQ Map's top border is missing
			// see: https://stackoverflow.com/questions/17271325/firefox-applying-border-outline-css-properties-to-svg-elements
			// Add 'blank' top axis as a substitute, eh?
			case 'top':
				return {
					count: 0,
					transform: `translate(${margin.left}, ${margin.top})`,
					// title: { text: '', x: 0, y: 0, rotate: 0 }
					title
				};

			default:
				return null; // unknown position: draw nothing
		}
	});

	// Everything the markup needs, computed from the scale (no DOM involved)
	let axis = $derived.by(() => {
		if (!config) return null;

		const { k, vertical, anchor, dy } = SIDES[position];
		const range = scale.range();
		const start = +range[0] + OFFSET;
		const end = +range[range.length - 1] + OFFSET;

		const values = scale.ticks ? scale.ticks(config.count) : scale.domain();
		const format =
			values.length && scale.tickFormat
				? scale.tickFormat(config.count)
				: (/** @type {number} */ d) => d;
		const spacing = TICK_SIZE + TICK_PADDING;

		return {
			anchor,
			dy,
			domain: vertical ? `M${OFFSET},${start}V${end}` : `M${start},${OFFSET}H${end}`,
			line: vertical ? { x2: k * TICK_SIZE, y2: 0 } : { x2: 0, y2: k * TICK_SIZE },
			text: vertical ? { x: k * spacing, y: 0 } : { x: 0, y: k * spacing },
			ticks: values.map((value) => {
				const at = scale(value) + OFFSET;
				return {
					value,
					label: String(format(value)),
					transform: vertical ? `translate(0,${at})` : `translate(${at},0)`
				};
			})
		};
	});
</script>

{#if axis && config}
	<g
		class="axis"
		transform={config.transform}
		fill="none"
		font-size="10"
		font-family="sans-serif"
		text-anchor={axis.anchor}
	>
		<path class="domain" stroke="currentColor" d={axis.domain} />

		{#each axis.ticks as tick (tick.value)}
			<g class="tick" opacity="1" transform={tick.transform}>
				<line stroke="currentColor" x2={axis.line.x2} y2={axis.line.y2} />
				<text fill="currentColor" x={axis.text.x} y={axis.text.y} dy={axis.dy}>{tick.label}</text>
			</g>
		{/each}

		{#if config.title.text}
			<text
				class="title"
				x={config.title.x}
				y={config.title.y}
				text-anchor="middle"
				style:transform="rotate({config.title.rotate}deg)"
			>
				{config.title.text}
			</text>
		{/if}
	</g>
{/if}

<style>
	.axis {
		color: var(--axis-color);
		opacity: 0.85;
		/* font-size: 5rem; */
	}

	.title {
		font-size: 0.85rem;
		/* fill: #414141; */
		fill: rgb(178, 178, 176);
	}
</style>
