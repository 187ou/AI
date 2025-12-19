<template>
  <a-layout-footer class="footer-container">
    <div class="footer-content">
      <p class="copyright-text">
        © {{ copyrightYear }} {{ brandName }}. All rights reserved.
      </p>
      <div class="footer-links" v-if="showExtraLinks">
        <a href="#" target="_blank" rel="noopener noreferrer">隐私政策</a>
        <span class="link-divider">|</span>
        <a href="#" target="_blank" rel="noopener noreferrer">使用条款</a>
        <span class="link-divider">|</span>
        <a href="#" target="_blank" rel="noopener noreferrer">联系我们</a>
      </div>
    </div>
  </a-layout-footer>
</template>

<script setup lang="ts">
const copyrightYear = '2025'
const brandName = 'AI'
const showExtraLinks = true
</script>

<style scoped>
.footer-container {
  background: #ffffff;
  padding: 24px 0;
  border-top: 1px solid #f0f2f5;
  margin-top: 40px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.copyright-text {
  margin: 0;
  color: #666666;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
}

.footer-links {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 13px;
}

.footer-links a {
  color: #8c8c8c;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-links a:hover {
  color: #165dff;
}

.link-divider {
  color: #eaeaea;
}

@media (max-width: 768px) {
  .footer-container {
    padding: 16px 0;
    margin-top: 24px;
  }

  .footer-content {
    padding: 0 16px;
  }

  .footer-links {
    flex-wrap: wrap;
    justify-content: center;
  }
}
</style>
