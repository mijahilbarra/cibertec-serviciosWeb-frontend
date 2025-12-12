<script setup>
import { onMounted, ref } from 'vue';
import BookForm from './components/BookForm.vue';
import BookList from './components/BookList.vue';
import LoanList from './components/LoanList.vue';

const apiBase = import.meta.env.VITE_API_BASE || 'http://localhost:5038';

const books = ref([]);
const loans = ref([]);
const selectedBook = ref(null);
const formKey = ref(0);
const alert = ref('');
const info = ref('');

async function fetchJson(url, options = {}) {
  const response = await fetch(url, options);
  let data = null;
  try {
    data = await response.json();
  } catch {
    data = null;
  }

  if (!response.ok) {
    const message = data?.message || 'Ocurrió un error con la API';
    throw new Error(message);
  }

  return data;
}

async function loadBooks() {
  const data = await fetchJson(`${apiBase}/api/books`);
  books.value = data;
}

async function loadLoans() {
  const data = await fetchJson(`${apiBase}/api/loans`);
  loans.value = data;
}

function clearMessages() {
  alert.value = '';
  info.value = '';
}

async function handleSaveBook(payload) {
  clearMessages();
  const url = selectedBook.value
    ? `${apiBase}/api/books/${selectedBook.value.id}`
    : `${apiBase}/api/books`;
  const method = selectedBook.value ? 'PUT' : 'POST';

  try {
    await fetchJson(url, {
      method,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
    info.value = selectedBook.value ? 'Libro actualizado' : 'Libro creado';
    selectedBook.value = null;
    formKey.value += 1;
    await loadBooks();
  } catch (error) {
    alert.value = error.message;
  }
}

async function handleDeleteBook(book) {
  clearMessages();
  try {
    const response = await fetch(`${apiBase}/api/books/${book.id}`, { method: 'DELETE' });
    if (!response.ok) {
      throw new Error('No se pudo eliminar el libro.');
    }
    info.value = 'Libro eliminado';
    if (selectedBook.value?.id === book.id) {
      selectedBook.value = null;
    }
    formKey.value += 1;
    await loadBooks();
  } catch (error) {
    alert.value = error.message;
  }
}

async function handleWithdraw(book) {
  clearMessages();
  try {
    const result = await fetchJson(`${apiBase}/api/books/${book.id}/dar-baja`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ reason: 'Retiro por mantenimiento' })
    });
    info.value = result.message;
    selectedBook.value = null;
    formKey.value += 1;
    await loadBooks();
  } catch (error) {
    alert.value = error.message;
  }
}

async function handleCreateLoan(payload) {
  clearMessages();
  try {
    await fetchJson(`${apiBase}/api/loans`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
    info.value = 'Préstamo registrado';
    await loadBooks();
    await loadLoans();
  } catch (error) {
    alert.value = error.message;
  }
}

async function handleReturnLoan(loan) {
  clearMessages();
  try {
    await fetchJson(`${apiBase}/api/loans/${loan.id}/devolver`, { method: 'POST' });
    info.value = 'Préstamo devuelto';
    await loadBooks();
    await loadLoans();
  } catch (error) {
    alert.value = error.message;
  }
}

function cancelEdit() {
  selectedBook.value = null;
  formKey.value += 1;
}

onMounted(async () => {
  try {
    await Promise.all([loadBooks(), loadLoans()]);
  } catch (error) {
    alert.value = error.message;
  }
});
</script>

<template>
  <header>
    <h1>Biblioteca universitaria</h1>
    <p class="subtitle">Gestiona libros y préstamos con stock controlado.</p>
  </header>

  <div v-if="alert" class="alert" style="margin-bottom: 12px">
    {{ alert }}
  </div>
  <div v-if="info" class="badge green" style="margin-bottom: 12px">
    {{ info }}
  </div>

  <div class="grid" style="grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); align-items: start">
    <BookForm
      :key="formKey"
      :selectedBook="selectedBook"
      @save="handleSaveBook"
      @cancel="cancelEdit"
    />

    <BookList
      :books="books"
      @edit="(book) => (selectedBook = book)"
      @delete="handleDeleteBook"
      @withdraw="handleWithdraw"
    />
  </div>

  <div class="grid" style="margin-top: 18px">
    <LoanList
      :books="books"
      :loans="loans"
      @create="handleCreateLoan"
      @return="handleReturnLoan"
    />
  </div>
</template>
