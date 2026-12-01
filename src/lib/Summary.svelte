<script lang="ts">
	import TestGraph from './uian/TestGraph.svelte';

	let {
		temp = 28,
		sal = 34.5,
		ph = 7.5,
		tan = 0.15,
		critPh = 7,
		uian
	}: {
		temp?: number;
		sal?: number;
		ph?: number;
		tan?: number;
		critPh?: number;
		uian?: number;
	} = $props();
</script>

<div class="mx-80 my-6 w-[500] rounded border border-yellow-400 p-2 pb-0">
	<!-- <h1>Summary</h1> -->

	<div class="grid-container">
		<div class="grid-item">
			<table class="custom-table">
				<!-- <thead>
    <tr>
      <th>Header 1</th>
      <th>Header 2</th>
    </tr>
  </thead> -->
				<tbody>
					<tr>
						<td>pH {ph.toFixed(2)} (NBS )</td>
						<td class="text-[#ffed29]">{critPh.toFixed(2)}</td>
					</tr>
					<tr>
						<td>TA-N {tan.toFixed(2)} mg/L</td>
						<td>UIA-N {uian?.toFixed(2)} µg/L</td>
					</tr>
					<tr>
						<td>{temp.toFixed(1)}º C</td>
						<td>{uian !== undefined ? ((100 * uian) / (tan * 1000)).toFixed(2) : ''}%</td>
					</tr>
					<tr>
						<td>{sal.toFixed(1)}‰</td>
						<td>Row 3, Cell 2</td>
					</tr>
				</tbody>
			</table>
		</div>
		<div class="grid-item">
			<section class="m-8 flex flex-col items-center">
				<TestGraph {critPh} />
			</section>
		</div>
	</div>
</div>

<style>
	.grid-container {
		display: grid;
		gap: 1rem; /* Space between items */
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
			grid-template-rows: repeat(2, 1fr);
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
		font-size: 1.25rem;
	}
</style>
