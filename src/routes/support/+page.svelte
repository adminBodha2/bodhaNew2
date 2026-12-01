<script lang="ts">
	import Container from '$lib/comps/wrapper.svelte';
	import Head from '$lib/comps/headcomponent.svelte';
	import Crumb from '$lib/comps/breadcrumb.svelte';
	import { absoluteImage, absoluteUrl, stringifyJsonLd, webPageJsonLd } from '$lib/utils/seo';
	import Reveal from '$lib/svelteanim/components/Reveal.svelte';
	import Slide from '$lib/svelteanim/components/Slide2.svelte';
	import Title from '$lib/comps/page-title.svelte';
	import RazorpayButton from '$lib/comps/RazorpayButton.svelte';
	import { browser } from '$app/environment';
	import Parallax from '$lib/comps/parallaxhalf.svelte';

	type SupportArea = {
		title: string;
		points: string[];
	};

	const title = 'Support Us';
	const metaDescription = 'Support long-term research, civilizational dialogue, and scholar training rooted in Hindu knowledge systems.';
	const metaUrl = absoluteUrl('/support');
	const metaImage = absoluteImage('/images/key-research.webp');
	const supportAreas: SupportArea[] = [
		{
			title: 'Research',
			points: ['Months of field immersion', 'Case studies across regions and communities', 'Development of frameworks rooted in dharma']
		},
		{
			title: 'Big Questions',
			points: ['Identifying civilizational problems worth solving', 'Bringing thinkers into structured dialogue', 'Producing ideas that move discourse forward']
		},
		{
			title: 'IKS',
			points: ['Training scholars in Indic anthropology and sociology', 'Building intellectual depth that compounds over decades']
		}
	];
	const supportAudience = ['Believe that India must think from within its own civilization', 'Feel that policy and academia are disconnected from cultural reality', 'Want to contribute to a long-term Hindu intellectual renaissance', 'Are committed to building long term institutions'];
	const jsonld = stringifyJsonLd(
		webPageJsonLd({
			name: title,
			description: metaDescription,
			url: metaUrl,
			image: metaImage
		})
	);


	let showRecurring = $state(false);

	function openRecurring() {
		showRecurring = true;
	}

	function closeRecurring() {
		showRecurring = false;
	}

	$effect(() => {
		if (!browser || !showRecurring) return;
		document.body.style.overflow = 'hidden';
		const onKey = (e: KeyboardEvent) => {
			if (e.key === 'Escape') showRecurring = false;
		};
		window.addEventListener('keydown', onKey);
		return () => {
			document.body.style.overflow = '';
			window.removeEventListener('keydown', onKey);
		};
	});
</script>

<Head {title} {metaDescription} {metaUrl} {metaImage} imWidth="1536" imHeight="1024" {jsonld} />

<Parallax imageLink="https://sddlbohniijgegvypkfk.supabase.co/storage/v1/object/public/bodhasite/supportus/support%20us.webp" wipe={true} />
<Container>
	<section class="wrapper-std">
		<Crumb showT={true} title="Support Us" showD={true} desc={metaDescription} />
		<div class="grid grid-cols-1 lg:grid-cols-2 cgap64 rgap16">
				<p class="highlight-text">
					Modern India is governed by frameworks that often remain disconnected from its own civilizational logic. Bodha exists to correct this. We are a research group and think tank working at the intersection of culture, policy, and Indian knowledge systems (IKS) - drawing from Hindu knowledge systems to engage with contemporary questions. Our work is to translate the wisdom of Hindu traditions into rigorous, field-tested insights that can inform policy, shape education, and guide our collective future.
				</p>
				<div class="box whitestone b-main p16 md:p24 lg:p32 rgap16">
					<p class="txt-sm tt-u w500 theme">This means</p>
					<ul class="support-list rgap12">
						<li class="txt-lg lh14 grey2">Field research into living Hindu institutions</li>
						<li class="txt-lg lh14 grey2">Deep theoretical work rooted in dharmic frameworks</li>
						<li class="txt-lg lh14 grey2">Training a new generation of scholars</li>
						<li class="txt-lg lh14 grey2">Asking the hardest questions facing Hindu society today</li>
						<li class="txt-lg lh14 grey2">Embedding IKS into curriculum, pedagogy, and methodologies</li>
					</ul>
				</div>
			</div>
	</section>
	<section class="wrapper-std growingline">
		<div class="box gap32">
			<Title text="Ways to Support" />
			<Reveal>
				<p class="highlight-text lg:width80">There is no single way to support Bodha. Different people contribute in different ways, according to their capacity and intent. You can elect to contribute freely in open donations of any amount. Or you may select a structured way to sustain us.</p>
			</Reveal>
			<div class="grid" id="buttonsrow">
				<div class="box gap8">
					<RazorpayButton buttonId="pl_TcCewgjDCbW7gS" />
					<p>₹ 10,001</p>
				</div>
				<div class="box gap8">
					<RazorpayButton buttonId="pl_TcCgAGtBeXMYeE" />
					<p>₹ 25,001</p>
				</div>
				<div class="box gap8">
					<RazorpayButton buttonId="pl_TcChAvu7okdl6K" />
					<p>₹ 50,001</p>
				</div>
				<div class="box gap8">
					<RazorpayButton buttonId="pl_TTWgfy1ExBHCJl" />
					<p>Your Choice</p>
				</div>
				<div class="box gap8">
					<button class="primary" onclick={openRecurring}><span>Recurring</span></button>
					<p>Select Monthly Amount</p>
				</div>
			</div>
			<p class="txt-sm grey2">Donations are eligible for deduction under Section 80G of the Income Tax Act, 1961. · Svayambodha Centre for Culture Studies Foundation · Registered under Section 12A.</p>
		</div>
	</section>
	<section class="wrapper-std growingline">
		<div class="box gap32">
			<Title text="Annual Report" />
			<a
				href="https://drive.google.com/file/d/1s77J-seD9fZMaNF20Zzwjkn_zUt8QMgd/view"
				target="_blank"
				rel="noopener noreferrer"
				class="report-card"
			>
				<div class="report-cover">
					<img
						src="https://sddlbohniijgegvypkfk.supabase.co/storage/v1/object/public/bodhasite/supportus/annual-report-cover.webp"
						alt="Bodha Annual Report 2026 cover"
						loading="lazy"
					/>
				</div>
				<div class="report-meta box gap12">
					<p class="txt-sm tt-u w500 theme">Annual Report</p>
					<p class="txt-2xl lg:txt-3xl w600 lh12">December 2025 – November 2026</p>
					<p class="txt-lg lh14 grey2">Field Research · Anveshi Yatras · Talks &amp; Keynotes · Online Courses · Academic Engagements</p>
					<span class="report-cta">Read Report →</span>
				</div>
			</a>
		</div>
	</section>
	<section class="wrapper-std growingline alternate">
		<Title text="What Your Support Makes Possible" />
		<Slide targetSelector=".support-area">
			<div class="grid grid-cols-1 lg:grid-cols-3 gap16">
				{#each supportAreas as area}
					<article class="box whitestone b-main p16 md:p24 lg:p32 rgap16 support-area">
						<h3 class="txt-2xl lg:txt-3xl w600 lh12 ls001m">{area.title}</h3>
						<ol class="support-list rgap12">
							{#each area.points as point}
								<li class="txt-lg lh14 grey2">{point}</li>
							{/each}
						</ol>
					</article>
				{/each}
			</div>
		</Slide>
	</section>
	<section class="wrapper-std growingline">
		<Title text="Sustain the Work" />
		<div class="grid grid-cols-1 lg:grid-cols-2 cgap64 rgap16">
			<Reveal>
				<div class="box">
				<p class="highlight-text">Fund continuity. This is the most powerful form of support, because it allows Bodha to think long-term.</p>
				<div class="box gap8" style="margin-top: 1.5rem">
					<button class="primary" onclick={openRecurring}><span>Recurring</span></button>
					<p>Select Monthly Amount</p>
				</div>
				</div>
			</Reveal>
			<Reveal start="top 70%">
				<div class="box whitestone b-main p16 md:p24 lg:p32 rgap16">
					<p class="txt-sm tt-u w500 theme">You can</p>
					<ul class="support-list rgap12">
						<li class="txt-lg lh14 grey2">Support a month, a quarter, or a full year of work</li>
						<li class="txt-lg lh14 grey2">Become a long-term institutional patron</li>
						<li class="txt-lg lh14 grey2">Help us operate without constantly optimizing for short-term funding</li>
					</ul>
				</div>
			</Reveal>
		</div>
	</section>
	<section class="wrapper-std growingline">
		<Title text="Sponsor a Complete Vertical" />
		<div class="grid grid-cols-1 lg:grid-cols-2 cgap64 rgap16">
			<Reveal>
				<div class="box rgap16">
					<p class="highlight-text">If you prefer precision, you can fund clearly defined units of work.</p>
					<p class="txt-lg lh14 grey2">Write to us at <a class="linked w500" href="mailto:contact@bodharesearch.in">contact@bodharesearch.in</a> to discuss how your contribution can be directed.</p>
				</div>
			</Reveal>
			<Slide targetSelector=".vertical-option">
				<div class="grid grid-cols-1 gap16">
					<div class="vertical-option box whitestone b-main p16 md:p24 rgap8">
						<p class="txt-xs tt-u w500 theme">01</p>
						<p class="txt-xl lg:txt-2xl w600 lh12">A research project</p>
					</div>
					<div class="vertical-option box whitestone b-main p16 md:p24 rgap8">
						<p class="txt-xs tt-u w500 theme">02</p>
						<p class="txt-xl lg:txt-2xl w600 lh12">A Big Question</p>
					</div>
					<div class="vertical-option box whitestone b-main p16 md:p24 rgap8">
						<p class="txt-xs tt-u w500 theme">03</p>
						<p class="txt-xl lg:txt-2xl w600 lh12">The training of one or more scholars for a year</p>
					</div>
				</div>
			</Slide>
		</div>
	</section>
	<section class="wrapper-std growingline alternate">
		<Title text="Who Should Support Bodha" />
		<div class="grid grid-cols-1 lg:grid-cols-2 cgap64 rgap16">
			<Reveal>
				<p class="highlight-text">Your participation ensures that the right questions are asked, the right frameworks built, and the long-term seeds for continuance are sown.</p>
			</Reveal>
			<Reveal start="top 70%">
				<div class="box whitestone b-main p16 md:p24 lg:p32 rgap16">
					<p class="txt-sm tt-u w500 theme">You may consider supporting Bodha if you</p>
					<ul class="support-list rgap12">
						{#each supportAudience as point}
							<li class="txt-lg lh14 grey2">{point}</li>
						{/each}
					</ul>
				</div>
			</Reveal>
		</div>
	</section>
</Container>

{#if showRecurring}
	<div
		class="recurring-overlay"
		role="presentation"
		onclick={(e) => {
			if (e.target === e.currentTarget) closeRecurring();
		}}
	>
		<div class="recurring-modal box whitestone b-main p16 md:p24 lg:p32 rgap16" role="dialog" aria-modal="true" aria-label="Recurring support">
			<div class="row ycenter xbetween">
				<p class="txt-sm tt-u w500 theme">Recurring Support</p>
				<button type="button" class="blank close-btn" aria-label="Close recurring options" onclick={closeRecurring}>✕</button>
			</div>
			<p class="txt-xl lg:txt-2xl w600 lh12">Sustain the Work</p>
			<p class="txt-lg lh14 grey2">Subscribe to a recurring contribution and keep the research, dialogue, and scholar training going.</p>
			<div class="paybuttons">
				<RazorpayButton buttonId="pl_TTWX3ioZrkUk0m" type="subscription" theme="brand-color" />
			</div>
		</div>
	</div>
{/if}

<style lang="sass">

.report-card
	display: grid
	grid-template-columns: 1fr
	align-items: center
	width: 100%
	border: 1px solid var(--b-main, #e2e2e2)
	border-radius: 8px
	overflow: hidden
	text-decoration: none
	color: inherit
	transition: box-shadow 0.2s ease
	@media (min-width: 768px)
		grid-template-columns: 260px 1fr

	&:hover
		box-shadow: 0 4px 24px rgba(0,0,0,0.1)

.report-cover
	overflow: hidden
	background: #f5f5f5
	align-self: stretch

	img
		width: 100%
		height: 100%
		object-fit: cover
		object-position: top
		display: block

.report-meta
	padding: 1.5rem
	@media (min-width: 1025px)
		padding: 2rem

.report-cta
	display: inline-block
	font-size: 0.9rem
	font-weight: 500
	color: var(--theme, #b97c3f)
	margin-top: 0.5rem

.support-list
	margin: 0
	padding-left: 1.25rem

.support-list li
	padding-left: 0.25rem

.support-list li + li
	margin-top: 0.75rem

.paybuttons
	min-height: 44px
	display: flex
	align-items: flex-start

.recurring-overlay
	position: fixed
	inset: 0
	background: rgba(0, 0, 0, 0.55)
	backdrop-filter: blur(4px)
	display: flex
	align-items: center
	justify-content: center
	padding: 1rem
	z-index: 200

.recurring-modal
	width: min(32rem, 100%)
	max-height: min(90vh, 70rem)
	overflow-y: auto
	box-shadow: 0 16px 48px rgba(0, 0, 0, 0.25)

.close-btn
	font-size: 1.1rem
	line-height: 1
	padding: 0.25rem 0.5rem
	cursor: pointer


</style>
