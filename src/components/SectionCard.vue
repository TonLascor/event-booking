<template>
    <RoundedCard>
        <RoundedCard>
            <h3 v-if="$slots.header" class="p-4 border-b border-gray-200 font-medium text-xl ">
                <slot name="header"></slot>
            </h3>
            <div v-if="$slots.default"  :class="{'p-4': true, 'border-b border-gray-200': !$slots.footer}">
                <slot></slot>
            </div>
            <div v-if="$slots.footer"  class="p-4">
                <slot name="footer"></slot>
            </div>
        </RoundedCard>
    </RoundedCard>


</template>


<script setup>
import RoundedCard from "./RoundedCard.vue";
</script>