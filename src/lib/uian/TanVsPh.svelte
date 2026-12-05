<script lang="ts">
	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';

	// @ts-expect-error d3 does not provide declarations in this project.
	import * as d3 from 'd3';
	import Axis from '#lib/axes/Axis.svelte';

	import { tanStore } from '#lib/stores/TanStore.svelte.js';
	import { tempStore } from '#lib/stores/TempStore.svelte.js';
	import { phStore } from '#lib/stores/PhStore.svelte.js';
	import { salStore } from '#lib/stores/SalStore.svelte.js';

	import {
		percentNh3ForTemp
		// critPhFreeForTanMillero,
		// phFreeToPhNbs,
		// phNbsToPhFree
	} from '#lib/wq-brains/CarbCalcFunctions.js';

	let {
		critPh = 7,
		critTan = 1,
		critTanArray = []
	}: {
		critPh: number;
		critTan: number;
		critTanArray: Array<{ ph: number; tan: number; posto: number }>;
	} = $props();

	const range = (start: number, stop: number, step: number): number[] =>
		Array.from(
			{ length: Math.floor((stop - start) / step) + 1 },
			(_, i): number => start + i * step
		);

	// const tempRangeC = range(4, 40, 0.5);
	const phRange = range(6.5, 8, 0.1);

	// Reactive tweened dataset for smooth curve transitions when store values change
	const tweenedData = Tween.of(
		() =>
			critTanArray.map((d) => ({
				x: d.ph,
				y: d.tan
			})),
		{ duration: 400, easing: cubicOut }
	);

	// console.log('critTan', critTan);

	// tweenedData.current.forEach((point) => {
	// 	console.log('point', point.x, point.y);
	// });

	const minX = $derived(Math.min(...tweenedData.current.map((obj) => obj.x)));
	const maxY = $derived(Math.max(...tweenedData.current.map((obj) => obj.y)));

	// Tweened critical pH and its corresponding percentage value
	const critPhTween = Tween.of(() => critPh, { duration: 400, easing: cubicOut });

	const postoAtCritPhTween = Tween.of(
		() => percentNh3ForTemp(tempStore.value + 273.15, salStore.value, critPh),
		{ duration: 400, easing: cubicOut }
	);

	type LinearScale = ((value: number) => number) & {
		domain(): number[];
		domain(values: number[]): LinearScale;
		range(): number[];
		range(values: number[]): LinearScale;
		ticks(count?: number): number[];
		tickFormat(count?: number): (value: number) => string;
	};

	type ChartPoint = { x: number; y: number };
	type LineGenerator = ((data: readonly ChartPoint[]) => string | null) & {
		x(callback: (point: ChartPoint) => number): LineGenerator;
		y(callback: (point: ChartPoint) => number): LineGenerator;
		curve(curve: unknown): LineGenerator;
	};

	type AreaGenerator = ((data: readonly ChartPoint[]) => string | null) & {
		x(callback: (point: ChartPoint) => number): AreaGenerator;
		y0(callback: (point: ChartPoint) => number): AreaGenerator;
		y1(callback: (point: ChartPoint) => number): AreaGenerator;
		curve(curve: unknown): AreaGenerator;
	};

	const typedD3 = d3 as unknown as {
		scaleLinear: () => LinearScale;
		line: () => LineGenerator;
		area: () => AreaGenerator;
		curveCatmullRom: { alpha(alpha: number): unknown };
		axisBottom: (scale: LinearScale) => unknown;
		axisLeft: (scale: LinearScale) => unknown;
	};

	// ** -- Set Chart Dimensions -- ** //
	let svgWidth = $state(300);
	let svgHeight = $state(250);

	let margin = { top: 20, right: 20, bottom: 30, left: 40 };

	let width = $derived(svgWidth - margin.left - margin.right);
	let height = $derived(svgHeight - margin.top - margin.bottom);

	let dimensions = $derived({
		width,
		height,
		margin
	});

	let boundedWidth = $derived(dimensions.width - dimensions.margin.left - dimensions.margin.right);
	let boundedHeight = $derived(
		dimensions.height - dimensions.margin.top - dimensions.margin.bottom
	);

	// ** SET DRAG LIMITS TO CHART VALUES ** //
	let minChartX = 6.0;
	let maxChartX = $derived(Math.max(...phRange));
	let minChartY = 0.0;
	let maxChartY = 3.0;
	// let maxChartY = $derived(Math.ceil(maxY / 2) * 2);
	// let maxChartY = $derived(Math.max(...tweenedData.current.map(({ y }) => y)));

	// Tweened domains for smooth axis scaling transitions
	const xDomainTween = Tween.of(() => [minChartX, maxChartX], { duration: 400, easing: cubicOut });
	const yDomainTween = Tween.of(() => [minChartY, maxChartY], { duration: 400, easing: cubicOut });

	let xScale = $derived(
		typedD3.scaleLinear().domain(xDomainTween.current).range([0, boundedWidth])
	);

	let yScale = $derived(
		typedD3.scaleLinear().domain(yDomainTween.current).range([boundedHeight, 0])
	);

	// Line generator configured with tweened data and scales
	let lineGenerator = $derived(
		typedD3
			.line()
			.x((d: ChartPoint) => xScale(d.x))
			.y((d: ChartPoint) => yScale(d.y))
			.curve(typedD3.curveCatmullRom.alpha(0.85))
	);

	let linePath = $derived(lineGenerator(tweenedData.current));

	// Area generator configured to fill from the line down to y = 0
	let areaGenerator = $derived(
		typedD3
			.area()
			.x((d: ChartPoint) => xScale(d.x))
			.y0(() => yScale(0)) // Baseline at bottom of chart
			.y1((d: ChartPoint) => yScale(d.y)) // Top edge follows line
			.curve(typedD3.curveCatmullRom.alpha(0.85))
	);

	let areaPath = $derived(areaGenerator(tweenedData.current));

	// Area generator configured to fill from the line down to y = 0
	let areaGeneratorUpper = $derived(
		typedD3
			.area()
			.x((d: ChartPoint) => xScale(d.x))
			.y0(() => yScale(maxY)) // Baseline at TOP of chart
			.y1((d: ChartPoint) => yScale(d.y)) // BOTTOM edge follows line
			.curve(typedD3.curveCatmullRom.alpha(0.85))
	);

	let areaPathUpper = $derived(areaGeneratorUpper(tweenedData.current));

	// Reactive X coordinate for the critical pH threshold line
	let critPhX = $derived(xScale(critPhTween.current));
</script>

<div class="scatter-plot-div" bind:clientWidth={svgWidth}>
	{#if svgWidth}
		<svg id="wq-svg" width={svgWidth} height={svgHeight}>
			<defs>
				<!-- Clip path for the left side (green fill) -->
				<clipPath id="left-clip">
					<rect x="0" y="0" width={critPhX} height={boundedHeight} />
				</clipPath>
				<!-- Clip path for the right side (red fill) -->
				<clipPath id="right-clip">
					<rect x={critPhX} y="0" width={boundedWidth - critPhX} height={boundedHeight} />
				</clipPath>
				<!-- Clip path for UPPER(red fill) -->
				<clipPath id="upper-clip">
					<rect x="0" y="0" width={boundedWidth} height={boundedHeight} />
				</clipPath>

				<!-- <clipPath id="plot-bounds">
					<rect x="0" y="0" width={boundedWidth} height={boundedHeight} />
				</clipPath>
				<clipPath id="upper-clip" clip-path="url(#plot-bounds)">
					{#if areaPathUpper}<path d={areaPathUpper} />{/if}
					{#each upperExtensions as extension, i (i)}
						<rect x={extension.x} y="0" width={extension.width} height={extension.height} />
					{/each}
				</clipPath> -->
			</defs>

			<g transform={`translate(${50}, ${dimensions.margin.top})`}>
				<g transform={`translate(${margin.left}, ${margin.top})`}>
					<!-- Green Area (Left of Critical pH) -->
					<path d={areaPath} fill="rgba(0, 128, 0, 0.3)" clip-path="url(#left-clip)" />

					<!-- Red Area (Right of Critical pH) -->
					<path d={areaPath} fill="rgba(0, 128, 0, 0.3)" clip-path="url(#right-clip)" />
					<!-- <path d={areaPath} fill="rgba(255, 0, 0, 0.5)" clip-path="url(#right-clip)" /> -->

					<!-- UPPER AREA ?? -->
					<path d={areaPathUpper} fill="rgba(255, 0, 0, 0.3)" clip-path="url(#upper-clip)" />

					{#if critPhTween.current >= minChartX && critPhTween.current <= maxChartX}
						<line
							x1={xScale(phStore.value)}
							x2={xScale(critPhTween.current)}
							y1={yScale(tanStore.value)}
							y2={yScale(tanStore.value)}
							stroke="white"
							stroke-width={1}
							stroke-dasharray="5 5"
						/>

						<line
							x1={xScale(phStore.value)}
							x2={xScale(phStore.value)}
							y1={yScale(tanStore.value)}
							y2={yScale(critTan)}
							stroke="white"
							stroke-width={1}
							stroke-dasharray="5 5"
						/>

						<circle
							cx={xScale(phStore.value)}
							cy={yScale(tanStore.value)}
							r={3}
							fill="transparent"
							stroke="white"
							// fill={lineXcrit < lineX ? '#00c951' : 'red'}
						/>

						<!-- <text
							x={xScale(critPhTween.current - 0.1)}
							y={yScale(postoAtCritPhTween.current) - 4}
							text-anchor="middle"
							dy="-5"
							fill="#ffed29"
							font-size="14"
						>
							{tweenedData.current.x}
						</text> -->
					{:else}
						<text
							x={xScale(maxChartX - 0.1)}
							y={yScale(maxChartY) - 4}
							text-anchor="middle"
							dy="-5"
							fill="#ffed29"
							font-size="14"
						>
							{critPhTween.current.toFixed(2)} →
						</text>
					{/if}
				</g>

				<!-- <g transform={`translate(${margin.left}, ${margin.top})`}>
					<path d={linePath} fill="none" stroke="red" stroke-width="2" />
				</g> -->

				<g transform={`translate(${margin.left}, ${margin.top})`}>
					<!-- Green Line Stroke (Left of Critical pH) -->
					<path
						d={linePath}
						fill="none"
						stroke="#ffed29"
						stroke-width="2"
						clip-path="url(#upper-clip)"
					/>

					<!-- Red Line Stroke (Right of Critical pH) -->
					<!-- <path
						d={linePath}
						fill="none"
						stroke="#ffed29"
						stroke-width="2"
						// clip-path="url(#right-clip)"
					/> -->
				</g>

				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={xScale}
					position="bottom"
					title={{ text: 'pH (NBS Scale)', x: width / 2.5, y: 36, rotate: 0 }}
				/>
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={yScale}
					position="left"
					title={{ text: 'TA-N (mg/L)', x: -75, y: height / 20 - 50, rotate: -90 }}
				/>
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={xScale}
					position="top"
					title={{ text: '', x: -75, y: height / 20 - 50, rotate: -90 }}
				/>
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={yScale}
					position="none"
					title={{ text: '', x: -75, y: height / 20 - 50, rotate: -90 }}
				/>
			</g>
		</svg>
	{/if}
</div>
