<template>
  <footer class="footer-personal">
    <div class="footer-container">
      
      <div class="footer-identity">
        <a href="https://t.me/vz_ya_ya" class="logo">Жаркова Вера</a>
        <p class="master-subtitle">Мастер маникюра. Тюмень</p>
      </div>

      <div class="footer-links">
        <p class="footer-link">Контакты</p>
        <div class="footer-socials">
                   <a v-for="link in socialLinks" :key="link.name" :href="link.url" target="_blank" rel="noopener noreferrer">
          {{ link.name }}
        </a> 
        </div>

      </div>

<div class="footer-info">
  <p class="cta-text">С любовью к вашим ногтям 💬</p>
  <p class="copy">
    &copy; {{ currentYear }} Все права защищены<br>
    <span class="dev-credit">Разработка сайта — <a href="https://t.me/Polina_Zhar" target="_blank">Мичкова Полина</a></span>
  </p>
</div>

    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue';
const currentYear = computed(() => new Date().getFullYear());
const socialLinks = [
  { name: 'Telegrammm', url: 'https://t.me/vz_ya_ya' },
  { name: 'VK', url: 'https://vk.com/@vzyaya' },
];
</script>

<style lang="less">
.footer-personal {
  background-color: @black;
  color: @white;
  padding: 60px 20px 40px;
  border-radius: 40px 40px 0 0; 
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 40px;
}

.footer-identity .logo {
  font-family: @font1;
  font-size: 36px;
  font-weight: 400;
  color: @white;
  text-decoration: none;
  letter-spacing: -2px;
  word-spacing: 5px;
  display: block;
  margin-bottom: 5px;
}

.master-subtitle {
  font-family: @font2;
  color: @pink;
  font-size: 0.9rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-links {
  font-family: @font2;
  display: flex;
  flex-direction: column; 
  align-items: center; 
  gap: 15px;
  font-weight: 500;
  font-size: 20px;
}
.footer-socials {
  display: flex;
  gap: 25px; 
  align-items: center;
}

.footer-links a {
  color: @white;
  text-decoration: none;
  font-weight: 600;
  font-size: 16px;
  position: relative;
  padding-bottom: 5px;
  word-spacing: 6px;
}

.footer-links a::after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: 0;
  left: 0;
  background-color: #f17ede;
  transition: width 0.3s ease;
}

.footer-links a:hover::after {
  width: 100%;
}

.footer-info {
  text-align: right;
}

.cta-text {
font-family: @font2;
  color: @white;
  font-size: 20px;
  font-weight: 500;
  margin-bottom: 8px;
}

.copy {
font-family: @font2;
  color: #666;
  font-size: 0.85rem;
}
.dev-credit {
  font-size: 0.75rem;
  color: #555; 
  
  a {
    color: #888;
    text-decoration: none;
    transition: color 0.2s;
    
    &:hover {
      color: @pink; 
    }
  }
}

@media (max-width: 900px) {
  .footer-container {
    flex-direction: column;
    text-align: center;
    gap: 30px;
  }
  .footer-info { text-align: center; }
  .footer-links { flex-wrap: wrap; justify-content: center; }
  .footer-identity .logo { font-size: 2.5rem; }
}
</style>