<template>
  <div class="about">
    <div class="about__container">
      <div class="about__hero-card">
        <span class="about__icon">👩‍🎨</span>
        <h3 class="about__hero-title">Привет, я Вера</h3>
        <p class="about__hero-info">
          Мастер маникюра в Тюмени. Работаю только качественными материалами и инструментами, создаю уютную атмосферу и вкладываюсь в каждый ноготь по максимуму. 
          Приходи за настроением, уходи с идеальными ногтями
        </p>
      </div>


      <div class="about__grid">
        <div class="about__card">
          <span class="about__icon">💅</span>
          <h3 class="about__title">Материалы</h3>
          <p class="about__info">
            Только проверенные бренды, которые держатся 3-4 недели
          </p>
        </div>

        <div class="about__card">
          <span class="about__icon">🧴</span>
          <h3 class="about__title">Стерильность</h3>
          <p class="about__info">
            100% обработка инструмента. Крафт-пакет вскрываю при тебе
          </p>
        </div>

        <div class="about__card">
          <span class="about__icon">☕</span>
          <h3 class="about__title">Атмосфера</h3>
          <p class="about__info">
            Пока город спешит — ты отдыхаешь. Музыка, забота о себе, идеальные ногти
          </p>
        </div>

        <div class="about__card">
          <span class="about__icon">📍</span>
          <h3 class="about__title">Локация</h3>
          <p class="about__info">
            Центр Тюмени, 5 минут от остановки. Удобно добраться из любой точки
          </p>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>

</script>

<style lang="less">
.about {
  width: 100%;
  padding: 60px 20px;
  box-sizing: border-box;
}

.about__container {
  max-width: 1200px;
  margin: 150px auto;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.about__hero-card {
  background-color: @black;
  color: @white;
  border-radius: 28px;
  padding: 36px 40px;
  box-sizing: border-box;
}

.about__hero-title {
  font-family: @font1;
  font-size: 28px;
  font-weight: 700;
  text-transform: uppercase;
  color: @pink; 
  margin: 14px 0 12px;
}

.about__hero-info {
  font-family: @font2;
  font-size: 16px;
  line-height: 1.55;
  color: @white;
  margin: 0;
}


.about__grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  width: 100%;
}


.about__card {
  background-color: @white;
  border: 2px solid @black;
  border-radius: 24px;
  box-shadow: 6px 6px 0 @black; 
  padding: 28px 32px;
  box-sizing: border-box;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.about__card:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0 #ec0378;
}

.about__icon {
  display: inline-block;
  font-size: 40px;
  line-height: 1;
  margin-bottom: 14px;
}

.about__title {
  font-family: @font1;
  text-transform: uppercase;
  color: @black;
  font-size: 22px;
  font-weight: 700;
  margin: 0 0 10px;
}

.about__info {
  font-family: @font2;
  color: #555252;
  font-size: 15px;
  line-height: 1.5;
  margin: 0;
}


@media (max-width: 900px) {
  .about {
    padding: 40px 16px;
  }

  .about__hero-card {
    padding: 28px 24px;
    border-radius: 22px;
  }

  .about__hero-title {
    font-size: 22px;
  }

  .about__hero-info {
    font-size: 14px;
  }

  .about__grid {
    grid-template-columns: 1fr;
    gap: 18px;
  }

  .about__card {
    padding: 22px 20px;
    border-radius: 20px;
    box-shadow: 4px 4px 0 @black;
  }

  .about__icon {
    font-size: 32px;
    margin-bottom: 10px;
  }

  .about__title {
    font-size: 19px;
  }

  .about__info {
    font-size: 14px;
  }
}
</style>