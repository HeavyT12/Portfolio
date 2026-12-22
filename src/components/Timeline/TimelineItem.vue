<template>
	<v-timeline-item
		ref="timelineItem"
		v-bind="$attrs"
		class="ty-timeline-item align-center"
		:dot-color="color"
		size="small"
	>
		<template #opposite>
			<span
				v-if="date"
				class="text-h5 font-weight-bold"
			>
				{{ dateString }}
			</span>
			<slot name="opposite" />
		</template>

		<v-card
			ref="timelineItemCard"
			class="ty-timeline-item__card"
			:style="cardStyles"
		>
			<v-card-title class="ty-timeline-item__card-title py-2 px-4">
				<slot name="title">
					<div
						v-if="title"
						class="text-h5"
					>
						{{ title }}
					</div>
				</slot>
			</v-card-title>

			<v-card-subtitle
				v-if="dense"
				class="py-1"
			>
				{{ dateString }}
			</v-card-subtitle>

			<template v-if="$slots.default">
				<v-divider />

				<v-card-text class="text-black">
					<slot />
					<div
						v-if="showCollapsed"
						class="ty-timeline-item__arrow-container ty-timeline-item__up-arrow-container pt-5 pb-2"
					>
						<TyButton
							class="ty-timeline-item__up-arrow-button text-white"
							color="rainBlue"
							icon
							size="x-small"
							@click="onOverlayClick"
						>
							<TyIcon>mdi-chevron-down</TyIcon>
						</TyButton>
					</div>
					<div
						v-if="showExpanded"
						class="ty-timeline-item__arrow-container ty-timeline-item__bottom-arrow-container"
					>
						<TyButton
							icon="mdi-chevron-up"
							@click="onUpArrowClick"
						/>
					</div>
				</v-card-text>
			</template>
		</v-card>
	</v-timeline-item>
</template>

<script>
	import TyButton from '@/components/Button/Button.vue';
	import TyIcon from '@/components/Icon/Icon.vue';

	import { debounce } from 'lodash-es';

	const MONTH_NAMES = [
		"January", "February", "March", "April", "May", "June",
		"July", "August", "September", "October", "November", "December"
	];

	const MAX_CARD_HEIGHT = 180;

	/** Specialized version of the v-timeline-item component. */
	export default {
		name: 'TyTimelineItem',

		inheritAttrs: false,

		components: {
			TyButton,
			TyIcon
		},

		inject: {
			timeline: {
				default: () => ({
					getColors: () => [],
					getDense: () => false,
					register: () => 0
				})
			}
		},

		props: {
			date: {
				type: Object,
				default: undefined,
				validator: date =>
					typeof date == 'undefined'
						|| date instanceof Date
			},

			title: {
				type: String,
				default: ''
			}
		},

		data: () => ({
			itemIndex: 0,
			oversized: false,
			clickExpanded: false,
			loading: true
		}),

		computed: {
			color() {
				const colors = this.timeline.getColors();

				return colors.length
					? colors[this.itemIndex % colors.length]
					: undefined;
			},

			dense() {
				return this.timeline.getDense();
			},

			cardStyles() {
				if (!this.showCollapsed) {
					return {};
				}

				return {
					'max-height': `${MAX_CARD_HEIGHT}px`
				};
			},

			dateString() {
				return `${this.getMonthName(this.date.getMonth())} ${this.date.getFullYear()}`
			},

			showCollapsed() {
				return this.loading || (this.oversized && !this.clickExpanded);
			},

			showExpanded() {
				return this.oversized && this.clickExpanded;
			}
		},

		created() {
			this.itemIndex = this.timeline.register();
			this.onResize = debounce(this.validateCardSize, 500);
		},

		mounted() {
			this.validateCardSize();
			window.addEventListener('resize', this.onResize);
		},

		beforeUnmount() {
			window.removeEventListener('resize', this.onResize);
		},

		methods: {
			validateCardSize() {
				this.oversized = this.clickExpanded
					|| (
						!!this.$refs.timelineItemCard
						&& !!this.$refs.timelineItemCard.$el
						&& this.$refs.timelineItemCard.$el.offsetHeight >= MAX_CARD_HEIGHT
					);

				this.loading = false;
			},

			onOverlayClick() {
				this.clickExpanded = true;
			},

			onUpArrowClick() {
				this.clickExpanded = false;
				this.$nextTick(() => {
					this.validateCardSize();
				});
			},

			getMonthName(index) {
				return MONTH_NAMES[index]
			}
		}
	};
</script>

<style lang="scss" scoped>
	.ty-timeline-item {
		// Let the card fill its side of the timeline rather than shrink to content.
		:deep(.v-timeline-item__body) {
			width: 100%;
		}

		.ty-timeline-item__card {
			overflow-y: hidden;
		}

		.ty-timeline-item__card-title {
			word-break: unset;
			// Vuetify's default nowrap lets one long title widen every card past the screen.
			white-space: normal;
		}

		.ty-timeline-item__arrow-container {
			display: flex;
			justify-content: center;
			align-items: center;

			&.ty-timeline-item__up-arrow-container {
				position: absolute;
				top: 120px;
				left: 0;
				right: 0;
				background: linear-gradient(rgba(255, 255, 255, 0), rgba(255, 255, 255, 1));
			}

			&.ty-timeline-item__bottom-arrow-container {
				margin-bottom: -16px;
			}
		}
	}
</style>
