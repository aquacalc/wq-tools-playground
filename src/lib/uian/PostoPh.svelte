<script lang="ts">
	// The project has no @types/d3; the small API used below is typed locally.
	// @ts-expect-error d3 has no declaration file in this project.
	import * as d3 from 'd3';

	// Route components must not declare arbitrary incoming props.
	const data: { date: Date; value: number }[] = [
		{ date: new Date('2026-01-01'), value: 25 },
		{ date: new Date('2026-02-01'), value: 42 },
		{ date: new Date('2026-03-01'), value: 38 },
		{ date: new Date('2026-04-01'), value: 65 },
		{ date: new Date('2026-05-01'), value: 58 },
		{ date: new Date('2026-06-01'), value: 84 }
	];
	const color = '#3b82f6';

	// 2. Responsive container state (bound to wrapper div)
	let width = $state(600);
	let height = $state(300);

	const margin = { top: 20, right: 20, bottom: 30, left: 40 };
    
	type TimeScale = ((date: Date) => number) & { ticks: (count: number) => Date[] };
	type TimeScaleBuilder = {
		domain: (domain: [Date, Date]) => TimeScaleBuilder;
		range: (range: [number, number]) => TimeScale;
	};
	type NumericScale = ((value: number) => number) & { ticks: (count: number) => number[] };

	// The workaround is purely a way to satisfy TypeScript's strict type checker,
	// not something required by the JavaScript engine.
	const typedD3 = d3 as unknown as {
		scaleTime: () => TimeScaleBuilder;
		timeFormat: (specifier: string) => (date: Date) => string;
	};

	// 3. Derived inner dimensions
	let innerWidth = $derived(Math.max(0, width - margin.left - margin.right));
	let innerHeight = $derived(Math.max(0, height - margin.top - margin.bottom));

	// 4. D3 Scales (recalculate automatically when data or dimensions change)
	let xScale = $derived(
		typedD3
			.scaleTime()
			.domain([data[0].date, data[data.length - 1].date])
			.range([0, innerWidth])
	);

	let yScale = $derived.by(() => {
		const maxValue = data.reduce((max, point) => Math.max(max, point.value), 0) * 1.1;
		const scale = ((value: number) => innerHeight * (1 - value / maxValue)) as NumericScale;
		scale.ticks = (count: number) =>
			Array.from({ length: count + 1 }, (_, index) => (maxValue * index) / count);
		return scale;
	});

	// 5. D3 Path Generators
	let linePath = $derived(
		data
			.map(
				(d: { date: Date; value: number }, index) =>
					`${index === 0 ? 'M' : 'L'}${xScale(d.date)},${yScale(d.value)}`
			)
			.join(' ')
	);

	let areaPath = $derived(
		data.length
			? `${data
					.map(
						(d: { date: Date; value: number }, index) =>
							`${index === 0 ? 'M' : 'L'}${xScale(d.date)},${yScale(d.value)}`
					)
					.join(
						' '
					)} L${xScale(data[data.length - 1].date)},${innerHeight} L${xScale(data[0].date)},${innerHeight} Z`
			: ''
	);

	// 6. Ticks for declarative axes
	let xTicks = $derived(xScale.ticks(Math.max(2, Math.floor(innerWidth / 80))));
	let yTicks = $derived(yScale.ticks(5));
</script>

<!-- Bind clientWidth and clientHeight for automatic responsiveness -->
<div class="chart-container" bind:clientWidth={width} bind:clientHeight={height}>
	{#if width > 0 && height > 0}
		<svg {width} {height}>
			<g transform="translate({margin.left}, {margin.top})">
				<!-- Horizontal Gridlines & Y-Axis -->
				{#each yTicks as tick (tick)}
					<g transform="translate(0, {yScale(tick)})">
						<line x2={innerWidth} stroke="#e2e8f0" stroke-dasharray="3,3" />
						<text x="-10" dy="0.32em" text-anchor="end" class="axis-text">
							{tick}
						</text>
					</g>
				{/each}

				<!-- X-Axis -->
				<g transform="translate(0, {innerHeight})">
					<line x2={innerWidth} stroke="#94a3b8" />
					{#each xTicks as tick (tick)}
						<g transform="translate({xScale(tick)}, 0)">
							<line y2="6" stroke="#94a3b8" />
							<text y="20" text-anchor="middle" class="axis-text">
								{typedD3.timeFormat('%b')(tick)}
							</text>
						</g>
					{/each}
				</g>

				<!-- Area Fill -->
				<path d={areaPath} fill={color} fill-opacity="0.15" />

				<!-- Data Line -->
				<path d={linePath} fill="none" stroke={color} stroke-width="2.5" />

				<!-- Interactive Data Points -->
				{#each data as d (d)}
					<circle
						cx={xScale(d.date)}
						cy={yScale(d.value)}
						r="4.5"
						fill="white"
						stroke={color}
						stroke-width="2"
						class="data-point"
					>
						<title>{typedD3.timeFormat('%b %Y')(d.date)}: {d.value}</title>
					</circle>
				{/each}
			</g>
		</svg>
	{/if}
</div>

<style>
	.chart-container {
		width: 30%;
		height: 300px; /* Or any flexible height */
		position: relative;
	}

	.axis-text {
		font-size: 12px;
		fill: #64748b;
		font-family: system-ui, sans-serif;
	}

	.data-point {
		transition: r 0.15s ease;
		cursor: pointer;
	}

	.data-point:hover {
		r: 7;
	}
</style>
