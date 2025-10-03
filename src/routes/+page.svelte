<script lang="ts">
	import { onMount } from 'svelte';
	import { Engine, Scene, UniversalCamera, Vector3, HemisphericLight, SceneLoader, Color4, Color3 } from '@babylonjs/core';
	import '@babylonjs/loaders';

	let canvas: HTMLCanvasElement;
	let engine: Engine;
	let scene: Scene;
	let camera: UniversalCamera;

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
	let showViewer = $state(false);

	function initBabylon() {
		engine = new Engine(canvas, true);
		scene = new Scene(engine);
		scene.clearColor = new Color4(1, 1, 1, 1);
		scene.collisionsEnabled = true;
		scene.ambientColor = new Vector3(1, 1, 1);

		camera = new UniversalCamera('camera', new Vector3(0, 1.6, 0), scene);
		camera.attachControl(canvas, true);
		camera.speed = 0.3;
		camera.angularSensibility = 2000;
		camera.minZ = 0.1;
		camera.ellipsoid = new Vector3(0.01, 0.8, 0.01);
		camera.checkCollisions = true;
		camera.applyGravity = true;

		camera.keysUp = [87]; // W
		camera.keysDown = [83]; // S
		camera.keysLeft = [65]; // A
		camera.keysRight = [68]; // D

		const light = new HemisphericLight('light', new Vector3(0, 1, 0), scene);
		light.intensity = 2;
		light.diffuse = new Color3(1, 1, 1);
		light.specular = new Color3(0, 0, 0);
		light.groundColor = new Color3(1, 1, 1);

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
		scene?.meshes.forEach(mesh => {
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

				result.meshes.forEach(mesh => {
					mesh.position.subtractInPlace(center);
					mesh.checkCollisions = true;
				});

				// Position camera slightly above the lowest point
				const lowestY = min.y - center.y;
				camera.position = new Vector3(0, lowestY + 1.7, 0);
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
		if (showViewer) {
			loadModel(selectedProperty);
		}
	}

	function openViewer() {
		showViewer = true;
		setTimeout(() => {
			initBabylon();
		}, 50);
	}

	function closeViewer() {
		showViewer = false;
		engine?.dispose();
	}
</script>

<div class="container">
	<div class="left-section">
		<div class="select-wrapper">
			<select value={selectedProperty} onchange={handlePropertyChange}>
				{#each properties as property}
					<option value={property}>{property}</option>
				{/each}
			</select>
		</div>

		<button class="play-button" onclick={openViewer}>
			<svg width="24" height="24" viewBox="0 0 24 24" fill="none">
				<path d="M8 5v14l11-7z" fill="currentColor"/>
			</svg>
			<span>View {selectedProperty}</span>
		</button>
	</div>

	<div class="right-section">
		<h1>LIDAR Property Tours</h1>

		<p class="demo-notice"><strong>This is a technology demonstration.</strong></p>

		<p class="highlight">SCAN A ROOM ON YOUR PHONE. UPLOAD TO DASHBOARD. EMBED IN BOSTON PADS.</p>

		<p>Experience interactive 3D walkthroughs of scanned properties using LIDAR technology. Walk through properties as if you were there.</p>

		<h2>Controls</h2>
		<ul>
			<li><strong>W</strong> - Move forward</li>
			<li><strong>S</strong> - Move backward</li>
			<li><strong>A</strong> - Move left</li>
			<li><strong>D</strong> - Move right</li>
			<li><strong>Mouse</strong> - Look around</li>
		</ul>

		<p class="instruction">Select a property and click the play button to start the tour.</p>

		<h2>The Vision</h2>
		<p class="features-intro">Features we're building to revolutionize property listings:</p>

		<h3>Mobile Scanning</h3>
		<p>Pull out your iPhone, open the app, and scan any room in minutes using built-in LIDAR. The technology is already in your pocket—we're making it dead simple to capture professional-quality 3D tours without expensive equipment or technical expertise.</p>

		<h3>Instant Dashboard Upload</h3>
		<p>Scans automatically sync to your property management dashboard. Review, organize, and manage your entire portfolio of 3D tours from one central location. Track which properties have tours, monitor viewer engagement, and update scans as units are refreshed.</p>

		<h3>One-Click Boston Pads Integration</h3>
		<p>Embedding tours into listing pages will be effortless. Copy a single line of code, paste it into your Boston Pads listing, and renters can explore the property instantly. No plugins, no downloads—just click and walk through.</p>

		<h3>AI Enhancement</h3>
		<p>Our planned AI upscaling will automatically clean up scan quality, removing artifacts and noise while preserving authentic details. The system will intelligently fill gaps and smooth surfaces, transforming raw LIDAR data into pristine virtual environments.</p>

		<h3>Virtual Staging</h3>
		<p>Imagine showing empty units fully furnished through AI. We're developing tools that will let prospective tenants visualize different furniture arrangements and décor styles in real-time—placing virtual furniture, changing wall colors, and swapping flooring while maintaining photorealistic accuracy within the actual scanned space.</p>
	</div>
</div>

{#if showViewer}
	<div class="modal-overlay">
		<div class="modal">
			<button class="close-button" onclick={closeViewer}>×</button>
			{#if isLoading}
				<div class="loading">Loading...</div>
			{/if}
			<canvas bind:this={canvas}></canvas>
		</div>
	</div>
{/if}

<style>
	.container {
		width: 100vw;
		height: 100vh;
		display: flex;
		background: #fafafa;
	}

	.left-section {
		flex: 1;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 2rem;
		padding: 3rem;
	}

	.right-section {
		flex: 1;
		display: flex;
		flex-direction: column;
		padding: 3rem 4rem;
		background: white;
		overflow-y: auto;
	}

	h1 {
		font-size: 2.5rem;
		font-weight: 600;
		color: #1d1d1f;
		margin: 0 0 1rem 0;
		letter-spacing: -0.03em;
	}

	h2 {
		font-size: 1.25rem;
		font-weight: 600;
		color: #1d1d1f;
		margin: 2rem 0 1rem 0;
		letter-spacing: -0.02em;
	}

	p {
		font-size: 1.125rem;
		line-height: 1.6;
		color: #515154;
		margin: 0 0 1rem 0;
	}

	.instruction {
		margin-top: 2rem;
		color: #86868b;
		font-size: 1rem;
	}

	ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	li {
		padding: 0.5rem 0;
		font-size: 1rem;
		color: #515154;
	}

	strong {
		display: inline-block;
		min-width: 2rem;
		padding: 0.25rem 0.5rem;
		background: #f5f5f7;
		border-radius: 0.375rem;
		font-weight: 500;
		color: #1d1d1f;
		margin-right: 0.75rem;
	}

	.select-wrapper {
		position: relative;
		width: 100%;
		max-width: 20rem;
	}

	select {
		appearance: none;
		width: 100%;
		padding: 1rem 3rem 1rem 1.5rem;
		font-size: 1.125rem;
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
		right: 1.25rem;
		top: 50%;
		transform: translateY(-50%);
		width: 0;
		height: 0;
		border-left: 5px solid transparent;
		border-right: 5px solid transparent;
		border-top: 6px solid #86868b;
		pointer-events: none;
	}

	.play-button {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 1rem 2rem;
		font-size: 1.125rem;
		font-weight: 500;
		color: white;
		background: #0071e3;
		border: none;
		border-radius: 0.75rem;
		cursor: pointer;
		transition: all 0.2s ease;
		outline: none;
	}

	.play-button:hover {
		background: #0077ed;
		transform: translateY(-1px);
		box-shadow: 0 4px 12px rgba(0, 113, 227, 0.3);
	}

	.play-button:active {
		transform: translateY(0);
	}

	.modal-overlay {
		position: fixed;
		inset: 0;
		background: rgba(0, 0, 0, 0.8);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
		padding: 2rem;
	}

	.modal {
		position: relative;
		width: 95vw;
		height: 90vh;
		background: white;
		border-radius: 1rem;
		overflow: hidden;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
	}

	.close-button {
		position: absolute;
		top: 1rem;
		right: 1rem;
		width: 3rem;
		height: 3rem;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 2rem;
		color: #1d1d1f;
		background: rgba(255, 255, 255, 0.9);
		backdrop-filter: blur(10px);
		border: 1px solid rgba(0, 0, 0, 0.1);
		border-radius: 50%;
		cursor: pointer;
		transition: all 0.2s ease;
		z-index: 10;
		outline: none;
		line-height: 1;
	}

	.close-button:hover {
		background: white;
		transform: scale(1.05);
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
		padding: 1.5rem 3rem;
		background: rgba(255, 255, 255, 0.95);
		border-radius: 1rem;
		font-size: 1.125rem;
		font-weight: 500;
		color: #1d1d1f;
		box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
		z-index: 10;
	}
</style>
