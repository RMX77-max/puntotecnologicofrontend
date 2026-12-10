<template>
  <section v-if="tieneContenido" class="seccion-ubicacion">
    <div class="seccion-ubicacion__tarjetas">
      <article v-if="ubicacion.direccion || ubicacion.ciudad" class="seccion-ubicacion__tarjeta">
        <q-icon name="location_on" />
        <div><span>Visítanos</span><h2>{{ configuracion?.nombre_tienda || ubicacion.ciudad }}</h2><p>{{ [ubicacion.direccion, ubicacion.ciudad].filter(Boolean).join(' · ') }}</p></div>
        <q-btn v-if="ubicacion.enlace_mapa" outline no-caps icon="near_me" label="Cómo llegar" :href="ubicacion.enlace_mapa" target="_blank" />
      </article>
      <article v-if="configuracion?.whatsapp_principal" class="seccion-ubicacion__tarjeta">
        <q-icon name="chat" />
        <div><span>Contacto directo</span><h2>Estamos para ayudarte</h2><p>{{ configuracion.whatsapp_principal }}</p></div>
        <q-btn unelevated no-caps icon="chat" label="Escribir por WhatsApp" :href="`https://wa.me/${configuracion.whatsapp_principal}`" target="_blank" />
      </article>
    </div>
  </section>
</template>
<script setup>
import { computed } from 'vue'
import 'src/css/components/ubicacion.css'
const props = defineProps({ configuracion: { type: Object, default: null } })
const ubicacion = computed(() => props.configuracion?.ubicacion || {})
const tieneContenido = computed(() => Boolean(props.configuracion?.whatsapp_principal || ubicacion.value.direccion || ubicacion.value.ciudad))
</script>
