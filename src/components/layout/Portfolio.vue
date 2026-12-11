<template>
    <div class="portfolio">
        <div class="portfolio__left">
            <div 
                v-for="(img, index) in images" 
                :key="index" 
                :class="['photo', { 'photo--big': index === 0 }]"
            >
                <img :src="img" alt="Работа мастера">
            </div>
        </div>
        <div class="portfolio__right">
            <div class="portfolio__horizontal-wrapper">
                <span class="portfolio__line"></span>
                <h1 class="portfolio__title">
                    <span>М</span><span>О</span><span>И</span>
                    <span class="space"></span>
                    <span>Р</span><span>А</span><span>Б</span><span>О</span><span>Т</span><span>Ы</span>
                </h1>
                <span class="portfolio__line"></span>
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
import nail7 from '@/assets/images/nail2.jpg'
const images = [nail1, nail2, nail3, nail4, nail5, nail6, nail7]
</script>

<style lang="less">
.portfolio {
    display: flex;
    align-items: center; 
    justify-content: space-between; 
    gap: 50px; 
    padding: 50px;
    margin: 80px 0;
    min-height: 100vh; 
    box-sizing: border-box;
}

.portfolio__left {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(3, 200px); 
    gap: 12px; 
    width: 100%; 
    margin-left: 150px; 
}

.photo {
    border-radius: 16px;
    overflow: hidden;
    background-color: @white; 
        box-shadow:         
        0 0 10px rgba(252, 42, 199, 1),  
        0 0 20px rgba(252, 42, 199, 0.8); 
}

.photo img {
    width: 100%;
    height: 100%;
    object-fit: cover; 
    display: block;
    transition: transform 0.3s ease;

}

.photo:hover img {
    transform: scale(1.05); 
}

.photo--big {
    grid-column: span 2;
    grid-row: span 3;
}


.portfolio__right {
    display: flex;
    justify-content: flex-end; 
    padding-right: 65px;
    align-items: center;
    width: 50%; 
}

.portfolio__horizontal-wrapper {
    display: flex;
    flex-direction: row; 
    align-items: center; 
    gap: 30px;           
}

.portfolio__line {
    display: block;
    width: 1px;        
    height: 600px;     
    background-color: @black; 
    flex-shrink: 0; 
}

.portfolio__title {
    font-family: @font1; 
    font-size: 55px; 
    text-transform: uppercase;
    color: @black;
    margin: 0;
    line-height: 1.1; 
    
    display: flex;
    flex-direction: row; 
    flex-wrap: wrap;     
    justify-content: center;
    width: 1.1em;        
    text-align: center;

    text-shadow:  
        -2px -2px 0 #fff,
         2px -2px 0 #fff,
        -2px  2px 0 #fff,
         2px  2px 0 #fff,
         0 0 15px rgba(255, 255, 255, 0.8); 
}

.portfolio__title span {
    display: block;
    width: 100%;
}

.portfolio__title .space {
    height: 0.5em; 
}


@media (max-width: 900px) {
     .portfolio {
        flex-direction: column;
        align-items: center; 
        justify-content: flex-start; 
        padding: 30px 15px 10px 15px;
        min-height: auto; 
        gap: 30px; 
    }
    
    .portfolio__right {
        order: -1; 
        width: 100%;
        padding-right: 0;
        justify-content: center;
    }

    .portfolio__left {
        order: 1; 
        width: 100%;
        margin-left: 0;
        margin-bottom: 0; 
        grid-template-columns: repeat(2, 1fr); 
        grid-template-rows: auto; 
        gap: 10px;
    }

    .photo--big {
        grid-column: span 1; 
        grid-row: span 1;
        height: 200px; 
    }

    .photo {
        height: 150px; 
    }

    .portfolio__horizontal-wrapper {
        flex-direction: column; 
        gap: 15px;
    }

    .portfolio__line {
        height: 1px; 
        width: 60px;  
    }
    
    .portfolio__title {
        font-size: 32px;
        text-align: center;
        
        display: block; 
        width: auto;  
        

        span {
            display: inline; 
            width: auto;
        }
        

        .space {
            display: inline-block; 
            width: 20px;           
            height: auto;          
        }
    }
}
</style>