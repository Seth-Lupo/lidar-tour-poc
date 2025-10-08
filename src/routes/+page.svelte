<script lang="ts">
	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';
	import { Engine, Scene, UniversalCamera, Vector3, HemisphericLight, SceneLoader, Color4, Color3 } from '@babylonjs/core';
	import '@babylonjs/loaders';

	let canvas: HTMLCanvasElement;
	let engine: Engine;
	let scene: Scene;
	let camera: UniversalCamera;

	const ROOM_ID = '410';

	let isLoading = $state(false);
	let showViewer = $state(false);
	let babylonReady = $state(false);
	let pressedKeys = $state(new Set<string>());
	let showControls = $state(true);
	let hasInteracted = $state(false);
	let canDetectInteraction = $state(false);
	let isMouseDown = $state(false);

	// Preload assets and initialize Babylon in background
	onMount(() => {
		initializeInBackground();

		// Track key presses for visual feedback and hide controls on interaction
		const handleKeyDown = (e: KeyboardEvent) => {
			const key = e.key.toUpperCase();
			if (['W', 'A', 'S', 'D'].includes(key)) {
				pressedKeys.add(key);
				pressedKeys = pressedKeys; // Trigger reactivity
				if (canDetectInteraction) {
					hideControlsOnInteraction();
				}
			}
		};

		const handleKeyUp = (e: KeyboardEvent) => {
			const key = e.key.toUpperCase();
			pressedKeys.delete(key);
			pressedKeys = pressedKeys; // Trigger reactivity
		};

		// Track mouse dragging to hide controls
		const handleMouseDown = () => {
			isMouseDown = true;
		};

		const handleMouseUp = () => {
			isMouseDown = false;
		};

		const handleMouseMove = () => {
			// Only trigger on drag (mouse down + move)
			if (isMouseDown && showViewer && !hasInteracted && canDetectInteraction) {
				hideControlsOnInteraction();
			}
		};

		window.addEventListener('keydown', handleKeyDown);
		window.addEventListener('keyup', handleKeyUp);
		window.addEventListener('mousedown', handleMouseDown);
		window.addEventListener('mouseup', handleMouseUp);
		window.addEventListener('mousemove', handleMouseMove);

		return () => {
			window.removeEventListener('keydown', handleKeyDown);
			window.removeEventListener('keyup', handleKeyUp);
			window.removeEventListener('mousedown', handleMouseDown);
			window.removeEventListener('mouseup', handleMouseUp);
			window.removeEventListener('mousemove', handleMouseMove);
		};
	});

	function hideControlsOnInteraction() {
		if (!hasInteracted) {
			hasInteracted = true;
			showControls = false;
			// Clear pressed keys when controls hide
			pressedKeys.clear();
			pressedKeys = pressedKeys;
		}
	}

	async function initializeInBackground() {
		// Preload the assets
		const assets = [
			`/scans/${ROOM_ID}/${ROOM_ID}.obj`,
			`/scans/${ROOM_ID}/${ROOM_ID}.mtl`,
			`/scans/${ROOM_ID}/textures/28b834b73ca66e050e7e4e5fe4fa0828.jpg`,
			`/scans/${ROOM_ID}/textures/9f1c9d0b8c41cd4a7bfafbd6c8e9215e.jpg`
		];

		for (const asset of assets) {
			try {
				await fetch(asset);
			} catch (error) {
				console.warn(`Failed to preload ${asset}:`, error);
			}
		}

		// Initialize Babylon and load the model
		await initBabylon();
	}

	async function initBabylon() {
		engine = new Engine(canvas, true);
		scene = new Scene(engine);
		scene.clearColor = new Color4(1, 1, 1, 1);
		scene.collisionsEnabled = true;
		scene.ambientColor = new Vector3(1, 1, 1);

		camera = new UniversalCamera('camera', new Vector3(0, 1.6, 0), scene);
		camera.attachControl(canvas, false); // Don't attach controls yet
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
			if (showViewer) {
				scene.render();
			}
		});

		window.addEventListener('resize', () => {
			engine.resize();
		});

		await loadModel(ROOM_ID);
		babylonReady = true;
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

	function openViewer() {
		if (!babylonReady) return;
		showViewer = true;
		// Reset controls visibility and interaction state
		showControls = true;
		hasInteracted = false;
		canDetectInteraction = false;
		isMouseDown = false;

		// Attach camera controls when viewer opens
		camera.attachControl(canvas, true);

		// Enable interaction detection after controls have fully appeared
		setTimeout(() => {
			canDetectInteraction = true;
		}, 800); // Wait for fade in animation (400ms + 200ms delay + buffer)
	}

	function closeViewer() {
		showViewer = false;
		canDetectInteraction = false;
		isMouseDown = false;
		// Detach camera controls when viewer closes
		camera.detachControl();
		// Clear pressed keys
		pressedKeys.clear();
		pressedKeys = pressedKeys;
	}
</script>

<div class="container">
	<div class="left-section">
		<div class="preview-container">
			<div class="preview-frame">
				<img src="/preview/410.webp" alt="Room 410 Preview" class="preview-image" />
				<button class="play-overlay" onclick={openViewer} disabled={!babylonReady}>
					<div class="room-label">Room {ROOM_ID}</div>
					<div class="play-icon-wrapper">
						{#if !babylonReady}
							<div class="loading-spinner" in:fade={{ duration: 300 }} out:fade={{ duration: 300 }}>
								<svg class="spinner" width="48" height="48" viewBox="0 0 48 48">
									<circle cx="24" cy="24" r="20" stroke="currentColor" stroke-width="3" fill="none" opacity="0.3"/>
									<circle cx="24" cy="24" r="20" stroke="currentColor" stroke-width="3" fill="none"
										stroke-dasharray="125.6"
										stroke-dashoffset="31.4"
										transform="rotate(-90 24 24)"
									/>
								</svg>
							</div>
						{:else}
							<svg width="48" height="48" viewBox="0 0 48 48" fill="none" class="play-icon" in:fade={{ duration: 300, delay: 200 }}>
								<circle cx="24" cy="24" r="23" stroke="currentColor" stroke-width="1.5" opacity="0.8"/>
								<path d="M18 14v20l16-10z" fill="currentColor"/>
							</svg>
						{/if}
					</div>
				</button>
			</div>
			<div class="tech-accent"></div>
		</div>
	</div>

	<div class="right-section">
		<h1>LIDAR Property Tours</h1>

		<p class="demo-notice"><strong>This is a technology demonstration.</strong></p>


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

		<div class="highlight diagram" style="display: flex; flex-direction: column; align-items: flex-start; margin: 18px 0;">
			<div style="font-size: 0.95rem; font-weight: 600; margin-bottom: 8px; color: #0077cc;">
				We plan that you...
			</div>
			<div style="display: flex; align-items: center; gap: 18px;">
				<div style="text-align: center;">
					<div style="border: 1.5px solid #0077cc; border-radius: 8px; padding: 8px 14px; font-size: 0.98rem; font-weight: 500; background: #f8fbff;">
						Scan a Room<br>on Your Phone
					</div>
				</div>
				<div style="font-size: 1.3rem; color: #0077cc;">&#8594;</div>
				<div style="text-align: center;">
					<div style="border: 1.5px solid #0077cc; border-radius: 8px; padding: 8px 14px; font-size: 0.98rem; font-weight: 500; background: #f8fbff;">
						Upload to<br> Online Dashboard
					</div>
				</div>
				<div style="font-size: 1.3rem; color: #0077cc;">&#8594;</div>
				<div style="text-align: center;">
					<div style="border: 1.5px solid #0077cc; border-radius: 8px; padding: 8px 14px; font-size: 0.98rem; font-weight: 500; background: #f8fbff;">
						Embed in<br>Boston Pads
					</div>
				</div>
			</div>
		</div>

		
		<p class="features-intro">Features we're building to revolutionize property listings:</p>

		<h2>Mobile Scanning</h2>
		<p>Pull out your iPhone, open the app, and scan any room in minutes using built-in LIDAR. The technology is already in your pocket—we're making it dead simple to capture professional-quality 3D tours without expensive equipment or technical expertise.</p>

		<h2>Instant Dashboard Upload</h2>
		<p>Scans automatically sync to your property management dashboard. Review, organize, and manage your entire portfolio of 3D tours from one central location. Track which properties have tours, monitor viewer engagement, and update scans as units are refreshed.</p>

		<h2>One-Click Boston Pads Integration</h2>
		<p>Embedding tours into listing pages will be effortless. Copy a single line of code, paste it into your Boston Pads listing, and renters can explore the property instantly. No plugins, no downloads—just click and walk through.</p>

		<h2>AI Enhancement</h2>
		<p>Our planned AI upscaling will automatically clean up scan quality, removing artifacts and noise while preserving authentic details. The system will intelligently fill gaps and smooth surfaces, transforming raw LIDAR data into pristine virtual environments.</p>

		<h2>Virtual Staging & Move-In Preview</h2>
		<p>Imagine showing empty units fully furnished through AI. We're developing tools that will let prospective tenants see exactly how their furniture would look before moving in. They'll be able to virtually place their couch, bed, and desk to ensure everything fits perfectly—then take a virtual walkthrough of their future home, completely furnished with their actual belongings.</p>
	</div>
</div>

<!-- Canvas always rendered but hidden when not in use -->
<div class="modal-overlay" class:visible={showViewer}>
	<div class="modal">
		<button class="close-button" onclick={closeViewer}>×</button>

		<!-- Top bar with room info -->
		{#if showViewer && showControls}
			<div class="viewer-header" in:fade={{ duration: 400, delay: 200 }} out:fade={{ duration: 400 }}>
				<h3 class="viewer-title">Room {ROOM_ID} - 3D Tour</h3>
				<p class="viewer-subtitle">Use your mouse to look around, WASD to move</p>
			</div>
		{/if}

		{#if isLoading}
			<div class="loading">Loading...</div>
		{/if}

		<canvas bind:this={canvas}></canvas>

		<!-- Bottom controls panel -->
		{#if showViewer && showControls}
			<div class="controls-panel" in:fade={{ duration: 400, delay: 200 }} out:fade={{ duration: 400 }}>
				<div class="controls-group">
					<div class="control-label">Movement</div>
					<div class="keyboard-controls">
						<div class="key-row">
							<div class="key" class:pressed={!hasInteracted && pressedKeys.has('W')}>W</div>
						</div>
						<div class="key-row">
							<div class="key" class:pressed={!hasInteracted && pressedKeys.has('A')}>A</div>
							<div class="key" class:pressed={!hasInteracted && pressedKeys.has('S')}>S</div>
							<div class="key" class:pressed={!hasInteracted && pressedKeys.has('D')}>D</div>
						</div>
					</div>
					<div class="control-hint">Forward / Left / Back / Right</div>
				</div>

				<div class="controls-divider"></div>

				<div class="controls-group">
					<div class="control-label">Look Around</div>
					<div class="mouse-icon">
						<svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<path d="M12 2C8.5 2 6 4.5 6 8v8c0 3.5 2.5 6 6 6s6-2.5 6-6V8c0-3.5-2.5-6-6-6z"/>
							<path d="M12 2v6"/>
						</svg>
					</div>
					<div class="control-hint">Drag to rotate view</div>
				</div>
			</div>
		{/if}
	</div>
</div>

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
		padding: 3rem;
		background: linear-gradient(135deg, #0a0e27 0%, #1a1f3a 100%);
		position: relative;
		overflow: hidden;
	}

	.left-section::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background:
			radial-gradient(circle at 20% 30%, rgba(0, 113, 227, 0.15) 0%, transparent 50%),
			radial-gradient(circle at 80% 70%, rgba(88, 28, 135, 0.15) 0%, transparent 50%);
		pointer-events: none;
	}

	.preview-container {
		position: relative;
		z-index: 1;
		width: 100%;
		max-width: 600px;
	}

	.preview-frame {
		position: relative;
		width: 100%;
		aspect-ratio: 16 / 9;
		border-radius: 16px;
		overflow: hidden;
		box-shadow:
			0 20px 60px rgba(0, 0, 0, 0.5),
			0 0 0 1px rgba(255, 255, 255, 0.1) inset,
			0 0 40px rgba(0, 113, 227, 0.3);
		transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.preview-frame:hover {
		box-shadow:
			0 30px 80px rgba(0, 0, 0, 0.6),
			0 0 0 1px rgba(255, 255, 255, 0.15) inset,
			0 0 60px rgba(0, 113, 227, 0.5);
	}

	.preview-image {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
		transition: filter 0.3s ease;
	}

	.preview-frame:hover .preview-image {
		filter: brightness(1.2);
	}

	.play-overlay {
		position: absolute;
		inset: 0;
		background: linear-gradient(
			to bottom,
			rgba(0, 0, 0, 0.1) 0%,
			rgba(0, 0, 0, 0.4) 100%
		);
		border: none;
		cursor: pointer;
		transition: all 0.3s ease;
		backdrop-filter: blur(0px);
	}

	.play-overlay:hover {
		background: linear-gradient(
			to bottom,
			rgba(0, 0, 0, 0.3) 0%,
			rgba(0, 0, 0, 0.6) 100%
		);
		backdrop-filter: blur(2px);
	}

	.play-icon-wrapper {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		display: flex;
		align-items: center;
		justify-content: center;
		width: 120px;
		height: 120px;
		border-radius: 50%;
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		border: 2px solid rgba(255, 255, 255, 0.2);
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.play-overlay:hover .play-icon-wrapper {
		background: rgba(255, 255, 255, 0.15);
		border-color: rgba(255, 255, 255, 0.4);
		box-shadow: 0 0 30px rgba(0, 113, 227, 0.6);
	}

	.play-icon {
		color: white;
		filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.5));
		transition: all 0.3s ease;
	}

	.play-overlay:hover .play-icon {
		color: #00d9ff;
	}

	.room-label {
		position: absolute;
		top: 1.5rem;
		left: 1.5rem;
		font-size: 1.25rem;
		font-weight: 600;
		color: white;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		text-shadow: 0 4px 12px rgba(0, 0, 0, 0.8);
		opacity: 0.9;
		transition: all 0.3s ease;
	}

	.play-overlay:hover .room-label {
		opacity: 1;
		color: #00d9ff;
	}

	.tech-accent {
		position: absolute;
		bottom: -40px;
		left: 50%;
		transform: translateX(-50%);
		width: 80%;
		height: 80px;
		background: linear-gradient(
			to bottom,
			rgba(0, 113, 227, 0.3) 0%,
			transparent 100%
		);
		filter: blur(30px);
		pointer-events: none;
		z-index: 0;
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

	.modal-overlay {
		position: fixed;
		inset: 0;
		background: rgba(0, 0, 0, 0.8);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
		padding: 2rem;
		opacity: 0;
		pointer-events: none;
		transition: opacity 0.3s ease;
	}

	.modal-overlay.visible {
		opacity: 1;
		pointer-events: all;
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
		padding: 0;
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
		font-family: Arial, sans-serif;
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

	.features-intro {
		font-size: 1.25rem;
		font-weight: 600;
		color: #1d1d1f;
		margin: 2rem 0 1rem 0;
		letter-spacing: -0.02em;
	}

	.spinner {
		color: white;
		filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.5));
	}

	.play-overlay:disabled {
		cursor: wait;
	}

	.loading-spinner {
		position: absolute;
		top: 50%;
		left: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		animation: spin 1.5s linear infinite;
	}

	.play-icon {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
	}

	@keyframes spin {
		from {
			transform: translate(-50%, -50%) rotate(0deg);
		}
		to {
			transform: translate(-50%, -50%) rotate(360deg);
		}
	}

	.viewer-header {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		padding: 1.5rem 2rem;
		background: linear-gradient(to bottom, rgba(0, 0, 0, 0.6) 0%, transparent 100%);
		backdrop-filter: blur(10px);
		z-index: 5;
	}

	.viewer-title {
		font-size: 1.25rem;
		font-weight: 600;
		color: white;
		margin: 0 0 0.25rem 0;
		text-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
	}

	.viewer-subtitle {
		font-size: 0.875rem;
		color: rgba(255, 255, 255, 0.8);
		margin: 0;
		text-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
	}

	.controls-panel {
		position: absolute;
		bottom: 0;
		left: 0;
		right: 0;
		padding: 1.5rem 2rem;
		background: linear-gradient(to top, rgba(0, 0, 0, 0.7) 0%, transparent 100%);
		backdrop-filter: blur(10px);
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 3rem;
		z-index: 5;
	}

	.controls-group {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.75rem;
	}

	.control-label {
		font-size: 0.875rem;
		font-weight: 600;
		color: rgba(255, 255, 255, 0.9);
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.keyboard-controls {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.key-row {
		display: flex;
		gap: 0.25rem;
		justify-content: center;
	}

	.key {
		width: 2.5rem;
		height: 2.5rem;
		display: flex;
		align-items: center;
		justify-content: center;
		background: rgba(255, 255, 255, 0.15);
		border: 1.5px solid rgba(255, 255, 255, 0.3);
		border-radius: 0.375rem;
		color: white;
		font-weight: 600;
		font-size: 1rem;
		text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
		backdrop-filter: blur(10px);
		transition: all 0.15s ease;
	}

	.key.pressed {
		background: rgba(0, 119, 204, 0.6);
		border-color: rgba(0, 200, 255, 0.8);
		transform: scale(0.95);
		box-shadow: 0 0 15px rgba(0, 200, 255, 0.5);
	}

	.control-hint {
		font-size: 0.75rem;
		color: rgba(255, 255, 255, 0.7);
	}

	.controls-divider {
		width: 1px;
		height: 4rem;
		background: rgba(255, 255, 255, 0.2);
	}

	.mouse-icon {
		color: rgba(255, 255, 255, 0.9);
		display: flex;
		align-items: center;
		justify-content: center;
		filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.5));
	}
</style>
