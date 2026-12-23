
<template>
  <div class="add-page relative flex h-screen items-center justify-center overflow-hidden px-4 pt-[84px] pb-[84px] sm:px-6">
    <div class="pointer-events-none absolute -left-40 -top-40 h-80 w-80 rounded-full bg-amber-300/10 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 -right-40 h-80 w-80 rounded-full bg-sky-400/10 blur-3xl"></div>
    <main class="add-card relative w-full max-w-lg max-h-full overflow-y-auto rounded-2xl border border-white/10 bg-[#fffaf0] p-4 shadow-2xl shadow-black/30 sm:p-5">
      <div class="absolute left-0 top-0 h-1 w-full bg-gradient-to-r from-amber-300 via-orange-300 to-amber-400"></div>
      <header class="mb-4">
        <div class="mb-3 flex items-center justify-between gap-2">
          <router-link
            to="/"
            class="inline-flex items-center gap-2 text-xs font-medium text-slate-500 transition-colors hover:text-amber-700"
          >
            <span class="transition-transform duration-300 hover:-translate-x-1">←</span>
            Zurück zu meinen Notizen
          </router-link>
          <span class="rounded-full border border-amber-200 bg-amber-50 px-3 py-1 text-[10px] font-semibold text-amber-700">Neue Notiz</span>
        </div>
        <div class="mb-2 flex h-10 w-10 items-center justify-center rounded-xl bg-amber-100 text-xl text-amber-700 shadow-sm">+</div>
        <h1 class="text-2xl font-bold tracking-tight text-slate-800 sm:text-3xl">Notizen hinzufügen</h1>
        <p class="mt-1 text-xs leading-5 text-slate-500">Halte deine Ideen, Gedanken und Erinnerungen fest.</p>
      </header>
      <form
        class="flex flex-col gap-3"
        @submit.prevent="submitNote"
      >
        <div class="add-form-group">
          <label for="title" class="mb-1.5 block text-xs font-semibold text-slate-700">Titel</label>
          <input
            id="title"
            v-model="form.title"
            type="text"
            placeholder="Gib deiner Notiz einen Titel..."
            class="add-input w-full rounded-lg border border-slate-200 bg-white px-3 py-2.5 text-sm text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
          />
        </div>
        <div class="add-form-group">
          <div class="mb-1.5 flex items-center justify-between">
            <label for="content" class="block text-xs font-semibold text-slate-700">Inhalt</label>
            <span class="text-[10px] text-slate-400">Deine Gedanken</span>
          </div>
          <textarea
            id="content"
            v-model="form.content"
            placeholder="Was möchtest du festhalten?"
            class="add-input h-32 w-full resize-none rounded-lg border border-slate-200 bg-white px-3 py-2.5 text-sm leading-6 text-slate-800 outline-none transition-all duration-300 placeholder:text-slate-400 focus:border-amber-400 focus:ring-4 focus:ring-amber-100"
          ></textarea>
        </div>
        <Transition name="message">
          <div
            v-if="message"
            class="rounded-lg border px-3 py-2 text-xs"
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
        <div class="mt-1 flex flex-col-reverse gap-2 sm:flex-row sm:justify-between">
          <button
            type="button"
            class="add-cancel-button rounded-lg border border-slate-200 bg-white px-5 py-2.5 text-xs font-semibold text-slate-600 transition-all duration-300 hover:-translate-y-0.5 hover:border-slate-300 hover:bg-slate-100 active:scale-95"
            @click="router.push('/')"
          >
            Abbrechen
          </button>
          <button
            type="submit"
            :disabled="isSubmitting"
            class="add-save-button group flex items-center justify-center gap-2 rounded-lg bg-amber-300 px-5 py-2.5 text-xs font-bold text-slate-900 shadow-lg shadow-amber-300/20 transition-all duration-300 hover:-translate-y-1 hover:bg-amber-200 hover:shadow-xl active:scale-95 disabled:cursor-not-allowed disabled:opacity-60 disabled:hover:translate-y-0"
          >
            <span v-if="isSubmitting" class="button-spinner"></span>
            <span v-else class="transition-transform duration-300 group-hover:rotate-90">+</span>
            {{ isSubmitting ? 'Wird gespeichert...' : 'Notiz speichern' }}
          </button>
        </div>
      </form>
      <footer class="mt-4 border-t border-slate-200 pt-3 text-center text-[10px] text-slate-400">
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
