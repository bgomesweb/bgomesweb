<script setup lang="ts">
import { computed } from 'vue'
import type { Certification, ComplementaryCertificate } from '@/types/portfolio'

const props = defineProps<{
  certifications: Certification[]
  complementaryCertificates: ComplementaryCertificate[]
}>()

const featuredCertifications = computed(() =>
  props.certifications.filter((certification) => certification.featured),
)

const otherCertifications = computed(() =>
  props.certifications.filter((certification) => !certification.featured),
)

// Nomes da Adobe seguem o padrão "<nível> - <trilha>".
function splitName(name: string): { level: string; track: string } {
  const [level, ...rest] = name.split(' - ')
  return rest.length ? { level, track: rest.join(' - ') } : { level: 'Certificação', track: name }
}

function formatDate(value: string | null): string {
  if (!value) return ''
  return new Date(value).toLocaleDateString('pt-BR', {
    month: 'long',
    year: 'numeric',
    timeZone: 'UTC',
  })
}
</script>

<template>
  <section id="certificacao" class="relative overflow-hidden py-24">
    <div
      class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_50%_0%,rgba(237,28,36,0.12),transparent_55%)]"
    ></div>

    <div class="relative mx-auto max-w-5xl px-6">
      <p class="section-eyebrow mb-3 text-center">Destaque</p>
      <h2 class="section-heading mb-12 text-center">Certificação Adobe</h2>

      <div class="grid gap-6 md:grid-cols-2">
        <article
          v-for="certification in featuredCertifications"
          :key="certification.id"
          class="rounded-3xl border border-[#ED1C24]/30 bg-gradient-to-br from-[#ED1C24]/10 via-white/5 to-transparent p-1 shadow-2xl shadow-black/40"
        >
          <div class="flex h-full flex-col rounded-[calc(1.5rem-4px)] bg-slate-950/80 p-8">
            <div
              class="flex h-16 w-16 items-center justify-center rounded-2xl bg-[#ED1C24] text-2xl font-black text-white"
            >
              Ai
            </div>
            <span
              class="mt-6 self-start rounded-full bg-[#ED1C24]/15 px-3 py-1 text-xs font-semibold uppercase tracking-wide text-[#ff6b6f]"
            >
              {{ splitName(certification.name).level }}
            </span>
            <h3 class="mt-2 text-2xl font-bold text-white">
              {{ splitName(certification.name).track }}
            </h3>
            <p class="mt-1 text-slate-400">{{ certification.issuer }}</p>

            <p v-if="certification.description" class="mt-6 text-slate-300">
              {{ certification.description }}
            </p>

            <div class="mt-auto pt-8">
              <dl class="grid grid-cols-2 gap-4 text-sm">
                <div>
                  <dt class="text-slate-500">Obtida em</dt>
                  <dd class="font-semibold text-white">{{ formatDate(certification.issuedAt) }}</dd>
                </div>
                <div v-if="certification.expiresAt">
                  <dt class="text-slate-500">Válida até</dt>
                  <dd class="font-semibold text-white">{{ formatDate(certification.expiresAt) }}</dd>
                </div>
              </dl>

              <div class="mt-8 flex flex-wrap gap-3">
                <a
                  v-if="certification.fileUrl"
                  :href="certification.fileUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-full bg-[#ED1C24] px-5 py-2.5 text-sm font-semibold text-white transition-transform hover:scale-105"
                >
                  Ver certificado (PDF)
                </a>
                <a
                  v-if="certification.credentialUrl"
                  :href="certification.credentialUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-full border border-white/20 px-5 py-2.5 text-sm font-semibold text-white transition-colors hover:bg-white/10"
                >
                  Validar credencial
                </a>
              </div>
            </div>
          </div>
        </article>
      </div>

      <div
        v-if="otherCertifications.length || complementaryCertificates.length"
        class="mx-auto mt-12 max-w-3xl"
      >
        <h3 class="mb-4 text-center text-sm font-semibold uppercase tracking-widest text-slate-500">
          Outros certificados
        </h3>
        <div class="flex flex-wrap justify-center gap-2">
          <span
            v-for="certification in otherCertifications"
            :key="certification.id"
            class="rounded-full border border-white/10 bg-white/5 px-4 py-1.5 text-xs text-slate-300"
          >
            {{ certification.name }} · {{ certification.issuer }}
          </span>
          <span
            v-for="complementary in complementaryCertificates"
            :key="complementary.id"
            class="rounded-full border border-white/10 bg-white/5 px-4 py-1.5 text-xs text-slate-300"
          >
            {{ complementary.name }} · {{ complementary.issuer }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
