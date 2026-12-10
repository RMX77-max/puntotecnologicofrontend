<template>
  <section v-if="combos.length" id="combos" class="combos-publicos">
    <header class="combos-publicos__encabezado"><div><span>Promociones vigentes</span><h2>Combos disponibles</h2></div><div v-if="puedeDesplazar" class="combos-publicos__controles"><q-btn flat round icon="arrow_back" aria-label="Ver combos anteriores" @click="desplazar(-1)"/><q-btn flat round icon="arrow_forward" aria-label="Ver más combos" @click="desplazar(1)"/></div></header>
    <div ref="carrusel" class="combos-publicos__carrusel">
      <article v-for="combo in combos" :key="combo.id" class="combo-publico" role="button" tabindex="0" :aria-label="`Ver combo ${combo.nombre}`" @click="abrirCombo(combo)" @keydown.enter="abrirCombo(combo)" @keydown.space.prevent="abrirCombo(combo)">
        <div class="combo-publico__imagen"><q-img v-if="combo.imagen_url" :src="combo.imagen_url" :alt="combo.nombre" fit="contain"/><q-icon v-else name="redeem" size="54px"/></div>
        <div class="combo-publico__franja"><div><h3>{{ combo.nombre }}</h3><strong>Bs {{ formatearNumero(combo.precio_bs) }}</strong></div><span>Ver combo <q-icon name="arrow_forward"/></span></div>
      </article>
    </div>

    <q-dialog :model-value="Boolean(comboActivo)" :position="$q.screen.lt.md ? 'bottom' : 'standard'" @hide="cerrarCombo">
      <q-card v-if="comboActivo" class="combo-dialogo" :class="{ 'combo-dialogo--movil': $q.screen.lt.md }">
        <q-card-section class="combo-dialogo__encabezado"><div><span>Promoción</span><h2>{{ comboActivo.nombre }}</h2></div><q-btn flat round icon="close" v-close-popup aria-label="Cerrar"/></q-card-section>
        <q-separator/>
        <div class="combo-dialogo__desplazable">
          <div class="combo-dialogo__cuerpo">
            <div class="combo-dialogo__visual"><div class="combo-dialogo__imagen"><q-img v-if="comboActivo.imagen_url" :src="comboActivo.imagen_url" :alt="comboActivo.nombre" fit="contain"/><q-icon v-else name="redeem" size="78px"/></div><p v-if="comboActivo.descripcion">{{ comboActivo.descripcion }}</p></div>
            <div class="combo-dialogo__informacion">
              <div class="combo-dialogo__resumen"><div><span>Disponibilidad</span><strong>{{ maximoCombo }} combo(s)</strong></div><div><span>Precio unitario</span><strong>Bs {{ formatearNumero(comboActivo.precio_bs) }}</strong></div></div>
              <section><h3>Productos incluidos</h3><ul><li v-for="item in comboActivo.componentes" :key="item.producto_id"><div class="combo-dialogo__miniatura"><q-img v-if="item.imagen_url" :src="item.imagen_url" :alt="item.producto" fit="contain"/><q-icon v-else name="inventory_2"/></div><div><strong>{{ item.producto }}</strong><small>{{ item.marca || item.categoria }}</small></div><b>× {{ item.cantidad }}</b></li></ul></section>
            </div>
          </div>
        </div>
        <q-separator/>
        <q-card-actions class="combo-dialogo__pie">
          <div class="combo-dialogo__selector"><span>Cantidad</span><div><q-btn flat round icon="remove" :disable="cantidad <= 1" @click="cantidad--"/><q-input v-model.number="cantidad" dense outlined type="number" min="1" :max="maximoAdicional" input-class="text-center" @update:model-value="validarCantidad"/><q-btn flat round icon="add" :disable="cantidad >= maximoAdicional" @click="cantidad++"/></div><small v-if="maximoAdicional > 0">Máximo permitido: {{ maximoCombo }} combos</small><small v-else>Ya alcanzaste el límite de esta promoción.</small></div>
          <div class="combo-dialogo__total"><span>Total aproximado</span><strong>Bs {{ formatearNumero(comboActivo.precio_bs * cantidad) }}</strong></div>
          <q-btn unelevated icon="add_shopping_cart" label="Agregar al carrito" :disable="maximoAdicional < 1" @click="agregarCombo"/>
        </q-card-actions>
      </q-card>
    </q-dialog>
  </section>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useQuasar } from 'quasar'
import { useCarritoStore } from 'src/stores/carritoStore'
const props = defineProps({ combos: { type: Array, default: () => [] } })
const $q = useQuasar(); const carritoStore = useCarritoStore(); const carrusel = ref(null); const comboActivo = ref(null); const cantidad = ref(1); const puedeDesplazar = ref(false)
let observador
const cantidadEnCarrito = computed(() => carritoStore.productosCotizacion.find((item) => item.tipo === 'combo' && Number(item.id) === Number(comboActivo.value?.id))?.cantidad || 0)
const maximoCombo = computed(() => Math.max(0, Math.trunc(Number(comboActivo.value?.stock_disponible || 0))))
const maximoAdicional = computed(() => Math.max(0, maximoCombo.value - cantidadEnCarrito.value))
watch(() => props.combos.length, () => nextTick(actualizarDesplazamiento))
onMounted(() => { observador = new ResizeObserver(actualizarDesplazamiento); if (carrusel.value) observador.observe(carrusel.value); nextTick(actualizarDesplazamiento) })
onBeforeUnmount(() => observador?.disconnect())
function abrirCombo(combo) { comboActivo.value = combo; cantidad.value = maximoAdicional.value > 0 ? 1 : 0 }
function cerrarCombo() { comboActivo.value = null; cantidad.value = 1 }
function validarCantidad(valor) { const numero = Math.trunc(Number(valor)); cantidad.value = maximoAdicional.value < 1 ? 0 : Math.min(maximoAdicional.value, Math.max(1, Number.isFinite(numero) ? numero : 1)) }
function actualizarDesplazamiento() { const elemento = carrusel.value; puedeDesplazar.value = Boolean(elemento && elemento.scrollWidth > elemento.clientWidth + 2) }
function formatearNumero(valor) { return new Intl.NumberFormat('es-BO', { maximumFractionDigits: 0 }).format(Math.ceil(Number(valor || 0))) }
function desplazar(direccion) { carrusel.value?.scrollBy({ left: direccion * Math.max(280, carrusel.value.clientWidth * .75), behavior: 'smooth' }) }
function agregarCombo() { validarCantidad(cantidad.value); if (cantidad.value < 1) return; const agregadas = carritoStore.agregarCombo(comboActivo.value, cantidad.value); if (!agregadas) { $q.notify({ type: 'warning', message: 'Ya alcanzaste el límite de esta promoción.' }); return } $q.notify({ type: 'positive', message: `${agregadas} combo(s) agregado(s) a la cotización` }); cerrarCombo() }
</script>

<style scoped>
.combos-publicos{width:min(1400px,calc(100% - 48px));margin:34px auto 12px}.combos-publicos__encabezado{display:flex;align-items:end;justify-content:space-between;margin-bottom:14px}.combos-publicos__encabezado span,.combo-dialogo__encabezado span{color:#ffd700;font-size:11px;font-weight:800;letter-spacing:.12em;text-transform:uppercase}.combos-publicos h2,.combo-dialogo h2{margin:3px 0 0;color:#f8fafc;font-size:clamp(24px,2.4vw,32px)}.combos-publicos__controles{display:flex;gap:4px}.combos-publicos__controles .q-btn{color:#f8fafc;border:1px solid #2d3140}.combos-publicos__carrusel{display:flex;gap:18px;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none}.combos-publicos__carrusel::-webkit-scrollbar{display:none}.combo-publico{flex:0 0 320px;overflow:hidden;cursor:pointer;scroll-snap-align:start;background:#171923;border:1px solid #2d3140;border-radius:12px}.combo-publico:focus-visible{outline:3px solid #ffd700;outline-offset:3px}.combo-publico__imagen{display:grid;aspect-ratio:1;place-items:center;color:#19d84f;background:#202330}.combo-publico__imagen .q-img{width:100%;height:100%}.combo-publico__franja{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:94px;padding:14px 16px;color:#0d0e16;background:#ffd700}.combo-publico h3{margin:0 0 5px;font-size:16px;line-height:1.2}.combo-publico strong{font-size:24px}.combo-publico__franja>span{display:flex;align-items:center;gap:5px;white-space:nowrap;font-size:12px;font-weight:900}.combo-dialogo{width:min(960px,calc(100vw - 32px));max-width:960px;max-height:90dvh;display:flex;flex-direction:column;overflow:hidden;color:#f8fafc;background:#171923;border-radius:16px}.combo-dialogo__encabezado{display:flex;flex:none;align-items:center;justify-content:space-between;padding:16px 20px;background:#202330}.combo-dialogo__encabezado h2{font-size:22px}.combo-dialogo__desplazable{min-height:0;overflow:auto}.combo-dialogo__cuerpo{display:grid;grid-template-columns:minmax(280px,380px) minmax(0,1fr);gap:24px;padding:22px}.combo-dialogo__visual{min-width:0}.combo-dialogo__visual p{margin:14px 0 0;color:#a1a8b8;line-height:1.5}.combo-dialogo__imagen{display:grid;aspect-ratio:1;place-items:center;color:#19d84f;background:#202330;border-radius:12px}.combo-dialogo__imagen .q-img{width:100%;height:100%}.combo-dialogo__informacion{display:grid;align-content:start;gap:20px;min-width:0}.combo-dialogo__resumen{display:grid;grid-template-columns:1fr 1fr;gap:10px}.combo-dialogo__resumen>div{display:grid;gap:3px;padding:12px;background:#202330;border:1px solid #2d3140;border-radius:10px}.combo-dialogo__resumen span,.combo-dialogo__total span,.combo-dialogo__selector>span{color:#a1a8b8;font-size:12px}.combo-dialogo__resumen strong{font-size:17px}.combo-dialogo h3{margin:0 0 10px;font-size:17px}.combo-dialogo ul{display:grid;gap:8px;margin:0;padding:0;list-style:none}.combo-dialogo li{display:grid;grid-template-columns:44px minmax(0,1fr) auto;gap:10px;align-items:center;padding:8px;background:#202330;border-radius:10px}.combo-dialogo__miniatura{width:44px;height:44px;display:grid;place-items:center;background:#171923;border-radius:8px}.combo-dialogo__miniatura .q-img{width:100%;height:100%}.combo-dialogo li div:nth-child(2){display:grid;min-width:0}.combo-dialogo li strong{overflow-wrap:anywhere}.combo-dialogo li small{color:#a1a8b8}.combo-dialogo__pie{display:grid;grid-template-columns:minmax(190px,1fr) auto auto;gap:18px;align-items:end;flex:none;padding:14px 20px calc(14px + env(safe-area-inset-bottom));background:#202330}.combo-dialogo__selector{display:grid;gap:5px}.combo-dialogo__selector>div{display:grid;grid-template-columns:40px 76px 40px;align-items:center}.combo-dialogo__selector .q-input{width:76px}.combo-dialogo__selector small{color:#a1a8b8}.combo-dialogo__total{display:grid;gap:2px;text-align:right}.combo-dialogo__total strong{color:#ffd700;font-size:23px}.combo-dialogo__pie>.q-btn{min-height:46px;color:#0d0e16;background:#19d84f;border-radius:10px;font-weight:900}.combo-dialogo--movil{width:100vw;max-width:100vw;max-height:92dvh;border-radius:16px 16px 0 0}.combo-dialogo--movil .combo-dialogo__cuerpo{grid-template-columns:1fr;padding:14px}.combo-dialogo--movil .combo-dialogo__imagen{max-height:220px}.combo-dialogo--movil .combo-dialogo__visual p{order:2}.combo-dialogo--movil .combo-dialogo__pie{grid-template-columns:1fr auto;gap:10px 14px}.combo-dialogo--movil .combo-dialogo__selector{grid-row:1}.combo-dialogo--movil .combo-dialogo__total{grid-row:1}.combo-dialogo--movil .combo-dialogo__pie>.q-btn{grid-column:1/-1;width:100%}@media(max-width:1024px){.combo-publico{flex-basis:280px}}@media(max-width:760px){.combos-publicos{width:calc(100% - 24px)}.combos-publicos__carrusel{gap:12px}.combo-publico{flex-basis:min(270px,calc(100vw - 36px))}.combo-publico__franja{min-height:84px;padding:12px}.combo-dialogo__resumen{grid-template-columns:1fr 1fr}}
</style>
