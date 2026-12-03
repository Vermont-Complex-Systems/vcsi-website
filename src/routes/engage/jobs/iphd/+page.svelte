<script>
	import Meta from '$lib/components/Meta.svelte';
	import { base } from '$app/paths';
	import { ArrowDown } from '@lucide/svelte';

	// Overview cards; each position section below is written out by hand so it can be customized.
	const positions = [
		{ id: 'wellness', title: 'Wellness & AI', img: 'feet01.png' },
		{ id: 'ai', title: 'Trustworthy & responsible AI', img: 'laptop02.png' }
	];
</script>

{#snippet positionHeader(
	/** @type {string} */ title,
	/** @type {string} */ img,
	/** @type {string} */ alt
)}
	<header class="position-header">
		<h2>{title}</h2>
		<img src="{base}/common/assets/drawing/{img}" {alt} />
	</header>
{/snippet}

<Meta
	title="NSF I-PhD Scholars"
	description="Two NSF UIDP Industry-Integrated PhD Scholars positions at VCSI, partnering with MassMutual R&D on wellness & AI and on trustworthy AI."
/>

<!-- Hero -->
<section class="hero">
	<div class="hero-text">
		<p class="kicker"><a href="{base}/engage/jobs">Jobs</a> · PhD positions</p>
		<h1>NSF UIDP I-PhD Scholars</h1>
		<p>
			The NSF UIDP Industry-Integrated PhD (I-PhD) Scholars Program is an NSF-supported pilot that
			creates a new model for STEM PhD funding and doctoral education. The program brings
			universities and industry together to co-invest in PhD students through collaborative funding,
			industry research experiences, and workforce development, preparing the next generation of
			STEM research leaders.
		</p>
		<div class="logos">
			<img
				src="{base}/common/assets/logos/nsf.png"
				alt="National Science Foundation"
				class="logo-nsf"
			/>
			<img src="{base}/common/assets/logos/mass-mutual.png" alt="MassMutual" class="logo-mm" />
		</div>
	</div>
	<img
		src="{base}/common/assets/logos/uidp-iphd-scholars.png"
		alt="UIDP I-PhD Scholars: Industry-Integrated PhD. UIDP, Strengthening University-Industry Partnerships"
		class="hero-logo"
	/>
</section>

<hr class="section-divider" />

<!-- Eligibility -->
<section class="eligibility">
	<h2>Who can apply</h2>
	<div class="card card-lg eligibility-card">
		<p>
			VCSI and MassMutual are partnering to recruit <strong>two NSF I-PhD Scholars</strong>.
			Interested applicants must be <strong>U.S. citizens or permanent residents</strong>, and can
			apply to the <a href="{base}/education/phd">Complex Systems and Data Science PhD Program</a> at
			UVM.
		</p>
		<p>
			In your application, tailor your research statement to explain how these opportunities align
			with your interests.
		</p>
	</div>
</section>

<!-- Overview -->
<section class="overview">
	<div class="overview-grid">
		{#each positions as p (p.id)}
			<a href="#{p.id}" class="overview-card">
				<img src="{base}/common/assets/drawing/{p.img}" alt="" />
				<div class="overview-card-text">
					<span class="lab">MassMutual R&D</span>
					<span class="plus">+</span>
					<span class="partner">{p.title}</span>
				</div>
				<ArrowDown class="overview-arrow" size={20} />
			</a>
		{/each}
	</div>
</section>

<hr class="section-divider" />

<!-- Position: Wellness & AI -->
<section id="wellness" class="position">
	{@render positionHeader('Wellness & AI', 'feet01.png', 'Feet mid-stride')}

	<p class="blurb">
		MassMutual R&D and UVM VCSI are seeking a motivated PhD student to pursue research at the
		intersection of health, longevity, and financial well-being through the UIDP Scholars Program.
		The scholar will work closely with both teams to jointly select problems where research and a
		life insurer's wellness initiatives inform each other: questions from real wellness programs
		that motivate new research, and research advances that translate into better outcomes for
		policyowners. The work will advance MassMutual's goal of helping policyowners live longer,
		healthier lives while contributing to fields such as biostatistics, epidemiology, machine
		learning and AI, digital health, actuarial science, and behavioral science.
	</p>
	<p class="blurb">
		Example topics include mortality and biological age modeling from wearable, biomarker, and
		underwriting data, mapping daily behaviors such as activity and sleep to long-term health
		trajectories, causal evaluation of wellness interventions, interpretable and fair AI for health
		risk scores, privacy-preserving health data analysis, and AI-driven financial planning that
		accounts for health and longevity. The ideal candidate has a research agenda that would benefit
		from real-world insurance and wellness data and the hands-on quantitative and engineering skills
		to make progress on applied problems.
	</p>
</section>

<!-- Position: Trustworthy & responsible AI -->
<section id="ai" class="position">
	{@render positionHeader(
		'Trustworthy & responsible AI',
		'laptop02.png',
		'Paws typing on a laptop'
	)}

	<p class="blurb">
		MassMutual R&D and UVM VCSI are seeking a motivated PhD student to pursue research in
		trustworthy and responsible AI through the UIDP Scholars Program. The scholar will work closely
		with both teams to jointly select problems where research and industrial AI engineering inform
		each other: deployment challenges that motivate new research, and research advances that
		translate into practice. The work will advance MassMutual's AI engineering goals while
		contributing to fields such as machine learning, natural language processing, information
		retrieval, ML systems, human-computer interaction, and fairness and accountability.
	</p>
	<p class="blurb">
		Example topics include, but are not limited to, policy-compliant model behavior, post-training,
		retrieval-augmented generation, model calibration, agentic AI architecture, AI system
		auditability, and cost-efficient model serving. The ideal candidate has a research agenda that
		would benefit from industry engagement and the hands-on engineering skills to make progress on
		applied problems.
	</p>
</section>

<style>
	.hero {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 4rem;
		padding-top: 4rem;
	}

	.hero-text {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		max-width: 55%;
	}

	.hero-text h1 {
		font-size: clamp(2.5rem, 6vw, 4.5rem);
		font-weight: 400;
		font-family: var(--serif);
		margin: 0;
	}

	.hero-text p:not(.kicker) {
		font-size: clamp(1.1rem, 2vw, 1.35rem);
		font-family: var(--serif);
		line-height: 1.5;
		margin: 0;
		color: var(--color-gray-700);
	}

	/* The UIDP logo is a screenshot with a white background, so keep it on white in both themes */
	.hero-logo {
		width: 26rem;
		max-width: 40%;
		height: auto;
		background: #fff;
		border-radius: var(--border-radius);
	}

	.logos {
		display: flex;
		align-items: center;
		flex-wrap: wrap;
		gap: 2rem;
		margin-top: 0.5rem;
	}

	.logo-nsf {
		height: 5.5rem;
		width: auto;
	}

	.logo-mm {
		height: 2.5rem;
		width: auto;
		/* Logo is dark-on-transparent; sit it on a light chip so it reads in dark mode */
		background: #fafafa;
		padding: 0.5rem 0.75rem;
		border-radius: var(--border-radius);
	}

	.kicker {
		font-family: var(--mono);
		font-size: 0.8rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		color: var(--color-gray-600);
		margin: 0;
	}

	.section-divider {
		margin: 4rem 0;
		width: 100vw;
		position: relative;
		left: 50%;
		transform: translateX(-50%);
		border: none;
		border-bottom: 1px solid var(--color-gray-300);
	}

	h2 {
		font-size: clamp(2rem, 4vw, 3rem);
		font-weight: 400;
		font-family: var(--serif);
		margin: 0 0 1.5rem;
	}

	.plus {
		color: var(--color-gray-500);
		padding-inline: 0.15em;
	}

	.eligibility-card {
		max-width: 48rem;
		font-family: var(--serif);
		font-size: 1.1rem;
		line-height: 1.6;
	}

	.eligibility-card p:last-of-type {
		margin-bottom: 0;
	}

	.overview {
		margin-top: 4rem;
	}

	.overview-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 2rem;
	}

	.overview-card {
		position: relative;
		display: flex;
		flex-direction: column;
		border: 0.5px solid var(--color-gray-300);
		padding: 1rem 1rem 1.25rem;
		text-decoration: none;
		color: inherit;
		transition:
			box-shadow 0.2s,
			border 0.2s;
	}

	.overview-card:hover {
		box-shadow: 4px 4px 0px var(--color-gray-400);
		border-color: var(--color-gray-600);
	}

	.overview-card img {
		height: 9rem;
		width: 100%;
		object-fit: contain;
		mix-blend-mode: multiply;
		margin-bottom: 1rem;
	}

	.overview-card-text {
		font-family: var(--serif);
		font-size: 1.1rem;
		line-height: 1.4;
		padding-right: 1.5rem;
	}

	.overview-card-text .partner {
		font-weight: 600;
	}

	:global(.overview-arrow) {
		position: absolute;
		right: 1rem;
		bottom: 1.25rem;
		color: var(--color-primary, #007acc);
		transition: transform 0.2s ease;
	}

	.overview-card:hover :global(.overview-arrow) {
		transform: translateY(3px);
	}

	.position {
		padding-block: 3rem;
		border-bottom: 1px solid var(--color-gray-300);
		scroll-margin-top: calc(var(--announcement-height, 0px) + var(--nav-height) + 1rem);
	}

	.position:last-of-type {
		border-bottom: none;
	}

	.position-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 2rem;
		margin-bottom: 1.5rem;
	}

	.position-header h2 {
		margin: 0;
	}

	.position-header img {
		width: 14rem;
		max-height: 10rem;
		object-fit: contain;
		mix-blend-mode: multiply;
		flex-shrink: 0;
	}

	.blurb {
		font-family: var(--serif);
		font-size: 1.1rem;
		line-height: 1.65;
		max-width: 52rem;
	}

	@media (max-width: 768px) {
		.hero {
			flex-direction: column;
			gap: 2rem;
			padding-top: 2rem;
		}

		.hero-text {
			max-width: 100%;
		}

		.hero-logo {
			max-width: 100%;
		}

		.overview-grid {
			grid-template-columns: 1fr;
			gap: 1.5rem;
		}

		.position-header {
			flex-direction: column-reverse;
			align-items: flex-start;
		}

		.position-header img {
			width: 10rem;
		}
	}
</style>
