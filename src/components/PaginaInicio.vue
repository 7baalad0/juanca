<template>
  <div class="video-container">
    <video autoplay muted loop playsinline class="background-video">
      <source src="../assets/3066415-uhd_4096_2160_24fps.mp4" type="video/mp4" />
      Tu navegador no soporta el elemento de video.
    </video>
    
    <div class="overlay">
      <h1>Bienvenido al Concesionario Teis</h1>
      <p>Tu próximo coche te espera</p>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.video-container {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.background-video {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.5); 
  z-index: -1;
  object-fit: cover;
  opacity: 0.85;
  pointer-events: none;
  min-width: 100vw;
  min-height: 100vh;
}

.overlay {
  position: relative;
  z-index: 1;
  color: white;
  text-align: center;
  top: 50%;
  transform: translateY(-50%);
  padding: 0 20px;
}

.overlay h1 {
  font-size: 5rem;
  text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.9);
  margin-bottom: 0.5em;
}

.overlay p {
  font-size: 2.5rem;
  text-shadow: 1px 1px 8px rgba(0, 0, 0, 0.7);
}
</style>
