<template>
	<TyTimeline
		v-bind="$attrs"
		class="progress-software"
		title="Progress"
		website="https://www.progress.com"
		:colors="colors"
		:skills="skills"
	>
		<TyTimelineItem
			:date="new Date('October 2026')"
			title="FileSet Personal Data Permissions"
		>
			FileSets needed to support more than just "everyone can see everything."
			I added Personal Data Permissions (PDP), giving different users varying views of the same file set.
			Policies can be set up for individual users or groups so each only sees the files they should have access to.
			Most of the effort went into designing the policy model so it would be flexible enough for many different setups
			while remaining easy to reason about.
		</TyTimelineItem>
		<TyTimelineItem
			:date="new Date('November 2026')"
			title="FileSets Powered by NucliaDB POC"
		>
			NucliaDB, another product under Progress, looked like a good fit for indexing and storing the semantic data of FileSet files.
			I built a proof of concept of FileSets powered by NucliaDB to evaluate that fit,
			and it is still being explored as a POC.
		</TyTimelineItem>
	</TyTimeline>
</template>

<script>
	import TyTimeline from '@/components/Timeline/Timeline.vue';
	import TyTimelineItem from '@/components/Timeline/TimelineItem.vue';

	export default {
		name: 'ProgressSoftware',

		inheritAttrs: false,

		components: {
			TyTimeline,
			TyTimelineItem
		},

		data: () => ({
			colors: [
				'#5CE500',
				'#4B4E52'
			],

			skills: [
				'Java',
				'Spring',
				'Vector Databases',
				'NucliaDB',
				'Access Policies'
			]
		})
	};
</script>
