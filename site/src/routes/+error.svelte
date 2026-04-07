<script>
	import { page } from '$app/stores';
</script>

<svelte:head>
	<title>Page Not Found | Wenoxo Technologies</title>
</svelte:head>

<main class="flex min-h-screen flex-col items-center justify-center bg-white px-6 text-center">
	<p class="text-6xl font-bold text-[#0B63E5]">404</p>
	<h1 class="mt-4 text-3xl font-bold text-gray-900 md:text-4xl">Page Not Found</h1>
	<p class="mt-4 max-w-md text-gray-500">
		The page you're looking for doesn't exist or has been moved.
	</p>
	<div class="mt-8 flex gap-4">
		<a
			href="/"
			class="rounded-lg bg-[#0B63E5] px-6 py-3 font-semibold text-white transition-colors hover:bg-[#0950c1]"
		>
			Back to Home
		</a>
		<a
			href="/our_services"
			class="rounded-lg border border-gray-300 px-6 py-3 font-semibold text-gray-700 transition-colors hover:bg-gray-50"
		>
			Our Services
		</a>
	</div>
</main>
