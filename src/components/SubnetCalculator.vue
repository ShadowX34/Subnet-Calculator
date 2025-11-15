
<template>
  <div class="subnet-calculator">
    <h2>Калькулятор подсетей</h2>
    <div class="input-group">
      <label for="ip-input">IP-адрес:</label>
      <input
        id="ip-input"
        v-model="ipInput"
        type="text"
        placeholder="Например, 192.168.1.150"
        @keyup.enter="calculate"
      />
      <p v-if="!isIpValid(ipInput)" class="error">Некорректный IP-адрес</p>
    </div>

    <div class="input-group">
      <label for="mask-select">Сетевая маска:</label>
      <select id="mask-select" v-model="selectedMaskOption">
        <option v-for="option in subnetOptions" :key="option.value" :value="option">
          {{ option.cidr }} / {{ option.mask }}
        </option>
      </select>
    </div>

    <button
      :disabled="!isIpValid(ipInput) || !selectedMaskOption"
      @click="calculate"
    >
      Рассчитать
    </button>

    <div v-if="result" class="results">
      <h3>Результаты:</h3>
      <p><strong>Введённый IP:</strong> {{ result.inputIp }}</p>
      <p><strong>Выбранная маска:</strong> {{ result.inputMask }}</p>
      <p><strong>Адрес сети:</strong> {{ result.networkAddress }}</p>
      <p><strong>Количество возможных адресов:</strong> {{ result.addressesCount }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { SUBNET_OPTIONS } from '../constants/subnetOptions'; // Импорт константы
import { isIpValid, getNetworkAddress, getAddressesCount } from '../utils/networkCalculations'; // Импорт функций

const ipInput = ref('');
const selectedMaskOption = ref(SUBNET_OPTIONS[24]); // По умолчанию /24
const result = ref(null);

const subnetOptions = computed(() => SUBNET_OPTIONS); // Использование computed, хотя не обязательно

const calculate = () => {
  if (isIpValid(ipInput.value) && selectedMaskOption.value) {
    const networkAddr = getNetworkAddress(ipInput.value, selectedMaskOption.value.mask);
    const addressesCount = getAddressesCount(selectedMaskOption.value.mask);

    result.value = {
      inputIp: ipInput.value,
      inputMask: selectedMaskOption.value.cidr + ' / ' + selectedMaskOption.value.mask,
      networkAddress: networkAddr,
      addressesCount: addressesCount
    };
  }
};
</script>

<style scoped>
.subnet-calculator {
  max-width: 500px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 1px solid var(--border-color, #ccc);
  border-radius: 8px;
  background-color: var(--bg-color, #f9f9f9);
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.input-group {
  margin-bottom: 1rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
}

input[type="text"], select {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid var(--border-color, #ccc);
  border-radius: 4px;
  box-sizing: border-box;
}

button {
  width: 100%;
  padding: 0.75rem;
  background-color: var(--primary-color, #007bff);
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
}

button:disabled {
  background-color: var(--disabled-color, #6c757d);
  cursor: not-allowed;
}

.error {
  color: var(--error-color, #dc3545);
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.results {
  margin-top: 1.5rem;
  padding: 1rem;
  background-color: var(--result-bg-color, #e9ecef);
  border-radius: 4px;
}

.results h3 {
  margin-top: 0;
}
</style>
