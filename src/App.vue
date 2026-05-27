<template>
  <div>
    <h1>Catálogo de Productos</h1>
    <ProductoForm :productoEditar="productoSeleccionado" @guardado="refrescar" @cancelar="productoSeleccionado = null" />
    <ProductosList ref="lista" @editar="productoSeleccionado = $event" />
  </div>
</template>

<script setup>
import { ref } from "vue";
import ProductoForm from "./components/ProductoForm.vue";
import ProductosList from "./components/ProductosList.vue";

const productoSeleccionado = ref(null);
const lista = ref(null);

const refrescar = () => {
	productoSeleccionado.value = null;
	lista.value?.cargarProductos();
};
</script>