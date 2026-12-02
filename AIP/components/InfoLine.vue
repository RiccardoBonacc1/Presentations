<template>
	<footer class="absolute bottom-0 left-0 right-0 flex text-center text-white">
		<div class="flex-1 p-1" style="background:#191959" v-html="renderTex($slidev.configs.author || 'Unknown author')" />
		<div class="flex-1 p-1" style="background:#262686" v-html="renderTex($slidev.configs.title || 'Unknown title')" />
		<div class="flex-1 p-1" style="background:#3333B3">
			<div class="float-right">
				{{ $slidev.nav.currentPage }} /
				<SlidesTotal />
			</div>
			{{ $slidev.configs.date || new Date().toLocaleDateString() }}
		</div>
	</footer>
</template>

<script setup lang="ts">
// Overrides the Frankfurt theme's InfoLine so $...$ in title/author renders as LaTeX.
import katex from "katex";
import SlidesTotal from "@slidev/client/builtin/SlidesTotal.vue";

function escapeHtml(s: string) {
	return s.replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]!));
}

function renderTex(text: string) {
	return text
		.split(/(\$[^$]+\$)/g)
		.map(part =>
			part.startsWith("$") && part.endsWith("$") && part.length > 2
				? katex.renderToString(part.slice(1, -1), { throwOnError: false })
				: escapeHtml(part),
		)
		.join("");
}
</script>
