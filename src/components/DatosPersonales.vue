<script setup>
import { ref } from 'vue';

// --- NUEVO: Importa los iconos localmente ---
// (Asegúrate que estas rutas sean correctas en tu proyecto)
import linkedinIcon from '/src/assets/linkedin_icon.svg';
import instagramIcon from '/src/assets/instagram_icon.svg';
import githubIcon from '/src/assets/github_icon.svg';

const nombre = 'Agustina Victoria Zuniga';
const titulo = 'Estudiante en Técnicatura Universitaria en Programación - UTN';
const presentacion = '¡Hola! Soy Agustina Zúñiga, estudiante de 29 años de la Tecnicatura Universitaria en Programación en la UTN. Mi viaje en el mundo de la programación es impulsado por una profunda curiosidad y un deseo constante de aprender y crear. Cada línea de código es un nuevo desafío que me apasiona resolver, y estoy comprometida con el desarrollo de soluciones eficientes y creativas. Estoy emocionada por aplicar mis conocimientos y seguir creciendo en un entorno profesional que me permita transformar ideas en realidad.';
const telefono = 'Mi Teléfono personal: +54 9 261-2525743';
const ubicacion = 'Tunuyán, Mendoza, Argentina';

// --- CAMBIO: URL de tu foto de perfil ---
const fotoPerfilUrl = '/agusperfil.jpeg';// **REEMPLAZA ESTO CON LA URL DE TU FOTO**

// URLs de los iconos de redes sociales
const linkedinUrl = 'https://www.linkedin.com/in/AgustinaZuniga/'; // Reemplaza con tu URL de LinkedIn
const instagramUrl = 'https://www.instagram.com/agustinaa.zuniga/#'; // Reemplaza con tu URL de Instagram
const githubUrl = 'https://github.com/AgustinaZu'; // Reemplaza con tu URL de GitHub
</script>

<template>
    <div class="presentacion-card">
        <img :src="fotoPerfilUrl" alt="Agustina Victoria Zuniga" class="profile-pic">

        <h1 class="nombre">{{ nombre }}</h1>
        <h2 class="titulo-profesional">{{ titulo }}</h2>
        <p class="presentacion-texto">{{ presentacion }}</p>

        <div class="redes-sociales">
            <a :href="linkedinUrl" target="_blank" rel="noopener noreferrer">
                <img :src="linkedinIcon" alt="LinkedIn">
            </a>
            <a :href="instagramUrl" target="_blank" rel="noopener noreferrer">
                <img :src="instagramIcon" alt="Instagram">
            </a>
            <a :href="githubUrl" target="_blank" rel="noopener noreferrer">
                <img :src="githubIcon" alt="GitHub">
            </a>
        </div>

        <p class="contacto">{{ telefono }}</p>
        <p class="contacto">{{ ubicacion }}</p>
    </div>
</template>

<style scoped>
/* Variables CSS (sin cambios) */
:root {
    --color-primary: white; 
    --color-secondary: rgba(255, 255, 255, 0.85); 
    --color-bg-dark: rgb(197, 90, 120);
    --color-text-light: #f0f0f0; 
    --font-sans: 'Roboto', sans-serif;
}

.presentacion-card {
    display: flex;
    flex-direction: column;
    align-items: center; 
    padding: 2.5rem;
    background-color: var(--color-bg-dark);
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(82, 28, 46, 0.2); 
    max-width: 800px;
    margin: 2rem auto;
    font-family: var(--font-sans);
    text-align: center; 
    position: relative; 
}

.profile-pic {
    width: 150px; 
    height: 150px;
    border-radius: 50%; 
    object-fit: cover; 
    border: 4px solid var(--color-primary); 
    margin-bottom: 1.5rem; 
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2); 
}

.nombre {
    font-size: 2.5rem;
    color: var(--color-primary);
    margin-bottom: 0.5rem;
    font-weight: 700;
}

.titulo-profesional {
    font-size: 1.4rem;
    color: var(--color-secondary);
    margin-bottom: 1.5rem;
    font-weight: 400;
}

.presentacion-texto {
    font-size: 1.1rem;
    color: var(--color-text-light);
    line-height: 1.8;
    margin-bottom: 2rem;
    max-width: 700px; 
}

.redes-sociales {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 1.5rem;
}

/* --- ESTILOS ACTUALIZADOS PARA LOS ICONOS --- */
.redes-sociales img {
    width: 35px;
    height: 35px;
    transition: transform 0.3s ease;
    
    /* Agregado para mejor visibilidad (como en tu otro componente) */
    background-color: white; /* Fondo blanco */
    border-radius: 50%;      /* Lo hace circular */
    padding: 5px;             /* Un pequeño espacio interno */
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1); /* Sombra sutil */
}

.redes-sociales img:hover {
    transform: scale(1.15); 
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2); /* Sombra más grande */
}

.contacto {
    font-size: 0.95rem;
    color: var(--color-secondary);
    margin: 0.3rem 0;
}

/* --- AJUSTES RESPONSIVOS (Sin cambios) --- */
@media (max-width: 768px) {
    .presentacion-card {
        padding: 1.5rem;
        margin: 1rem auto;
    }
    .profile-pic {
        width: 120px;
        height: 120px;
        margin-bottom: 1rem;
    }
    .nombre {
        font-size: 2rem;
    }
    .titulo-profesional {
        font-size: 1.2rem;
    }
    .presentacion-texto {
        font-size: 1rem;
        margin-bottom: 1.5rem;
    }
    /* --- CAMBIO AQUÍ --- */
    .redes-sociales img {
        width: 30px;  /* Ajustado al tamaño original */
        height: 30px;
        padding: 4px; /* Un poco menos de padding para móvil */
    }
    .contacto {
        font-size: 0.9rem;
    }
}

@media (max-width: 480px) {
    .presentacion-card {
        padding: 1rem;
        border-radius: 10px;
    }
    .profile-pic {
        width: 100px;
        height: 100px;
    }
    .nombre {
        font-size: 1.8rem;
    }
    .titulo-profesional {
        font-size: 1rem;
    }
    .presentacion-texto {
        font-size: 0.9rem;
    }
}
</style>