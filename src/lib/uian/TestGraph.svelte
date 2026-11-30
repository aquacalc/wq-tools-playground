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
		percentNh3ForTemp,
		critPhFreeForTanMillero,
		phFreeToPhNbs,
		phNbsToPhFree
	} from '#lib/wq-brains/CarbCalcFunctions.js';

	const range = (start: number, stop: number, step: number): number[] =>
		Array.from(
			{ length: Math.floor((stop - start) / step) + 1 },
			(_, i): number => start + i * step
		);

	const tempRangeC = range(4, 40, 0.5);
	const phRange = range(6, 9, 0.1);

	// Reactive tweened dataset for smooth curve transitions when store values change
	const tweenedData = Tween.of(
		() =>
			phRange.map((ph) => ({
				x: ph,
				y: percentNh3ForTemp(tempStore.value + 273.15, salStore.value, ph)
			})),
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

	const typedD3 = d3 as unknown as {
		scaleLinear: () => LinearScale;
		line: () => LineGenerator;
		curveCatmullRom: { alpha(alpha: number): unknown };
		axisBottom: (scale: LinearScale) => unknown;
		axisLeft: (scale: LinearScale) => unknown;
	};

	const dummyData = [
		{ x: 0, y: 2 },
		{ x: 0.1, y: 1.9 },
		{ x: 0.2, y: 1.8 },
		{ x: 0.3, y: 1.7 },
		{ x: 0.4, y: 1.6 },
		{ x: 0.5, y: 1.5 },
		{ x: 0.6, y: 1.4 },
		{ x: 0.7, y: 1.3 },
		{ x: 0.8, y: 1.2 },
		{ x: 0.9, y: 1.1 },
		{ x: 1, y: 1 },
		{ x: 2, y: 2 },
		{ x: 3, y: 3 }
	];

	// ** -- Set Chart Dimensions -- ** //
	let svgWidth = $state(650);
	let svgHeight = $state(450);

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
	let minChartX = 6;
	let maxChartX = 8.5;
	let minChartY = 0.0;
	let maxChartY = 30.0;

	// Tweened domains for smooth axis scaling transitions
	const xDomainTween = Tween.of(() => [minChartX, maxChartX], { duration: 400, easing: cubicOut });
	const yDomainTween = Tween.of(() => [minChartY, maxChartY], { duration: 400, easing: cubicOut });

	let xScale = $derived(
		typedD3.scaleLinear().domain(xDomainTween.current).range([0, boundedWidth])
	);

	let yScale = $derived(
		typedD3.scaleLinear().domain(yDomainTween.current).range([boundedHeight, 0])
	);

	let yScalePpm = $derived(typedD3.scaleLinear().domain([0, 400]).range([boundedHeight, 0]));

	// Line generator configured with tweened data and scales
	let lineGenerator = $derived(
		typedD3
			.line()
			.x((d: ChartPoint) => xScale(d.x))
			.y((d: ChartPoint) => yScale(d.y))
			.curve(typedD3.curveCatmullRom.alpha(0.85))
	);

	let linePath = $derived(lineGenerator(tweenedData.current));
</script>

<div class="scatter-plot-div" bind:clientWidth={svgWidth}>
	{#if svgWidth}
		<svg id="wq-svg" width={svgWidth} height={svgHeight}>
			<g transform={`translate(${50}, ${dimensions.margin.top})`}>
				<!-- DATA -->
				<g transform={`translate(${margin.left}, 0)`}>
					<path d={linePath} fill="none" stroke="red" stroke-width="2" />
				</g>

				<!-- AXES -->
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={xScale}
					position="bottom"
					title={{ text: 'pH (NBS Scale)', x: width / 2, y: 33, rotate: 0 }}
				/>
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={yScale}
					position="left"
					title={{ text: 'pH (NBS Scale)', x: -140, y: height / 20 - 50, rotate: -90 }}
				/>
			</g>
		</svg>
	{/if}
</div>


<!-- ----------- -->

<!-- <script lang="ts">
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
		percentNh3ForTemp,
		critPhFreeForTanMillero,
		phFreeToPhNbs,
		phNbsToPhFree
	} from '#lib/wq-brains/CarbCalcFunctions.js';

	const range = (start: number, stop: number, step: number): number[] =>
		Array.from(
			{ length: Math.floor((stop - start) / step) + 1 },
			(_, i): number => start + i * step
		);

	const tempRangeC = range(4, 40, 0.5);
	const phRange = range(6, 9, 0.1);

	// Reactive tweened dataset for smooth curve transitions when store values change
	const tweenedData = Tween.of(
		() =>
			phRange.map((ph) => ({
				x: ph,
				y: percentNh3ForTemp(tempStore.value + 273.15, salStore.value, ph)
			})),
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

	const typedD3 = d3 as unknown as {
		scaleLinear: () => LinearScale;
		line: () => LineGenerator;
		curveCatmullRom: { alpha(alpha: number): unknown };
		axisBottom: (scale: LinearScale) => unknown;
		axisLeft: (scale: LinearScale) => unknown;
	};

	const dummyData = [
		{ x: 0, y: 2 },
		{ x: 0.1, y: 1.9 },
		{ x: 0.2, y: 1.8 },
		{ x: 0.3, y: 1.7 },
		{ x: 0.4, y: 1.6 },
		{ x: 0.5, y: 1.5 },
		{ x: 0.6, y: 1.4 },
		{ x: 0.7, y: 1.3 },
		{ x: 0.8, y: 1.2 },
		{ x: 0.9, y: 1.1 },
		{ x: 1, y: 1 },
		{ x: 2, y: 2 },
		{ x: 3, y: 3 }
	];

	// ** -- Set Chart Dimensions -- ** //
	let svgWidth = $state(650);
	let svgHeight = $state(450);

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
	let minChartX = 6;
	let maxChartX = 8.5;
	let minChartY = 0.0;
	let maxChartY = 30.0;

	// Tweened domains for smooth axis scaling transitions
	const xDomainTween = Tween.of(() => [minChartX, maxChartX], { duration: 400, easing: cubicOut });
	const yDomainTween = Tween.of(() => [minChartY, maxChartY], { duration: 400, easing: cubicOut });

	let xScale = $derived(
		typedD3.scaleLinear().domain(xDomainTween.current).range([0, boundedWidth])
	);

	let yScale = $derived(
		typedD3.scaleLinear().domain(yDomainTween.current).range([boundedHeight, 0])
	);

	let yScalePpm = $derived(typedD3.scaleLinear().domain([0, 400]).range([boundedHeight, 0]));

	// Line generator configured with tweened data and scales
	let lineGenerator = $derived(
		typedD3
			.line()
			.x((d: ChartPoint) => xScale(d.x))
			.y((d: ChartPoint) => yScale(d.y))
			.curve(typedD3.curveCatmullRom.alpha(0.85))
	);

	let linePath = $derived(lineGenerator(tweenedData.current));
</script>

<div class="scatter-plot-div" bind:clientWidth={svgWidth}>
	{#if svgWidth}
		<svg id="wq-svg" width={svgWidth} height={svgHeight}>
			<g transform={`translate(${50}, ${dimensions.margin.top})`}>
				
            
				<g transform={`translate(${margin.left}, 0)`}>
					<path d={linePath} fill="none" stroke="red" stroke-width="2" />
				</g>

				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={xScale}
					position="bottom"
					title={{ text: 'pH (NBS Scale)', x: width / 2, y: 33, rotate: 0 }}
				/>
				<Axis
					width={dimensions.width}
					height={boundedHeight}
					margin={dimensions.margin}
					scale={yScale}
					position="left"
					title={{ text: 'pH (NBS Scale)', x: -140, y: height / 20 - 50, rotate: -90 }}
				/>
			</g>
		</svg>
	{/if}
</div> -->
