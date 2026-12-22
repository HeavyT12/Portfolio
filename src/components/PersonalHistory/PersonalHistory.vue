<template>
	<div class="personal-history">
		<StateFoodSafety :dense="dense" />
		<Domo :dense="dense" />
		<ProgressSoftware :dense="dense" />
		<div
			class="text-h4"
			:class="presentClasses"
		>
			Present Day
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
			presentClasses() {
				return {
					'text-center': !this.dense
				};
			}
		}
	};
</script>
