<template>
  <main class="stage">
    <P5Sketch />
  </main>
</template>

<style>
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #__nuxt {
  width: 100%;
  height: 100%;
  background: #0a0a0f;
  overflow: hidden;
}

.stage {
  width: 100vw;
  height: 100vh;
}
</style>
