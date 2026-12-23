
<template>
  <div class="notes-page relative flex min-h-screen items-center justify-center px-4 pt-[84px] pb-[84px] sm:px-6">

    <!-- Background decorations -->
    <div class="pointer-events-none absolute -left-40 -top-40 h-80 w-80 rounded-full bg-amber-300/10 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 -right-40 h-80 w-80 rounded-full bg-sky-400/10 blur-3xl"></div>

    <main class="relative mx-auto flex min-h-full w-full max-w-7xl flex-col">

      <!-- Header -->
      <header class="mb-5 flex shrink-0 flex-col justify-between gap-3 sm:flex-row sm:items-center notes-header">

        <div>
          <div class="mb-1 flex items-center gap-2">
            <span class="h-1.5 w-1.5 rounded-full bg-amber-400"></span>
            <span class="text-[10px] font-semibold uppercase tracking-[0.25em] text-amber-200/80">
              Dein persönlicher Bereich
            </span>
          </div>

          <h1 class="text-2xl font-bold tracking-tight text-white sm:text-3xl">
            Meine
            <span class="text-amber-300">Notizen.</span>
          </h1>

          <p class="mt-1 text-xs text-slate-400 sm:text-sm">
            Ideen, Gedanken und Erinnerungen an einem Ort.
          </p>
        </div>

        <router-link
          to="/addNotizen"
          class="add-note-button group inline-flex items-center justify-center gap-2 rounded-lg bg-amber-300 px-4 py-2.5 text-sm font-semibold text-slate-900 shadow-lg shadow-amber-300/10 transition-all duration-300 hover:-translate-y-1 hover:bg-amber-200 hover:shadow-xl hover:shadow-amber-300/20 active:scale-95"
        >
          <span class="text-lg transition-transform duration-300 group-hover:rotate-90">+</span>
          Neue Notiz erstellen
        </router-link>

      </header>

      <!-- Stats -->
      <section class="mb-5 grid shrink-0 grid-cols-1 gap-3 sm:grid-cols-3">

        <div class="stat-card !min-h-0 !p-3">
          <div>
            <p class="text-xs text-slate-400">Gespeicherte Notizen</p>
            <p class="mt-1 text-2xl font-bold text-white">{{ notes.length }}</p>
          </div>
          <div class="stat-icon">✎</div>
        </div>

        <div class="stat-card !min-h-0 !p-3">
          <div>
            <p class="text-xs text-slate-400">Status</p>
            <p class="mt-1 text-base font-semibold text-emerald-300">Alles bereit</p>
          </div>
          <div class="stat-icon">✓</div>
        </div>

        <div class="stat-card !min-h-0 !p-3">
          <div>
            <p class="text-xs text-slate-400">Organisation</p>
            <p class="mt-1 text-base font-semibold text-amber-300">Dein Workspace</p>
          </div>
          <div class="stat-icon">▤</div>
        </div>

      </section>

      <!-- Loading -->
      <div
        v-if="loading"
        class="flex min-h-0 flex-1 flex-col items-center justify-center py-10 text-center"
      >
        <div class="loading-spinner mb-3"></div>
        <p class="text-xs text-slate-300">Deine Notizen werden geladen...</p>
      </div>

      <!-- Error -->
      <div
        v-else-if="error"
        class="shrink-0 rounded-xl border border-red-400/20 bg-red-400/10 p-4 text-center"
      >
        <p class="text-sm font-semibold text-red-300">Notizen konnten nicht geladen werden.</p>
        <p class="mt-1 text-xs text-red-200/70">{{ error }}</p>

        <button
          @click="getNotes"
          class="mt-3 rounded-lg bg-red-400/20 px-4 py-2 text-xs font-semibold text-red-200 transition hover:bg-red-400/30"
        >
          Erneut versuchen
        </button>
      </div>

      <!-- Empty State -->
      <div
        v-else-if="notes.length === 0"
        class="empty-state flex min-h-[300px] flex-col items-center justify-center rounded-2xl border border-white/10 bg-white/[0.03] px-4 py-10 text-center backdrop-blur-sm"
      >
        <div class="mb-3 flex h-14 w-14 items-center justify-center rounded-2xl bg-amber-300/10 text-3xl text-amber-300">
          ✎
        </div>

        <h2 class="text-xl font-bold text-white">
          Noch keine Notizen
        </h2>

        <p class="mt-2 max-w-sm text-xs leading-5 text-slate-400">
          Halte deine Gedanken und Ideen fest. Erstelle deine erste Notiz!
        </p>

        <router-link
          to="/addNotizen"
          class="mt-4 rounded-lg bg-amber-300 px-5 py-2.5 text-sm font-semibold text-slate-900 transition hover:-translate-y-1 hover:bg-amber-200"
        >
          Erste Notiz erstellen
        </router-link>
      </div>

      <!-- Notes Grid -->
      <section v-else class="flex flex-col">

        <div class="mb-3 flex shrink-0 items-center justify-between">
          <h2 class="text-sm font-semibold text-white">
            Alle Notizen
          </h2>

          <span class="rounded-full border border-white/10 bg-white/5 px-3 py-1 text-[10px] text-slate-400">
            {{ notes.length }} Einträge
          </span>
        </div>

        <TransitionGroup
          name="note"
          tag="div"
          class="notes-grid"
        >
          <article
            v-for="(note, index) in notes"
            :key="note.id"
            class="note-card group relative flex h-[180px] min-h-[180px] flex-col overflow-hidden rounded-xl border border-white/10 bg-[#fffaf0] p-3 shadow-lg shadow-black/10 transition-all duration-300 hover:-translate-y-1 hover:border-amber-300/60 hover:shadow-xl hover:shadow-black/25"
            :style="{ animationDelay: `${index * 80}ms` }"
          >

            <!-- Decorative top line -->
            <div class="absolute left-0 top-0 h-1 w-full bg-gradient-to-r from-amber-300 via-orange-300 to-amber-400"></div>

            <!-- Card Header -->
            <div class="mb-2 flex shrink-0 items-start justify-between gap-2">
              <h3 class="min-w-0 flex-1 truncate text-base font-bold text-slate-800 transition-colors group-hover:text-amber-700">
                {{ note.title || 'Ohne Titel' }}
              </h3>

              <span class="shrink-0 rounded-md bg-amber-100 px-2 py-1 text-[10px] font-medium text-amber-700">
                #{{ note.id }}
              </span>
            </div>

            <!-- Content -->
            <div class="mb-2 min-h-0 flex-1 overflow-hidden whitespace-pre-wrap break-words text-xs leading-5 text-slate-600">
              {{ note.content }}
            </div>

            <!-- Date -->
            <div class="mb-2 flex shrink-0 items-center gap-2 border-t border-slate-200 pt-2 text-[10px] text-slate-400">
              <span>◷</span>
              {{ formatDate(note.createdAt) }}
            </div>

            <!-- Actions -->
            <div class="flex shrink-0 gap-2">
              <router-link
                :to="`/editNotizen/${note.id}`"
                class="flex flex-1 items-center justify-center gap-2 rounded-lg bg-slate-800 px-2 py-2 text-xs font-semibold text-white transition-all duration-200 hover:bg-slate-700 active:scale-95"
              >
                <span>✎</span>
                Bearbeiten
              </router-link>

              <button
                @click="deleteNote(note.id)"
                :disabled="deletingId === note.id"
                class="rounded-lg border border-red-200 bg-red-50 px-3 py-2 text-xs font-semibold text-red-500 transition-all duration-200 hover:border-red-300 hover:bg-red-100 active:scale-95 disabled:cursor-not-allowed disabled:opacity-50"
                title="Notiz löschen"
              >
                {{ deletingId === note.id ? '...' : '✕' }}
              </button>
            </div>

          </article>
        </TransitionGroup>

      </section>

      <!-- Footer -->
      <footer class="mt-3 shrink-0 border-t border-white/10 py-2 text-center text-[10px] text-slate-500">
        Dein persönlicher Notizblock
        <span class="mx-2 text-amber-300">•</span>
        Organisiere deine Gedanken.
      </footer>

    </main>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { fetchNotes, deleteNote as deleteNoteApi } from '@/services/notes'
import { formatDate } from '@/utils/date'

const notes = ref([])
const loading = ref(true)
const error = ref('')
const deletingId = ref(null)

const getNotes = async () => {
  loading.value = true
  error.value = ''

  try {
    notes.value = await fetchNotes()
  } catch (err) {
    console.error('Fehler beim Laden der Notizen:', err)
    error.value = 'Bitte überprüfe deine Verbindung zum Backend.'
  } finally {
    loading.value = false
  }
}

const deleteNote = async (id) => {
  const confirmed = window.confirm('Möchtest du diese Notiz wirklich löschen?')

  if (!confirmed) return

  deletingId.value = id

  try {
    await deleteNoteApi(id)
    notes.value = notes.value.filter((note) => note.id !== id)
  } catch (err) {
    console.error('Fehler beim Löschen:', err)
    window.alert('Die Notiz konnte nicht gelöscht werden.')
  } finally {
    deletingId.value = null
  }
}

onMounted(() => {
  getNotes()
})
</script>

<style scoped>
.notes-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  grid-auto-rows: 180px;
  gap: 12px;
  width: 100%;
}

.note-card {
  height: 180px;
  min-height: 180px;
}

/* Tablet */
@media (max-width: 1024px) {
  .notes-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* Smartphone */
@media (max-width: 640px) {
  .notes-grid {
    grid-template-columns: 1fr;
  }
}
</style>
