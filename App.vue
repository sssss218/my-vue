<script setup>
const appName = 'my-vue'
</script>

<template>
  <main class="page">
    <section class="card">
      <p class="badge">课堂案例 · 自动化部署</p>
      <h1>{{ appName }}</h1>
      <p>Vue + Vite 生产打包示例项目。</p>
      <ul>
        <li>本地开发：npm run dev</li>
        <li>项目打包：npm run build</li>
        <li>部署上线：GitHub + Vercel</li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  margin: 0;
  background: linear-gradient(135deg, #1f2937, #111827);
  color: #f9fafb;
  font-family: Arial, 'Microsoft YaHei', sans-serif;
}

.card {
  width: min(520px, 88vw);
  padding: 32px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.35);
}

.badge {
  color: #93c5fd;
  font-size: 14px;
}

ul {
  line-height: 1.9;
}
</style>
