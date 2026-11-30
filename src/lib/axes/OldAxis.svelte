

<script>
	// I've migrated Axis.svelte to runes. The D3 drawing code is unchanged, and the svelte/legacy import is gone. It compiles in runes mode with no warnings (Svelte 5.59.2). I also mounted it in jsdom for all four positions and changed width from 500 to 800. Each axis drew correctly: 7 ticks for bottom and left, 13 for right, and none for top. The bottom label's x moved from 250 to 400, and the right axis moved from translate(550, 20) to translate(850, 20).

	// What changed:

	// run(...) is now $derived.by plus $effect. The old run block assigned transform, text, x, y, rotate and anchor inside the effect. Now a $derived.by computes the axis, transform and label from position, width, height, margin and scale. The $effect only draws, and it no longer writes to state.
	// transform is a derived value, so the template line <g class="axis" bind:this={g} {transform} /> is unchanged.
	// The title object and the let { text, x, y, … } = $state(title) destructuring are gone. Destructured $state doesn't stay reactive, so those values were just plain locals.
	// Unused import removed: selectAll was imported but never used.
	// Unknown position: it now draws nothing. Before, it would throw, because select(g).call(undefined) fails.

	// Behavior to know about:

	// The bottom label isn't centered. anchor = "center" isn't a valid SVG text-anchor value (valid ones are start, middle, end). Browsers ignore it, so the label starts at x = width / 2 and runs to the right. I left it as it was and added a comment. If you want it centered, change it to "middle", which will shift the label left, so you may want to re-tune y and x afterwards.
	// scale changes in place: the axis redraws when scale is replaced with a new object, as before. If a parent changes a scale's domain in place without reassigning it, nothing redraws. Wrapping the scale in $derived in the parent fixes that.
	// Client only: $effect doesn't run on the server, so the axis is drawn in the browser only, as D3 needs a DOM.

	// see: Tom Février's https://github.com/TomFevrier/svelte-d3-demo/blob/master/src/ScatterPlot.svelte

	import { select } from 'd3-selection';
	import { axisBottom, axisLeft, axisRight, axisTop } from 'd3-axis';

	let { width, height, margin, position, scale } = $props();

	let g = $state();

	// Everything that depends on `position` and the size props is derived. The $effect below
	// then only has to draw, and it no longer writes to state (which the old run() did).
	let config = $derived.by(() => {
		switch (position) {
			case 'bottom':
				return {
					axis: axisBottom(scale).tickSizeOuter(0).ticks(7),
					transform: `translate(${margin.left}, ${height + margin.top})`,
					title: {
						text: 'Dissolved Inorganic Carbon [mmol/kg]',
						x: width / 2,
						y: 33,
						rotate: 0,
						// [NB] "center" is not a valid SVG text-anchor (the browser falls back to "start").
						//      Kept as it was; use "middle" if the label should be centred on x.
						anchor: 'center'
					}
				};

			case 'left':
				return {
					axis: axisLeft(scale).tickSizeOuter(0).ticks(7),
					transform: `translate(${margin.left}, ${margin.top})`,
					title: {
						text: 'Alkalinity [meq/kg]',
						x: -140,
						y: height / 20 - 50,
						rotate: -90,
						anchor: 'middle'
					}
				};

			case 'right':
				return {
					axis: axisRight(scale).tickSizeOuter(0).ticks(12),
					transform: `translate(${width + margin.left}, ${margin.top})`,
					title: {
						text: 'Alkalinity [ppm]',
						x: -140,
						y: 45,
						rotate: -90,
						anchor: 'middle'
					}
				};

			// [NB] Firefox won't display outline/border of 'invisible' <rect>,
			//      so the WQ Map's top border is missing
			// see: https://stackoverflow.com/questions/17271325/firefox-applying-border-outline-css-properties-to-svg-elements
			// Add 'blank' top axis as a substitute, eh?
			case 'top':
				return {
					axis: axisTop(scale).tickSizeOuter(0).ticks(0),
					transform: `translate(${margin.left}, ${margin.top})`,
					title: { text: '', x: 0, y: 0, rotate: 0, anchor: 'middle' }
				};

			default:
				return null; // unknown position: draw nothing instead of throwing
		}
	});

	let transform = $derived(config?.transform);

	// Draw with D3 whenever the config changes (and once the <g> exists).
	$effect(() => {
		if (!g || !config) return;
		const { axis, title } = config;

		select(g).selectAll('*').remove();

		select(g)
			.call(axis)
			.append('text')
			.style('transform', `rotate(${title.rotate}deg)`)
			.style('text-anchor', title.anchor)
			.attr('x', title.x)
			.attr('y', title.y)
			.style('font-size', '0.85rem')
			.style('fill', '#414141')
			.text(title.text);
	});
</script>

<g class="axis" bind:this={g} {transform} />

<style>
	.axis {
		color: var(--axis-color);
		opacity: 0.85;
		/* font-size: 5rem; */
	}
</style>
