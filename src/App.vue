<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Local scam alerts and checks</h1>
    <p>A community wiki with a photo checking tool for local marketplace groups.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Share warnings without naming people.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
