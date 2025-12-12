<script setup>
import { computed, reactive, watch } from 'vue';

const emit = defineEmits(['save', 'cancel']);
const props = defineProps({
  selectedBook: {
    type: Object,
    default: null
  }
});

const form = reactive({
  title: '',
  author: '',
  isbn: '',
  stock: 0
});

watch(
  () => props.selectedBook,
  (book) => {
    if (book) {
      form.title = book.title;
      form.author = book.author;
      form.isbn = book.isbn;
      form.stock = book.stock;
    } else {
      reset();
    }
  },
  { immediate: true }
);

const modeLabel = computed(() => (props.selectedBook ? 'Editar libro' : 'Registrar libro'));

function reset() {
  form.title = '';
  form.author = '';
  form.isbn = '';
  form.stock = 0;
}

function submit() {
  emit('save', { ...form });
}
</script>

<template>
  <div class="panel">
    <div style="display: flex; justify-content: space-between; align-items: center; gap: 10px">
      <div>
        <p class="pill">Libros</p>
        <h2>{{ modeLabel }}</h2>
      </div>
      <button v-if="selectedBook" class="btn-secondary" type="button" @click="() => emit('cancel')">
        Cancelar edición
      </button>
    </div>
    <form @submit.prevent="submit">
      <div>
        <label for="title">Título</label>
        <input id="title" v-model="form.title" placeholder="Título del libro" required />
      </div>
      <div>
        <label for="author">Autor</label>
        <input id="author" v-model="form.author" placeholder="Autor" required />
      </div>
      <div>
        <label for="isbn">ISBN</label>
        <input id="isbn" v-model="form.isbn" placeholder="Código ISBN" required />
      </div>
      <div>
        <label for="stock">Stock</label>
        <input id="stock" v-model.number="form.stock" type="number" min="0" />
      </div>
      <div style="display: flex; gap: 10px; justify-content: flex-end">
        <button class="btn-primary" type="submit">{{ selectedBook ? 'Actualizar' : 'Guardar' }}</button>
      </div>
    </form>
  </div>
</template>
