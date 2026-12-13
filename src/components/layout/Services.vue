<template>
    <div class="services">
        <div class="services__wrapper">
            <h1 class="services__title">Стоимость услуг</h1>
            <div class="services__price-list">
                <div class="services__row">
                    <span class="services__item">Снятие чужой работы</span>
                    <span class="services__dots"></span>
                    <span class="services__value">100 ₽</span> 
                </div>

                <div class="services__row">
                    <span class="services__item">Маникюр + однотонное покрытие</span>
                    <span class="services__dots"></span>
                    <span class="services__value">700 ₽</span> 
                </div>

                <div class="services__row">
                    <span class="services__item">Маникюр + покрытие с дизайном</span>
                    <span class="services__dots"></span>
                    <span class="services__value">800 ₽</span> 
                </div>
            </div>
            <div class="services__btn">
                    <a href="https://t.me/vz_ya_ya" target="_blank" class="services__btn-btn"> Записаться на маникюр</a>
            </div>
        </div>
       
    </div>

</template>
<script setup></script>
<style lang="less">
.services {
    min-height: 100vh; 
    display: flex;
    justify-content: center; 
    align-items: center; 
    padding: 20px;    
    margin: 150px 0;
}

.services__wrapper {
    display: flex;
    flex-direction: column; 
    padding: 50px;
    align-items: center;    
    width: 100%;
    max-width: 1000px;
    border-radius: 20px; 
    background-color: @black;
    border: 3px solid @black; 
    box-shadow: 10px 10px 0 0 @white;  
}

.services__title {
    font-family: @font1;
    color: @white;
    text-transform: uppercase;
    margin-bottom: 50px; 
    font-size: 50px;
    font-weight: 500;
}


.services__price-list {
    display: flex;
    flex-direction: column;
    width: 100%;
    margin-bottom: 30px;
}

.services__row {
    display: flex;
    position: relative;
    align-items: baseline;
    padding: 15px 0;

    &::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 0;
        width: 100%;
        height: 1px;
        background-color: rgba(255, 255, 255, 0.2); 
        transition: background-color 0.3s ease; 
    }

    &:hover {

        &::after {
            background-color: @white; 
        }
        
        .services__item {
            transform: translateX(15px);
        }

    }
}


.services__item {
    font-family: @font2;
    font-weight: 400;
    color: @white;
    font-size: 24px;
    transition: transform 0.2s ease;
}


.services__dots {
     flex-grow: 1;
     border-bottom: 2px dotted rgba(255, 255, 255, 0.5);
     margin: 0 30px; 
     position: relative;
     bottom: 4px;
}

.services__value {
    font-family: @font2;
    color: @white;
    font-size: 24px;
    white-space: nowrap;
    font-weight: bold;
    text-transform: uppercase;
    text-shadow: 0 0 8px @pink;
}
.services__btn {
    margin: 30px;
    border: 2px solid @white;
    border-radius: 30px;
    padding: 15px 30px; 
    transition: all 0.3s ease; 
    cursor: pointer;

    &:hover {
        background-color: @pink;
        border-color: @pink; 
        color: @black;       
        

        .services__btn-btn {
            color: @black; 
        }
    }
}

.services__btn-btn {
    font-family: @font2;
    font-size: 25px;
    color: @white;       
    text-decoration: none; 
    display: block;       
    transition: color 0.3s ease;
}
@media (max-width: 768px) {
    .services {
        padding: 15px;
    }

    .services__wrapper {
        padding: 30px 20px; 
        border-radius: 15px;
    }

    .services__title {
        font-size: 28px; 
        margin-bottom: 25px;
    }

    .services__row {
        padding: 12px 0;
        flex-wrap: wrap; 
    }

    .services__item {
        font-size: 16px;
        white-space: normal; 
        flex: 1 1 60%; 
    }

    .services__dots {
        display: none; 
        margin: 0 15px;
    }

    .services__value {
        font-size: 18px;
        flex-shrink: 0; 
        filter: blur(0);
        opacity: 1;
        transform: none;
    }
    
    .services__row:hover {
        .services__item {
            transform: none;
        }
    }
}
</style>