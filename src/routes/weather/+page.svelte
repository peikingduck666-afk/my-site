<script lang="ts">
	type CurrentWeather = {
		temperature_2m: number;
		weather_code: number;
		wind_speed_10m: number;
	};

	type HourlyWeather = {
		time: string[];
		temperature_2m: number[];
	};

	type WeatherResponse = {
		latitude: number;
		longitude: number;
		timezone: string;
		current: CurrentWeather;
		hourly: HourlyWeather;
	};

	const cities = {
		Chicago: { label: 'Chicago', lat: 41.88, lon: -87.63 },
		Eugene: { label: 'Eugene', lat: 44.05, lon: -123.08 },
		Luoyang: { label: 'Luoyang', lat: 34.74, lon: 112.53 },
		Zhengzhou: { label: 'Zhengzhou', lat: 34.75, lon: 113.62 },
		Beijing: { label: 'Beijing', lat: 39.90, lon: 116.40 },
		Taiyuan: { label: 'Taiyuan', lat: 37.87, lon: 112.55 }

	} as const;

	type City = keyof typeof cities;

	const weatherDescriptions: Record<number, string> = {
		0: 'Clear sky',
		1: 'Mainly clear',
		2: 'Partly cloudy',
		3: 'Overcast',
		45: 'Fog',
		48: 'Depositing rime fog',
		51: 'Light drizzle',
		53: 'Moderate drizzle',
		55: 'Dense drizzle',
		61: 'Slight rain',
		63: 'Moderate rain',
		65: 'Heavy rain',
		71: 'Slight snow',
		73: 'Moderate snow',
		75: 'Heavy snow',
		80: 'Rain showers',
		81: 'Stronger showers',
		82: 'Violent showers',
		95: 'Thunderstorm'
	};

	let city = $state<City>('Chicago');
	let weather = $state<WeatherResponse | null>(null);
	let loading = $state(false);
	let error = $state<string | null>(null);

	const selectedCity = $derived(cities[city]);

	const forecastPoints = $derived.by(() => {
		const w = weather;

		if (!w) {
			return [] as { id: string; label: string; temperature: number }[];
		}

		return w.hourly.time.slice(0, 8).map((time, index) => ({
			id: time,
			label: new Date(time).toLocaleTimeString([], { hour: 'numeric' }),
			temperature: w.hourly.temperature_2m[index]
		}));
	});

	const chartStats = $derived.by(() => {
		if (forecastPoints.length === 0) {
			return { min: 0, max: 0, range: 1 };
		}

		const temperatures = forecastPoints.map((point) => point.temperature);
		const min = Math.min(...temperatures);
		const max = Math.max(...temperatures);

		return { min, max, range: Math.max(max - min, 1) };
	});

	function barHeight(temp: number) {
		return `${18 + ((temp - chartStats.min) / chartStats.range) * 110}px`;
	}

	async function fetchWeather() {
		loading = true;
		error = null;

		try {
			const { lat, lon } = cities[city];
			const url =
				`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}` +
				'&current=temperature_2m,weather_code,wind_speed_10m' +
				'&hourly=temperature_2m' +
				'&temperature_unit=fahrenheit&wind_speed_unit=mph&forecast_days=1';

			const response = await fetch(url);

			if (!response.ok) {
				throw new Error(`Weather request failed with status ${response.status}`);
			}

			const data: WeatherResponse = await response.json();
			weather = data;
		} catch (caughtError) {
			weather = null;
			error = caughtError instanceof Error ? caughtError.message : 'Failed to fetch weather data.';
		} finally {
			loading = false;
		}
	}
</script>

<h1>Nature Report</h1>
<p class="subtitle">
	Where I used to live/living now...what's the mood here and there? 
	The most natural thing in the city is death, and human are animals who consume uselessly.
</p>

<form
	class="controls"
	onsubmit={(e) => {
		e.preventDefault();
		fetchWeather();
	}}
>
	<div class="field">
		<label for="city-select">Choose a city</label>
		<select id="city-select" bind:value={city}>
			{#each Object.entries(cities) as [value, details] (value)}
				<option value={value}>{details.label}</option>
			{/each}
		</select>
	</div>

	<button type="submit">Get Weather</button>
</form>

<div class="status" aria-live="polite">
	{#if loading}
		<p class="muted">Loading weather data...</p>
	{/if}

	{#if error}
		<p class="error">{error}</p>
	{/if}
</div>

{#if weather}
	<section class="dashboard" aria-labelledby="current-weather-title">
		<div class="summary-card">
			<h2 id="current-weather-title">Current conditions in {selectedCity.label}</h2>
			<p class="temperature">{weather.current.temperature_2m}°F</p>
			<p class="condition">{weatherDescriptions[weather.current.weather_code] ?? 'Unknown conditions'}</p>
			<p class="meta">Wind: {weather.current.wind_speed_10m} mph</p>
			<p class="meta">Coordinates: {weather.latitude.toFixed(2)}, {weather.longitude.toFixed(2)}</p>
			<p class="meta">Timezone: {weather.timezone}</p>
		</div>

		<div class="chart-card">
			<h2>8-hour temperature trend</h2>
			<div class="chart" role="img" aria-label={`Eight-hour temperature chart for ${selectedCity.label}`}>
				<div class="bars">
					{#each forecastPoints as point (point.id)}
						<div class="bar-group">
							<div class="bar" style:height={barHeight(point.temperature)} aria-hidden="true"></div>
							<span class="bar-temp">{Math.round(point.temperature)}°</span>
							<span class="bar-label">{point.label}</span>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</section>
{/if}

<style>
	h1 {
		margin: 0 0 0.5rem 0;
		font-size: 2rem;
	}

	.subtitle {
		margin: 0 0 1.5rem 0;
		color: #444;
		line-height: 1.6;
		max-width: 700px;
	}

	.controls {
		display: flex;
		flex-wrap: wrap;
		align-items: end;
		gap: 1rem;
		margin-bottom: 1rem;
		padding: 1.25rem;
		background: #fff;
		border: 1px solid #ddd;
		border-radius: 12px;
		box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
	}

	.field {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		min-width: 240px;
		flex: 1;
	}

	label {
		font-weight: 600;
	}

	select {
		padding: 0.75rem 0.9rem;
		border: 1px solid #ccc;
		border-radius: 8px;
		font: inherit;
		background: white;
	}

	button {
		padding: 0.8rem 1.2rem;
		border: none;
		border-radius: 8px;
		background: #8b0000;
		color: white;
		font: inherit;
		font-weight: 600;
		cursor: pointer;
		transition: opacity 0.15s ease, transform 0.15s ease;
	}

	button:hover {
		opacity: 0.92;
		transform: translateY(-1px);
	}

	.status {
		min-height: 1.5rem;
		margin-bottom: 1rem;
	}

	.muted {
		color: #666;
		margin: 0;
	}

	.error {
		color: #b00020;
		margin: 0;
		font-weight: 500;
	}

	.dashboard {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 1.25rem;
		margin-top: 1rem;
	}

	.summary-card,
	.chart-card {
		padding: 1.25rem;
		background: white;
		border: 1px solid #ddd;
		border-radius: 12px;
		box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
	}

	.summary-card h2,
	.chart-card h2 {
		margin: 0 0 0.9rem 0;
		font-size: 1.2rem;
		color: #8b0000;
	}

	.temperature {
		font-size: 2.5rem;
		font-weight: 700;
		margin: 0 0 0.4rem 0;
		line-height: 1.1;
	}

	.condition {
		margin: 0 0 0.75rem 0;
		font-size: 1.05rem;
		color: #333;
	}

	.meta {
		margin: 0.35rem 0;
		color: #555;
	}

	.chart {
		padding-top: 0.5rem;
	}

	.bars {
		display: grid;
		grid-template-columns: repeat(8, minmax(0, 1fr));
		align-items: end;
		gap: 0.75rem;
		min-height: 220px;
		padding: 0.5rem 0;
	}

	.bar-group {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: end;
		gap: 0.4rem;
		height: 100%;
	}

	.bar {
		width: 100%;
		max-width: 36px;
		border-radius: 10px 10px 4px 4px;
		background: linear-gradient(to top, #8b0000, #d14a4a);
		min-height: 18px;
	}

	.bar-temp {
		font-size: 0.9rem;
		font-weight: 600;
		color: #333;
	}

	.bar-label {
		font-size: 0.82rem;
		color: #666;
	}

	@media (max-width: 640px) {
		.controls {
			flex-direction: column;
			align-items: stretch;
		}

		button {
			width: 100%;
		}

		.bars {
			gap: 0.5rem;
		}

		.bar {
			max-width: 28px;
		}
	}
</style>