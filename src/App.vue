<template>
  <ion-page class="mt-gold-theme">
    <!-- MENU HAMBURGER KIRI (DRAWER) -->
    <ion-menu side="start" content-id="weather-main" class="mt-side-menu">
      <ion-header class="ion-no-border">
        <ion-toolbar class="mt-menu-header">
          <ion-title class="mt-menu-brand">WeatherJakarta</ion-title>
        </ion-toolbar>
      </ion-header>

      <ion-content class="mt-menu-content">
        <div class="menu-section-label">FILTER WAKTU PRAKIRAAN</div>

        <button
          type="button"
          class="menu-action-card"
          :class="{ active: onlyFromCurrentHour }"
          @click="selectHourFilter(true)"
        >
          <ion-icon :icon="timeOutline" class="menu-item-icon"></ion-icon>
          <div class="menu-item-text">
            <span class="menu-item-title">Mulai Jam Ini</span>
            <span class="menu-item-desc">Tampilkan dari jam sekarang</span>
          </div>
          <ion-icon
            v-if="onlyFromCurrentHour"
            :icon="checkmarkCircle"
            class="menu-check-icon"
          ></ion-icon>
        </button>

        <button
          type="button"
          class="menu-action-card"
          :class="{ active: !onlyFromCurrentHour }"
          @click="selectHourFilter(false)"
        >
          <ion-icon :icon="calendarOutline" class="menu-item-icon"></ion-icon>
          <div class="menu-item-text">
            <span class="menu-item-title">Semua Jam</span>
            <span class="menu-item-desc">Tampilkan seluruh jadwal API</span>
          </div>
          <ion-icon
            v-if="!onlyFromCurrentHour"
            :icon="checkmarkCircle"
            class="menu-check-icon"
          ></ion-icon>
        </button>

        <div class="menu-divider"></div>
        <div class="menu-section-label">NAVIGASI & AKSI</div>

        <button
          type="button"
          class="menu-action-card"
          :disabled="loading"
          @click="handleRefreshFromMenu"
        >
          <ion-icon :icon="refreshOutline" class="menu-item-icon"></ion-icon>
          <div class="menu-item-text">
            <span class="menu-item-title">Refresh Data</span>
            <span class="menu-item-desc">Perbarui suhu terbaru</span>
          </div>
        </button>

        <button
          type="button"
          class="menu-action-card"
          @click="handleBackHome"
        >
          <ion-icon :icon="homeOutline" class="menu-item-icon"></ion-icon>
          <div class="menu-item-text">
            <span class="menu-item-title">Halaman Awal</span>
            <span class="menu-item-desc">Kembali ke layar pembuka</span>
          </div>
        </button>
      </ion-content>
    </ion-menu>

    <!-- KONTEN UTAMA -->
    <div id="weather-main" class="ion-page">
      <!-- TAMPILAN 1: HALAMAN AWAL -->
      <ion-content v-if="!showWeather" class="ion-padding mt-content" :scroll-y="false">
        <div class="welcome-wrapper">
          <div class="welcome-card">
            <div class="welcome-icon-box">
              <ion-icon :icon="partlySunnyOutline" class="welcome-icon"></ion-icon>
            </div>

            <span class="mt-badge-live">BMKG • OPEN-METEO</span>
            <h1 class="welcome-title">WeatherJakarta</h1>
            <p class="welcome-subtitle">Prediksi cuaca tes jos jis jos kwwkwk</p>

            <ion-button expand="block" class="mt-cta-btn" @click="handleStartWeather">
              Cek Cuaca
            </ion-button>
          </div>
        </div>
      </ion-content>

      <!-- TAMPILAN 2: HALAMAN CUACA (FULL CARDS + HAMBURGER MENU) -->
      <template v-else>
        <ion-header class="ion-no-border">
          <ion-toolbar class="mt-toolbar">
            <ion-buttons slot="start">
              <ion-menu-button class="mt-hamburger-btn"></ion-menu-button>
            </ion-buttons>
            <ion-title class="mt-toolbar-title">WeatherJakarta</ion-title>
            <ion-buttons slot="end">
              <ion-button class="mt-refresh-btn" @click="fetchWeather" :disabled="loading">
                <ion-icon slot="icon-only" :icon="refreshOutline"></ion-icon>
              </ion-button>
            </ion-buttons>
          </ion-toolbar>
        </ion-header>

        <ion-content class="ion-padding mt-content">
          <!-- Hero Card Info Lokasi & Status Filter -->
          <ion-card class="ion-no-margin ion-margin-bottom mt-hero-card">
            <ion-card-header>
              <div class="hero-top-row">
                <span class="mt-badge-live">LIVE WEATHER</span>
                <span class="mt-filter-pill">
                  {{ onlyFromCurrentHour ? 'Filter: Mulai Jam Ini' : 'Filter: Semua Jam' }}
                </span>
              </div>
              <ion-card-title class="mt-card-title">Jakarta</ion-card-title>
              <ion-card-subtitle class="mt-card-subtitle">
                Koordinat: -6.2, 106.8 • {{ displayedWeather.length }} kartu prakiraan
              </ion-card-subtitle>
            </ion-card-header>
          </ion-card>

          <!-- State Loading -->
          <div v-if="loading" class="ion-text-center ion-padding mt-state-box">
            <ion-spinner name="crescent" class="mt-spinner"></ion-spinner>
            <p class="mt-muted-text">Memuat data cuaca Jakarta...</p>
          </div>

          <!-- State Error -->
          <ion-card v-else-if="errorMsg" class="ion-no-margin mt-error-card">
            <ion-card-content>
              <p class="mt-error-text ion-no-margin">{{ errorMsg }}</p>
            </ion-card-content>
          </ion-card>

          <!-- State Kosong -->
          <ion-card v-else-if="displayedWeather.length === 0" class="ion-no-margin mt-empty-card">
            <ion-card-content class="ion-text-center mt-muted-text">
              Tidak ada data prakiraan mulai jam saat ini.
            </ion-card-content>
          </ion-card>

          <!-- GRID KARTU CUACA PER JAM (PENGGANTI ION-LIST) -->
          <div v-else class="weather-cards-grid">
            <ion-card
              v-for="(item, index) in displayedWeather"
              :key="index"
              class="ion-no-margin weather-item-card"
              :class="getTempCardClass(item.temp)"
            >
              <ion-card-content class="weather-card-body">
                <div class="weather-card-top">
                  <span class="weather-date-text">{{ formatDateOnly(item.time) }}</span>
                  <ion-icon :icon="thermometerOutline" class="weather-card-icon"></ion-icon>
                </div>

                <div class="weather-hour-text">{{ formatHourOnly(item.time) }}</div>

                <div class="weather-card-bottom">
                  <span class="weather-temp-big">{{ item.temp }}°C</span>
                  <span class="weather-status-tag" :class="getTempBadgeClass(item.temp)">
                    {{ getTempLabel(item.temp) }}
                  </span>
                </div>
              </ion-card-content>
            </ion-card>
          </div>
        </ion-content>
      </template>
    </div>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import {
  IonPage,
  IonMenu,
  IonMenuButton,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonButtons,
  IonButton,
  IonIcon,
  IonContent,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonSpinner,
  menuController,
} from '@ionic/vue';
import {
  refreshOutline,
  partlySunnyOutline,
  timeOutline,
  calendarOutline,
  homeOutline,
  thermometerOutline,
  checkmarkCircle,
} from 'ionicons/icons';

interface HourlyItem {
  time: string;
  temp: number;
}

const API_URL =
  'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';

const showWeather = ref<boolean>(false);
const hourlyWeather = ref<HourlyItem[]>([]);
const onlyFromCurrentHour = ref<boolean>(true);
const loading = ref<boolean>(false);
const errorMsg = ref<string>('');

const handleStartWeather = () => {
  showWeather.value = true;
  if (hourlyWeather.value.length === 0) {
    fetchWeather();
  }
};

// Aksi dari Menu Hamburger Kiri
const selectHourFilter = async (fromCurrent: boolean) => {
  onlyFromCurrentHour.value = fromCurrent;
  await menuController.close();
};

const handleRefreshFromMenu = async () => {
  await menuController.close();
  fetchWeather();
};

const handleBackHome = async () => {
  await menuController.close();
  showWeather.value = false;
};

const parseApiTime = (isoString: string): number => {
  const normalized = isoString.length === 16 ? `${isoString}:00` : isoString;
  return new Date(normalized).getTime();
};

const getCurrentHourStartMs = (): number => {
  const now = new Date();
  now.setMinutes(0, 0, 0);
  return now.getTime();
};

const displayedWeather = computed<HourlyItem[]>(() => {
  if (!onlyFromCurrentHour.value) {
    return hourlyWeather.value;
  }
  const startMs = getCurrentHourStartMs();
  return hourlyWeather.value.filter((item) => {
    const itemMs = parseApiTime(item.time);
    return !Number.isNaN(itemMs) && itemMs >= startMs;
  });
});

const formatDateOnly = (isoString: string): string => {
  const date = new Date(parseApiTime(isoString));
  if (Number.isNaN(date.getTime())) return isoString;
  return date.toLocaleDateString('id-ID', {
    day: '2-digit',
    month: 'short',
    year: 'numeric',
  });
};

const formatHourOnly = (isoString: string): string => {
  const date = new Date(parseApiTime(isoString));
  if (Number.isNaN(date.getTime())) return isoString;
  return date.toLocaleTimeString('id-ID', {
    hour: '2-digit',
    minute: '2-digit',
  });
};

const getTempLabel = (temp: number): string => {
  if (temp >= 30) return 'Panas';
  if (temp >= 26) return 'Hangat';
  return 'Sejuk';
};

const getTempBadgeClass = (temp: number): string => {
  if (temp >= 30) return 'temp-hot';
  if (temp >= 26) return 'temp-warm';
  return 'temp-cool';
};

const getTempCardClass = (temp: number): string => {
  if (temp >= 30) return 'card-border-hot';
  if (temp >= 26) return 'card-border-warm';
  return 'card-border-cool';
};

const fetchWeather = async () => {
  loading.value = true;
  errorMsg.value = '';
  try {
    const response = await fetch(API_URL);
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    const data = await response.json();
    const times: string[] = data?.hourly?.time ?? [];
    const temps: number[] = data?.hourly?.temperature_2m ?? [];

    hourlyWeather.value = times.map((time, idx) => ({
      time,
      temp: temps[idx],
    }));
  } catch (err) {
    errorMsg.value = 'Gagal mengambil data cuaca. Periksa koneksi internet kamu.';
    console.error(err);
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
/* Palet Utama: Kuning Emas & Hitam Elegan */
.mt-gold-theme {
  --mt-yellow: #facc15;
  --mt-yellow-hover: #eab308;
  --mt-yellow-soft: #fef08a;
  --mt-black: #09090b;
  --mt-surface: #141417;
  --mt-surface-alt: #1c1c21;
  --mt-border: rgba(250, 204, 21, 0.24);
  --mt-text: #fafafa;
  --mt-muted: #a1a1aa;

  --ion-background-color: var(--mt-black);
  --ion-card-background: var(--mt-surface);
  --ion-text-color: var(--mt-text);
}

.mt-content {
  --background: var(--mt-black);
}

/* Styling Hamburger Menu Kiri */
.mt-side-menu {
  --width: 280px;
}

.mt-menu-header {
  --background: #0d0d10;
  --color: var(--mt-yellow);
  border-bottom: 1px solid var(--mt-border);
}

.mt-menu-brand {
  font-weight: 800;
  font-size: 1.15rem;
  letter-spacing: 0.3px;
}

.mt-menu-content {
  --background: #0c0c0f;
  --padding-start: 14px;
  --padding-end: 14px;
  --padding-top: 16px;
}

.menu-section-label {
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.8px;
  color: var(--mt-muted);
  margin: 4px 4px 10px;
}

.menu-action-card {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 12px;
  background: var(--mt-surface);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 14px;
  padding: 12px 14px;
  margin-bottom: 10px;
  text-align: left;
  color: var(--mt-text);
  transition: all 0.2s ease;
}

.menu-action-card.active {
  background: rgba(250, 204, 21, 0.14);
  border-color: var(--mt-yellow);
}

.menu-item-icon {
  font-size: 22px;
  color: var(--mt-yellow);
  flex-shrink: 0;
}

.menu-item-text {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.menu-item-title {
  font-size: 0.92rem;
  font-weight: 700;
  color: var(--mt-text);
}

.menu-item-desc {
  font-size: 0.75rem;
  color: var(--mt-muted);
  margin-top: 2px;
}

.menu-check-icon {
  font-size: 20px;
  color: var(--mt-yellow);
}

.menu-divider {
  height: 1px;
  background: var(--mt-border);
  margin: 14px 0 16px;
}

/* Styling Tampilan Awal (Welcome Screen) */
.welcome-wrapper {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
}

.welcome-card {
  width: 100%;
  max-width: 380px;
  background: linear-gradient(160deg, #18181d 0%, #101013 100%);
  border: 1px solid var(--mt-border);
  border-radius: 24px;
  padding: 36px 24px;
  text-align: center;
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.65), 0 0 24px rgba(250, 204, 21, 0.08);
}

.welcome-icon-box {
  width: 76px;
  height: 76px;
  margin: 0 auto 18px;
  border-radius: 22px;
  background: rgba(250, 204, 21, 0.14);
  border: 1px solid rgba(250, 204, 21, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
}

.welcome-icon {
  font-size: 40px;
  color: var(--mt-yellow);
}

.welcome-title {
  margin: 6px 0 8px;
  font-size: 1.85rem;
  font-weight: 800;
  color: var(--mt-text);
  letter-spacing: -0.5px;
}

.welcome-subtitle {
  margin: 0 0 28px;
  font-size: 0.98rem;
  line-height: 1.5;
  color: var(--mt-muted);
}

.mt-cta-btn {
  --background: var(--mt-yellow);
  --background-activated: var(--mt-yellow-hover);
  --color: var(--mt-black);
  --border-radius: 14px;
  --box-shadow: 0 6px 20px rgba(250, 204, 21, 0.32);
  height: 50px;
  font-size: 1rem;
  font-weight: 800;
  letter-spacing: 0.3px;
  text-transform: none;
}

/* Header Toolbar */
.mt-toolbar {
  --background: #0d0d10;
  --color: var(--mt-yellow);
  border-bottom: 1px solid var(--mt-border);
}

.mt-toolbar-title {
  font-weight: 700;
  letter-spacing: 0.3px;
}

.mt-hamburger-btn,
.mt-refresh-btn {
  --color: var(--mt-yellow);
}

/* Hero Card */
.mt-hero-card {
  background: linear-gradient(145deg, #18181d 0%, #111114 100%);
  border: 1px solid var(--mt-border);
  border-left: 4px solid var(--mt-yellow);
  border-radius: 18px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
}

.hero-top-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
}

.mt-badge-live {
  display: inline-block;
  font-size: 0.68rem;
  font-weight: 800;
  letter-spacing: 0.8px;
  color: var(--mt-black);
  background: var(--mt-yellow);
  padding: 3px 9px;
  border-radius: 6px;
}

.mt-filter-pill {
  font-size: 0.72rem;
  font-weight: 700;
  color: var(--mt-yellow);
  background: rgba(250, 204, 21, 0.12);
  border: 1px solid rgba(250, 204, 21, 0.3);
  padding: 3px 10px;
  border-radius: 999px;
}

.mt-card-title {
  color: var(--mt-text);
  font-weight: 800;
  font-size: 1.35rem;
}

.mt-card-subtitle {
  color: var(--mt-muted);
  margin-top: 2px;
}

/* GRID KARTU CUACA (2 KOLOM RESPONSIF) */
.weather-cards-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  padding-bottom: 20px;
}

.weather-item-card {
  background: linear-gradient(165deg, #17171c 0%, #111115 100%);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 18px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
}

.card-border-hot {
  border-top: 3px solid var(--mt-yellow);
}

.card-border-warm {
  border-top: 3px solid rgba(250, 204, 21, 0.55);
}

.card-border-cool {
  border-top: 3px solid rgba(254, 240, 138, 0.25);
}

.weather-card-body {
  padding: 14px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 10px;
}

.weather-card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.weather-date-text {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--mt-muted);
}

.weather-card-icon {
  font-size: 16px;
  color: var(--mt-yellow);
}

.weather-hour-text {
  font-size: 1.25rem;
  font-weight: 800;
  color: var(--mt-text);
  letter-spacing: -0.3px;
}

.weather-card-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 8px;
  border-top: 1px solid rgba(250, 204, 21, 0.12);
}

.weather-temp-big {
  font-size: 1.05rem;
  font-weight: 800;
  color: var(--mt-yellow);
}

.weather-status-tag {
  font-size: 0.68rem;
  font-weight: 800;
  padding: 3px 8px;
  border-radius: 999px;
}

.temp-hot {
  background: var(--mt-yellow);
  color: var(--mt-black);
}

.temp-warm {
  background: rgba(250, 204, 21, 0.16);
  color: var(--mt-yellow);
  border: 1px solid rgba(250, 204, 21, 0.35);
}

.temp-cool {
  background: var(--mt-surface-alt);
  color: var(--mt-yellow-soft);
  border: 1px solid rgba(254, 240, 138, 0.2);
}

.mt-spinner {
  --color: var(--mt-yellow);
}

.mt-muted-text {
  color: var(--mt-muted);
}

.mt-empty-card {
  background: var(--mt-surface);
  border: 1px solid var(--mt-border);
  border-radius: 16px;
}

.mt-error-card {
  background: rgba(239, 68, 68, 0.12);
  border: 1px solid rgba(239, 68, 68, 0.35);
  border-radius: 14px;
}

.mt-error-text {
  color: #fca5a5;
  font-weight: 500;
}
</style>