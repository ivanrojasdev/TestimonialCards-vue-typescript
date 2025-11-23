<script setup lang="ts">
import { Testimonial } from '@/types/testimonial';

const props = defineProps<{
  testimonial: Testimonial;
}>();

console.log(props.testimonial);
</script>

<template>
  <article
    class="laptop:flex laptop:w-full w-80 overflow-hidden rounded-md shadow-md 2xl:m-auto 2xl:w-11/12"
  >
    <img
      :src="`/images/testimonials/${testimonial.image}.png`"
      class="h-80 w-80 object-cover"
      :alt="`Foto de ${testimonial.name}`"
    />
    <div class="content-center bg-white px-7 py-10 xl:px-10">
      <h3 class="mb-3.5 text-center text-xl lg:text-2xl">
        <strong>{{ testimonial.name }}</strong> {{ testimonial.country }}
      </h3>
      <p class="mb-7 text-center text-xl lg:text-2xl">
        {{ testimonial.jobTitle }} en <strong>{{ testimonial.company }}</strong>
      </p>
      <p class="text-lg">
        {{ testimonial.quote }}
      </p>
    </div>
  </article>
</template>

<style scoped></style>
