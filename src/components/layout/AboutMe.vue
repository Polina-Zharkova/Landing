<template>
    <div class="about">
        <div class="about__left">
            <div class="about__vertical-wrapper">
                        <span class="about__line"></span>
                        <h1 class="about__title">Обо мне</h1>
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

<style lang="less">
.about {
    display: flex;
    align-items: center; 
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
    width: 200px; 
    min-height: 500px; 
     margin-left: 30px; 
}

.about__vertical-wrapper {
    display: flex;
    flex-direction: column; 
    align-items: center;    
    gap: 30px;             
    transform: rotate(-90deg);
}

.about__line {
    display: block;
    height: 1px;        
    width: 400px;       
    background-color: @black; 
    flex-shrink: 0; 
}

.about__title {
    font-family: @font1;
    font-size: 64px; 
    text-transform: uppercase;
    color: @black;
    margin: 0;
    line-height: 1; 
    white-space: nowrap; 
    text-shadow:  
    -2px -2px 0 @white,
    2px -2px 0 @white,
    -2px  2px 0 @white,
    2px  2px 0 @white,
    0 0 15px rgba(255, 255, 255, 0.8); 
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


@media (max-width: 768px) {
    .about {
        flex-direction: column;
        align-items: center; 
        justify-content: flex-start; 
         padding: 30px 15px 10px 15px;
        min-height: auto; 
        gap: 20px; 
    }
    
    .about__left {
        width: 100%;
        height: auto; 
        min-height: auto; 
        margin-bottom: 0; 
        margin-left: 0;
    }

    .about__vertical-wrapper {
        transform: none; 
        width: 100%;
        flex-direction: column; 
        justify-content: center;
        align-items: center;
        gap: 10px; 
    }
    
    .about__line {
        height: 1px;    
        width: 60px;   
    }
    
    .about__title {
        font-size: 32px;
        text-align: center;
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