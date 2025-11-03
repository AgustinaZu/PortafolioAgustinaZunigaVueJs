<script setup>
import { ref } from 'vue';

const fechaColor = ref([]);
/* CAMBIO: Ajustado a los colores de tu tema rosado */
fechaColor.value = [
  {color: 'rgb(197, 90, 120)'}, // Rosa principal
  {color: 'rgb(82, 28, 46)'}    // Rosa oscuro/vino
];

/* Modificado con tu información de la UTN y la Universidad Maza */
const educacion = ref([
  {
    fecha: '2025', //es el año que se esta cursando.
    title: 'Tecnicatura Universitaria en Programación', 
    descripcion: 'Cursando en la Universidad Tecnológica Nacional (UTN) - Facultad Regional Mendoza. Adquiriendo habilidades en desarrollo de software, lenguajes de programación y análisis de sistemas.', 
    enlace:'https://www.frsr.utn.edu.ar/'
  },
  {
    fecha: '2022', // año en que se finalizo.
    title: 'Licenciatura en Turismo y Hoteleria', 
    // Corregí un typo: "obetino" -> "obtenido", "Encargafs" -> "Encargados"
    descripcion: 'Título obtenido en el Instituto Superior Técnico de Estudios Económicos de Cuyo. Encargados de planificar, controlar y coordinar funciones relativas a la actividad hotelera. Desarrollo de competencias para identificar, valorizar y promover atractivos con potencialidad turística, para transformarlos en recursos y organizar su explotación responsable.', 
    enlace:'https://isteec.edu.ar/'
  }
]);
</script>

<template>
    <ul>
        <li v-for="(item, index) in educacion" :key="index" :style="{ '--fecha-color': fechaColor[index].color}">
        <div class="fecha">{{ item.fecha }}</div>
        <h3 class="title">{{ item.title }}</h3>
        <div class="descripcion">{{ item.descripcion }}</div>
        <a class="enlace" :href="item.enlace" target="_blank">Saber más</a>
    </li>
    </ul>
</template>

<style scoped>
/* NOTA: Los @import de fuentes y los resets (*) deben ir 
   en tu archivo CSS global (ej. main.css), no aquí. */


/* Estilos para la lista (timeline) */
ul {
  /* CAMBIO: Se movieron las variables aquí desde el "body" */
  --color: #333; /* Texto principal oscuro */
  --cardBgColor: #ffffff; /* Fondo de las tarjetas de eventos */
  
  /* --- CAMBIOS DE COLOR AL TEMA ROSA --- */
  --lineColor: rgb(197, 90, 120); /* Color de la línea de tiempo */
  --shadowColor: rgba(197, 90, 120, 0.15); /* Sombra rosada sutil */
  --hoverShadow: rgba(197, 90, 120, 0.25); /* Sombra rosada al pasar el mouse */

  margin-top: 2rem;
  --col-gap: 3rem;
  --row-gap: 3rem;
  --line-w: 0.2rem;
  display: grid;
  grid-template-columns: var(--line-w) 1fr; /* Esta es la vista móvil (1 columna) */
  grid-auto-columns: max-content;
  column-gap: var(--col-gap);
  list-style: none;
  width: min(70rem, 95%);
  margin-inline: auto;
  position: relative;
  font-family: 'Inter', sans-serif; /* Asumiendo que 'Inter' está cargada globalmente */
}

/* Estilo para la línea vertical que conecta los elementos de la lista */
ul::before {
  content: "";
  grid-column: 1;
  grid-row: 1 / span 20;
  background: var(--lineColor); /* CAMBIO: usa la variable de color rosa */
  border-radius: calc(var(--line-w) / 2);
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: var(--line-w);
}

/* Estilo para los elementos de la lista que no son el último */
ul li:not(:last-child) {
  margin-bottom: var(--row-gap);
}

/* Estilo para cada ítem de la lista */
ul li {
  grid-column: 2;
  --inlineP: 1.5rem;
  margin-inline: var(--inlineP);
  grid-row: span 2;
  display: grid;
  grid-template-rows: min-content min-content min-content auto;
  background: var(--cardBgColor); /* Fondo blanco de la tarjeta */
  border-radius: 8px;
  box-shadow: 0 4px 12px var(--shadowColor); /* CAMBIO: usa sombra rosada */
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  padding: 1.5rem;
  position: relative;
}

/* Efecto hover en los ítems */
ul li:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 20px var(--hoverShadow); /* CAMBIO: usa sombra rosada */
}

/* Estilo para la fecha dentro de cada ítem */
ul li .fecha {
  --dateH: 2.5rem;
  height: var(--dateH);
  line-height: var(--dateH);
  text-align: center;
  background-color: var(--fecha-color); /* Se define desde el <script> */
  color: white;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 6px;
  position: absolute;
  top: 1.5rem;
  left: calc(-1 * var(--inlineP));
  padding: 0 1rem;
  min-width: 6rem;
  z-index: 1;
}

ul li .fecha::before {
    content: none;
}


/* Estilo para el círculo que conecta la fecha con la línea */
ul li .fecha::after {
  content: "";
  position: absolute;
  width: 0.8rem;
  aspect-ratio: 1;
  background: var(--cardBgColor); /* Usa el color de fondo de la tarjeta */
  border: 0.25rem solid var(--fecha-color); /* Usa el color de la fecha */
  border-radius: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  left: calc(var(--inlineP) * -1 - (var(--line-w) / 2) );
  z-index: 2;
}

/* Estilos para el título, descripción y enlace dentro de cada ítem */
ul li .title {
  padding-block-start: 0.5rem;
  padding-block-end: 0.5rem;
  font-weight: 600;
  font-size: 1.25rem;
  margin-top: 2rem;
  color: #212529;
}

ul li .descripcion {
  padding-block-end: 1rem;
  font-weight: 400;
  line-height: 1.6;
  color: #6c757d;
  flex-grow: 1;
}

/* Enlace "Saber más" */
ul li .enlace {
    display: inline-block;
    margin-top: 1rem;
    padding: 0.5rem 1rem;
    background-color: var(--fecha-color); /* Usa el color de la fecha */
    color: white;
    text-decoration: none;
    border-radius: 4px;
    font-size: 0.9rem;
    font-weight: 500;
    transition: filter 0.3s ease, transform 0.2s ease;
    align-self: start;
    justify-self: start;
}

ul li .enlace:hover {
    filter: brightness(1.15);
    transform: translateY(-2px);
}


ul li .title::before,
ul li .descripcion::before {
  content: none;
}


/* ESTA ES LA VISTA DE ESCRITORIO (2 columnas) */
@media (min-width: 40rem) {
  ul {
    grid-template-columns: 1fr var(--line-w) 1fr;
  }
  ul::before {
    grid-column: 2;
    left: 50%;
    transform: translateX(-50%);
  }
  ul li:nth-child(odd) {
    grid-column: 1;
    margin-inline-end: var(--col-gap); 
    margin-inline-start: 0;
  }
  ul li:nth-child(even) {
    grid-column: 3;
    margin-inline-start: var(--col-gap);
    margin-inline-end: 0;
  }

  ul li:nth-child(2) {
    grid-row: auto;
  }

  /* Ajustes específicos para los ítems impares (lado izquierdo) */
  ul li:nth-child(odd) .fecha {
    left: auto;
    right: calc(-1 * var(--inlineP));
    border-radius: 6px;
  }

  ul li:nth-child(odd) .fecha::after {
    transform: translate(50%, -50%);
    left: auto;
    right: calc(var(--inlineP) * -1 - (var(--line-w) / 2) );
  }

  /* Ajustes para el padding de las tarjetas en responsive */
  ul li:nth-child(odd) {
      padding-right: calc(1.5rem + var(--inlineP));
      padding-left: 1.5rem;
  }
  ul li:nth-child(even) {
      padding-left: calc(1.5rem + var(--inlineP));
      padding-right: 1.5rem;
  }
}
</style>