<template>
  <section v-if="hayBanners" class="banner-promocional" :style="{ aspectRatio: proporcionActiva }">
    <q-carousel
      v-if="hayBanners && usarCarrusel"
      v-model="bannerActivo"
      animated
      infinite
      autoplay
      arrows
      navigation
      height="100%"
      class="banner-promocional__carrusel"
    >
      <q-carousel-slide
        v-for="banner in bannersVisibles"
        :key="banner.id"
        :name="banner.id"
        class="banner-promocional__slide"
      >
        <picture class="banner-promocional__picture">
          <source v-if="banner.imagen_movil_url" media="(max-width: 767px)" :srcset="banner.imagen_movil_url" />
          <img :src="banner.imagen_url" :alt="banner.titulo" class="banner-promocional__imagen" @load="registrarProporcion(banner.id, $event)" />
        </picture>
      </q-carousel-slide>
    </q-carousel>

    <template v-else-if="hayBanners && bannerPrincipal">
      <picture class="banner-promocional__picture">
        <source v-if="bannerPrincipal.imagen_movil_url" media="(max-width: 767px)" :srcset="bannerPrincipal.imagen_movil_url" />
        <img :src="bannerPrincipal.imagen_url" :alt="bannerPrincipal.titulo || 'Banner principal'" class="banner-promocional__imagen" @load="registrarProporcion(bannerPrincipal.id, $event)" />
      </picture>
    </template>

  </section>
</template>

<script setup>
import { computed, ref, watch } from 'vue'
import 'src/css/components/banner-promocional.css'
import 'src/css/comercial.css'

const props = defineProps({
  banners: { type: Array, default: () => [] },
})

const hayBanners = computed(() => props.banners.length > 0)
const bannersVisibles = computed(() => props.banners)
const bannerPrincipal = computed(() => bannersVisibles.value[0])
const usarCarrusel = computed(() => bannersVisibles.value.length > 1)
const bannerActivo = ref(bannerPrincipal.value?.id)
const proporciones = ref({})
const proporcionActiva = computed(() => proporciones.value[bannerActivo.value] || '16 / 5')

function registrarProporcion(id, evento) {
  const imagen = evento.target
  if (imagen?.naturalWidth && imagen?.naturalHeight) proporciones.value = { ...proporciones.value, [id]: `${imagen.naturalWidth} / ${imagen.naturalHeight}` }
}

watch(
  bannersVisibles,
  (bannersActuales) => {
    if (!bannersActuales.some((banner) => banner.id === bannerActivo.value)) {
      bannerActivo.value = bannersActuales[0]?.id
    }
  },
  { immediate: true },
)
</script>
