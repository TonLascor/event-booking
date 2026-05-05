<template>
    <SectionCard class="border border-gray-200 bg-white rounded-md">
        <template #header>
            {{ title }}
        </template>
        {{ when }}
        <template #footer>
            {{ description }}
            <section class="flex justify-end">
                <RoundButton @click="$emit('register')">Register</RoundButton>
            </section>
        </template>


    </SectionCard>
</template>

<script setup>
import RoundButton from "./RoundButton.vue";
import SectionCard from "./SectionCard.vue";

defineProps({
    title: String,
    when: String,
    description: String
});

defineEmits(['register']);
</script>