<template>
  <div class="flex flex-col flex-1">
    <!-- Overview -->
    <div class="flex flex-col py-12 items-center">
      <AnimatedPlaceholder class="max-w-[300px] w-full mb-2" />
      <AnimatedPlaceholder class="max-w-[300px] w-full mb-2" />
      <AnimatedPlaceholder class="max-w-[300px] h-[100px] w-full mb-2" />
      <AnimatedPlaceholder class="max-w-[300px] w-full mb-2" />
      <AnimatedPlaceholder class="max-w-[300px] w-full h-[75px]" />
    </div>

    <!-- Hourly -->
    <div class="flex flex-col py-12 items-center">
      <AnimatedPlaceholder class="max-w-screen-md h-[100px] w-full mb-2" />
    </div>

    <!-- Weekly -->
    <div class="flex flex-col py-12 items-center">
      <AnimatedPlaceholder class="max-w-screen-md h-[100px] w-full mb-2" />
    </div>
  </div>
</template>

<script setup>
import AnimatedPlaceholder from './AnimatedPlaceholder.vue'
</script>
