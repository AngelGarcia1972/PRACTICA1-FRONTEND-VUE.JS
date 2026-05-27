<template>
  <div>
    <h2>Lista de Productos</h2>
    <table>
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Descripcion</th>
          <th>Precio</th>
          <th>Stock</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="producto in productos" :key="producto.id">
          <td>{{ producto.nombre }}</td>
          <td>{{ producto.descripcion }}</td>
          <td>{{ producto.precio }}</td>
          <td>{{ producto.stock }}</td>
          <td>
            <button @click="$emit('editar', producto)">Editar</button>
            <button @click="eliminar(producto.id)">Eliminar</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { getProductos, deleteProducto } from "../services/productoService";

const productos = ref([]);

onMounted(async () => {
	const response = await getProductos();
	productos.value = response.data;
});

const eliminar = async (id) => {
	if (confirm("Seguro que quieres eliminar este producto?")) {
		await deleteProducto(id);
		productos.value = productos.value.filter((p) => p.id !== id);
	}
};

const cargarProductos = async () => {
	const response = await getProductos();
	productos.value = response.data;
};

defineExpose({ cargarProductos });
</script>