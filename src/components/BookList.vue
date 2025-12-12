<script setup>
const props = defineProps({
  books: {
    type: Array,
    default: () => []
  }
});

const emit = defineEmits(['edit', 'delete', 'withdraw']);
</script>

<template>
  <div class="panel">
    <div style="display: flex; justify-content: space-between; align-items: center">
      <div>
        <p class="pill">Inventario</p>
        <h2>Libros disponibles</h2>
      </div>
      <span class="badge gray">Total: {{ books.length }}</span>
    </div>

    <table class="table" v-if="books.length">
      <thead>
        <tr>
          <th>Título</th>
          <th>Autor</th>
          <th>ISBN</th>
          <th>Stock</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="book in books" :key="book.id">
          <td>{{ book.title }}</td>
          <td>{{ book.author }}</td>
          <td>{{ book.isbn }}</td>
          <td>
            <span class="badge" :class="book.stock > 0 ? 'green' : 'gray'">
              {{ book.stock }} en stock
            </span>
          </td>
          <td>
            <div class="actions">
              <button class="btn-secondary" @click="emit('edit', book)">Editar</button>
              <button class="btn-danger" @click="emit('withdraw', book)">Dar baja</button>
              <button class="btn-secondary" @click="emit('delete', book)">Eliminar</button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>

    <p v-else class="muted">No hay libros registrados.</p>
  </div>
</template>
