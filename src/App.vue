<script setup>
import EventCard from "./components/EventCard.vue";
import BookingItem from "./components/BookingItem.vue";

</script>

<template>
  <main class="container mx-auto my-8 space-y-8">
    <h1 class="text-4xl font-medium">Event booking</h1>
    <h2 class="text-2xl font-medium">All events</h2>
    <section class="grid grid-cols-2 gap-8">
      <EventCard v-for="i in 8" :key="i" title="Vue conference" when="2024-04-01" description="Conference about vue"
        @register="console.log('Registered')" />
    </section>
    <h2 class="text-2xl font-medium">Your bookings</h2>
    <section class="grid grid-cols gap-4">
      <BookingItem v-for="i in 3" :key="i" />

    </section>
  </main>
</template>
