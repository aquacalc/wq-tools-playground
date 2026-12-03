<script lang="ts">
	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';

	let {
		min_scale = 0,
		max_scale = 40,
		step = 0.1,
		id = 'dummy-id',
		options = [],
		store
	}: {
		min_scale?: number;
		max_scale?: number;
		step?: number;
		id: string;
		options: string[];
		store: { value: number; set: (value: number) => void };
	} = $props();

	// Tween the value smoothly whenever store.value changes
	const tweenedValue = Tween.of(() => store.value, {
		duration: 350,
		easing: cubicOut
	});
</script>

<!--
	The label is the flex item: it takes whatever width is left in the card (flex-1) and is allowed to
	shrink below its content (min-w-0). The input fills the label, so nothing has a fixed width.
-->
<label
	class="range-input-label block min-w-0 flex-1 ps-4 text-left max-[40rem]:ps-2"
	for={`${id}-slider`}
>
	<input
		id={`${id}-slider`}
		type="range"
		class="block w-full cursor-pointer touch-pan-y max-[40rem]:h-8"
		value={tweenedValue.current}
		// value={store.value}
		oninput={(e) => store.set(+e.currentTarget.value)}
		min={min_scale}
		max={max_scale}
		{step}
		list={`${id}-markers`}
	/>

	<!-- display: none by default, so it needs no classes -->
	<datalist id={`${id}-markers`}>
		{#each options as opt (opt)}
			<option value={+opt} label={opt}></option>
		{/each}
	</datalist>
</label>
