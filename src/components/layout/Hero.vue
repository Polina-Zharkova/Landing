<template>
  <div class="hero">
    <div class="hero__container">

      <div class="hero__content">
        <span class="hero__badge">· Тюмень </span>

        <h1 class="hero__title">Nail-мастер</h1>
          <h2 class="hero__title-name">ВЕРА</h2>

        <div class="hero__signature">
          <span class="hero__signature-star">✦</span>
          <p class="hero__signature-text">
            Делаю ногти так, как хотела бы для себя
          </p>
          <span class="hero__signature-star">✦</span>
        </div>

        <p class="hero__desc">
          Чистая форма, стойкое покрытие и индивидуальный дизайн. Записывайтесь —
          подберём образ под ваш стиль.
        </p>

        <a href="https://t.me/vz_ya_ya" class="hero__btn">Записаться на маникюр</a>
      </div>

      <div class="hero__photo">
        <img :src="heroPhoto" alt="Вера — мастер маникюра" />
      </div>

    </div>
  </div>
</template>

<script setup>
import heroPhoto from '@/assets/images/nail11.jpg'
</script>

<style lang="less">
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 60px 20px;
  box-sizing: border-box;
}

.hero__container {
  width: 100%;
  max-width: 1185px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 50px;
  align-items: center;
}

.hero__content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.hero__badge {
  font-family: @font2;
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  background-color: @black;
  color: @white;
  padding: 8px 16px;
  border-radius: 999px;
  margin-bottom: 24px;
}

.hero__title {
  font-family: @font1;
  font-size: clamp(44px, 7vw, 96px);
  font-weight: 800;
  text-transform: uppercase;
  line-height: 0.9;
  letter-spacing: -2px;
  color: @white;
  margin: 0 0 24px 0;
  text-shadow: 4px 4px 0 @black;
}
.hero__title-name {
  font-family: @font1;
  font-size: clamp(44px, 7vw, 96px);
  font-weight: 800;
  text-transform: uppercase;
  line-height: 0.9;
  letter-spacing: -2px;
  color: @black;
  margin: 0 0 24px 0;
  text-shadow: 4px 4px 0 @white;
}

.hero__signature {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 24px;
  padding: 10px 18px;
  border-left: 4px solid @black;
  background-color: rgba(255, 255, 255, 0.55);
  border-radius: 0 12px 12px 0;
}

.hero__signature-star {
  font-size: 18px;
  color: @black;
  line-height: 1;
  text-shadow: 0 0 8px @pink;
}

.hero__signature-text {
  font-family: @font2;
  font-size: 14px;
  font-weight: 600;
  font-style: italic;
  color: @black;
  margin: 0;
  line-height: 1.4;
}

.hero__desc {
  font-family: @font2;
  font-size: 16px;
  color: @black;
  max-width: 460px;
  margin: 0 0 32px 0;
  line-height: 1.5;
}

.hero__btn {
  display: inline-block;
  background-color: @black;
  color: @white;
  padding: 18px 36px;
  border-radius: 30px;
  font-family: @font2;
  font-weight: 700;
  font-size: 15px;
  text-transform: uppercase;
  text-decoration: none;
  border: 3px solid transparent; 
  transition: all 0.3s ease; 
    cursor: pointer;

  &:hover {
    background-color: @pink;
    border: 3px solid @black;
    color: @black;
  }
}

.hero__photo {
  position: relative;
  width: 100%;
  aspect-ratio: 4 / 5;
  border-radius: 24px;
  border: 3px solid @black;
  box-shadow: 10px 10px 0 @black;
  overflow: hidden;
  background-color: @white;
   transform: translateZ(0);

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
}


@media (max-width: 900px) {
  .hero {
    padding: 32px 16px;
    min-height: auto;
  }

  .hero__container {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .hero__photo {
    max-width: 100%;
    order: -1;
    aspect-ratio: 4 / 3;
    box-shadow: 6px 6px 0 @black;
    border-radius: 18px;
  }

  .hero__title {
    font-size: clamp(36px, 10vw, 56px);
    letter-spacing: -1px;
    text-shadow: 3px 3px 0 @black;
    margin-bottom: 16px;
  }

  .hero__badge {
    font-size: 11px;
    padding: 6px 14px;
    margin-bottom: 16px;
  }

  .hero__signature {
    padding: 8px 14px;
    margin-bottom: 16px;
    gap: 8px;
    width: 100%;
  }

  .hero__signature-text {
    font-size: 13px;
  }

  .hero__desc {
    font-size: 14px;
    margin-bottom: 24px;
    max-width: 100%;
  }

  .hero__btn {
    width: 100%;          
    max-width: 100%;
    box-sizing: border-box;
    text-align: center;
    padding: 16px 20px;   
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .hero {
    padding: 24px 12px;
  }

  .hero__photo {
    aspect-ratio: 1 / 1;
    box-shadow: 4px 4px 0 @black;
  }

  .hero__title {
    font-size: 34px;
    text-shadow: 2px 2px 0 @black;
  }

  .hero__signature {
    flex-wrap: wrap;
    border-left-width: 3px;
  }

  .hero__signature-star {
    font-size: 14px;
  }

  .hero__desc {
    font-size: 13px;
  }

  .hero__btn {
    padding: 14px 16px;
    font-size: 13px;
  }
}
</style>