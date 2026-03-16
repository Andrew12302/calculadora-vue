<script setup>
import { reactive, computed } from 'vue'

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: '+'
})

const resultado = computed(() => {
  const { numero1, numero2, operacao } = estado

  switch (operacao) {
    case '+':
      return Number(numero1) + Number(numero2)
    case '-':
      return Number(numero1) - Number(numero2)
    case '*':
      return Number(numero1) * Number(numero2)
    case '/':
      return numero2 != 0 ? Number(numero1) / Number(numero2) : 'Erro'
    default:
      return 0
  }
})
</script>

<template>
  <div class="fundo">
    <div class="calculadora">

      <h1>Calculadora</h1>

      <input type="number" v-model="estado.numero1" />

      <select v-model="estado.operacao">
        <option value="+">+</option>
        <option value="-">-</option>
        <option value="*">*</option>
        <option value="/">/</option>
      </select>

      <input type="number" v-model="estado.numero2" />

      <h2>Resultado: {{ resultado }}</h2>

    </div>
  </div>
</template>

<style scoped>
.fundo {
  background-color: #4a90e2;
  height: 100vh;

  display: flex;
  justify-content: center;
  align-items: center;
}

.calculadora {
  background-color: white;
  padding: 30px;
  border-radius: 10px;
  text-align: center;

  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

input, select {
  margin: 10px;
  padding: 8px;
  font-size: 16px;
}
</style>