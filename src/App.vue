<script setup lang="ts">
import { ref, onMounted } from 'vue'
import Login from './Login.vue'

const isLoggedIn = ref(false)

onMounted(() => {
  if (window.location.pathname === '/dashboard') {
    isLoggedIn.value = true
  }
})

const goToDashboard = () => {
  window.history.pushState({}, '', '/dashboard')
  isLoggedIn.value = true
}
</script>

<template>
  <div>
    <!-- صفحه لاگین -->
    <Login v-if="!isLoggedIn" @login-success="goToDashboard" />

    <!-- داشبورد -->
    <div v-else class="flex h-screen bg-gray-100" dir="rtl">
      <aside class="w-64 bg-white shadow-md flex flex-col">
        <div class="h-16 flex items-center justify-center border-b">
          <h1 class="text-xl font-bold text-emerald-600">RescueSync 🚑</h1>
        </div>
        <nav class="flex-1 p-4 space-y-2">
          <button class="w-full flex items-center space-x-3 space-x-reverse px-4 py-3 rounded-lg bg-emerald-500 text-white text-right">
            <span>📊</span><span>داشبورد</span>
          </button>
          <button class="w-full flex items-center space-x-3 space-x-reverse px-4 py-3 rounded-lg text-gray-700 hover:bg-gray-100 text-right">
            <span>🚨</span><span>ثبت حادثه</span>
          </button>
          <button class="w-full flex items-center space-x-3 space-x-reverse px-4 py-3 rounded-lg text-gray-700 hover:bg-gray-100 text-right">
            <span>👥</span><span>مدیریت اکیپ‌ها</span>
          </button>
        </nav>
      </aside>
      <main class="flex-1 flex flex-col">
        <header class="h-16 bg-white shadow-sm flex items-center justify-between px-6">
          <h2 class="text-lg font-semibold text-gray-800">داشبورد</h2>
          <div class="flex items-center space-x-4 space-x-reverse">
            <span class="text-sm text-gray-600">فرمانده صحنه</span>
            <div class="w-10 h-10 bg-emerald-500 rounded-full flex items-center justify-center text-white font-bold">ف</div>
          </div>
        </header>
        <div class="p-6 overflow-y-auto">
          <div class="bg-emerald-600 rounded-xl p-6 text-white mb-6 flex justify-between items-center">
            <div>
              <h2 class="text-2xl font-bold mb-2">خوش آمدید، فرمانده!</h2>
              <p class="opacity-90">سیستم آماده مدیریت بحران است.</p>
            </div>
            <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center text-3xl">🛡️</div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <h3 class="text-gray-500 text-sm mb-1">حوادث فعال</h3>
              <p class="text-3xl font-bold text-red-500">۳</p>
            </div>
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <h3 class="text-gray-500 text-sm mb-1">اکیپ‌های آزاد</h3>
              <p class="text-3xl font-bold text-emerald-500">۷</p>
            </div>
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <h3 class="text-gray-500 text-sm mb-1">اکیپ‌های در ماموریت</h3>
              <p class="text-3xl font-bold text-orange-500">۲</p>
            </div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>