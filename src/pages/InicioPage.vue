<template>
  <q-page class="pagina-inicio pagina-inicio--punto">
    <q-inner-loading :showing="catalogoStore.cargando" color="primary" />

    <BannerPromocional :banners="bannersPrincipales" />
    <SeccionCombos id="combos" :combos="combos" />

    <SeccionProductosPopulares
      etiqueta="Los mas vendidos"
      titulo="Productos favoritos de la tienda"
      :productos="productosMasVendidos"
    />

    <SeccionCategorias
      etiqueta="Explora por categoría"
      titulo="Encuentra lo que estás buscando"
      :categorias="categoriasInicio"
    />

    <section v-if="productosRestantes.length" class="seccion-contenido productos-catalogo-home">
      <header class="seccion-contenido__encabezado">
        <div><p>Catálogo</p><h2>Más productos disponibles</h2></div>
        <q-btn flat no-caps icon-right="arrow_forward" label="Ver catálogo completo" to="/catalogo" />
      </header>
      <q-infinite-scroll :offset="320" @load="cargarMasProductos">
        <div class="grilla-productos">
          <TarjetaProducto v-for="producto in productosVisibles" :key="producto.id" :producto="producto" />
        </div>
        <template #loading><div class="productos-catalogo-home__carga"><q-spinner color="primary" size="34px"/><span>Cargando más productos…</span></div></template>
      </q-infinite-scroll>
    </section>

    <DirectorioSucursales :sucursales="sucursalesContacto" compacto />
  </q-page>
</template>

<script setup>
import { useMeta } from 'quasar'
import { computed, onMounted, ref } from 'vue'
import BannerPromocional from 'components/inicio/BannerPromocional.vue'
import SeccionProductosPopulares from 'components/inicio/SeccionProductosPopulares.vue'
import SeccionCategorias from 'components/inicio/SeccionCategorias.vue'
import DirectorioSucursales from 'components/contacto/DirectorioSucursales.vue'
import SeccionCombos from 'components/catalogo/SeccionCombos.vue'
import TarjetaProducto from 'components/catalogo/TarjetaProducto.vue'
import { obtenerCombosPublicos } from 'src/services/api/combosServicio'
import { useCatalogoStore } from 'src/stores/catalogoStore'
import { sucursalesContacto } from 'src/data/sucursalesContacto'
import 'src/css/pages/inicio.css'
import 'src/css/comercial.css'
import 'src/css/pages/inicio-punto.css'

useMeta({
  title: 'Punto Tecnologico | Catalogo tecnologico',
  meta: {
    description: {
      name: 'description',
      content: 'Catalogo de productos tecnologicos con cotizacion por WhatsApp.',
    },
  },
})

const catalogoStore = useCatalogoStore()

const combos = ref([])
const cantidadProductosVisibles = ref(12)

function bannersPorUbicacion(ubicacion) {
  return catalogoStore.banners
    .filter(
      (banner) => banner.ubicacion === ubicacion || (!banner.ubicacion && ubicacion === 'principal'),
    )
    .sort((a, b) => Number(a.orden || 0) - Number(b.orden || 0))
}

const bannersPrincipales = computed(() => bannersPorUbicacion('principal'))
const productosDisponibles = computed(() =>
  catalogoStore.productos.filter((producto) => producto.stock_publico?.disponible),
)
const productosMasVendidos = computed(() => {
  const destacados = catalogoStore.productosPopulares.slice(0, 8)

  if (destacados.length) return destacados

  return productosDisponibles.value.slice(3, 11)
})
const categoriasInicio = computed(() => {
  const destacadas = catalogoStore.categoriasDestacadas
  return (destacadas.length ? destacadas : catalogoStore.categorias).slice(0, 8)
})
const productosRestantes = computed(() => {
  const destacados = new Set(productosMasVendidos.value.map((producto) => Number(producto.id)))
  return productosDisponibles.value.filter((producto) => !destacados.has(Number(producto.id)))
})
const productosVisibles = computed(() => productosRestantes.value.slice(0, cantidadProductosVisibles.value))

function cargarMasProductos(_indice, finalizar) {
  if (cantidadProductosVisibles.value >= productosRestantes.value.length) {
    finalizar(true)
    return
  }
  cantidadProductosVisibles.value = Math.min(cantidadProductosVisibles.value + 12, productosRestantes.value.length)
  finalizar(cantidadProductosVisibles.value >= productosRestantes.value.length)
}

onMounted(async () => {
  try { combos.value = await obtenerCombosPublicos() } catch { combos.value = [] }
})
</script>
