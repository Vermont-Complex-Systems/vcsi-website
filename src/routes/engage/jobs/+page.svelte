<script>
	import Meta from '$lib/components/Meta.svelte';
	import { base } from '$app/paths';
	import { ArrowRight } from '@lucide/svelte';

	const programs = [
		{
			href: `${base}/engage/jobs/iphd`,
			title: 'NSF UIDP I-PhD Scholars',
			text: 'Two PhD positions with MassMutual R&D, in wellness & AI and in trustworthy AI.',
			img: 'laptop02.png'
		},
		{
			href: `${base}/engage/jobs/aim`,
			title: 'AIM PhD Fellowships',
			text: 'Six PhD fellowships in AI, Machine Learning and Data Science, each with an industry partner.',
			img: 'crow05.png'
		}
	];
</script>

<Meta
	title="Jobs"
	description="PhD positions at the Vermont Complex Systems Institute: NSF I-PhD Scholars and AIM PhD Fellowships."
/>

<section class="intro">
	<h1>Jobs</h1>
	<p class="lead">
		Would you like to be part of a thriving scientific community in Burlington, Vermont? See the
		open positions at VCSI. We look forward to receiving your application.
	</p>
</section>

<section class="programs">
	{#each programs as p (p.href)}
		<a href={p.href} class="program-card">
			<img src="{base}/common/assets/drawing/{p.img}" alt="" />
			<div class="program-text">
				<h2>{p.title}</h2>
				<p>{p.text}</p>
				<span class="more">Learn more <ArrowRight size={18} /></span>
			</div>
		</a>
	{/each}
</section>

<style>
	.intro {
		padding-top: 4rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
		max-width: 52rem;
	}

	.intro h1 {
		font-size: clamp(2.5rem, 6vw, 4.5rem);
		font-weight: 400;
		font-family: var(--serif);
		margin: 0;
	}

	.lead {
		font-family: var(--serif);
		font-size: clamp(1.1rem, 2vw, 1.35rem);
		line-height: 1.5;
		color: var(--color-gray-700);
		margin: 0;
	}

	.programs {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 2rem;
		margin-block: 3rem 5rem;
	}

	.program-card {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		border: 0.5px solid var(--color-gray-300);
		padding: 1.5rem;
		text-decoration: none;
		color: inherit;
		transition:
			box-shadow 0.2s,
			border 0.2s;
	}

	.program-card:hover {
		box-shadow: 4px 4px 0px var(--color-gray-400);
		border-color: var(--color-gray-600);
	}

	.program-card img {
		height: 11rem;
		width: 100%;
		object-fit: contain;
		mix-blend-mode: multiply;
	}

	.program-text {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.program-text h2 {
		font-family: var(--serif);
		font-weight: 400;
		font-size: 1.75rem;
		margin: 0;
	}

	.program-text p {
		font-family: var(--serif);
		line-height: 1.55;
		margin: 0;
	}

	.more {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		margin-top: 0.5rem;
		font-family: var(--sans);
		font-weight: 500;
		color: var(--color-primary, #007acc);
	}

	@media (max-width: 768px) {
		.intro {
			padding-top: 2rem;
		}
		.programs {
			grid-template-columns: 1fr;
		}
	}
</style>
