<script lang="ts">
	import { onMount } from 'svelte';
	import { Engine, Scene, ArcRotateCamera, Vector3, HemisphericLight, SceneLoader, Color4 } from '@babylonjs/core';
	import '@babylonjs/loaders';

	let canvas: HTMLCanvasElement;
	let engine: Engine;
	let scene: Scene;
	let camera: ArcRotateCamera;

	const properties = [
		'410',
		'413',
		'416',
		'420',
		'10_2_2025',
		'10_2_2025 2',
		'10_2_2025 3',
		'10_2_2025 4'
	];

	let selectedProperty = $state(properties[0]);
	let isLoading = $state(false);

	function initBabylon() {
		engine = new Engine(canvas, true);
		scene = new Scene(engine);
		scene.clearColor = new Color4(0.95, 0.95, 0.97, 1);

		camera = new ArcRotateCamera(
			'camera',
			Math.PI / 2,
			Math.PI / 2,
			10,
			Vector3.Zero(),
			scene
		);
		camera.attachControl(canvas, true);
		camera.wheelPrecision = 50;
		camera.minZ = 0.1;

		const light = new HemisphericLight('light', new Vector3(0, 1, 0), scene);
		light.intensity = 1.2;

		engine.runRenderLoop(() => {
			scene.render();
		});

		window.addEventListener('resize', () => {
			engine.resize();
		});

		loadModel(selectedProperty);
	}

	async function loadModel(propertyName: string) {
		isLoading = true;

		// Clear existing meshes
		scene.meshes.forEach(mesh => {
			if (mesh.name !== 'camera') {
				mesh.dispose();
			}
		});

		try {
			const result = await SceneLoader.ImportMeshAsync(
				'',
				`/scans/${propertyName}/`,
				`${propertyName}.obj`,
				scene
			);

			if (result.meshes.length > 0) {
				// Calculate bounding box for entire model
				const rootMesh = result.meshes[0];
				rootMesh.computeWorldMatrix(true);

				let min = new Vector3(Infinity, Infinity, Infinity);
				let max = new Vector3(-Infinity, -Infinity, -Infinity);

				result.meshes.forEach(mesh => {
					const boundingInfo = mesh.getBoundingInfo();
					const boundingMin = boundingInfo.boundingBox.minimumWorld;
					const boundingMax = boundingInfo.boundingBox.maximumWorld;

					min = Vector3.Minimize(min, boundingMin);
					max = Vector3.Maximize(max, boundingMax);
				});

				const center = Vector3.Center(min, max);
				const size = max.subtract(min);

				// Center all meshes
				result.meshes.forEach(mesh => {
					mesh.position.subtractInPlace(center);
				});

				// Adjust camera
				camera.target = Vector3.Zero();
				camera.radius = size.length() * 1.5;
			}
		} catch (error) {
			console.error('Error loading model:', error);
		} finally {
			isLoading = false;
		}
	}

	function handlePropertyChange(event: Event) {
		const target = event.target as HTMLSelectElement;
		selectedProperty = target.value;
		loadModel(selectedProperty);
	}

	onMount(() => {
		initBabylon();

		return () => {
			engine?.dispose();
		};
	});
</script>

<div class="container">
	<header>
		<h1>Property Tours</h1>
		<div class="select-wrapper">
			<select value={selectedProperty} onchange={handlePropertyChange}>
				{#each properties as property}
					<option value={property}>{property}</option>
				{/each}
			</select>
		</div>
	</header>

	<div class="viewer-container">
		{#if isLoading}
			<div class="loading">Loading...</div>
		{/if}
		<canvas bind:this={canvas}></canvas>
	</div>
</div>

<style>
	.container {
		width: 100vw;
		height: 100vh;
		display: flex;
		flex-direction: column;
		background: #fafafa;
	}

	header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 1.5rem 2rem;
		background: rgba(255, 255, 255, 0.8);
		backdrop-filter: blur(10px);
		border-bottom: 1px solid rgba(0, 0, 0, 0.06);
	}

	h1 {
		font-size: 1.5rem;
		font-weight: 600;
		color: #1d1d1f;
		margin: 0;
		letter-spacing: -0.02em;
	}

	.select-wrapper {
		position: relative;
	}

	select {
		appearance: none;
		padding: 0.5rem 2.5rem 0.5rem 1rem;
		font-size: 0.9375rem;
		font-weight: 400;
		color: #1d1d1f;
		background: white;
		border: 1px solid rgba(0, 0, 0, 0.1);
		border-radius: 0.75rem;
		cursor: pointer;
		transition: all 0.2s ease;
		outline: none;
	}

	select:hover {
		border-color: rgba(0, 0, 0, 0.2);
	}

	select:focus {
		border-color: #0071e3;
		box-shadow: 0 0 0 4px rgba(0, 113, 227, 0.1);
	}

	.select-wrapper::after {
		content: '';
		position: absolute;
		right: 1rem;
		top: 50%;
		transform: translateY(-50%);
		width: 0;
		height: 0;
		border-left: 4px solid transparent;
		border-right: 4px solid transparent;
		border-top: 5px solid #86868b;
		pointer-events: none;
	}

	.viewer-container {
		position: relative;
		flex: 1;
		overflow: hidden;
	}

	canvas {
		width: 100%;
		height: 100%;
		display: block;
		outline: none;
	}

	.loading {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		padding: 1rem 2rem;
		background: rgba(255, 255, 255, 0.95);
		border-radius: 1rem;
		font-size: 0.9375rem;
		font-weight: 500;
		color: #1d1d1f;
		box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
		z-index: 10;
	}
</style>
