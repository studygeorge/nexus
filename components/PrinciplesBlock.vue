<template>
  <div class="principles-block">
    <h3 class="principles-title">{{ $t('values.title') }}</h3>
    <div class="principles-list">
      <div
        v-for="(value, index) in values"
        :key="value.id"
        class="principle-wrapper animate-on-scroll"
        :style="{ transitionDelay: `${index * 0.1}s` }"
      >
        <div 
          class="principle-card"
          :class="{ 'image-right': index % 2 === 1 }"
        >
          <div v-if="value.image" class="card-image">
            <img :src="value.image" :alt="value.title" />
          </div>
          <div class="card-content">
            <div class="principle-number">{{ String(index + 1).padStart(2, '0') }}</div>
            <h4 class="principle-title-card">{{ value.title }}</h4>
            <p class="principle-description">{{ value.description }}</p>
            <div class="principle-hover-line"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// ИМПОРТИРУЕМ ИЗОБРАЖЕНИЯ
import value1 from './cards/value1.png'
import value2 from './cards/value2.png'
import value3 from './cards/value3.png'
import value4 from './cards/value4.png'
import value5 from './cards/value5.png'

export default {
  name: 'PrinciplesBlock',
  data() {
    return {
      values: [
        {
          id: 1,
          image: value1,
          title: '',
          description: ''
        },
        {
          id: 2,
          image: value2,
          title: '',
          description: ''
        },
        {
          id: 3,
          image: value3,
          title: '',
          description: ''
        },
        {
          id: 4,
          image: value4,
          title: '',
          description: ''
        },
        {
          id: 5,
          image: value5,
          title: '',
          description: ''
        }
      ]
    }
  },
  mounted() {
    // Заполняем тексты после монтирования
    this.values[0].title = this.$t('values.sovereignty.title')
    this.values[0].description = this.$t('values.sovereignty.description')
    
    this.values[1].title = this.$t('values.markets.title')
    this.values[1].description = this.$t('values.markets.description')
    
    this.values[2].title = this.$t('values.legitimation.title')
    this.values[2].description = this.$t('values.legitimation.description')
    
    this.values[3].title = this.$t('values.diversification.title')
    this.values[3].description = this.$t('values.diversification.description')
    
    this.values[4].title = this.$t('values.participation.title')
    this.values[4].description = this.$t('values.participation.description')
  }
}
</script>

<style scoped>
.principles-block {
  margin: 80px 0 40px;
  background: transparent;
}

.principles-title {
  font-size: 2.5rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 60px;
  text-align: center;
  letter-spacing: 0.05em;
  position: relative;
}

.principles-title::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 2px;
  background: linear-gradient(90deg, transparent, #ffd700, transparent);
}

.principles-list {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.principle-wrapper {
  width: 100%;
}

/* СТИЛИ ДЛЯ КАРТОЧЕК */
.principle-card {
  display: flex;
  align-items: center;
  gap: 50px;
  padding: 0;
  border: 1px solid #222222;
  position: relative;
  transition: all 0.4s ease;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(10px);
  overflow: hidden;
}

.principle-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 0;
  height: 100%;
  background: rgba(255, 215, 0, 0.03);
  transition: width 0.4s ease;
  z-index: 0;
}

.principle-card:hover {
  border-color: #ffd700;
  transform: translateX(10px);
  background: rgba(0, 0, 0, 0.85);
}

.principle-card:hover::before {
  width: 100%;
}

.card-image {
  flex: 0 0 45%;
  height: 320px;
  overflow: hidden;
  position: relative;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.5s ease;
  filter: brightness(0.8) contrast(1.1);
}

.principle-card:hover .card-image img {
  transform: scale(1.1);
  filter: brightness(0.9) contrast(1.15);
}

.card-content {
  flex: 1;
  padding: 40px 40px 40px 0;
  position: relative;
}

.principle-number {
  font-size: 4rem;
  font-weight: 400;
  color: #ffd700;
  opacity: 0.2;
  margin-bottom: 15px;
  position: relative;
  z-index: 1;
  line-height: 1;
}

.principle-card:hover .principle-number {
  opacity: 0.35;
}

.principle-title-card {
  font-size: 1.6rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 16px;
  letter-spacing: 0.03em;
  position: relative;
  z-index: 1;
  transition: color 0.3s ease;
}

.principle-card:hover .principle-title-card {
  color: #ffd700;
}

.principle-description {
  font-size: 1rem;
  color: #b8b8b8;
  line-height: 1.7;
  margin: 0;
  font-weight: 400;
  position: relative;
  z-index: 1;
}

.principle-hover-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #ffd700;
  transition: width 0.4s ease;
}

.principle-card:hover .principle-hover-line {
  width: 100%;
}

/* ШАХМАТНЫЙ ПОРЯДОК - изображение справа */
.principle-card.image-right {
  flex-direction: row-reverse;
}

.principle-card.image-right .card-content {
  padding: 40px 0 40px 40px;
}

.animate-on-scroll {
  opacity: 0;
  transform: translateY(50px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

.animate-on-scroll.animate-in {
  opacity: 1;
  transform: translateY(0);
}

/* АДАПТИВНОСТЬ */
@media (max-width: 968px) {
  .principles-block {
    margin: 60px 0 30px;
  }

  .principles-title {
    font-size: 2rem;
    margin-bottom: 40px;
  }

  .principles-list {
    gap: 30px;
  }

  .principle-card {
    flex-direction: column !important;
    gap: 0;
  }

  .card-image {
    flex: 0 0 auto;
    width: 100%;
    height: 250px;
  }

  .card-content {
    padding: 30px 25px !important;
  }

  .principle-number {
    font-size: 3rem;
  }

  .principle-title-card {
    font-size: 1.3rem;
  }

  .principle-description {
    font-size: 0.95rem;
  }
}

@media (max-width: 480px) {
  .principles-block {
    margin: 50px 0 25px;
  }

  .principles-title {
    font-size: 1.7rem;
    margin-bottom: 35px;
  }

  .principles-list {
    gap: 25px;
  }

  .card-image {
    height: 200px;
  }

  .card-content {
    padding: 25px 20px !important;
  }

  .principle-number {
    font-size: 2.5rem;
  }

  .principle-title-card {
    font-size: 1.2rem;
  }
}
</style>