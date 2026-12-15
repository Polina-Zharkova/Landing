<template>
  <div class="portfolio">
    <div class="portfolio__container">
      <h2 class="portfolio__main-title">Мои работы</h2>

      <div class="portfolio__signature">
        <span class="portfolio__signature-star">✦</span>
        <p class="portfolio__signature-text">
          Форма, цвет, настроение. Всё подбираю под тебя
        </p>
        <span class="portfolio__signature-star">✦</span>
      </div>


      <div class="portfolio__scroll">
        <div
          v-for="(item, index) in works"
          :key="index"
          class="photo-card"
        >
          <div class="photo-card__img">
            <img :src="item.image" :alt="item.title" />
          </div>

          <div class="photo-card__body">
            <span class="photo-card__badge">{{ item.badge }}</span>
            <h3 class="photo-card__title">{{ item.title }}</h3>
            <p class="photo-card__desc">{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import nail1 from '@/assets/images/nail5.jpg'
import nail2 from '@/assets/images/nail4.jpg'
import nail3 from '@/assets/images/nail6.jpg'
import nail4 from '@/assets/images/nail8.jpg'
import nail5 from '@/assets/images/nail9.jpg'
import nail6 from '@/assets/images/nail1.jpg'

const works = [
  { image: nail1, badge: 'ХИТ', title: 'Leopard AESTHETIC', desc: 'Уютный шоколадный оттенок с волшебным переливом' },
  { image: nail2, badge: 'ДИЗАЙН', title: 'Wine Stains', desc: 'Тихий минимализм с красным акцентом' },
  { image: nail3, badge: 'НОВОЕ', title: 'SPARK', desc: 'Пепел, графика и серебро. Строго, но с искрой' },
  { image: nail4, badge: 'ЛЕТО', title: 'SUMMER', desc: 'Под загар и белое платье' },
  { image: nail5, badge: 'ТРЕНД', title: 'GLITTER ART', desc: 'Блёстки для особого случая' },
  { image: nail6, badge: 'КЛАССИКА', title: 'DARK CHERRY', desc: 'Глубокий бордо' },
]
</script>

<style lang="less">
.portfolio {
  padding: 70px 0;
  box-sizing: border-box;
}

.portfolio__container {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.portfolio__main-title {
  font-family: @font1;
  font-size: 56px;
  font-weight: 400;
  text-transform: uppercase;
  color: @black;
  text-align: right;
  align-self: flex-end;
  margin: 0 80px 20px 0;
  text-shadow:
    -2px -2px 0 @white,
     2px -2px 0 @white,
    -2px  2px 0 @white,
     2px  2px 0 @white,
     0 0 15px rgba(255, 255, 255, 0.8);
}

.portfolio__signature {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 40px;
  padding: 10px 18px;
  border-right: 4px solid @black;
  background-color: rgba(255, 255, 255, 0.55);
  border-radius: 12px 0 0 12px;
  align-self: flex-end;
  margin-right: 40px;
}

.portfolio__signature-star {
  font-size: 18px;
  color: @black;
  line-height: 1;
  text-shadow: 0 0 8px @pink;
}

.portfolio__signature-text {
  font-family: @font2;
  font-size: 14px;
  font-weight: 600;
  font-style: italic;
  color: @black;
  margin: 0;
  line-height: 1.4;
}


.portfolio__scroll {
  display: flex;
  gap: 24px;
  width: 100%;
  overflow-x: auto;
  padding: 10px 40px 30px;
  box-sizing: border-box;
  scroll-padding-left: 40px;


  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;


  scrollbar-width: thin;
  scrollbar-color: @black rgba(0, 0, 0, 0.08);


  &::-webkit-scrollbar {
    height: 20px;
  }

  &::-webkit-scrollbar-track {
    background-color: @black;
    border-radius: 999px;
    margin: 0 40px; 
  }

  &::-webkit-scrollbar-thumb {
    background-color: @black;
    border-radius: 999px;
    border: 2px solid transparent;
    background-clip: padding-box;

    &:hover {
      background-color: @pink;
    }
  }
}


.photo-card {
  flex: 0 0 280px;
  scroll-snap-align: start;
  display: flex;
  flex-direction: column;
  border-radius: 24px;
  overflow: hidden;
  border: 2px solid @black;
  box-shadow: 8px 8px 0 0 @black;
  background-color: @white;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.photo-card:hover {
  transform: translate(-3px, -3px);
  box-shadow: 11px 11px 0 0 #ec0378;
}


.photo-card__img {
  width: 100%;
  height: 320px;
  overflow: hidden;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.6s ease;
  }
}

.photo-card:hover .photo-card__img img {
  transform: scale(1.08);
}


.photo-card__body {
  padding: 18px 20px 22px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.photo-card__badge {
  display: inline-block;
  align-self: flex-start;
  font-family: @font2;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: @white;
  background-color: #e91e63;
  padding: 4px 10px;
  border-radius: 999px;
}

.photo-card__title {
  font-family: @font1;
  font-size: 20px;
  font-weight: 800;
  text-transform: uppercase;
  color: @black;
  margin: 0;
}

.photo-card__desc {
  font-family: @font2;
  font-size: 14px;
  color: #6b666b;
  margin: 0;
  line-height: 1.4;
}


@media (max-width: 900px) {
  .portfolio {
    padding: 60px 0;
  }

  .portfolio__main-title {
    font-size: 40px;
    margin-right: 20px;
  }

  .portfolio__signature {
    margin-right: 20px;
  }

  .portfolio__scroll {
    padding: 10px 20px 24px;
    gap: 16px;
  }

  .photo-card {
    flex: 0 0 240px;
  }

  .photo-card__img {
    height: 260px;
  }
}

@media (max-width: 600px) {
  .portfolio__main-title {
    font-size: 32px;
  }

  .photo-card {
    flex: 0 0 80vw;
  }

  .photo-card__img {
    height: 280px;
  }
}
</style>