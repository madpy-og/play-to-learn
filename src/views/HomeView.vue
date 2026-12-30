<script setup lang="ts">
import { ref } from 'vue'

const stars = ref<number>(0)
</script>

<template>
  <main class="min-h-screen flex flex-col items-center justify-center p-6 text-center">
    <div class="max-w-2xl rounded-3xl bg-white p-10 shadow-lg border-4 border-amber-200">
      <h1 class="text-4xl font-extrabold text-amber-600 mb-4">Play to Learn</h1>
      <p class="text-lg text-slate-600 mb-8">
        Web belajar interaktif dengan gamifikasi untuk anak TK.
      </p>
      <button
        type="button"
        class="px-8 py-4 rounded-2xl bg-emerald-500 hover:bg-emerald-600 active:scale-95 text-white text-2xl font-bold shadow-md transition cursor-pointer"
        @click="stars++"
      >
        Mulai Bermain ⭐ ({{ stars }})
      </button>
    </div>
  </main>
</template>
