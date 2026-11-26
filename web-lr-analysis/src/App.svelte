<script lang="ts">
 type Dist={MeanLeft:number;MedianLeft:number;StdDev:number}; type Bucket={LowerW:number;UpperW:number;Samples:number;DurationSeconds:number;MeanPowerW:number;Reported:Dist;Corrected:Dist}; type Cell={PowerLowerW:number;PowerUpperW:number;CadenceLowerRPM:number;CadenceUpperRPM:number;MeanLeft:number;MeanRight:number;Samples:number;DurationSeconds:number}; type Reg={InterceptLeftAtReference:number;PowerPPPer100W:number;CadencePPPer10RPM:number;RSquared:number;RMSE:number;Samples:number;ReferencePowerW:number;ReferenceCadenceRPM:number}; type Report={fileName:string;samples:number;durationSeconds:number;skipped:number;buckets:Bucket[];reportedHeatmap:Cell[];correctedHeatmap:Cell[];reportedRegression?:Reg;correctedRegression?:Reg};
 let dragging = false;
 let file: File | null = null;
 let input: HTMLInputElement;
 let loading = false;
 let error = '';
 let report: Report | null = null;
 let corrected = false;
 function choose(files: FileList | null) {
   const next = files?.[0];
   if (!next || loading) return;
   if (!next.name.toLowerCase().endsWith('.fit')) {
     error = 'Choose a .FIT file.';
     return;
   }
   if (next.size > 25 * 1024 * 1024) {
     error = 'Choose a FIT file under 25 MB.';
     return;
   }
   file = next;
   error = '';
   report = null;
 }

 async function analyse(event: SubmitEvent) {
   event.preventDefault();
   if (!file || loading) return;

   loading = true;
   error = '';
   const body = new FormData(event.currentTarget as HTMLFormElement);
   body.set('file', file);

   try {
     const response = await fetch('/api/analyse', { method: 'POST', body });
     if (!(response.headers.get('content-type') ?? '').includes('application/json')) {
       throw new Error('The analysis server did not return a result. Check that it is running and try again.');
     }
     const data = await response.json();
     if (!response.ok) throw new Error(data.error || 'Analysis failed.');
     report = data;
   } catch (cause) {
     error = cause instanceof Error ? cause.message : 'Analysis failed.';
   } finally {
     loading = false;
   }
 }

 const f = (value: number, decimals = 1) => value.toFixed(decimals);
 const split = (left: number, right = 100 - left) => `${f(left)} / ${f(right)}`;
 const signed = (value: number) => `${value >= 0 ? '+' : ''}${f(value, 2)}`;
 const duration = (seconds: number) => {
   const rounded = Math.round(seconds);
   return `${Math.floor(rounded / 60)}m ${rounded % 60}s`;
 };

 function colour(left: number) {
   const difference = Math.min(Math.abs(left - 50) / 5, 1);
   if (difference === 0) return '#f3f5f7';
   const rgb = left > 50 ? '47 103 174' : '180 102 32';
   return `rgb(${rgb} / ${0.07 + difference * 0.25})`;
 }

 function arrangeHeatmap(cells: Cell[]) {
   const powerBuckets = new Map<number, number>();
   const cadenceRows = new Map<number, { lowerRPM: number; upperRPM: number; cells: Map<number, Cell> }>();

   for (const cell of cells) {
     powerBuckets.set(cell.PowerLowerW, cell.PowerUpperW);
     let row = cadenceRows.get(cell.CadenceLowerRPM);
     if (!row) {
       row = { lowerRPM: cell.CadenceLowerRPM, upperRPM: cell.CadenceUpperRPM, cells: new Map() };
       cadenceRows.set(row.lowerRPM, row);
     }
     row.cells.set(cell.PowerLowerW, cell);
   }

   return {
     columns: [...powerBuckets].sort(([a], [b]) => a - b),
     rows: [...cadenceRows.values()].sort((a, b) => a.lowerRPM - b.lowerRPM)
   };
 }

 $: heatmap = arrangeHeatmap((corrected ? report?.correctedHeatmap : report?.reportedHeatmap) ?? []);
</script>

<svelte:head>
  <meta name="description" content="Analyse cycling left/right power balance from a FIT file." />
</svelte:head>

<header class="masthead">
  <div class="shell">
    <h1>Pedal Balance Lab</h1>
    <p>Left/right power analysis for cycling FIT files</p>
  </div>
</header>

<main class="shell">
  <section class="setup" aria-labelledby="ride-title">
    <form onsubmit={analyse}>
      <h2 id="ride-title">Ride file</h2>
      <input bind:this={input} hidden type="file" accept=".fit"
        onchange={(event) => {
          choose(event.currentTarget.files);
          event.currentTarget.value = '';
        }} />
      <div class="file-row" class:dragging role="group" aria-label="FIT file selection"
        ondragover={(event) => { event.preventDefault(); dragging = !loading; }}
        ondragleave={() => { dragging = false; }}
        ondrop={(event) => {
          event.preventDefault();
          dragging = false;
          choose(event.dataTransfer?.files ?? null);
        }}>
        <div class="file-details" aria-live="polite">
          {#if file}
            <strong>{file.name}</strong>
            <span>{f(file.size / (1024 * 1024), 2)} MB</span>
          {:else}
            <strong>Drop a FIT file here</strong>
            <span>Up to 25 MB</span>
          {/if}
        </div>
        <button type="button" class="secondary" disabled={loading} onclick={() => input.click()}>
          {file ? 'Change file' : 'Choose FIT file'}
        </button>
      </div>

      <div class="settings">
        <fieldset>
          <legend>Crank lengths</legend>
          <div class="fields">
            <label>Left (mm)<input name="leftCrankMM" type="number" min="0.01" step="any" value={160} required /></label>
            <label>Right (mm)<input name="rightCrankMM" type="number" min="0.01" step="any" value={165} required /></label>
            <label>Meter (mm)<input name="configuredCrankMM" type="number" min="0.01" step="any" value={162.5} required /></label>
          </div>
        </fieldset>

        <fieldset>
          <legend>Bucket settings</legend>
          <div class="fields">
            <label>Power (W)<input name="powerBucketW" type="number" min="0.01" step="any" value={50} required /></label>
            <label>Cadence (rpm)<input name="cadenceBucketRPM" type="number" min="0.01" step="any" value={10} required /></label>
            <label>Min. samples<input name="minSamples" type="number" min="1" step="1" value={5} required /></label>
            <label>Min. time (s)<input name="minDurationSeconds" type="number" min="0" step="any" value={5} required /></label>
          </div>
        </fieldset>
      </div>

      <div class="form-actions">
        <button class="primary" type="submit" disabled={!file || loading}>
          {loading ? 'Analysing…' : 'Analyse ride'}
        </button>
        <span>FIT files are discarded after analysis.</span>
      </div>
      {#if error}<p class="error" role="alert">{error}</p>{/if}
    </form>
  </section>

  {#if report}
    <section class="results" aria-labelledby="results-title">
      <div class="report-heading">
        <h2 id="results-title">Results</h2>
        <p>{report.fileName}</p>
      </div>
      <dl class="summary">
        <div><dt>Valid samples</dt><dd>{report.samples.toLocaleString()}</dd></div>
        <div><dt>Time represented</dt><dd>{duration(report.durationSeconds)}</dd></div>
        <div><dt>Skipped records</dt><dd>{report.skipped.toLocaleString()}</dd></div>
      </dl>

      <section class="result-section" aria-labelledby="buckets-title">
        <h3 id="buckets-title">Power buckets</h3>
        {#if report.buckets.length}
          <!-- svelte-ignore a11y_no_noninteractive_tabindex (Keyboard users can focus and scroll the table.) -->
          <div class="table-scroll" role="region" aria-labelledby="buckets-title" tabindex="0">
            <table aria-labelledby="buckets-title">
              <thead>
                <tr>
                  <th scope="col">Power</th><th scope="col">Samples</th><th scope="col">Time</th>
                  <th scope="col">Mean power</th><th scope="col">Reported L/R</th>
                  <th scope="col">Corrected L/R</th><th scope="col">Reported median</th>
                  <th scope="col">Reported SD (pp)</th>
                </tr>
              </thead>
              <tbody>
                {#each report.buckets as bucket}
                  <tr>
                    <th scope="row">{bucket.LowerW}–{bucket.UpperW} W</th>
                    <td>{bucket.Samples}</td><td>{duration(bucket.DurationSeconds)}</td>
                    <td>{f(bucket.MeanPowerW, 0)} W</td>
                    <td>{split(bucket.Reported.MeanLeft)}</td><td>{split(bucket.Corrected.MeanLeft)}</td>
                    <td>{split(bucket.Reported.MedianLeft)}</td><td>{f(bucket.Reported.StdDev)}</td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {:else}
          <p class="empty">No power buckets meet the sample and time thresholds.</p>
        {/if}
      </section>

      <section class="result-section" aria-labelledby="heatmap-title">
        <div class="section-heading">
          <h3 id="heatmap-title">Power × cadence</h3>
          <div class="toggle" role="group" aria-label="Heatmap balance">
            <button type="button" aria-pressed={!corrected} onclick={() => { corrected = false; }}>Reported</button>
            <button type="button" aria-pressed={corrected} onclick={() => { corrected = true; }}>Corrected</button>
          </div>
        </div>
        {#if heatmap.rows.length}
          <div class="legend" id="heatmap-note">
            <span><i class="left-swatch"></i> Left-biased</span>
            <span><i class="even-swatch"></i> 50/50</span>
            <span><i class="right-swatch"></i> Right-biased</span>
          </div>
          <!-- svelte-ignore a11y_no_noninteractive_tabindex (Keyboard users can focus and scroll the table.) -->
          <div class="table-scroll" role="region" aria-labelledby="heatmap-title" tabindex="0">
            <table class="heatmap" aria-labelledby="heatmap-title" aria-describedby="heatmap-note">
              <thead>
                <tr>
                  <th scope="col">Cadence</th>
                  {#each heatmap.columns as [lowerW, upperW] (lowerW)}
                    <th scope="col">{lowerW}–{upperW} W</th>
                  {/each}
                </tr>
              </thead>
              <tbody>
                {#each heatmap.rows as row (row.lowerRPM)}
                  <tr>
                    <th scope="row">{row.lowerRPM}–{row.upperRPM} rpm</th>
                    {#each heatmap.columns as [lowerW] (lowerW)}
                      {@const cell = row.cells.get(lowerW)}
                      {#if cell}
                        <td style:background={colour(cell.MeanLeft)}>
                          <strong>{split(cell.MeanLeft, cell.MeanRight)}</strong>
                          <small>{cell.Samples} samples</small>
                        </td>
                      {:else}
                        <td class="missing" aria-label="No qualifying samples">—</td>
                      {/if}
                    {/each}
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {:else}
          <p class="empty">No heatmap cells meet the sample and time thresholds.</p>
        {/if}
      </section>

      <section class="result-section" aria-labelledby="regression-title">
        <h3 id="regression-title">Regression</h3>
        {#if report.reportedRegression || report.correctedRegression}
          {@const reference = report.reportedRegression ?? report.correctedRegression}
          <p class="section-note">Left-side share modelled using power and cadence, centred at {reference?.ReferencePowerW} W and {reference?.ReferenceCadenceRPM} rpm. Effects are in percentage points (pp).</p>
          <div class="table-scroll">
            <table class="regression" aria-labelledby="regression-title">
              <thead><tr><th scope="col">Measure</th><th scope="col">Reported</th><th scope="col">Corrected</th></tr></thead>
              <tbody>
                {#each [
                  { label: 'Estimated L/R at reference', value: (r: Reg) => split(r.InterceptLeftAtReference) },
                  { label: 'Power effect per 100 W', value: (r: Reg) => `${signed(r.PowerPPPer100W)} pp` },
                  { label: 'Cadence effect per 10 rpm', value: (r: Reg) => `${signed(r.CadencePPPer10RPM)} pp` },
                  { label: 'R²', value: (r: Reg) => f(r.RSquared, 3) },
                  { label: 'RMSE', value: (r: Reg) => `${f(r.RMSE, 2)} pp` }
                ] as measure}
                  <tr>
                    <th scope="row">{measure.label}</th>
                    <td>{report.reportedRegression ? measure.value(report.reportedRegression) : '—'}</td>
                    <td>{report.correctedRegression ? measure.value(report.correctedRegression) : '—'}</td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {:else}
          <p class="empty">Regression needs enough samples with variation in both power and cadence.</p>
        {/if}
      </section>
    </section>
  {/if}
</main>
