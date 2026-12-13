---
vim: ts=3
scripts-local: true
style-local: true
permalink: /analysis/cadences/index.html
---

<h1> Cadential analysis </h1>

<details class="description">
<summary> Description </summary>
<p>
Cadences in the scores were identified automatically with the
autocadence tool of the <a target="_blank" href="https://github.com/craigsapp/humlib">humlib</a>
library, so the labels are approximate.  Choose a cadence type to step
through every place where it occurs in the corpus.  Each place is shown
with the measure that contains the cadence label and the chosen number
of measures before and after it.  Several cadences of the same type in
one measure are shown together.  Below the cadence type, you can limit
the places to scores by the year of their first edition, original clefs,
key signature, composer, final, poetic genre (the work of Tasso's that
they set) and whether they have a basso continuo, as on the
<a href="/browse">Browse</a> page.
</p>
<p>
In the notation, cadence labels are shown in red and cadential voice
functions in blue.  Use the arrow keys (&larr; and &rarr;) to move between
places.  Scores marked as incomplete are missing one or more voices, so
their cadences may be mislabeled; they are left out unless you uncheck
<i>Complete scores only</i>.
</p>
</details>

<details class="definitions">
<summary> Cadence definitions </summary>
<p>The Tasso repertoire includes a high proportion of <i>cadenze semplici</i>, which are cadential motions that do not require a suspension. We score the strength of authentic cadences on a 0-1 scale based on whether they meet each of about a dozen criteria. High scores are labelled "Strong", medium scores "Weak", and low scores are discarded as "Attenuated Authentic" which had cadential potential but were insufficiently emphasized.</p>
<p>While we generally do not distinguish between <i>semplici</i> and suspension-based authentic cadences, the presence of a suspension is one of the criteria contributing to the strength of the cadences. All our types other than realized authentic cadences are suspension-based.</p>
<table class="cadence-definitions">
	<thead>
		<tr>
			<th>Cadence name</th>
			<th>Status</th>
			<th>Type</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr><td>Strong Authentic</td><td>Realized</td><td>Authentic</td><td>Pronounced Authentic cadence with or without a suspension</td></tr>
		<tr><td>Weak Authentic</td><td>Realized</td><td>Authentic</td><td>Less pronounced Authentic cadence with or without a suspension</td></tr>
		<tr><td>Inverted Authentic</td><td>Realized</td><td>Authentic</td><td>Authentic cadence where the Bassizans-type voice is not the lowest voice due to invertible counterpoint @12</td></tr>
		<tr><td>Plagal</td><td>Realized</td><td>Plagal</td><td>Section-ending plagal motion</td></tr>
		<tr><td>Plagal Phrygian 9-8-5</td><td>Realized</td><td>Plagal</td><td>Plagal cadence with an integrated suspension</td></tr>
		<tr><td>Clausula Vera</td><td>Realized</td><td>Clausula vera</td><td>Core suspension-based cadence type</td></tr>
		<tr><td>Phrygian Clausula Vera</td><td>Realized</td><td>Clausula vera</td><td>Clausula vera with the semitonal motion in the Tenorizans</td></tr>
		<tr><td>Double Leading Tone</td><td>Realized</td><td>Clausula vera</td><td>Clausula vera with an Altizans resulting in two patient-type cadential voice functions</td></tr>
		<tr><td>Phrygian Double Leading Tone</td><td>Realized</td><td>Clausula vera</td><td>Double leading tone cadence with the semitonal motion in the Tenorizans</td></tr>
		<tr><td>Altizans Only</td><td>Realized</td><td>Clausula vera</td><td>Like a Clausula vera but with interval pattern 4-3-5</td></tr>
		<tr><td>Phrygian Altizans Only</td><td>Realized</td><td>Clausula vera</td><td>Altizans only with the semitonal motion in the Tenorizans</td></tr>
		<tr><td>Leaping Contratenor</td><td>Realized</td><td>Clausula vera</td><td>Authentic cadence where Bassizans leaps up by octave</td></tr>
		<tr><td>Phrygian 9-8-5</td><td>Realized</td><td>Clausula vera</td><td>A plagal cadential voice function (bass ↓4/↑5) added to a Phrygian clausula vera</td></tr>
		<tr><td>Incomplete 9-8-5</td><td>Realized</td><td>Clausula vera</td><td>Like a Phrygian 9-8-5 but lacking a Tenorizans cadential voice function</td></tr>
	</tbody>
	<tbody>
		<tr><td>Evaded Authentic</td><td>Evaded</td><td>Authentic</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Inverted Authentic</td><td>Evaded</td><td>Authentic</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Clausula Vera</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Phrygian Clausula Vera</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Double Leading Tone</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Phrygian Double Leading Tone</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Altizans Only</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Phrygian Altizans Only</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded 9-8-5</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
		<tr><td>Evaded Phrygian 9-8-5</td><td>Evaded</td><td>Clausula vera</td><td>Cadential goal evaded by non-cadential pattern</td></tr>
	</tbody>
	<tbody>
		<tr><td>Abandoned Authentic</td><td>Abandoned</td><td>Authentic</td><td>Cadential goal abandoned by rest</td></tr>
		<tr><td>Abandoned Inverted Authentic</td><td>Abandoned</td><td>Authentic</td><td>Cadential goal abandoned by rest</td></tr>
		<tr><td>Abandoned Clausula Vera</td><td>Abandoned</td><td>Clausula vera</td><td>Cadential goal abandoned by rest</td></tr>
		<tr><td>Abandoned Phrygian Clausula Vera</td><td>Abandoned</td><td>Clausula vera</td><td>Cadential goal abandoned by rest</td></tr>
	</tbody>
</table>
</details>

<form id="cadence-browser" class="cadence-controls">
	<fieldset class="cadence-filters" aria-label="Cadence type and scores to include" disabled>
		<div class="filter-header">
			<output name="scoreCount" class="score-count" aria-live="polite"></output>
			<label class="cadence-type"> Cadence type
				<select name="label" disabled>
					<option value="">Loading…</option>
				</select>
			</label>
			<label>
				<input name="complete" type="checkbox" checked> Complete scores only
			</label>
			<button type="button" name="reset">Reset filters</button>
		</div>
		<div class="filter-grid">
			<div class="filter filter-years">
				<span class="filter-label" id="year-range-label">Years of first edition</span>
				<div class="year-range">
					<div class="range-slider" role="group" aria-labelledby="year-range-label">
						<input name="yearFrom" type="range" aria-label="One end of the year range">
						<input name="yearTo" type="range" aria-label="Other end of the year range">
					</div>
					<output name="years" aria-live="polite"></output>
				</div>
			</div>
			<label class="filter">
				<span class="filter-label">Composer</span>
				<select name="composer"><option value="">Any</option></select>
			</label>
			<label class="filter">
				<span class="filter-label">Poetic genre</span>
				<select name="genre"><option value="">Any</option></select>
			</label>
			<label class="filter">
				<span class="filter-label">Clefs</span>
				<select name="clefs"><option value="">Any</option></select>
			</label>
			<label class="filter">
				<span class="filter-label">Key signature</span>
				<select name="keysig"><option value="">Any</option></select>
			</label>
			<label class="filter">
				<span class="filter-label">Final</span>
				<select name="final"><option value="">Any</option></select>
			</label>
			<label class="filter">
				<span class="filter-label">Basso continuo</span>
				<select name="continuo">
					<option value="">Any</option>
					<option value="without">Without</option>
					<option value="with">With</option>
				</select>
			</label>
		</div>
	</fieldset>
	<nav class="cadence-nav" aria-label="Cadence places">
		<button type="button" name="previous" aria-keyshortcuts="ArrowLeft" disabled>&lsaquo; Previous</button>
		<output name="position" aria-live="polite">&ndash;</output>
		<button type="button" name="next" aria-keyshortcuts="ArrowRight" disabled>Next &rsaquo;</button>
	</nav>
</form>

<p id="cadence-status" role="status">Loading the cadence index…</p>

<figure id="cadence-figure" hidden>
	<figcaption>
		<span class="cadence-caption"></span>
		<label class="cadence-context">
			<span class="filter-label">Measures before/after</span>
			<input name="context" form="cadence-browser" type="number" min="0" max="8" step="1" value="2" required>
		</label>
	</figcaption>
	<div class="cadence-score"></div>
</figure>

<p id="cadence-provenance" class="provenance"></p>
