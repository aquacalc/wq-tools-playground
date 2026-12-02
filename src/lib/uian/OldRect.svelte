<script lang="ts">
	// @ts-expect-error d3 declarations are not installed in this project.
	import * as d3 from 'd3';

	import { fade } from 'svelte/transition';

	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';

	let {
		width = 500,
		height = 70,
		borderRadius = 0,
		min_scale = 0,
		max_scale = 50,
		steps = 5,
		x_pos = 12.5,
		line_color = 'yellow',
		line_width = 5,
		critUianPos = 12.5
	}: {
		width?: number;
		height?: number;
		borderRadius?: number;
		min_scale?: number;
		max_scale?: number;
		steps?: number;
		x_pos?: number;
		line_color?: string;
		line_width?: number;
		critUianPos: number;
	} = $props();

	const axisHeight = 30; // room below the rectangle for tick marks and labels
	const tickSize = 6;

	let baseColor = $derived(
		(
			d3 as unknown as {
				color: (value: string) => { darker: (amount?: number) => { toString(): string } } | null;
			}
		).color('#22c55e')
	);
	let strokeColor = $derived(baseColor ? baseColor.darker(0.5).toString() : '#15803d');

	let xScale: (value: number) => number = $derived((value: number) => {
		const domainWidth = max_scale - min_scale;
		return domainWidth === 0 ? width / 2 : ((value - min_scale) / domainWidth) * width;
	});

	let ticks: number[] = $derived(
		steps > 0 && max_scale > min_scale && Number.isFinite(steps)
			? Array.from(
					{ length: Math.ceil((max_scale - min_scale) / steps + 0.5) },
					(_, index) => +(min_scale + index * steps).toPrecision(12)
				)
			: []
	);

	const tPos = new Tween(0, { duration: 750, easing: cubicOut });

	$effect(() => {
		if (Number.isFinite(x_pos)) tPos.target = x_pos;
	});

	const tPosCrit = new Tween(12.5, { duration: 750, easing: cubicOut });

	$effect(() => {
		if (Number.isFinite(critUianPos)) tPosCrit.target = critUianPos;
	});

	let lineX = $derived(xScale(tPos.current));
	let lineVisible = $derived(tPos.current >= min_scale && tPos.current <= max_scale);

	let lineXcrit = $derived(xScale(tPosCrit.current));
	let lineVisibleCrit = $derived(tPosCrit.current >= min_scale && tPosCrit.current <= max_scale);

	let gradientStops = $derived.by(() => {
		const domainWidth = max_scale - min_scale;
		if (domainWidth === 0) return { yellowStart: '50%', yellowEnd: '50%' };

		const currentFraction = (tPos.current - min_scale) / domainWidth;
		const centerPercent = Math.max(0, Math.min(100, currentFraction * 100));

		const halfBandWidth = 0.5;
		const yellowStart = Math.max(0, centerPercent - halfBandWidth);
		const yellowEnd = Math.min(100, centerPercent + halfBandWidth);

		return {
			yellowStart: `${yellowStart.toFixed(2)}%`,
			yellowEnd: `${yellowEnd.toFixed(2)}%`
		};
	});

	const gradientId = `linear-gradient-${Math.random().toString(36).substring(2, 9)}`;
</script>

<div class="svg-container">
	<svg
		viewBox="0 0 {width} {height + axisHeight}"
		role="img"
		aria-label="Rectangle with a horizontal axis from {min_scale} to {max_scale} and a vertical line at {x_pos}"
	>
		<defs>
			<linearGradient id={gradientId} x1="0%" y1="0%" x2="100%" y2="0%">
				<stop offset="0%" stop-color="#14532d" />
				<stop offset={gradientStops.yellowStart} stop-color="#86efac" />
				<stop offset={gradientStops.yellowStart} stop-color="#eab308" />
				<stop offset={gradientStops.yellowEnd} stop-color="#eab308" />
				<stop offset={gradientStops.yellowEnd} stop-color="#fca5a5" />
				<stop offset="100%" stop-color="#7f1d1d" />
			</linearGradient>
		</defs>

		<rect
			{width}
			{height}
			fill="url(#{gradientId})"
			stroke={strokeColor}
			stroke-width="1"
			rx={borderRadius}
			ry={borderRadius}
		/>

		<text
			class="wq-props"
			x={lineX}
			y={height * 1.55}
			font-size={16}
			fill="#FFED29"
			text-anchor="middle"
		>
			critical: {x_pos.toFixed(1)} µg/L
		</text>

		{#if lineVisible}
			<line
				x1={lineX}
				x2={lineX}
				y1={height + 5}
				y2="0"
				stroke={line_color}
				stroke-width={line_width}
			/>
		{/if}

		{#if lineVisibleCrit}
			<text
				class="wq-props"
				x={lineXcrit}
				y={-8}
				font-size={16}
				fill={lineXcrit < lineX ? '#00c951' : 'red'}
				text-anchor="middle"
			>
				<tspan fill={lineXcrit < lineX ? '#00c951' : 'red'}>estimated</tspan>: {critUianPos.toFixed(
					2
				)} µg/L
			</text>

			<line
				x1={lineXcrit}
				x2={lineXcrit}
				y1={height}
				y2="-5"
				stroke="white"
				stroke-width={2}
				stroke-dasharray="5 5"
			/>
		{:else}
			<text
				x={xScale(50)}
				y={-5}
				fill="red"
				text-anchor="middle"
			>
				estimated: {critUianPos.toFixed(1)} µg/L →
			</text>
		{/if}

		<g class="axis" transform="translate(0, {height})" text-anchor="middle">
			<line x1="0" x2={width} stroke="currentColor" />
			{#each ticks as tick (tick)}
				<g transform="translate({xScale(tick)}, 0)">
					<line y2={tickSize} stroke="currentColor" />
					<text y={tickSize + 4} dy="0.71em" fill="currentColor">{tick}</text>
				</g>
			{/each}
		</g>
	</svg>
</div>

<style>
	.svg-container {
		width: 100%;
		max-width: 40rem;
		overflow: visible;
	}

	svg {
		width: 100%;
		height: auto;
		display: block;
		overflow: visible;
	}

	.axis text {
		font-size: 11px;
	}
</style>
