<template>
    <div class="portfolio">
        <div class="portfolio__container">
                   <h2 class="portfolio__main-title"> Мои работы</h2>
                   <span class="portfolio__line"></span>
        
        <div class="portfolio__grid">
            <div 
                v-for="(img, index) in images" 
                :key="index" 
                class="photo"
            >
                <img :src="img" alt="Работа мастера">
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

const images = [nail1, nail2, nail3, nail4, nail5, nail6]
</script>

<style lang="less">
.portfolio {
    display: flex;
    flex-direction: column; 
    justify-content: center; 
    align-items: center; 
    padding: 80px 20px;
    box-sizing: border-box;
    min-height: 100vh;
    margin: 150px 0;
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
    text-align: center; 
    margin: 0 0 40px 0; 
    padding: 0; 
    text-shadow:  
    -2px -2px 0 @white,
    2px -2px 0 @white,
    -2px  2px 0 @white,
    2px  2px 0 @white,
    0 0 15px rgba(255, 255, 255, 0.8); 
}

.portfolio__line {
    display: block;
    height: 1px;        
    width: 600px;       
    background-color: @black; 
    flex-shrink: 0;
    margin: 0 0 40px 0; 
}
.portfolio__grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    width: 100%;
    box-sizing: border-box; 
    padding: 40px 90px;
}

.photo {
    border-radius: 24px; 
    overflow: hidden;
    height: 300px; 
    background-color: @white; 
     box-shadow: 10px 10px 0 0 @white;
}

.photo img {
    width: 100%;
    height: 100%;
    object-fit: cover; 
    display: block;
    transition: transform 0.6s ease;
}

.photo:hover img {
    transform: scale(1.25); 
}


@media (max-width: 900px) {
    .portfolio {
        padding: 60px 15px;
    }
    
    .portfolio__main-title {
        font-size: 40px;
        margin-bottom: 30px;
    }

    .portfolio__grid {
        grid-template-columns: repeat(2, 1fr); 
        gap: 16px;
    }
    
    .photo {
        height: 220px;
    }
}

@media (max-width: 600px) {
    .portfolio__grid {
        grid-template-columns: 1fr; 
    }
    
    .photo {
        height: 300px; 
    }
}
</style>