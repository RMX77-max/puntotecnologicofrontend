<template>
  <q-layout view="lHh Lpr lFf">
    <EncabezadoPrincipal
      :categorias="catalogoStore.categorias"
      :configuracion="configuracionStore.configuracion"
      @abrir-menu="toggleLeftDrawer"
    />

    <q-drawer v-model="leftDrawerOpen" side="left" bordered class="drawer-catalogo">
      <q-list>
        <q-item-label header> Menu</q-item-label>
        <q-item clickable v-ripple to="/" exact :active="route.path==='/' && !route.hash" active-class="drawer-catalogo__item--activo" @click="leftDrawerOpen = false">
          <q-item-section avatar><q-icon name="home" /></q-item-section>
          <q-item-section>Inicio</q-item-section>
        </q-item>
        <q-expansion-item icon="storefront" label="Catálogo">
          <q-item v-for="categoria in catalogoStore.categorias" :key="categoria.id" clickable v-ripple :to="`/categoria/${categoria.slug}`" @click="leftDrawerOpen=false"><q-item-section>{{ categoria.nombre }}</q-item-section></q-item>
        </q-expansion-item>
        <q-item clickable v-ripple to="/#combos" :active="route.path==='/' && route.hash==='#combos'" active-class="drawer-catalogo__item--activo" @click="leftDrawerOpen=false"><q-item-section avatar><q-icon name="redeem"/></q-item-section><q-item-section>Combos</q-item-section></q-item>
        <q-item clickable v-ripple to="/carrito" @click="leftDrawerOpen = false">
          <q-item-section avatar><q-icon name="shopping_cart" /></q-item-section>
          <q-item-section>Mi cotización</q-item-section>
        </q-item>
        <q-item clickable v-ripple to="/contacto" @click="leftDrawerOpen=false"><q-item-section avatar><q-icon name="support_agent"/></q-item-section><q-item-section>Contacto</q-item-section></q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>

    <PiePagina
      :categorias="catalogoStore.categorias"
      :configuracion="configuracionStore.configuracion"
    />
  </q-layout>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import EncabezadoPrincipal from 'components/layout/EncabezadoPrincipal.vue'
import PiePagina from 'components/layout/PiePagina.vue'
import { useCatalogoStore } from 'src/stores/catalogoStore'
import { useConfiguracionStore } from 'src/stores/configuracionStore'
import { useCarritoStore } from 'src/stores/carritoStore'
import 'src/css/components/layout-punto.css'
import 'src/css/publico-punto.css'

const leftDrawerOpen = ref(false)
const catalogoStore = useCatalogoStore()
const configuracionStore = useConfiguracionStore()
const carritoStore = useCarritoStore()
const route = useRoute()

onMounted(async () => {
  carritoStore.cargarCarritoLocal()
  await Promise.all([catalogoStore.cargarCatalogo(), configuracionStore.cargarConfiguracion()])
})

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
