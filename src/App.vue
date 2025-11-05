<template>
  <div class="container">
    <div class="header">
      <h1>📱 Vue iPhone</h1>
      <p>Basit Vue 3 Projesi Ahmet</p>
    </div>

    <div class="card">
      <h2>Hoş Geldiniz!</h2>
      <p>Sayaç: <strong>{{ count }}</strong></p>
      <div class="button-group">
        <button @click="increment" class="btn btn-primary">Artır</button>
        <button @click="decrement" class="btn btn-secondary">Azalt</button>
        <button @click="reset" class="btn btn-danger">Sıfırla</button>
      </div>
    </div>

    <div class="card">
      <h3>Mesaj Göster</h3>
      <input 
        v-model="message" 
        type="text" 
        placeholder="Bir mesaj yazın..."
        class="input"
      />
      <p v-if="message" class="message">{{ message }}</p>
    </div>

    <div class="footer">
      <p>Vue 3 + Vite ile yapıldı ⚡</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
const message = ref('')

const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const reset = () => {
  count.value = 0
}
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

.header {
  text-align: center;
  margin-bottom: 2rem;
}

.header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  background: linear-gradient(45deg, #42b883, #35495e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.header p {
  color: #666;
  font-size: 1.1rem;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

.card h2, .card h3 {
  margin-top: 0;
  color: #2c3e50;
}

.button-group {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn-primary {
  background: #42b883;
  color: white;
}

.btn-primary:hover {
  background: #359268;
}

.btn-secondary {
  background: #35495e;
  color: white;
}

.btn-secondary:hover {
  background: #2c3e50;
}

.btn-danger {
  background: #e74c3c;
  color: white;
}

.btn-danger:hover {
  background: #c0392b;
}

.input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  margin-top: 1rem;
  transition: border-color 0.3s ease;
}

.input:focus {
  outline: none;
  border-color: #42b883;
}

.message {
  margin-top: 1rem;
  padding: 1rem;
  background: #f8f9fa;
  border-left: 4px solid #42b883;
  border-radius: 4px;
  font-size: 1.1rem;
  color: #2c3e50;
}

.footer {
  text-align: center;
  margin-top: 2rem;
  color: #666;
}
</style>

