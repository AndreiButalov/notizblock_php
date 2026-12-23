<template>
  <div class="add-page relative flex min-h-screen items-center justify-center overflow-hidden px-4 py-10">

    <!-- Background decorations -->
    <div class="pointer-events-none absolute -left-40 -top-40 h-96 w-96 rounded-full bg-amber-300/10 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 -right-40 h-96 w-96 rounded-full bg-sky-400/10 blur-3xl"></div>

    <!-- Main Card -->
    <main class="add-card relative w-full max-w-xl overflow-hidden rounded-3xl border border-white/10 bg-[#fffaf0] p-6 shadow-2xl shadow-black/30 sm:p-9">

      <!-- Top decorative line -->
      <div class="absolute left-0 top-0 h-1.5 w-full bg-gradient-to-r from-amber-300 via-orange-300 to-amber-400"></div>

      <!-- Header -->
      <header class="mb-8">

        <div class="mb-6 flex items-center justify-between">
          <router-link
            to="/notizen"
            class="inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-amber-700"
          >
            <span class="transition-transform duration-300 hover:-translate-x-1">←</span>
            Zurück zu meinen Notizen
          </router-link>

          <span class="rounded-full border border-amber-200 bg-amber-50 px-3 py-1.5 text-xs font-semibold text-amber-700">
            Neue Notiz
          </span>
        </div>

        <div class="mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-amber-100 text-2xl text-amber-700 shadow-sm">
          +
        </div>

        <h1 class="text-3xl font-bold tracking-tight text-slate-800 sm:text-4xl">
          Notizen hinzufügen
        </h1>

        <p class="mt-2 text-sm leading-6 text-slate-500">
          Halte deine Ideen, Gedanken und Erinnerungen fest.
        </p>

      </header>

      <!-- Form -->
      <form
        class="flex flex-col gap-6"
        @submit.prevent="submitNote"
      >

        <!-- Title -->
        <div class="add-form-group">
          <label
            for="title"
            class="mb-2 block text-sm font-semibold text-slate-700"
          >
            Titel
          </label>

          <input
            id="title"
            v-model="form.title"
            type="text"
            placeholder="Gib deiner Notiz einen Titel..."
            class="add-input w-full rounded-xl border border-slate-200 bg-white px-4 py-3.5 text-sm text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
          />
        </div>

        <!-- Content -->
        <div class="add-form-group">
          <div class="mb-2 flex items-center justify-between">
            <label
              for="content"
              class="block text-sm font-semibold text-slate-700"
            >
              Inhalt
            </label>

            <span class="text-xs text-slate-400">
              Deine Gedanken
            </span>
          </div>

          <textarea
            id="content"
            v-model="form.content"
            placeholder="Was möchtest du festhalten?"
            class="add-input min-h-56 w-full resize-none rounded-xl border border-slate-200 bg-white px-4 py-3.5 text-sm leading-7 text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
          ></textarea>
        </div>

        <!-- Message -->
        <Transition name="message">
          <div
            v-if="message"
            class="rounded-xl border px-4 py-3 text-sm"
            :class="
              messageType === 'error'
                ? 'border-red-200 bg-red-50 text-red-600'
                : 'border-emerald-200 bg-emerald-50 text-emerald-700'
            "
          >
            <div class="flex items-center gap-2">
              <span>{{ messageType === 'error' ? '⚠' : '✓' }}</span>
              {{ message }}
            </div>
          </div>
        </Transition>

        <!-- Actions -->
        <div class="mt-2 flex flex-col-reverse gap-3 sm:flex-row sm:justify-between">

          <button
            type="button"
            class="add-cancel-button rounded-xl border border-slate-200 bg-white px-6 py-3.5 text-sm font-semibold text-slate-600 transition-all duration-300 hover:-translate-y-0.5 hover:border-slate-300 hover:bg-slate-100 active:scale-95"
            @click="router.push('/notizen')"
          >
            Abbrechen
          </button>

          <button
            type="submit"
            :disabled="isSubmitting"
            class="add-save-button group flex items-center justify-center gap-2 rounded-xl bg-amber-300 px-7 py-3.5 text-sm font-bold text-slate-900 shadow-lg shadow-amber-300/20 transition-all duration-300 hover:-translate-y-1 hover:bg-amber-200 hover:shadow-xl active:scale-95 disabled:cursor-not-allowed disabled:opacity-60 disabled:hover:translate-y-0"
          >
            <span v-if="isSubmitting" class="button-spinner"></span>
            <span v-else class="transition-transform duration-300 group-hover:rotate-90">+</span>

            {{ isSubmitting ? 'Wird gespeichert...' : 'Notiz speichern' }}
          </button>

        </div>

      </form>

      <!-- Footer -->
      <footer class="mt-9 border-t border-slate-200 pt-5 text-center text-xs text-slate-400">
        Dein persönlicher Notizblock
        <span class="mx-1 text-amber-500">•</span>
        Neue Notiz erstellen
      </footer>

    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { createNote } from '@/services/notes';

const router = useRouter();
const form = ref({ title: '', content: '' });
const message = ref('');
const messageType = ref('success');
const isSubmitting = ref(false);

const submitNote = async () => {
  if (!form.value.title.trim() || !form.value.content.trim()) {
    message.value = 'Bitte Titel und Inhalt ausfüllen.';
    messageType.value = 'error';
    return;
  }

  isSubmitting.value = true;
  message.value = '';

  try {
    await createNote({
      title: form.value.title.trim(),
      content: form.value.content.trim(),
    });

    form.value.title = '';
    form.value.content = '';
    message.value = 'Notiz wurde gespeichert.';
    messageType.value = 'success';

    setTimeout(() => {
      router.push('/');
    }, 600);
  } catch (error) {
    console.error(error);
    message.value = 'Fehler beim Speichern der Notiz.';
    messageType.value = 'error';
  } finally {
    isSubmitting.value = false;
  }
};
</script>
