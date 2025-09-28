<script>
	
</script>

<section class="hero">
	<h1>TydalWave</h1>
	<p class="tagline h2">Orchestrate data workflows without the glue‑code.</p>
	<p class="problem">
		Stop copy‑pasting scripts and manual steps. TydalWave lets you define repeatable
		workflows that pull from APIs, files, and services — then run them reliably.
	</p>

	<div class="cta-row">
		<a class="get-started h2" href="/workflows?new=true">Get Started</a>
		<a class="secondary-cta" href="/workflows">Browse Workflows</a>
	</div>
</section>

<section class="examples">
	<h2>Where it helps</h2>
	<ul>
		<li>
			<strong>Marketing ops</strong>: Combine CSV exports, enrich with an API, and publish to a
			shared sheet — on a schedule.
		</li>
		<li>
			<strong>Data engineering</strong>: Nightly pipeline that fetches data, normalizes it, and
			loads into your warehouse.
		</li>
	</ul>
</section>

<style>
    section {
        padding: 1rem;
    }

    .hero {
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
        max-width: 60rem;
        margin: 0 auto;
        text-align: left;
    }

    .tagline {
        color: var(--primary-500);
    }

    .problem {
        color: var(--neutral-900);
        line-height: 1.6rem;
        max-width: 50rem;
    }

    .cta-row {
        display: flex;
        flex-wrap: wrap;
        gap: 0.75rem;
        margin-top: 0.5rem;
    }

    .get-started {
        width: 100%;
        max-width: 20rem;
        padding: 1rem;
        font-size: 1.75rem;
        color: var(--neutral-900);
        background-color: var(--primary-400);
        border-radius: 0.5rem;
        text-decoration: none;
        text-align: center;
        transition: all 0.2s ease-in-out;

        &:hover {
            background-color: var(--primary-500);
            box-shadow: 0 0 1rem 0 var(--primary-500);
        }
    }

    .secondary-cta {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 0.75rem 1rem;
        min-height: 2.75rem;
        color: var(--neutral-900);
        background-color: var(--neutral-150);
        border: 1px solid var(--neutral-350);
        border-radius: 0.5rem;
        text-decoration: none;
        transition: all 0.2s ease-in-out;

        &:hover {
            background-color: var(--neutral-200);
            border-color: var(--neutral-450);
        }
    }

    .examples {
        max-width: 60rem;
        margin: 0 auto;
    }

    .examples h2 {
        margin-bottom: 0.5rem;
    }

    .examples ul {
        display: grid;
        grid-template-columns: 1fr;
        gap: 0.75rem;

        @media (min-width: 768px) {
            grid-template-columns: 1fr 1fr;
        }
    }

    .examples li {
        list-style: none;
        padding: 0.75rem;
        background: var(--neutral-150);
        border: 1px solid var(--neutral-300);
        border-radius: 0.5rem;
    }
</style>