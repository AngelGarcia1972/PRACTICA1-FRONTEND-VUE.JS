<template>
  <div>
    <h2>{{ modoEdicion ? 'Editar Producto' : 'Nuevo Producto' }}</h2>

    <div v-if="mensaje" style="color: green">{{ mensaje }}</div>
    <div v-if="error" style="color: red">{{ error }}</div>

    <div>
      <label>Nombre</label>
      <input v-model="form.nombre" type="text" placeholder="Nombre del producto" />
    </div>
    <div>
      <label>Descripción</label>
      <input v-model="form.descripcion" type="text" placeholder="Descripción" />
    </div>
    <div>
      <label>Precio</label>
      <input v-model="form.precio" type="number" placeholder="0.00" />
    </div>
    <div>
      <label>Stock</label>
      <input v-model="form.stock" type="number" placeholder="0" />
    </div>

    <button @click="guardar">{{ modoEdicion ? 'Actualizar' : 'Crear' }}</button>
    <button v-if="modoEdicion" @click="cancelar">Cancelar</button>
  </div>
</template>

<script setup>
import { ref, watch } from "vue";
import { createProducto, updateProducto } from "../services/productoService";

const props = defineProps({
	productoEditar: Object,
});

const emit = defineEmits(["guardado", "cancelar"]);

const form = ref({ nombre: "", descripcion: "", precio: "", stock: "" });
const modoEdicion = ref(false);
const mensaje = ref("");
const error = ref("");

watch(
	() => props.productoEditar,
	(producto) => {
		if (producto) {
			form.value = { ...producto };
			modoEdicion.value = true;
		}
	},
);

const guardar = async () => {
	try {
		if (modoEdicion.value) {
			await updateProducto(form.value.id, form.value);
			mensaje.value = "Producto actualizado correctamente";
		} else {
			await createProducto(form.value);
			mensaje.value = "Producto creado correctamente";
		}
		form.value = { nombre: "", descripcion: "", precio: "", stock: "" };
		modoEdicion.value = false;
		error.value = "";
		emit("guardado");
		setTimeout(() => (mensaje.value = ""), 3000);
	} catch (e) {
		error.value = "Error al guardar el producto";
	}
};

const cancelar = () => {
	form.value = { nombre: "", descripcion: "", precio: "", stock: "" };
	modoEdicion.value = false;
	emit("cancelar");
};
</script>