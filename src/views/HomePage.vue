<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>Cryptocurrency List</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Cryptocurrency</ion-title>
        </ion-toolbar>
      </ion-header>

      <div class="content-wrapper">
        <!-- Loading state -->
        <div v-if="loading" class="loading-container">
          <ion-spinner name="crescent"></ion-spinner>
          <p>Loading cryptocurrencies...</p>
        </div>

        <!-- Error state -->
        <div v-else-if="error" class="error-container">
          <ion-icon :icon="alertCircleOutline" color="danger" size="large"></ion-icon>
          <p>{{ error }}</p>
          <ion-button @click="fetchCryptos" color="primary">Retry</ion-button>
        </div>

        <!-- Crypto list -->
        <ion-list v-else>
          <ion-item v-for="crypto in cryptos" :key="crypto.id" lines="full">
            <div class="crypto-item">
              <div class="crypto-header">
                <div class="rank-badge">
                  #{{ crypto.rank }}
                </div>
                <div class="crypto-info">
                  <h2>{{ crypto.name }}</h2>
                  <p class="symbol">{{ crypto.symbol }}</p>
                </div>
              </div>
              <div class="crypto-price">
                <span class="price">${{ formatPrice(crypto.price_usd) }}</span>
              </div>
            </div>
          </ion-item>
        </ion-list>

        <!-- Refresh button -->
        <div v-if="!loading && !error" class="refresh-container">
          <ion-button @click="fetchCryptos" expand="block" fill="outline">
            <ion-icon slot="start" :icon="refreshOutline"></ion-icon>
            Refresh Data
          </ion-button>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { 
  IonContent, 
  IonHeader, 
  IonPage, 
  IonTitle, 
  IonToolbar,
  IonList,
  IonItem,
  IonSpinner,
  IonButton,
  IonIcon
} from '@ionic/vue';
import { refreshOutline, alertCircleOutline } from 'ionicons/icons';

interface Crypto {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
}

const cryptos = ref<Crypto[]>([]);
const loading = ref(true);
const error = ref('');

const fetchCryptos = async () => {
  try {
    loading.value = true;
    error.value = '';
    
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    
    if (!response.ok) {
      throw new Error('Failed to fetch cryptocurrency data');
    }
    
    const data = await response.json();
    cryptos.value = data.data || [];
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'An error occurred';
    console.error('Error fetching cryptos:', err);
  } finally {
    loading.value = false;
  }
};

const formatPrice = (price: string): string => {
  const numPrice = parseFloat(price);
  if (numPrice >= 1) {
    return numPrice.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
  }
  return numPrice.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 8 });
};

onMounted(() => {
  fetchCryptos();
});
</script>

<style scoped>
.content-wrapper {
  padding: 0;
}

.loading-container,
.error-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

.loading-container ion-spinner {
  margin-bottom: 16px;
}

.error-container ion-icon {
  margin-bottom: 16px;
}

.error-container p {
  color: #666;
  margin-bottom: 20px;
}

.crypto-item {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
}

.crypto-header {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
}

.rank-badge {
  background: var(--ion-color-primary);
  color: white;
  font-weight: bold;
  font-size: 12px;
  padding: 4px 8px;
  border-radius: 12px;
  min-width: 40px;
  text-align: center;
}

.crypto-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.crypto-info h2 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--ion-text-color);
}

.crypto-info .symbol {
  margin: 0;
  font-size: 13px;
  color: #666;
  font-weight: 500;
}

.crypto-price {
  text-align: right;
}

.crypto-price .price {
  font-size: 16px;
  font-weight: 600;
  color: var(--ion-color-success);
}

.refresh-container {
  padding: 16px;
}

ion-list {
  padding-bottom: 80px;
}
</style>
