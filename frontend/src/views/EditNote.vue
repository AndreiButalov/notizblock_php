
<template>
  <div class="edit-page relative flex min-h-screen items-center justify-center overflow-hidden px-4 py-10">

    <!-- Background decorations -->
    <div class="pointer-events-none absolute -left-40 -top-40 h-96 w-96 rounded-full bg-amber-300/10 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 -right-40 h-96 w-96 rounded-full bg-sky-400/10 blur-3xl"></div>

    <!-- Main Card -->
    <div class="edit-card relative w-full max-w-xl overflow-hidden rounded-3xl border border-white/10 bg-[#fffaf0] p-6 shadow-2xl shadow-black/30 sm:p-9">

      <!-- Top decorative line -->
      <div class="absolute left-0 top-0 h-1.5 w-full bg-gradient-to-r from-amber-300 via-orange-300 to-amber-400"></div>

      <!-- Header -->
      <div class="mb-8">

        <router-link
          to="/notizen"
          class="mb-7 inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-amber-700"
        >
          <span class="transition-transform duration-300 hover:-translate-x-1">←</span>
          Zurück zu meinen Notizen
        </router-link>

        <div class="mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-amber-100 text-2xl text-amber-700 shadow-sm">
          ✎
        </div>

        <h1 class="text-3xl font-bold tracking-tight text-slate-800">
          Notiz bearbeiten
        </h1>

        <p class="mt-2 text-sm leading-6 text-slate-500">
          Passe deinen Titel und den Inhalt deiner Notiz an.
        </p>

      </div>

      <!-- Loading -->
      <div
        v-if="loading"
        class="flex min-h-60 flex-col items-center justify-center"
      >
        <div class="loading-spinner mb-5"></div>
        <p class="text-sm text-slate-500">Notiz wird geladen...</p>
      </div>

      <!-- Form -->
      <form
        v-else
        class="flex flex-col gap-6"
        @submit.prevent="saveNote"
      >

        <!-- Title -->
        <div class="form-group">
          <label
            class="mb-2 block text-sm font-semibold text-slate-700"
            for="title"
          >
            Titel
          </label>

          <input
            id="title"
            v-model="title"
            class="form-input w-full rounded-xl border border-slate-200 bg-white px-4 py-3.5 text-sm text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
            type="text"
            placeholder="Titel eingeben"
          />
        </div>

        <!-- Content -->
        <div class="form-group">
          <div class="mb-2 flex items-center justify-between">
            <label
              class="block text-sm font-semibold text-slate-700"
              for="content"
            >
              Inhalt
            </label>

            <span class="text-xs text-slate-400">
              Deine Gedanken
            </span>
          </div>

          <textarea
            id="content"
            v-model="content"
            class="form-input min-h-48 w-full resize-none rounded-xl border border-slate-200 bg-white px-4 py-3.5 text-sm leading-7 text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
            placeholder="Notizinhalt eingeben..."
          ></textarea>
        </div>

        <!-- Error -->
        <Transition name="fade">
          <div
            v-if="error"
            class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm text-red-600"
          >
            <div class="flex items-center gap-2">
              <span>⚠</span>
              {{ error }}
            </div>
          </div>
        </Transition>

        <!-- Actions -->
        <div class="mt-2 flex flex-col-reverse gap-3 sm:flex-row sm:justify-between">

          <button
            type="button"
            class="cancel-button rounded-xl border border-slate-200 bg-white px-6 py-3.5 text-sm font-semibold text-slate-600 transition-all duration-300 hover:-translate-y-0.5 hover:border-slate-300 hover:bg-slate-100 active:scale-95"
            @click="cancel"
          >
            Abbrechen
          </button>

          <button
            type="submit"
            class="save-button group flex items-center justify-center gap-2 rounded-xl bg-amber-300 px-7 py-3.5 text-sm font-bold text-slate-900 shadow-lg shadow-amber-300/20 transition-all duration-300 hover:-translate-y-1 hover:bg-amber-200 hover:shadow-xl active:scale-95"
          >
            <span class="transition-transform duration-300 group-hover:rotate-12">✓</span>
            Änderungen speichern
          </button>

        </div>

      </form>

      <!-- Footer -->
      <div class="mt-9 border-t border-slate-200 pt-5 text-center text-xs text-slate-400">
        Dein persönlicher Notizblock
        <span class="mx-1 text-amber-500">•</span>
        Bearbeitungsmodus
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { fetchNote, updateNote } from '@/services/notes'

const route = useRoute()
const router = useRouter()
const noteId = route.params.id

const title = ref('')
const content = ref('')
const error = ref('')
const loading = ref(false)

const loadNote = async () => {
  if (!noteId) {
    error.value = 'Keine Notiz ausgewählt.'
    return
  }

  loading.value = true
  error.value = ''

  try {
    const data = await fetchNote(noteId)
    title.value = data.title
    content.value = data.content
  } catch (err) {
    error.value = 'Notiz konnte nicht geladen werden.'
    console.error(err)
  } finally {
    loading.value = false
  }
}

const saveNote = async () => {
  if (!title.value.trim() || !content.value.trim()) {
    error.value = 'Titel und Inhalt dürfen nicht leer sein.'
    return
  }

  try {
    await updateNote(noteId, {
      title: title.value,
      content: content.value,
    })
    router.push({ name: 'notizen' })
  } catch (err) {
    error.value = 'Beim Speichern ist ein Fehler aufgetreten.'
    console.error(err)
  }
}

const cancel = () => {
  router.push({ name: 'notizen' })
}

onMounted(loadNote)
</script>
