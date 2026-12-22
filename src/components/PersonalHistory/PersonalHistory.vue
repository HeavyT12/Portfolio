<template>
	<div class="personal-history">
		<div
			class="personal-history__marker personal-history__marker--present text-h4 px-4 py-8"
			:class="markerClasses"
		>
			Present Day
		</div>
		<ProgressSoftware :dense="dense" />
		<Domo :dense="dense" />
		<StateFoodSafety :dense="dense" />
		<div
			class="personal-history__marker personal-history__marker--beginning text-h4 px-4 py-8"
			:class="markerClasses"
		>
			The Beginning
		</div>
	</div>
</template>

<script>
	import Domo from '@/components/Period/Domo/Domo.vue';
	import ProgressSoftware from '@/components/Period/ProgressSoftware/ProgressSoftware.vue';
	import StateFoodSafety from '@/components/Period/StateFoodSafety/StateFoodSafety.vue';

	export default {
		name: 'PersonalHistory',

		inheritAttrs: false,

		components: {
			StateFoodSafety,
			Domo,
			ProgressSoftware,
		},

		props: {
			dense: {
				type: Boolean,
				default: false
			}
		},

		computed: {
			markerClasses() {
				return {
					'text-center': !this.dense
				};
			}
		}
	};
</script>

<style lang="scss" scoped>
	// Scoped, so it outranks the weight that typography.css gives text-h4.
	.personal-history__marker {
		font-weight: 700;
	}

	// A short rule in the logo's element colors, on the side facing the timeline.
	.personal-history__marker::after,
	.personal-history__marker::before {
		display: block;
		width: 8rem;
		height: 4px;
		border-radius: 2px;
		background: linear-gradient(
			90deg,
			rgb(var(--v-theme-fireRed)),
			rgb(var(--v-theme-fireOrange)),
			rgb(var(--v-theme-fireYellow)),
			rgb(var(--v-theme-leafGreen)),
			rgb(var(--v-theme-rainBlue))
		);
	}

	.personal-history__marker--present::after {
		content: '';
		margin-top: 0.75rem;
	}

	.personal-history__marker--beginning::before {
		content: '';
		margin-bottom: 0.75rem;
	}

	.personal-history__marker.text-center::after,
	.personal-history__marker.text-center::before {
		margin-inline: auto;
	}
</style>
