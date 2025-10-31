<template>
  <div class="app">
    <div class="wrap grid">
      <div class="card">
        <div class="hero">
          <img class="hero-logo" :src="ron95Logo" alt="Logo RON95" loading="lazy" />
          <div class="hero-text">
            <h1 class="title">Kalkulator Paparan Pam BUDI95</h1>
            <p class="sub">
              Masukkan jumlah yang dibayar. Sistem kira paparan pam, liter diisi, dan jumlah subsidi. Anda boleh ubah
              harga pasaran dan harga subsidi bila perlu.
            </p>
          </div>
        </div>
        <div class="row">
          <div>
            <label class="label" for="amountPaid">Jumlah dibayar, RM</label>
            <input
              id="amountPaid"
              ref="amountPaidInput"
              v-model="amountPaid"
              class="input"
              type="number"
              inputmode="decimal"
              min="0"
              step="0.01"
              placeholder="cth: 50.00"
            />
          </div>
          <div>
            <label class="label" for="priceMarket">Harga pasaran RON95, RM/liter</label>
            <input
              id="priceMarket"
              v-model="priceMarket"
              class="input"
              type="number"
              inputmode="decimal"
              min="0"
              step="0.01"
            />
          </div>
        </div>
        <div class="row">
          <div>
            <label class="label" for="priceSubsidy">Harga subsidi BUDI95, RM/liter</label>
            <input
              id="priceSubsidy"
              v-model="priceSubsidy"
              class="input"
              type="number"
              inputmode="decimal"
              min="0"
              step="0.01"
            />
          </div>
          <div>
            <label class="label" for="subsidyPerL">Subsidi per liter, RM/liter</label>
            <input id="subsidyPerL" class="input" type="text" :value="subsidyPerLDisplay" disabled />
          </div>
        </div>
        <div class="btnbar">
          <button
            v-for="example in exampleAmounts"
            :key="example.value"
            class="btn"
            type="button"
            @click="setAmount(example.value)"
          >
            {{ example.label }}
          </button>
          <button class="btn" type="button" @click="reset">Reset</button>
        </div>
      </div>

      <div v-if="alertMessage" class="card">
        <div :class="['alert', alertClass]">{{ alertMessage }}</div>
      </div>

      <div class="card">
        <h2 class="title">Keputusan</h2>
        <p class="sub">Kiraan masa nyata berdasarkan input.</p>
        <div class="outgrid">
          <div class="stat">
            <h3>Liter diisi</h3>
            <div class="val">{{ litersDisplay }}</div>
            <div class="foot">{{ litersRawDisplay }}</div>
          </div>
          <div class="stat">
            <h3>Paparan pam, RM</h3>
            <div class="val">{{ displayDisplay }}</div>
            <div class="foot">{{ displayRawDisplay }}</div>
          </div>
          <div class="stat">
            <h3>Subsidi kerajaan, RM</h3>
            <div class="val ok">{{ subsidyDisplay }}</div>
            <div class="foot">{{ subsidyRawDisplay }}</div>
          </div>
        </div>
      </div>

      <div class="card">
        <h2 class="title">Formula</h2>
        <ul class="sub" style="line-height:1.8">
          <li>subsidi_per_liter = harga_pasar - harga_subsidi</li>
          <li>liter = jumlah_dibayar / harga_subsidi</li>
          <li>paparan_pam = liter * harga_pasar</li>
          <li>jumlah_subsidi = liter * subsidi_per_liter</li>
        </ul>
        <p class="foot">
          Pembundaran paparan: wang kepada 2 titik perpuluhan, liter kepada 2 titik untuk bacaan pantas, nilai tepat
          dipaparkan di baris kecil.
        </p>
      </div>

      <div class="card external-card">
        <h2 class="title">Portal Rasmi BUDI95</h2>
        <p class="sub">
          Perlukan maklumat lanjut atau ingin akses papan pemuka rasmi? Layari halaman BUDI95 dan log masuk melalui
          pautan di bawah.
        </p>
        <a
          class="btn primary external-link"
          href="https://www.budi95.gov.my/landing?returnUrl=dashboard"
          target="_blank"
          rel="noopener"
        >
          Buka Portal BUDI95
        </a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, nextTick, ref } from 'vue'
import ron95Logo from '../logo/ron95.png'

const amountPaid = ref('')
const priceMarket = ref('2.60')
const priceSubsidy = ref('1.99')

const amountPaidInput = ref(null)

const exampleAmounts = [
  { label: 'Isi RM1', value: '1.00' },
  { label: 'Isi RM5', value: '5.00' },
  { label: 'Isi RM10', value: '10.00' },
  { label: 'Isi RM20', value: '20.00' },
  { label: 'Isi RM30', value: '30.00' },
  { label: 'Isi RM50', value: '50.00' },
  { label: 'Isi RM100', value: '100.00' },
]

const parseNumeric = (value) => {
  const numeric = parseFloat(value)
  return Number.isFinite(numeric) ? numeric : 0
}

const paidValue = computed(() => parseNumeric(amountPaid.value))
const priceMarketValue = computed(() => parseNumeric(priceMarket.value))
const priceSubsidyValue = computed(() => parseNumeric(priceSubsidy.value))

const subsidyPerLiter = computed(() => priceMarketValue.value - priceSubsidyValue.value)
const hasInvalidSubsidy = computed(() => priceSubsidyValue.value <= 0)

const litersValue = computed(() => (hasInvalidSubsidy.value ? 0 : paidValue.value / priceSubsidyValue.value || 0))
const displayValue = computed(() => litersValue.value * priceMarketValue.value)
const subsidyValue = computed(() => litersValue.value * subsidyPerLiter.value)

const alertMessage = computed(() => {
  if (priceSubsidyValue.value <= 0) {
    return 'Harga subsidi mesti lebih besar daripada 0'
  }
  if (priceMarketValue.value < priceSubsidyValue.value) {
    return 'Harga pasaran lebih rendah daripada harga subsidi, semak nilai input'
  }
  return ''
})

const alertClass = computed(() => (priceSubsidyValue.value <= 0 ? 'err' : 'warn'))

const fmtRM = (value) => (Number.isFinite(value) ? `RM${value.toFixed(2)}` : 'RM0.00')
const fmtL = (value) => (Number.isFinite(value) ? `${value.toFixed(2)} L` : '0.00 L')
const fmtRawRM = (value) => (Number.isFinite(value) ? `RM${value.toFixed(4)} tepat` : 'RM0 tepat')
const fmtRawL = (value) => (Number.isFinite(value) ? `${value.toFixed(6)} L tepat` : '0 tepat')

const subsidyPerLDisplay = computed(() => subsidyPerLiter.value.toFixed(2))
const litersDisplay = computed(() => fmtL(litersValue.value))
const litersRawDisplay = computed(() => fmtRawL(litersValue.value))
const displayDisplay = computed(() => fmtRM(displayValue.value))
const displayRawDisplay = computed(() => fmtRawRM(displayValue.value))
const subsidyDisplay = computed(() => fmtRM(subsidyValue.value))
const subsidyRawDisplay = computed(() => fmtRawRM(subsidyValue.value))

const setAmount = (value) => {
  amountPaid.value = value
}

const reset = () => {
  amountPaid.value = ''
  priceMarket.value = '2.60'
  priceSubsidy.value = '1.99'
  nextTick(() => {
    amountPaidInput.value?.focus()
  })
}
</script>

<style>
:root {
  --bg: #0f172a;
  --card: #111827;
  --muted: #94a3b8;
  --text: #e5e7eb;
  --accent: #22c55e;
  --danger: #ef4444;
}

html,
body,
#app {
  height: 100%;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Inter, Helvetica, Arial, sans-serif;
  background: linear-gradient(180deg, #0b1220, #0f172a) fixed;
  color: var(--text);
  -webkit-font-smoothing: antialiased;
}

.app {
  min-height: 100%;
}

.wrap {
  width: min(900px, 100%);
  margin: clamp(16px, 6vw, 48px) auto;
  padding: 0 clamp(12px, 5vw, 32px) clamp(32px, 8vw, 64px);
}

.grid {
  display: grid;
  gap: clamp(16px, 4vw, 24px);
}

.card {
  background: var(--card);
  border: 1px solid #1f2937;
  border-radius: 14px;
  padding: clamp(16px, 4vw, 24px);
  box-shadow: 0 18px 40px rgba(8, 15, 30, 0.35);
}

.hero {
  display: flex;
  gap: clamp(12px, 4vw, 20px);
  align-items: center;
  margin-bottom: clamp(16px, 4vw, 24px);
  flex-wrap: wrap;
}

.hero-logo {
  width: clamp(60px, 20vw, 96px);
  max-width: 100%;
  height: auto;
  border-radius: 18px;
  box-shadow: 0 12px 22px rgba(8, 15, 30, 0.45);
  background: radial-gradient(circle at 50% 30%, rgba(255, 255, 255, 0.25), rgba(34, 197, 94, 0.05) 60%);
}

.hero-text {
  flex: 1 1 220px;
}

.hero .sub {
  margin: clamp(8px, 2.4vw, 14px) 0 0;
}

.title {
  font-weight: 700;
  font-size: clamp(20px, 4.5vw, 26px);
  margin: 0 0 clamp(6px, 2vw, 12px);
  line-height: 1.2;
}

.sub {
  color: var(--muted);
  font-size: clamp(13px, 3.6vw, 16px);
  margin: 0 0 clamp(12px, 3vw, 18px);
  line-height: 1.6;
}

.row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: clamp(12px, 3vw, 20px);
  align-items: end;
}

.row + .row {
  margin-top: clamp(12px, 3vw, 18px);
}

.label {
  font-size: clamp(12px, 3.2vw, 14px);
  color: var(--muted);
  margin-bottom: 6px;
}

.input {
  appearance: textfield;
  -moz-appearance: textfield;
  width: 100%;
  padding: clamp(12px, 3.5vw, 16px);
  border-radius: 12px;
  border: 1px solid #374151;
  background: #0b1220;
  color: var(--text);
  font-size: clamp(16px, 4.5vw, 18px);
  line-height: 1.4;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.btnbar {
  margin-top: clamp(12px, 3vw, 20px);
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 10px;
}

.btn {
  background: #1f2937;
  border: 1px solid #374151;
  color: var(--text);
  padding: clamp(10px, 3.2vw, 16px);
  border-radius: 12px;
  cursor: pointer;
  font-weight: 600;
  font-size: clamp(15px, 4vw, 16px);
  text-align: center;
  transition: transform 0.15s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.btn:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.btn:active {
  transform: scale(0.98);
}

.btn.primary {
  background: #2563eb;
  border-color: #2563eb;
}

.external-card {
  display: grid;
  gap: clamp(12px, 3.5vw, 18px);
  justify-items: center;
}

.external-card .external-link {
  width: min(280px, 100%);
  justify-content: center;
  display: inline-flex;
  align-items: center;
}

.outgrid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: clamp(12px, 4vw, 20px);
}

.stat {
  border: 1px solid #1f2937;
  background: #0b1220;
  border-radius: 12px;
  padding: clamp(16px, 4vw, 22px);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.stat h3 {
  margin: 0;
  font-size: clamp(13px, 3.2vw, 15px);
  color: var(--muted);
}

.val {
  font-size: clamp(22px, 6.5vw, 28px);
  font-weight: 700;
}

.ok {
  color: var(--accent);
}

.warn {
  color: #fde68a;
}

.err {
  color: var(--danger);
}

.foot {
  font-size: clamp(12px, 3vw, 14px);
  color: var(--muted);
}

.alert {
  font-size: clamp(13px, 3.4vw, 15px);
  font-weight: 600;
  line-height: 1.4;
}

@media (max-width: 600px) {
  body {
    background-attachment: scroll;
  }

  .wrap {
    padding-bottom: clamp(48px, 12vw, 72px);
  }

  .btn {
    font-size: clamp(15px, 4.5vw, 17px);
  }
}

@media (max-width: 820px) {
  .row {
    grid-template-columns: 1fr;
  }

  .outgrid {
    grid-template-columns: 1fr;
  }
}
</style>
