<template>
  <div class="about">
    <div class="about__left">
      <div class="about__vertical-wrapper">
        <span class="about__line"></span>
        
        <h1 class="about__title">
          <span>О</span><span>Б</span><span>О</span>
          <span class="space"></span>
          <span>М</span><span>Н</span><span>Е</span>
        </h1>
        
        <span class="about__line"></span>
      </div>
    </div>

    <div class="about__right">
      <ul class="about__star-list-unicode">
        <li><span class="star">✦</span> Меня зовут Вера и я начинающий мастер маникюра</li>
        <li><span class="star">✦</span> Работаю в центре Тюмени</li>
        <li><span class="star">✦</span> Только качественные материалы и инструменты</li>
        <li><span class="star">✦</span> В каждую работу я стараюсь вкладываться по максимуму. Создам уютную атмосферу и комфорт для вас!</li>
      </ul>
    </div>
  </div>
</template>

<script setup>

</script>

<style lang="less">
.about {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 50px;
  padding: 50px;
  min-height: 100vh;
  box-sizing: border-box;
  background-color: @pink;
  margin: 150px 0;
}

.about__left {
  display: flex;
  justify-content: center;
  align-items: center;
  width: auto; 
  min-height: 500px;
  margin-left: 30px;
}

.about__vertical-wrapper {
  display: flex;
  flex-direction: row; 
  align-items: center;
  gap: 25px;
}

.about__line {
  display: block;
  width: 1px; 
  height: 400px; 
  background-color: @black;
  flex-shrink: 0;
}

.about__title {
  font-family: @font1;
  font-size: 56px;
  font-weight: 400;
  text-transform: uppercase;
  color: @black; 
  margin: 0;


  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  width: 1.1em;
  text-align: center;
  line-height: 1.1;


  text-shadow: 4px 4px 0 @white;
}

.about__title span {
  display: block;
  width: 100%;
}


.about__title .space {
  height: 0.5em;
}

.about__right {
  max-width: 799px;
  margin-left: 80px;
}

.about__star-list-unicode {
  list-style: none;
  padding: 0;
  margin: 0;

  li {
    margin-bottom: 15px;
    font-family: @font2;
    font-size: 24px;
    font-weight: 400;
    line-height: 1.6;
    color: @black;
    display: flex;
    align-items: flex-start;
  }

  .star {
    color: @black;
    font-size: 30px;
    margin-right: 12px;
    line-height: 1;
    text-shadow:
      0 0 10px rgba(252, 42, 199, 1),
      0 0 20px rgba(252, 42, 199, 0.8),
      0 0 40px rgba(252, 42, 199, 0.6);
  }
}


@media (max-width: 900px) {
  .about {
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 30px 15px 10px 15px;
    min-height: auto;
    gap: 30px;
    margin: 60px 0;
  }

  .about__left {
    width: 100%;
    min-height: auto;
    margin-left: 0;
  }

  .about__vertical-wrapper {
    flex-direction: column; 
    gap: 15px;
  }

  .about__line {
    height: 1px;
    width: 60px;
  }

  .about__title {
    font-size: 32px;

    display: block;
    width: auto;

    span {
      display: inline;
      width: auto;
    }

    .space {
      display: inline-block;
      width: 15px;
      height: auto;
    }
  }

  .about__right {
    width: 100%;
    max-width: 100%;
    margin-left: 0;
  }

  .about__star-list-unicode {
    li {
      font-size: 16px;
      line-height: 1.4;
      margin-bottom: 15px;
    }

    .star {
      font-size: 18px;
      margin-right: 10px;
      margin-top: 3px;
    }
  }
}
</style>