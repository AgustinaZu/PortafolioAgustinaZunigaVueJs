<script setup>
/* CAMBIO: Ya no necesitamos los 'import' de los íconos */
import { ref } from 'vue';

const titulo = 'Desarrolladora de Software';
const fecha = 'Proyectos y Habilidades Relevantes';

const experiencias = ref([
    { 
      id: 1, 
      /* Ícono de Java (blanco) */
      src: 'https://api.iconify.design/logos:java.svg', 
      parrafo: 'Diseñé y desarrollé "Agro Gestión Integral", una aplicación de escritorio full-stack en Java (NetBeans) para la gestión agrícola, implementando una base de datos relacional en MySQL.' 
    },
    { 
      id: 2, 
      /* Ícono de Linux (blanco) */
      src: 'https://api.iconify.design/logos:linux-tux.svg', 
      parrafo: 'Administración de entornos de desarrollo en Linux Mint, abarcando la instalación de software, configuración del sistema y resolución de problemas (troubleshooting) de bases de datos.' 
    },
    { 
      id: 3, 
      /* Ícono de Git (blanco) */
      src: 'https://api.iconify.design/logos:git-icon.svg', 
      parrafo: 'Gestión de control de versiones con Git, incluyendo estrategias de ramificación (branching) y flujos de colaboración en equipo (Pull Requests) vía GitHub.' 
    },
    { 
      id: 4, 
      /* NUEVO ÍTEM: Ícono de Viajes/Mundo para Amadeus */
      src: 'https://api.iconify.design/mdi:alpha-a-circle.svg?color=white', 
      parrafo: 'Experiencia con Sistemas GDS (Amadeus): Conocimiento práctico en la gestión de reservas aéreas, hoteleras y servicios turísticos a través del sistema de distribución global (GDS) Amadeus, optimizando procesos de venta y emisión.' 
    }
]);
</script>

<template>
    <div class="card">
        <h3 class="titulo">{{ titulo.toLocaleUpperCase() }}</h3>
        <p class="fecha">{{ fecha }}</p>
        <ul class="listado">
            <li class="item" v-for="experencia in experiencias" :key="experencia.id">
                <img 
                    class="imagen-svg" 
                    :src="experencia.src" 
                    :alt="experencia.parrafo"
                >
                <p v-html="experencia.parrafo"></p>
            </li>
        </ul>
    </div>
</template>

<style scoped>
/* Estilos generales para el layout y la tipografía */

.card {
    /* Variables CSS adaptadas al tema rosa */
    --color-primary: white; 
    --color-secondary: rgba(255, 255, 255, 0.85); 
    --color-bg-dark: rgb(197, 90, 120); /* Fondo rosado principal */
    --color-text-light: #f0f0f0; 
    --font-sans: 'Roboto', sans-serif;

    display: flex;
    flex-direction: column;
    padding: 2.5rem;
    background-color: var(--color-bg-dark);
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(82, 28, 46, 0.2); /* Sombra rosada oscura */
    max-width: 800px;
    margin: 2rem auto;
    font-family: var(--font-sans);
}

.titulo {
    font-size: 1.8rem;
    color: var(--color-primary);
    margin-bottom: 0.5rem;
    font-weight: 700;
    letter-spacing: 0.05em;
}

.fecha {
    font-size: 1.1rem;
    color: var(--color-secondary);
    margin-bottom: 2rem;
    font-weight: 300;
}

.listado {
    display: flex;
    flex-direction: column;
    list-style: none;
    padding: 0;
    margin: 0;
}

.item {
    display: flex;
    align-items: flex-start;
    padding: 1.2rem 0;
    gap: 1.5rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2); 
    transition: background-color 0.3s ease;
}

.item:last-child {
    border-bottom: none;
}

.item:hover {
    background-color: rgba(255, 255, 255, 0.05); 
    border-radius: 5px;
}

.imagen-svg {
    flex-shrink: 0;
    /* Controlamos el tamaño desde CSS */
    width: 45px;
    height: 45px;
    object-fit: contain; 
}

.item p {
    font-size: 1rem;
    color: var(--color-text-light);
    line-height: 1.6;
    margin: 0;
}
</style>