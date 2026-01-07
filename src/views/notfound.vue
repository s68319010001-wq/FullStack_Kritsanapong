<template>
  <div class="w-screen h-screen flex flex-col items-center justify-center bg-blue-100 text-center">
    <h1 class="text-9xl font-extrabold text-blue-700 mb-4">404</h1>
    <p class="text-xl text-blue-700 mb-8">
      The page you're looking for doesn't exist.
    </p>
    <button
      @click="goHome"
      class="px-8 py-3 bg-blue-600 text-white text-lg rounded-lg hover:bg-blue-700 transition"
    >
      Go to Home
    </button>
  </div>
</template>

<script>
export default {
  name: 'NotFound',
  methods: {
    goHome() {
      this.$router.push('/');
    }
  }
};
</script>

<style scoped>
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow: hidden;
}
</style>