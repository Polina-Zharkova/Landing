<template>
    <div class="layout">
    <div class="container">
          <Hero />  
    <main>
        <router-view />

    </main>
        </div>

        <Footer class="layout__footer" />  



    </div>
    </template>

    <script setup>
import Hero from '@/components/layout/Hero.vue'
import Footer from '@/components/layout/Footer.vue'
</script>
  
<style lang="less">
.layout {
position: relative; 
  min-height: 100vh;
  box-sizing: border-box;
}
.container {
  margin: 20px;             
  border: 3px solid @black; 
  border-radius: 30px;      
  overflow: hidden;        
  background-color: #f5d0d8;
  position: relative;
  z-index: 1;
  padding-bottom: 120px;  
}
.layout__border {
margin: 20px; 
border: 3px solid @pink; 
}
.layout__footer {
position: relative;
  z-index: 10;              
  margin-left: calc(-50vw + 50%); 
  margin-top: -80px;         
  margin-bottom: 0;
  border-radius: 20px 20px 0 0;         
  box-sizing: border-box;
}
</style>