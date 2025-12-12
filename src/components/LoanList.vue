<script setup>
import { computed, reactive } from 'vue';

const props = defineProps({
  books: {
    type: Array,
    default: () => []
  },
  loans: {
    type: Array,
    default: () => []
  }
});

const emit = defineEmits(['create', 'return']);

const form = reactive({
  bookId: '',
  studentName: ''
});

const availableBooks = computed(() =>
  props.books.filter((b) => b.isActive !== false && b.stock > 0)
);

const activeLoans = computed(() => props.loans.filter((l) => l.status === 'Active'));

function submit() {
  emit('create', { ...form, bookId: Number(form.bookId) });
}
</script>

<template>
  <div class="panel">
    <div style="display: flex; justify-content: space-between; align-items: center">
      <div>
        <p class="pill">Préstamos</p>
        <h2>Préstamos activos</h2>
      </div>
      <span class="badge gray">Activos: {{ activeLoans.length }}</span>
    </div>

    <table class="table" v-if="activeLoans.length">
      <thead>
        <tr>
          <th>Libro</th>
          <th>Estudiante</th>
          <th>Fecha</th>
          <th>Estado</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="loan in activeLoans" :key="loan.id">
          <td>{{ loan.bookTitle }}</td>
          <td>{{ loan.studentName }}</td>
          <td>{{ new Date(loan.loanDate).toLocaleString() }}</td>
          <td class="status">{{ loan.status }}</td>
          <td>
            <button class="btn-primary" @click="emit('return', loan)">Devolver</button>
          </td>
        </tr>
      </tbody>
    </table>
    <p v-else class="muted">No hay préstamos activos.</p>

    <div style="margin-top: 16px">
      <h3>Registrar nuevo préstamo</h3>
      <form @submit.prevent="submit">
        <div>
          <label for="book">Libro</label>
          <select id="book" v-model="form.bookId" required>
            <option value="" disabled>Seleccione un libro</option>
            <option v-for="book in availableBooks" :key="book.id" :value="book.id">
              {{ book.title }} — Stock: {{ book.stock }}
            </option>
          </select>
          <p v-if="!availableBooks.length" class="alert">No hay stock disponible en ningún libro.</p>
        </div>
        <div>
          <label for="student">Estudiante</label>
          <input id="student" v-model="form.studentName" placeholder="Nombre del estudiante" required />
        </div>
        <div style="display: flex; justify-content: flex-end">
          <button class="btn-primary" type="submit" :disabled="!form.bookId">Prestar</button>
        </div>
      </form>
    </div>
  </div>
</template>
