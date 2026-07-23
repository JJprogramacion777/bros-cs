<script setup lang="ts">
import { ref } from 'vue'

// Puedes definir variables reactivas aquí
const title = ref('Bienvenido a mi aplicación')
const description = ref('Esta es la página principal construida con Vue 3 + TypeScript.')
</script>

<template>
  <main class="home-container">
    <!-- Hero Section -->
    <section class="hero">
      <div class="badge">PROYECTO VUE 3</div>
      <h1>{{ title }}</h1>
      <p class="subtitle">{{ description }}</p>
      
      <div class="actions">
        <button class="btn btn-primary">Comenzar</button>
        <button class="btn btn-secondary">Saber más</button>
      </div>
    </section>

    <!-- Tarjetas de características -->
    <section class="features">
      <div class="card">
        <div class="icon">🚀</div>
        <h3>Rápido y Moderno</h3>
        <p>Aprovecha el poder de Vite y la reactividad de Vue 3.</p>
      </div>

      <div class="card">
        <div class="icon">🛠️</div>
        <h3>Fácil de personalizar</h3>
        <p>Estructura modular lista para escalar tus proyectos.</p>
      </div>

      <div class="card">
        <div class="icon">⚡</div>
        <h3>Componentes Reutilizables</h3>
        <p>Diseña tu interfaz combinando pequeñas piezas de código.</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.home-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #f3f4f6;
}

/* Estilos de Hero */
.hero {
  text-align: center;
  margin-bottom: 4rem;
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background-color: rgba(66, 184, 131, 0.15);
  color: #42b883;
  border-radius: 9999px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

h1 {
  font-size: 2.75rem;
  font-weight: 800;
  color: #ffffff;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.subtitle {
  font-size: 1.2rem;
  color: #9ca3af;
  max-width: 600px;
  margin: 0 auto 2rem auto;
}

/* Botones */
.actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.btn {
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s ease;
  border: none;
}

.btn-primary {
  background-color: #42b883;
  color: #1a1a1a;
}

.btn-primary:hover {
  background-color: #33a06f;
}

.btn-secondary {
  background-color: #2b2b2b;
  color: #ffffff;
  border: 1px solid #3f3f46;
}

.btn-secondary:hover {
  background-color: #3f3f46;
}

/* Seccion de Cards */
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.card {
  background-color: #1a1a1e;
  border: 1px solid #2e2e32;
  border-radius: 12px;
  padding: 1.75rem;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  border-color: #42b883;
}

.icon {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.card h3 {
  font-size: 1.25rem;
  color: #ffffff;
  margin-bottom: 0.5rem;
}

.card p {
  color: #9ca3af;
  font-size: 0.95rem;
  line-height: 1.5;
}
</style>