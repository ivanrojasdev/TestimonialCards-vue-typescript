<script setup lang="ts">
import { ref } from 'vue';
import TestimonialCard from './components/TestimonialCard.vue';
import { testimonials as initialTestimonials } from './data/testimonials';
import { Testimonial } from './types/testimonial';

const testimonials = ref<Testimonial[]>(initialTestimonials);
</script>

<template>
  <main>
    <section class="bg-gray-50 py-24">
      <div class="mx-auto w-[90%] max-w-7xl 2xl:w-full">
        <h2 class="mb-10 text-center text-4xl font-bold text-indigo-950 lg:mx-auto xl:mb-14">
          Esto es lo que dicen nuestros alumnos sobre freeCodeCamp:
        </h2>
        <div class="mx-auto grid justify-center gap-6 md:gap-12">
          <TestimonialCard
            v-for="testimonial in testimonials"
            :key="testimonial.id"
            :testimonial="testimonial"
          />
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped></style>
