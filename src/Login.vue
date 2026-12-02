<template>
  <div class="flex items-center justify-center h-screen bg-gray-100" dir="rtl">
    <div class="bg-white p-8 rounded-xl shadow-lg w-96">
      <div class="text-center mb-8">
        <h1 class="text-3xl font-bold text-emerald-600 mb-2">RescueSync 🚑</h1>
        <p class="text-gray-500 text-sm">سیستم مدیریت بحران و امداد</p>
      </div>

      <form @submit.prevent="handleLogin">
        <div class="mb-4">
          <label class="block text-gray-700 text-sm font-bold mb-2">نام کاربری</label>
          <input type="text" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-emerald-500 text-left" dir="ltr" placeholder="admin">
        </div>
        <div class="mb-6">
          <label class="block text-gray-700 text-sm font-bold mb-2">رمز عبور</label>
          <input type="password" class="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-emerald-500 text-left" dir="ltr" placeholder="••••••••">
        </div>
        <button type="submit" class="w-full bg-emerald-600 text-white font-bold py-2 px-4 rounded-lg hover:bg-emerald-700 transition">
          ورود به سیستم
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
const handleLogin = () => {
  // برای دموی فعلی، بعد از کلیک روی ورود، به داشبورد می‌رویم
  window.location.reload(); 
}
</script>