<template>
  <q-header class="encabezado-principal">
    <q-toolbar class="encabezado-principal__barra">
      <q-btn flat dense round icon="menu" class="lt-md" @click="$emit('abrir-menu')" />

      <router-link to="/" class="encabezado-principal__marca" :aria-label="configuracion?.nombre_tienda || 'Punto Tecnologico'">
        <img
          class="encabezado-principal__logo"
          :src="configuracion?.logo_url || logoPuntoTecnologico"
          :alt="`${configuracion?.nombre_tienda || 'Punto Tecnologico'} logo`"
        />
      </router-link>

      <nav class="encabezado-principal__nav gt-sm">
        <div
          v-for="grupoMenu in gruposMenu"
          :key="grupoMenu.nombre"
          class="mega-menu"
          :class="{ 'mega-menu--activo': grupoActivo === grupoMenu.nombre }"
          @mouseenter="grupoActivo = grupoMenu.nombre"
          @mouseleave="grupoActivo = ''"
        >
          <router-link
            class="mega-menu__disparador"
            :to="grupoMenu.enlace"
            :class="{ 'mega-menu__disparador--activo': grupoActivo === grupoMenu.nombre }"
            @click="cerrarMenu"
          >
            {{ grupoMenu.nombre }}
            <q-icon name="keyboard_arrow_down" size="20px" />
          </router-link>

          <div class="mega-menu__panel">
            <div class="mega-menu__descubre">
              <span>Descubrelo</span>
              <router-link :to="grupoMenu.enlace" @click="cerrarMenu">Todo</router-link>
              <p>{{ grupoMenu.descripcion }}</p>
            </div>

            <div class="mega-menu__lista">
              <h3>{{ grupoMenu.nombre }}</h3>
              <router-link
                v-for="opcionMenu in grupoMenu.opciones"
                :key="opcionMenu.nombre"
                :to="opcionMenu.enlace"
                @click="cerrarMenu"
              >
                {{ opcionMenu.nombre }}
              </router-link>
            </div>

            <div class="mega-menu__visuales">
              <router-link
                v-for="opcionDestacada in grupoMenu.destacadas"
                :key="opcionDestacada.nombre"
                :to="opcionDestacada.enlace"
                class="mega-menu__tarjeta"
                :class="{ 'mega-menu__tarjeta--con-imagen': Boolean(opcionDestacada.imagen) }"
                @click="cerrarMenu"
              >
                <img
                  v-if="opcionDestacada.imagen"
                  :src="opcionDestacada.imagen"
                  :alt="opcionDestacada.nombre"
                  loading="lazy"
                />
                <template v-else>
                  <q-icon :name="opcionDestacada.icono" size="34px" />
                  <span>{{ opcionDestacada.nombre }}</span>
                </template>
                <span v-if="opcionDestacada.imagen">{{ opcionDestacada.nombre }}</span>
              </router-link>
            </div>
          </div>
        </div>

        <router-link to="/catalogo">Catalogo</router-link>
        <router-link to="/contacto">Contacto</router-link>
      </nav>

      <q-space />

      <q-input
        v-model="busqueda"
        dense
        outlined
        placeholder="Buscar"
        class="encabezado-principal__buscador gt-sm"
        @keyup.enter="buscarProductos"
      >
        <template #append>
          <q-btn flat round dense icon="search" @click="buscarProductos">
            <q-tooltip>Buscar productos</q-tooltip>
          </q-btn>
        </template>
      </q-input>

      <div class="encabezado-principal__ancla-busqueda lt-md">
        <q-btn flat round icon="search" class="encabezado-principal__accion-movil encabezado-principal__buscar-movil" aria-label="Buscar productos" />
        <q-menu v-model="buscadorMovilAbierto" anchor="bottom right" self="top right" :offset="[0, 10]" class="encabezado-principal__menu-busqueda" @show="enfocarBusquedaMovil">
          <q-input ref="campoBusquedaMovil" v-model="busqueda" autofocus dense outlined placeholder="Buscar productos" @keyup.enter="buscarProductos" @keyup.esc="buscadorMovilAbierto = false"><template #append><q-btn flat round dense icon="search" aria-label="Realizar búsqueda" @click="buscarProductos" /></template></q-input>
        </q-menu>
      </div>

      <q-btn class="encabezado-principal__carrito gt-sm" flat round icon="shopping_cart" to="/carrito">
        <q-badge v-if="cantidadTotalProductos" color="primary" floating>
          {{ cantidadTotalProductos }}
        </q-badge>
        <q-tooltip>Carrito de cotizacion</q-tooltip>
      </q-btn>
      <router-link class="encabezado-principal__accion-movil encabezado-principal__carrito-movil lt-md" to="/carrito" aria-label="Mi cotización"><q-icon name="shopping_cart" /><q-badge v-if="cantidadTotalProductos" color="primary" floating>{{ cantidadTotalProductos }}</q-badge></router-link>
    </q-toolbar>
  </q-header>
</template>

<script setup>
import { computed, nextTick, ref } from 'vue'
import { useRouter } from 'vue-router'
import logoPuntoTecnologico from 'src/assets/imagenes/marca/logo-punto-tecnologico.png'
import imagenAlmacenamientos from 'assets/imagenes/productos/categoria-almacenamientos.png'
import imagenGraficas from 'assets/imagenes/productos/categoria-graficas.png'
import imagenProcesadores from 'assets/imagenes/productos/categoria-procesadores.png'
import imagenRam from 'assets/imagenes/productos/categoria-ram.png'
import imagenLaptopEstudio from 'assets/imagenes/categorias/laptop estudio.jpg'
import imagenLaptopGaming from 'assets/imagenes/categorias/laptop gaming.jpg'
import imagenMonitores from 'assets/imagenes/categorias/monitores.avif'
import imagenMouse from 'assets/imagenes/categorias/mouse.avif'
import imagenStreaming from 'assets/imagenes/categorias/streaming.jpg'
import imagenTeclados from 'assets/imagenes/categorias/teclados.avif'
import { useCarritoStore } from 'src/stores/carritoStore'
import 'src/css/components/layout.css'

defineProps({
  categorias: { type: Array, default: () => [] },
  configuracion: { type: Object, default: null },
})

defineEmits(['abrir-menu'])

const router = useRouter()
const carritoStore = useCarritoStore()
const busqueda = ref('')
const grupoActivo = ref('')
const buscadorMovilAbierto = ref(false)
const campoBusquedaMovil = ref(null)
const cantidadTotalProductos = computed(() => carritoStore.cantidadTotalProductos)

const gruposMenu = [
  {
    nombre: 'Componentes',
    enlace: '/catalogo',
    descripcion: 'Piezas para armar, mejorar o renovar tu PC.',
    opciones: [
      { nombre: 'Gabinetes', enlace: '/buscar?q=gabinete' },
      { nombre: 'Procesadores AMD', enlace: '/categoria/procesadores' },
      { nombre: 'Procesadores Intel', enlace: '/categoria/procesadores' },
      { nombre: 'Placas Madre AMD', enlace: '/buscar?q=placa%20madre%20amd' },
      { nombre: 'Placas Madre Intel', enlace: '/buscar?q=placa%20madre%20intel' },
      { nombre: 'Memorias RAM', enlace: '/categoria/memorias-ram' },
      { nombre: 'Almacenamientos', enlace: '/categoria/almacenamientos' },
      { nombre: 'Graficas', enlace: '/categoria/tarjetas-graficas' },
      { nombre: 'Fuentes', enlace: '/buscar?q=fuente' },
      { nombre: 'Enfriamientos', enlace: '/buscar?q=enfriamiento' },
    ],
    destacadas: [
      { nombre: 'Procesadores', enlace: '/categoria/procesadores', icono: 'memory', imagen: imagenProcesadores },
      { nombre: 'RAM', enlace: '/categoria/memorias-ram', icono: 'developer_board', imagen: imagenRam },
      { nombre: 'Graficas', enlace: '/categoria/tarjetas-graficas', icono: 'view_in_ar', imagen: imagenGraficas },
      { nombre: 'SSD / NVMe', enlace: '/categoria/almacenamientos', icono: 'storage', imagen: imagenAlmacenamientos },
    ],
  },
  {
    nombre: 'Perifericos',
    enlace: '/buscar?q=perifericos',
    descripcion: 'Accesorios para setup gamer, oficina y streaming.',
    opciones: [
      { nombre: 'Monitores', enlace: '/buscar?q=monitor' },
      { nombre: 'Teclados', enlace: '/buscar?q=teclado' },
      { nombre: 'Mouses', enlace: '/buscar?q=mouse' },
      { nombre: 'Microfonos', enlace: '/buscar?q=microfono' },
      { nombre: 'Auriculares', enlace: '/buscar?q=auriculares' },
      { nombre: 'Padmouses', enlace: '/buscar?q=padmouse' },
      { nombre: 'Sillas y Mesas', enlace: '/buscar?q=silla' },
      { nombre: 'Streaming', enlace: '/buscar?q=streaming' },
      { nombre: 'Mandos', enlace: '/buscar?q=mando' },
    ],
    destacadas: [
      { nombre: 'Monitores', enlace: '/buscar?q=monitor', icono: 'desktop_windows', imagen: imagenMonitores },
      { nombre: 'Teclados', enlace: '/buscar?q=teclado', icono: 'keyboard', imagen: imagenTeclados },
      { nombre: 'Mouses', enlace: '/buscar?q=mouse', icono: 'mouse', imagen: imagenMouse },
      { nombre: 'Streaming', enlace: '/buscar?q=streaming', icono: 'videocam', imagen: imagenStreaming },
    ],
  },
  {
    nombre: 'Laptops',
    enlace: '/categoria/laptops',
    descripcion: 'Equipos listos para estudiar, trabajar, jugar y crear.',
    opciones: [
      { nombre: 'Laptops gamer', enlace: '/categoria/laptops' },
      { nombre: 'Laptops oficina', enlace: '/categoria/laptops' },
      { nombre: 'Workstations', enlace: '/categoria/laptops' },
      { nombre: 'Accesorios laptop', enlace: '/buscar?q=accesorio%20laptop' },
      { nombre: 'Memorias laptop', enlace: '/buscar?q=ram%20laptop' },
      { nombre: 'Almacenamiento laptop', enlace: '/buscar?q=ssd%20laptop' },
    ],
    destacadas: [
      { nombre: 'Gaming', enlace: '/categoria/laptops', icono: 'sports_esports', imagen: imagenLaptopGaming },
      { nombre: 'Trabajo', enlace: '/categoria/laptops', icono: 'business_center', imagen: imagenLaptopEstudio },
      { nombre: 'Estudio', enlace: '/categoria/laptops', icono: 'school', imagen: imagenLaptopEstudio },
      { nombre: 'Upgrade', enlace: '/buscar?q=upgrade%20laptop', icono: 'upgrade', imagen: imagenRam },
    ],
  },
]

function buscarProductos() {
  const consulta = busqueda.value.trim()

  if (!consulta) return
  buscadorMovilAbierto.value = false
  router.push({ path: '/buscar', query: { q: consulta } })
}

function enfocarBusquedaMovil() {
  nextTick(() => campoBusquedaMovil.value?.focus())
}

function cerrarMenu() {
  grupoActivo.value = ''
}
</script>


