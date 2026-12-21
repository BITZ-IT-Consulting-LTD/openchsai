<template>
  <!-- D-SAFE offers routed by OpenCARE, read through the D-SAFE mediator's offers desk (VITE_DSAFE_OFFERS_URL). -->
  <div class="space-y-6">
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-xl font-semibold" :class="isDarkMode ? 'text-gray-100' : 'text-gray-900'">
          Offers from OpenCARE
        </h1>
        <p class="text-sm" :class="isDarkMode ? 'text-gray-400' : 'text-gray-600'">
          Matters routed to D-SAFE that OpenSafe can take. Only a short summary is shown; the
          first partner to take a matter receives it, and its case is created here.
        </p>
      </div>
      <button class="px-4 py-2 rounded-lg text-sm border"
        :class="isDarkMode ? 'border-gray-700 text-gray-200' : 'border-gray-300 text-gray-700'"
        @click="load">Refresh</button>
    </div>

    <div v-if="!BASE" class="rounded-lg p-4 text-sm bg-amber-50 text-amber-800" data-offers-off>
      Offers from D-SAFE are not set up for this helpline.
    </div>

    <div v-if="error" class="rounded-lg p-4 text-sm bg-red-50 text-red-800" data-offers-error>
      {{ error }}
    </div>

    <div v-if="taken" class="rounded-lg p-4 text-sm bg-green-50 text-green-800" data-offers-taken>
      You took {{ taken.reference || 'the matter' }}. Case {{ taken.vertical_ref }} was created.
      <RouterLink to="/cases" class="underline font-medium ml-1">Open Cases</RouterLink>
    </div>

    <div v-if="BASE && !loading && offers.length === 0 && !error"
      class="rounded-lg p-8 text-center text-sm shadow"
      :class="isDarkMode ? 'bg-black text-gray-400' : 'bg-white text-gray-600'">
      No offers waiting.
    </div>

    <div v-for="o in offers" :key="o.referral_id" data-offer
      class="rounded-xl p-5 shadow flex items-center justify-between gap-6"
      :class="isDarkMode ? 'bg-black text-gray-200' : 'bg-white text-gray-800'">
      <dl class="grid grid-cols-4 gap-6 flex-1 text-sm">
        <div><dt class="text-xs uppercase opacity-60">Need</dt><dd class="font-medium">{{ needName(o.need_category) }}</dd></div>
        <div><dt class="text-xs uppercase opacity-60">Area</dt><dd class="font-medium">{{ o.routed_area || 'Anywhere' }}</dd></div>
        <div><dt class="text-xs uppercase opacity-60">Priority</dt>
          <dd class="font-medium" :class="o.priority === 'critical' || o.priority === 'high' ? 'text-red-600' : ''">{{ word(o.priority) }}</dd></div>
        <div><dt class="text-xs uppercase opacity-60">Time left to take it</dt><dd class="font-medium">{{ timeLeft(o.routing_deadline) }}</dd></div>
      </dl>
      <button class="px-5 py-2 rounded-lg text-sm font-medium text-white bg-amber-700 hover:bg-amber-800 disabled:opacity-50"
        :disabled="busy === o.referral_id" @click="take(o)">
        {{ busy === o.referral_id ? 'Taking…' : 'Take this matter' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, inject, onMounted, onUnmounted } from 'vue'

const isDarkMode = inject('isDarkMode')
import { DSAFE_OFFERS_URL as BASE } from '@/utils/dsafeOffers'

const offers = ref([])
const loading = ref(true)
const error = ref('')
const busy = ref('')
const taken = ref(null)
const now = ref(Date.now())

async function load() {
  try {
    const r = await fetch(`${BASE}/offers`)
    if (!r.ok) throw new Error(String(r.status))
    offers.value = (await r.json()).data || []
    error.value = ''
  } catch {
    error.value = 'The offers could not be read from D-SAFE. Try again shortly.'
  } finally {
    loading.value = false
  }
}

async function take(o) {
  busy.value = o.referral_id
  taken.value = null
  try {
    const r = await fetch(`${BASE}/offers/${encodeURIComponent(o.referral_id)}/take`, { method: 'POST' })
    const body = await r.json()
    if (r.status === 200) taken.value = body
    else if (r.status === 409) error.value = 'Another partner took this matter first.'
    else error.value = 'The matter could not be taken. Try again.'
  } catch {
    error.value = 'The matter could not be taken. Try again.'
  } finally {
    busy.value = ''
    await load()
  }
}

function word(v) {
  if (!v) return '—'
  return v.charAt(0).toUpperCase() + v.slice(1).replace(/[_-]/g, ' ')
}

function needName(code) {
  if (!code) return 'Not given'
  return word(String(code).split('--').pop())
}

function timeLeft(deadline) {
  if (!deadline) return '—'
  const ms = new Date(deadline).getTime() - now.value
  if (ms <= 0) return 'Time is up'
  const h = Math.floor(ms / 3600000)
  const m = Math.floor((ms % 3600000) / 60000)
  return h ? `${h}h ${m}m` : `${m}m`
}

let timer
onMounted(() => {
  if (!BASE) { loading.value = false; return }
  load()
  timer = setInterval(() => { now.value = Date.now(); load() }, 10000)
})
onUnmounted(() => clearInterval(timer))
</script>
