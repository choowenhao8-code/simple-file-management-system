
<script setup>
import { ref, computed, onMounted } from 'vue'

const API_URL = 'http://localhost:8081/api/notes'

const notes = ref([])
const loading = ref(false)
const error = ref('')
const searchQuery = ref('')
const showForm = ref(false)
const editingId = ref(null)
const saving = ref(false)

const form = ref({
  title: '',
  content: ''
})

const filteredNotes = computed(() => {
  const keyword = searchQuery.value.toLowerCase().trim()

  if (!keyword) return notes.value

  return notes.value.filter(note =>
    note.title.toLowerCase().includes(keyword) ||
    (note.content || '').toLowerCase().includes(keyword)
  )
})

async function fetchNotes() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(API_URL)

    if (!response.ok) throw new Error('Unable to load notes.')

    notes.value = await response.json()
  } catch (err) {
    error.value = 'Unable to connect to the server. Make sure Spring Boot is running on port 8081.'
  } finally {
    loading.value = false
  }
}

function openCreateForm() {
  editingId.value = null
  form.value = { title: '', content: '' }
  showForm.value = true
}

function openEditForm(note) {
  editingId.value = note.id
  form.value = {
    title: note.title,
    content: note.content || ''
  }
  showForm.value = true
}

function closeForm() {
  showForm.value = false
  editingId.value = null
  form.value = { title: '', content: '' }
}

async function saveNote() {
  if (!form.value.title.trim()) {
    alert('Please enter a note title.')
    return
  }

  saving.value = true

  try {
    const isEditing = editingId.value !== null
    const url = isEditing ? `${API_URL}/${editingId.value}` : API_URL

    const response = await fetch(url, {
      method: isEditing ? 'PUT' : 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title: form.value.title.trim(),
        content: form.value.content.trim()
      })
    })

    if (!response.ok) throw new Error('Failed to save note.')

    await fetchNotes()
    closeForm()
  } catch (err) {
    alert('Unable to save note. Please check the backend.')
  } finally {
    saving.value = false
  }
}

async function deleteNote(id) {
  if (!confirm('Are you sure you want to delete this note?')) return

  try {
    const response = await fetch(`${API_URL}/${id}`, {
      method: 'DELETE'
    })

    if (!response.ok) throw new Error('Failed to delete note.')

    await fetchNotes()
  } catch (err) {
    alert('Unable to delete note.')
  }
}

function formatDate(dateString) {
  if (!dateString) return 'Recently'

  const date = new Date(dateString)

  if (Number.isNaN(date.getTime())) return 'Recently'

  return date.toLocaleDateString('en-MY', {
    day: 'numeric',
    month: 'short',
    year: 'numeric'
  })
}

onMounted(fetchNotes)
</script>

<template>
  <div class="app-layout">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-icon">N</div>
        <span>NoteSpace</span>
      </div>

      <div class="sidebar-label">WORKSPACE</div>

      <nav class="navigation">
        <button class="nav-item active">
          <span>▤</span>
          All Notes
          <span class="nav-count">{{ notes.length }}</span>
        </button>
      </nav>

      <div class="sidebar-bottom">
        <div class="profile-avatar">U</div>
        <div class="profile-info">
          <strong>My Workspace</strong>
          <small>Personal account</small>
        </div>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb">Workspace <span>/</span> All Notes</div>
        <div class="status"><span></span> Workspace active</div>
      </header>

      <section class="content">
        <div class="page-heading">
          <div>
            <div class="eyebrow">YOUR PERSONAL WORKSPACE</div>
            <h1>All Notes</h1>
            <p>Keep your thoughts, ideas and important information in one place.</p>
          </div>

          <button class="primary-button" @click="openCreateForm">
            <span>＋</span> Create Note
          </button>
        </div>

        <div class="stats-row">
          <div class="stat-card">
            <div class="stat-icon purple">▤</div>
            <div>
              <span>Total Notes</span>
              <strong>{{ notes.length }}</strong>
            </div>
          </div>

          <div class="stat-card">
            <div class="stat-icon blue">⌕</div>
            <div>
              <span>Search Results</span>
              <strong>{{ filteredNotes.length }}</strong>
            </div>
          </div>
        </div>

        <div class="toolbar">
          <div class="search-box">
            <span>⌕</span>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Search your notes..."
            />
          </div>

          <span class="results-label">
            {{ filteredNotes.length }} notes found
          </span>
        </div>

        <div v-if="loading" class="message-state">
          Loading your notes...
        </div>

        <div v-else-if="error" class="message-state error-state">
          {{ error }}
          <button class="retry-button" @click="fetchNotes">Try again</button>
        </div>

        <div v-else-if="filteredNotes.length" class="notes-grid">
          <article
            v-for="note in filteredNotes"
            :key="note.id"
            class="note-card"
          >
            <div class="note-card-top">
              <div class="note-symbol">▤</div>
              <div class="note-actions">
                <button title="Edit note" @click="openEditForm(note)">✎</button>
                <button title="Delete note" @click="deleteNote(note.id)">×</button>
              </div>
            </div>

            <h3>{{ note.title }}</h3>
            <p class="note-content">{{ note.content || 'No additional content.' }}</p>

            <div class="note-footer">
              <span>NOTE #{{ note.id }}</span>
              <span>{{ formatDate(note.updatedAt || note.createdAt) }}</span>
            </div>
          </article>
        </div>

        <div v-else class="empty-state">
          <div class="empty-icon">▤</div>
          <h2>{{ searchQuery ? 'No matching notes' : 'No notes yet' }}</h2>
          <p>
            {{ searchQuery
              ? 'Try another keyword.'
              : 'Create your first note to get started.' }}
          </p>
          <button
            v-if="!searchQuery"
            class="primary-button"
            @click="openCreateForm"
          >
            ＋ Create your first note
          </button>
        </div>
      </section>
    </main>

    <div v-if="showForm" class="modal-overlay" @click.self="closeForm">
      <section class="modal">
        <div class="modal-heading">
          <div>
            <div class="eyebrow">{{ editingId ? 'UPDATE NOTE' : 'NEW NOTE' }}</div>
            <h2>{{ editingId ? 'Edit Note' : 'Create a Note' }}</h2>
          </div>
          <button class="close-button" @click="closeForm">×</button>
        </div>

        <form @submit.prevent="saveNote">
          <label for="note-title">Title</label>
          <input
            id="note-title"
            v-model="form.title"
            type="text"
            maxlength="150"
            placeholder="Enter your note title"
            required
          />

          <label for="note-content">Content</label>
          <textarea
            id="note-content"
            v-model="form.content"
            rows="7"
            placeholder="Write something..."
          ></textarea>

          <div class="modal-buttons">
            <button type="button" class="secondary-button" @click="closeForm">
              Cancel
            </button>
            <button type="submit" class="primary-button" :disabled="saving">
              {{ saving ? 'Saving...' : editingId ? 'Save Changes' : 'Create Note' }}
            </button>
          </div>
        </form>
      </section>
    </div>
  </div>
</template>
