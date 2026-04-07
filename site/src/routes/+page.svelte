<script lang="ts">
	import { onMount } from 'svelte';
	import { activeSection } from '$lib/stores';
	import Milestones from '@/components/home/Milestones.svelte';
	import Service from '@/components/home/Service.svelte';
	import HowWeWork from '@/components/home/How_we_work.svelte';
	import Contact from '@/components/home/contact.svelte';
	import Demo from '@/components/home/demo.svelte';
	import Header from '@/components/shared/Header.svelte';
	import Cursor from '@/components/shared/Cursor.svelte';
	import Footer from '@/components/shared/Footer.svelte';

	let isHomeSectionInView = true;
	let isContactSectionInView = false;
	let isFooterInView = false;
	let lastScrollY = 0;
	let scrollDirection = 'down';

	onMount(() => {
		const VITE_RESEND_API_KEY = import.meta.env.VITE_RESEND_API_KEY;
		console.log(VITE_RESEND_API_KEY, 'VITE_RESEND_API_KEY');
		if (typeof IntersectionObserver !== 'undefined') {
			// Track scroll direction
			const handleScroll = () => {
				const currentScrollY = window.scrollY;
				scrollDirection = currentScrollY > lastScrollY ? 'down' : 'up';
				lastScrollY = currentScrollY;
			};
			window.addEventListener('scroll', handleScroll, { passive: true });

			const observer = new IntersectionObserver(
				(entries) => {
					let mostVisibleSection = null;
					let maxVisibility = 0;
					let headerActionTaken = false;

					entries.forEach((entry) => {
						const visibility = entry.intersectionRatio;
						const sectionId = entry.target.id;

						// Update header visibility
						if (!headerActionTaken) {
							if (sectionId === 'home') {
								isHomeSectionInView = entry.isIntersecting;
							} else if (sectionId === 'contact') {
								isContactSectionInView = entry.isIntersecting;
							} else if (sectionId === 'footer') {
								isFooterInView = entry.isIntersecting;
							}

							// const header = document.querySelector('.header');
							// if (header) {
							//   if (isContactSectionInView || isFooterInView) {
							//     header.classList.add('hidden');
							//   } else {
							//     header.classList.remove('hidden');
							//   }
							// }
							headerActionTaken = true;
						}

						// Special handling for home section when scrolling up
						if (scrollDirection === 'up' && sectionId === 'home' && visibility > 0.1) {
							mostVisibleSection = 'home';
							maxVisibility = 1; // Force home section to be selected
						}
						// For other sections, require at least 50% visibility
						else if (visibility > 0.5 && visibility > maxVisibility) {
							maxVisibility = visibility;
							mostVisibleSection = sectionId;
						}
					});

					if (mostVisibleSection) {
						activeSection.set(mostVisibleSection);
						console.log('Active section:', mostVisibleSection, 'Direction:', scrollDirection);
					}
				},
				{
					threshold: [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1],
					rootMargin: '-100px 0px -20% 0px'
				}
			);

			const sections = [
				document.getElementById('home'),
				document.getElementById('about'),
				document.getElementById('service'),
				document.getElementById('howWeWork'),
				document.getElementById('contact'),
				document.getElementById('footer')
			];

			sections.forEach((section) => {
				if (section) observer.observe(section);
			});

			return () => {
				sections.forEach((section) => {
					if (section) observer.unobserve(section);
				});
				window.removeEventListener('scroll', handleScroll);
			};
		}
	});
</script>

<svelte:head>
	<title>Wenoxo Technologies | Digital Solutions for Web, Mobile &amp; E-Commerce</title>
	<meta name="description" content="Wenoxo Technologies builds dynamic, high-performing websites and mobile applications. Specializing in web development, mobile apps, e-commerce, IT staffing, and digital marketing." />
	<script type="application/ld+json">{JSON.stringify({
		"@context": "https://schema.org",
		"@type": "FAQPage",
		"mainEntity": [
			{
				"@type": "Question",
				"name": "What services does Wenoxo Technologies offer?",
				"acceptedAnswer": {
					"@type": "Answer",
					"text": "Wenoxo Technologies offers web development, mobile app development (iOS & Android), e-commerce solutions, IT staffing, and digital marketing services. We serve clients in India, Oman, and globally."
				}
			},
			{
				"@type": "Question",
				"name": "How long does it take to develop a mobile app?",
				"acceptedAnswer": {
					"@type": "Answer",
					"text": "Mobile app development at Wenoxo Technologies typically takes 8 to 16 weeks depending on the complexity, features required, and platform (iOS, Android, or both). We follow an agile process: Discover, Design, Build, and Launch."
				}
			},
			{
				"@type": "Question",
				"name": "Where is Wenoxo Technologies located?",
				"acceptedAnswer": {
					"@type": "Answer",
					"text": "Wenoxo Technologies has offices in Nagercoil, Tamil Nadu, India (+91 63800 58663) and Muscat, Sultanate of Oman (+968 95661601). You can also reach us at info@wenoxo.in."
				}
			},
			{
				"@type": "Question",
				"name": "How much does web development cost at Wenoxo?",
				"acceptedAnswer": {
					"@type": "Answer",
					"text": "Web development costs vary based on project scope, features, and complexity. Wenoxo Technologies provides custom quotes tailored to your business requirements. Contact us at info@wenoxo.in for a free consultation."
				}
			},
			{
				"@type": "Question",
				"name": "Does Wenoxo Technologies work with international clients?",
				"acceptedAnswer": {
					"@type": "Answer",
					"text": "Yes, Wenoxo Technologies works with clients across India, Oman, and internationally. We have delivered 100+ projects across e-commerce, healthcare, finance, education, logistics, and real estate industries."
				}
			}
		]
	})}</script>
</svelte:head>

<main class="relative">
	<!-- <div class="hidden lg:block">
    <Cursor />
  </div>

  <div class={`header ${$activeSection==='home' ? 'lg:pt-8' : 'pt-0'} ${$activeSection==='contact'|| $activeSection === 'footer'?'hidden transition-all duration-900':'block transition-all duration-900'} transition-all duration-900`}>
    <Header />
  </div> -->

	<div id="home">
		<Demo />
	</div>

	<div class="mt-0">
		<Milestones />
	</div>

	<div class="mt-0">
		<HowWeWork />
	</div>

	<div class="mt-0">
		<Service />
	</div>

	<!-- FAQ Section -->
	<section class="container mx-auto px-4 py-16 md:py-24" aria-label="Frequently Asked Questions">
		<h2 class="mb-10 text-center text-3xl font-bold text-gray-900 md:text-4xl">
			Frequently Asked Questions
		</h2>
		<div class="mx-auto max-w-3xl divide-y divide-gray-200">
			{#each [
				{ q: 'What services does Wenoxo Technologies offer?', a: 'Wenoxo Technologies offers web development, mobile app development (iOS & Android), e-commerce solutions, IT staffing, and digital marketing services. We serve clients in India, Oman, and globally.' },
				{ q: 'How long does it take to develop a mobile app?', a: 'Mobile app development at Wenoxo Technologies typically takes 8 to 16 weeks depending on the complexity, features required, and platform. We follow an agile process: Discover, Design, Build, and Launch.' },
				{ q: 'Where is Wenoxo Technologies located?', a: 'We have offices in Nagercoil, Tamil Nadu, India and Muscat, Sultanate of Oman. You can reach us at info@wenoxo.in.' },
				{ q: 'How much does web development cost at Wenoxo?', a: 'Costs vary based on project scope and complexity. We provide custom quotes tailored to your business requirements. Contact us at info@wenoxo.in for a free consultation.' },
				{ q: 'Does Wenoxo work with international clients?', a: 'Yes. We have delivered 100+ projects for clients across e-commerce, healthcare, finance, education, logistics, and real estate industries worldwide.' }
			] as item}
				<details class="group py-5">
					<summary class="flex cursor-pointer list-none items-center justify-between gap-4 text-lg font-semibold text-gray-900">
						{item.q}
						<span class="ml-4 flex-shrink-0 text-[#0B63E5] transition-transform duration-300 group-open:rotate-45">+</span>
					</summary>
					<p class="mt-3 text-base leading-relaxed text-gray-500">{item.a}</p>
				</details>
			{/each}
		</div>
	</section>

	<!-- <div id="contact" class="mt-0">
    <Contact />
  </div> -->
</main>

<style>
	.header {
		transition:
			opacity 0.9s ease,
			transform 0.9s ease,
			padding-top 0.9s ease;
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 50;
		backdrop-filter: blur(10px);
		background: rgba(255, 255, 255, 0.1);
	}

	.header.hidden {
		opacity: 0;
		transform: translateY(-100%);
		pointer-events: none;
	}

	html {
		scroll-padding-top: 100px;
	}

	#home,
	#about,
	#service,
	#howWeWork,
	#contact,
	#footer {
		scroll-margin-top: 100px;
	}
	@media (max-width: 639px) {
		/* .header {
      padding-top: 0.5rem;
    }
    .header.lg\:pt-8 {
      padding-top: 1rem;
    } */
		html {
			scroll-padding-top: 100px;
		}

		#home,
		#about,
		#service,
		#howWeWork,
		#contact,
		#footer {
			scroll-margin-top: 100px;
		}
	}
</style>
