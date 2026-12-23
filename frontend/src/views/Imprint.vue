
<template>
  <div class="legal-page relative flex h-screen items-center justify-center overflow-hidden px-4 pt-[84px] pb-[84px] sm:px-6">

    <!-- Background decorations -->
    <div class="pointer-events-none absolute -left-40 -top-40 h-96 w-96 rounded-full bg-amber-300/10 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 -right-40 h-96 w-96 rounded-full bg-sky-400/10 blur-3xl"></div>

    <!-- Main Card -->
    <main class="legal-card relative flex h-full w-full max-w-6xl flex-col overflow-hidden rounded-3xl border border-white/10 bg-[#fffaf0] shadow-2xl shadow-black/30">

      <!-- Top decorative line -->
      <div class="h-1.5 w-full shrink-0 bg-gradient-to-r from-amber-300 via-orange-300 to-amber-400"></div>

      <!-- Header -->
      <header class="shrink-0 border-b border-amber-100 px-6 py-5 sm:px-10">

        <div class="mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-amber-100 text-2xl text-amber-700">
          §
        </div>

        <div class="flex flex-col justify-between gap-3 sm:flex-row sm:items-end">
          <div>
            <p class="mb-2 text-xs font-semibold uppercase tracking-[0.25em] text-black">
              Informationen
            </p>

            <h1 class="text-3xl font-bold tracking-tight text-black sm:text-4xl">
              Legal Notice
            </h1>

            <p class="mt-2 text-sm text-black">
              Rechtliche Informationen und Nutzungsbedingungen.
            </p>
          </div>

          <span class="w-fit rounded-full border border-amber-200 bg-amber-50 px-4 py-2 text-xs font-semibold text-black">
            Notizblock
          </span>
        </div>

      </header>

      <!-- Scrollable Content -->
      <div class="legal-content min-h-0 flex-1 overflow-y-auto px-6 py-5 sm:px-10 sm:py-7">

        <div class="mx-auto max-w-4xl">

          <!-- Imprint -->
          <section class="legal-section mb-8">
            <div class="mb-4 flex items-center gap-3">
              <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-amber-100 text-amber-700">
                01
              </span>
              <h2 class="text-xl font-bold text-black sm:text-2xl">
                Imprint
              </h2>
            </div>

            <div class="rounded-2xl border border-amber-100 bg-white p-5 shadow-sm">
              <ul class="space-y-3 text-sm leading-6 text-black">
                <li class="flex items-center gap-3">
                  <span class="text-amber-500">●</span>
                  Andrei Butalov
                </li>
                <li class="flex items-center gap-3">
                  <span class="text-amber-500">●</span>
                  Nordstr. 44
                </li>
                <li class="flex items-center gap-3">
                  <span class="text-amber-500">●</span>
                  50170 Kerpen
                </li>
              </ul>
            </div>
          </section>

          <!-- Exploring the Board -->
          <section class="legal-section mb-8">
            <div class="mb-4 flex items-center gap-3">
              <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-amber-100 text-amber-700">
                02
              </span>
              <h2 class="text-xl font-bold text-black sm:text-2xl">
                Exploring the Board
              </h2>
            </div>

            <div class="rounded-2xl border border-amber-100 bg-white p-5 shadow-sm">
              <p class="text-sm leading-7 text-black">
                Email:
                <a
                  href="mailto:andrei.butalov@gmx.de"
                  class="font-semibold text-black transition-colors hover:text-amber-700 hover:underline"
                >
                  andrei.butalov@gmx.de
                </a>
              </p>
            </div>
          </section>

          <!-- Acceptance of terms -->
          <section class="legal-section mb-8">
            <div class="mb-4 flex items-center gap-3">
              <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-amber-100 text-amber-700">
                03
              </span>
              <h2 class="text-xl font-bold text-black sm:text-2xl">
                Acceptance of terms
              </h2>
            </div>

            <div class="rounded-2xl border border-amber-100 bg-white p-5 shadow-sm">
              <p class="text-sm leading-7 text-black">
                By accessing and using
                <mark class="bg-transparent font-semibold text-black">Notizblock</mark>
                (Product), you acknowledge and agree to the following terms and conditions, and any
                policies, guidelines, or amendments thereto that may be presented to you from time to
                time.
              </p>
            </div>
          </section>

          <!-- Use of product -->
          <section class="legal-section mb-8">
            <div class="mb-4 flex items-center gap-3">
              <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-amber-100 text-amber-700">
                04
              </span>
              <h2 class="text-xl font-bold text-black sm:text-2xl">
                Use of the product
              </h2>
            </div>

            <div class="rounded-2xl border border-amber-100 bg-white p-5 shadow-sm">
              <p class="text-sm leading-7 text-black">
                <mark class="bg-transparent font-semibold text-black">Notizblock</mark>
                is intended to be used for lawful purposes only, in accordance with all applicable
                laws and regulations.
              </p>
            </div>
          </section>

          <!-- Disclaimer -->
          <section class="legal-section mb-8">
            <div class="mb-4 flex items-center gap-3">
              <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-amber-100 text-amber-700">
                05
              </span>
              <h2 class="text-xl font-bold text-black sm:text-2xl">
                Disclaimer of warranties and limitation of liability
              </h2>
            </div>

            <div class="rounded-2xl border border-amber-100 bg-white p-5 shadow-sm">
              <p class="text-sm leading-7 text-black">
                <mark class="bg-transparent font-semibold text-black">Notizblock</mark>
                is provided "as is" without warranty of any kind.
              </p>
            </div>
          </section>

          <!-- Footer -->
          <footer class="mt-8 border-t border-amber-100 pt-5 text-center">
            <p class="text-xs text-black">
              Notizblock
              <span class="mx-1 text-amber-500">•</span>
              Legal Information
            </p>
          </footer>

        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
</script>
