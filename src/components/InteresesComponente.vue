<script setup>
import { ref } from 'vue';
// He eliminado la línea: import FondoSvg from './FondoSvg.vue'; 

// --- CAMBIO: Array de intereses actualizado ---
const intereses = ref([
    'Desarrollo de Software y "Travel Tech": Pasión por la intersección entre la programación y la industria del turismo. Mi experiencia en la gestión de la sucursal de AlMundo Tunuyán me da una visión directa de los desafíos operativos y las oportunidades para optimizar procesos, gestionar reservas y mejorar la experiencia del cliente a través de la tecnología.',
    'Innovación para el Turismo Regional: Residiendo en el Valle de Uco, me motiva aplicar mis habilidades de desarrollo para potenciar el enoturismo y la hotelería local. Busco activamente crear herramientas de software que faciliten la conexión entre los proveedores de servicios turísticos de Mendoza y los viajeros.',
    'Arquitectura de Sistemas de Viajes: Curiosidad por la arquitectura de software que impulsa a las grandes OTAs (Online Travel Agencies) y GDS (Global Distribution Systems). Me interesa el desarrollo de sistemas de reservas, pasarelas de pago y plataformas de recomendación personalizadas.'
]);
</script>

<template>
    <div class="intereses-contenedor">
        
        <div class="bubbles-bg">
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
            <div class="bubble"></div>
        </div>
        
        <ul class="contenedor-lista">
            <li class="item" v-for="interes in intereses" :key="interes">
                {{ interes }}
            </li>
        </ul>
    </div>
</template>

<style scoped>
/* ======================================= */
/* === ESTILOS DEL CONTENEDOR PRINCIPAL === */
/* ======================================= */
.intereses-contenedor {
    position: relative; 
    margin: 2rem auto; 
    max-width: 85%;
    padding: 1rem;
    overflow: hidden; 
    border-radius: 10px; 
    box-shadow: 0 10px 30px rgba(0,0,0,0.5); /* Sombra un poco más oscura para contraste */
    
    /* --- CAMBIO CLAVE: Fondo Rosado Degradado --- */
    background: linear-gradient(to top right, #ffafbd, #ffc3a0); 
}

/* ======================================= */
/* === ESTILOS DE BURBUJAS ANIMADAS (FONDO) === */
/* ======================================= */

/* Contenedor de las burbujas */
.bubbles-bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0; 
    pointer-events: none; /* Asegura que no interfieran con clics */
}

/* Estilo base de cada burbuja */
.bubble {
    position: absolute;
    border-radius: 50%;
    /* Rosado muy claro, semitransparente para un efecto suave */
    background: rgba(255, 255, 255, 0.4); 
    box-shadow: 0 0 10px rgba(255, 255, 255, 0.6); /* Pequeño brillo */
    animation: bubble-float linear infinite;
    bottom: -100px; /* Inicia desde abajo, fuera de la vista */
}

/* Distribución aleatoria (tamaño, velocidad, posición) de las 10 burbujas */
.bubble:nth-child(1) { width: 60px; height: 60px; left: 10%; animation-duration: 12s; animation-delay: 0s; }
.bubble:nth-child(2) { width: 40px; height: 40px; left: 30%; animation-duration: 15s; animation-delay: 2s; }
.bubble:nth-child(3) { width: 80px; height: 80px; left: 50%; animation-duration: 10s; animation-delay: 4s; }
.bubble:nth-child(4) { width: 50px; height: 50px; left: 70%; animation-duration: 13s; animation-delay: 6s; }
.bubble:nth-child(5) { width: 70px; height: 70px; left: 90%; animation-duration: 11s; animation-delay: 8s; }
.bubble:nth-child(6) { width: 45px; height: 45px; left: 5%; animation-duration: 14s; animation-delay: 1s; }
.bubble:nth-child(7) { width: 65px; height: 65px; left: 20%; animation-duration: 9s; animation-delay: 5s; }
.bubble:nth-child(8) { width: 35px; height: 35px; left: 85%; animation-duration: 16s; animation-delay: 3s; }
.bubble:nth-child(9) { width: 55px; height: 55px; left: 40%; animation-duration: 10s; animation-delay: 7s; }
.bubble:nth-child(10) { width: 75px; height: 75px; left: 60%; animation-duration: 18s; animation-delay: 9s; }


/* Animación de las burbujas */
@keyframes bubble-float {
  0% {
    transform: translateY(0) translateX(0) scale(1);
    opacity: 0.5;
  }
  50% {
    transform: translateY(-50vh) translateX(5vw) scale(1.05); /* Movimiento y cambio de tamaño sutil */
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) translateX(-5vw) scale(1.1); /* Salen por arriba */
    opacity: 0;
  }
}

/* ======================================= */
/* === ESTILOS DEL CONTENIDO (LISTA) === */
/* ======================================= */
.contenedor-lista {
    position: relative; 
    list-style-type: none;
    padding: 1rem;
    margin-bottom: .5rem;
    color: var(--vt-c-white-soft, #f0f0f0); 
    font-size: 1.4rem; 
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8); 
    z-index: 1; /* Asegura que el texto esté delante de las burbujas */
}

.item {
    margin-bottom: 1.5rem; 
}

/* --- AJUSTES RESPONSIVOS --- */
@media (max-width: 600px) {
    .intereses-contenedor {
        max-width: 95%; 
        padding: 0.5rem;
    }

    .contenedor-lista {
        font-size: 1.1rem; 
        padding: 1rem;
    }
}
</style>