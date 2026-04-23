<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'
import api from '../services/api'
import { auth } from '../services/auth'

// PrimeVue
import InputText from 'primevue/inputtext'
import Password from 'primevue/password'
import Button from 'primevue/button'
import Checkbox from 'primevue/checkbox'

// Keep the OLD working logic - DO NOT CHANGE
const username = ref('')
const password = ref('')
const rememberMe = ref(false)
const loading = ref(false)
const error = ref('')

const router = useRouter()

// KEEP THIS EXACT SAME LOGIN FUNCTION - IT WORKS
const login = async () => {
  loading.value = true
  error.value = ''

  try {
    const res = await api.post('/api/admin/auth/login', {
      username: username.value,
      password: password.value
    })

    auth.setTokens({
      accessToken: res.data.accessToken,
      refreshToken: res.data.refreshToken
    })

    router.push('/')
  } catch (err) {
    error.value = err.response?.data || 'Invalid credentials or access denied'
  } finally {
    loading.value = false
  }
}

// Mouse move effects for new UI
let gradientEl
let cardEl
let particles = []

const onMouseMove = (e) => {
  const x = e.clientX / window.innerWidth
  const y = e.clientY / window.innerHeight

  if (gradientEl) {
    gradientEl.style.background = `radial-gradient(circle at ${x * 100}% ${y * 100}%, #1a1a2e, #16213e, #0f3460, #1a1a2e)`
  }

  if (cardEl) {
    const rotateX = (y - 0.5) * 8
    const rotateY = (x - 0.5) * -8
    const translateX = (x - 0.5) * -5
    const translateY = (y - 0.5) * -5
    cardEl.style.transform = `translate(${translateX}px, ${translateY}px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`
  }
}

const createParticles = () => {
  const container = document.querySelector('.particles-container')
  if (!container) return

  for (let i = 0; i < 50; i++) {
    const particle = document.createElement('div')
    particle.classList.add('particle')
    particle.style.left = Math.random() * 100 + '%'
    particle.style.animationDelay = Math.random() * 20 + 's'
    particle.style.animationDuration = 15 + Math.random() * 10 + 's'
    particle.style.opacity = 0.3 + Math.random() * 0.5
    particle.style.width = 2 + Math.random() * 4 + 'px'
    particle.style.height = particle.style.width
    container.appendChild(particle)
    particles.push(particle)
  }
}

onMounted(() => {
  gradientEl = document.querySelector('.animated-gradient')
  cardEl = document.querySelector('.login-card')
  window.addEventListener('mousemove', onMouseMove)
  createParticles()
})

onBeforeUnmount(() => {
  window.removeEventListener('mousemove', onMouseMove)
  particles.forEach(particle => particle.remove())
})
</script>

<template>
  <div class="login-page">
    <!-- Animated Background -->
    <div class="background-gradient"></div>
    <div class="animated-gradient"></div>
    <div class="particles-container"></div>

    <!-- Login Card -->
    <div class="login-card fade-in">
      <!-- Logo Section -->
      <div class="logo-section">
        <div class="logo-icon">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 2L15 8H9L12 2Z" fill="#d4af37"/>
            <path d="M12 22L9 16H15L12 22Z" fill="#d4af37"/>
            <rect x="4" y="8" width="16" height="8" rx="2" fill="#d4af37" opacity="0.8"/>
            <circle cx="12" cy="12" r="2" fill="#1a1a2e"/>
          </svg>
        </div>
        <h1 class="logo-text">BADDIES<span class="gold">.CO.ZA</span></h1>
        <p class="tagline">Admin Control Panel</p>
      </div>

      <!-- Welcome Text -->
      <div class="welcome-section">
        <h2>Welcome Back</h2>
        <p>Sign in to manage your escort agency</p>
      </div>

      <!-- Login Form - USING OLD WORKING BINDINGS -->
      <form @submit.prevent="login" class="login-form">
        <div class="input-group">
          <label for="username">
            <svg class="input-icon" width="18" height="18" viewBox="0 0 24 24" fill="none">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" stroke="currentColor" stroke-width="2" fill="none"/>
              <circle cx="12" cy="7" r="4" stroke="currentColor" stroke-width="2" fill="none"/>
            </svg>
            Email or Username
          </label>
          <InputText
            id="username"
            v-model="username"
            type="text"
            placeholder="Enter your email or username"
            class="custom-input"
            :class="{ 'p-invalid': error }"
            autocomplete="username"
          />
        </div>

        <div class="input-group">
          <label for="password">
            <svg class="input-icon" width="18" height="18" viewBox="0 0 24 24" fill="none">
              <rect x="3" y="11" width="18" height="11" rx="2" stroke="currentColor" stroke-width="2" fill="none"/>
              <path d="M7 11V7a5 5 0 0 1 10 0v4" stroke="currentColor" stroke-width="2" fill="none"/>
            </svg>
            Password
          </label>
          <Password
            id="password"
            v-model="password"
            toggleMask
            :feedback="false"
            placeholder="Enter your password"
            class="custom-password"
            :class="{ 'p-invalid': error }"
            autocomplete="current-password"
          />
        </div>

        <div class="options-row">
          <div class="remember-me">
            <Checkbox v-model="rememberMe" binary inputId="remember" />
            <label for="remember">Remember me</label>
          </div>
          <a href="#" class="forgot-link" @click.prevent="error = 'Contact administrator to reset password'">
            Forgot password?
          </a>
        </div>

        <Button
          type="submit"
          label="Sign In"
          :loading="loading"
          class="login-button"
          @click="login"
        >
          <template v-if="!loading">
            <span>Sign In</span>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </template>
        </Button>

        <!-- Error Message - USING OLD ERROR DISPLAY -->
        <div v-if="error" class="error-message">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <line x1="12" y1="8" x2="12" y2="12"/>
            <line x1="12" y1="16" x2="12.01" y2="16"/>
          </svg>
          {{ error }}
        </div>
      </form>

      <!-- Footer -->
      <div class="login-footer">
        <p>© 2024 Baddies Agency. All rights reserved.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* ===============================
   Page & Background
================================= */
.login-page {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  position: relative;
  overflow: hidden;
  background: #0a0a0a;
}

.background-gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
  z-index: -2;
}

.animated-gradient {
  position: absolute;
  inset: -50%;
  background: radial-gradient(circle at 50% 50%, #d4af37, #f1c40f, #d4af37, #1a1a2e);
  background-size: 600% 600%;
  border-radius: 50%;
  filter: blur(120px);
  transition: background 0.3s ease;
  z-index: -1;
  opacity: 0.3;
}

.particles-container {
  position: absolute;
  inset: 0;
  z-index: -1;
  overflow: hidden;
}

.particle {
  position: absolute;
  bottom: -10px;
  background: linear-gradient(135deg, #d4af37, #f1c40f);
  border-radius: 50%;
  animation: float linear infinite;
  opacity: 0;
}

@keyframes float {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 0.5;
  }
  90% {
    opacity: 0.5;
  }
  100% {
    transform: translateY(-100vh) rotate(360deg);
    opacity: 0;
  }
}

/* ===============================
   Card
================================= */
.login-card {
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(10px);
  border-radius: 32px;
  padding: 3rem;
  width: 100%;
  max-width: 460px;
  transition: transform 0.1s ease;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
  border: 1px solid rgba(212, 175, 55, 0.2);
  position: relative;
  z-index: 1;
}

.fade-in {
  opacity: 0;
  transform: translateY(20px);
  animation: fadeIn 0.6s forwards;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ===============================
   Logo Section
================================= */
.logo-section {
  text-align: center;
  margin-bottom: 2rem;
}

.logo-icon {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 1rem;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.logo-text {
  font-size: 1.8rem;
  font-weight: 700;
  letter-spacing: 2px;
  margin: 0;
  color: #1f2937;
}

.logo-text .gold {
  color: #d4af37;
}

.tagline {
  font-size: 0.85rem;
  color: #6b7280;
  margin-top: 0.25rem;
}

/* ===============================
   Welcome Section
================================= */
.welcome-section {
  text-align: center;
  margin-bottom: 2rem;
}

.welcome-section h2 {
  font-size: 1.75rem;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 0.5rem;
}

.welcome-section p {
  color: #6b7280;
  font-size: 0.9rem;
}

/* ===============================
   Form Styles
================================= */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.input-group label {
  font-size: 0.85rem;
  font-weight: 500;
  color: #374151;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.input-icon {
  color: #d4af37;
}

.custom-input :deep(input),
.custom-password :deep(input) {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1.5px solid #e5e7eb;
  border-radius: 12px;
  font-size: 0.95rem;
  transition: all 0.3s;
  background: white;
}

.custom-input :deep(input):focus,
.custom-password :deep(input):focus {
  outline: none;
  border-color: #d4af37;
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
}

.custom-input :deep(input):hover,
.custom-password :deep(input):hover {
  border-color: #d4af37;
}

.custom-password :deep(.p-password) {
  width: 100%;
}

.custom-password :deep(.p-password-input) {
  width: 100%;
}

.options-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.85rem;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.remember-me label {
  color: #6b7280;
  cursor: pointer;
}

.forgot-link {
  color: #d4af37;
  text-decoration: none;
  font-size: 0.85rem;
  transition: color 0.3s;
}

.forgot-link:hover {
  color: #f1c40f;
  text-decoration: underline;
}

.login-button {
  width: 100%;
  background: linear-gradient(135deg, #d4af37 0%, #f1c40f 100%);
  border: none;
  color: #000;
  font-weight: 600;
  font-size: 1rem;
  padding: 0.875rem;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.login-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(212, 175, 55, 0.3);
}

.login-button:active:not(:disabled) {
  transform: translateY(0);
}

.login-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Error Message */
.error-message {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem;
  background: #fef2f2;
  border-radius: 10px;
  color: #dc2626;
  font-size: 0.85rem;
  border: 1px solid #fecaca;
}

/* Footer */
.login-footer {
  margin-top: 2rem;
  text-align: center;
  padding-top: 1.5rem;
  border-top: 1px solid #e5e7eb;
}

.login-footer p {
  font-size: 0.75rem;
  color: #9ca3af;
}

/* ===============================
   Responsive
================================= */
@media (max-width: 640px) {
  .login-card {
    margin: 1rem;
    padding: 2rem;
  }
  
  .logo-text {
    font-size: 1.4rem;
  }
  
  .welcome-section h2 {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .login-card {
    padding: 1.5rem;
  }
  
  .options-row {
    flex-direction: column;
    gap: 0.75rem;
    align-items: flex-start;
  }
}
</style>