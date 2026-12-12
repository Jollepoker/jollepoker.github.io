<template>
    <div
        ref="pullUpDrawer"
        class="nepSchedule-nepPullUpDrawerWrapper"
        :class="{ 'is-open': isOpen }"
    >
        <div
            class="nepSchedule-nepPullUpDrawerHeaderWrapper"
            @click="isOpen = !isOpen"
        >
            <div class="nepSchedule-nepPullUpDrawerArrow">
                <svg viewBox="0 0 24 24" focusable="false">
                    <path d="M6 15l6-6 6 6" />
                </svg>
            </div>
            <div class="nepSchedule-nepPullUpDrawerHeader">
                <img src="/assets/images/twitchemotes/30/nepuLove.webp" />
                <h3>SUPPORT NEPPIE ON PATREON!!</h3>
            </div>
        </div>
        <div

            class="nepSchedule-nepPullUpDrawerBody"
        >
            <a href="https://www.patreon.com/cw/neppienep" target="_blank">
                <img src="/assets/images/site/pullUpDrawer/patreon.webp" />
            </a>
        </div>
    </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';

export default defineComponent({
    name: 'NepPullUpDrawer',
    data() {
        return {
            isOpen: false,
        }
    },
    methods: {
        handleOutsideClick(event: MouseEvent): void {
            if (this.isOpen) {
                const pullUpDrawer = this.$refs.pullUpDrawer as HTMLDivElement | undefined;

                if (
                    pullUpDrawer &&
                    event.target instanceof Node &&
                    (!pullUpDrawer.contains(event.target) || event.target === pullUpDrawer)
                ) {
                    this.isOpen = false;
                }
            }
        }
    },
    mounted() {
        document.addEventListener("click", this.handleOutsideClick);
    },
    beforeUnmount() {
        document.removeEventListener("click", this.handleOutsideClick);
    },
});
</script>
