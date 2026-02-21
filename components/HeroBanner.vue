<template>
  <section class="hero-banner">
    <div class="hero-container">
      <div class="hero-content">
        <h1 class="hero-title animate-on-scroll">
          {{ $t('hero.title') }}
        </h1>
        <p class="hero-subtitle animate-on-scroll">
          {{ $t('hero.subtitle') }}
        </p>
        <div class="hero-counters animate-on-scroll">
          <CounterItem 
            :value="110" 
            :label="$t('hero.members')" 
            :prefix="$t('hero.more') + ' '" 
          />
          <CounterItem 
            :value="5" 
            :label="$t('hero.approvalRate')" 
            prefix="<" 
            suffix="%" 
          />
          <CounterItem 
            :value="20" 
            :label="$t('hero.countries')" 
            suffix="+" 
          />
        </div>
        <div class="animate-on-scroll">
          <PrinciplesBlock />
        </div>
        <div class="hero-actions animate-on-scroll">
          <button @click="openModal" class="btn btn-primary">
            {{ $t('hero.applyButton') }}
          </button>
          <button @click="scrollToTools" class="btn btn-secondary">
            {{ $t('hero.exploreTools') }}
          </button>
        </div>
      </div>
    </div>
    
    <div class="hero-gold-accent"></div>
  </section>
</template>

<script>
import CounterItem from './CounterItem.vue'
import PrinciplesBlock from './PrinciplesBlock.vue'

export default {
  name: 'HeroBanner',
  components: {
    CounterItem,
    PrinciplesBlock
  },
  methods: {
    openModal() {
      this.$emit('open-application')
    },
    scrollToTools() {
      const advantageCards = document.querySelector('.advantage-cards')
      if (advantageCards) {
        advantageCards.scrollIntoView({ behavior: 'smooth', block: 'start' })
      }
    }
  }
}
</script>

<style scoped>
/* ... остальные стили остаются без изменений ... */
.hero-banner {
  position: relative;
  min-height: 100vh;
  background: transparent;
  display: flex;
  align-items: center;
  padding: 120px 20px 30px;
  overflow: hidden;
}

.hero-gold-accent {
  position: absolute;
  left: 0;
  top: 50%;
  width: 3px;
  height: 200px;
  background: linear-gradient(180deg, transparent, #ffd700, transparent);
  transform: translateY(-50%);
  opacity: 0.6;
}

.hero-container {
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
  position: relative;
  z-index: 2;
}

.hero-content {
  max-width: 1100px;
  margin: 0 auto;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 30px;
  line-height: 1.3;
  letter-spacing: 0.02em;
}

.hero-subtitle {
  font-size: 1.3rem;
  color: #d4d4d4;
  margin: 0 0 60px;
  line-height: 1.6;
  font-weight: 400;
}

.hero-counters {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
  margin-bottom: 60px;
  padding: 40px 0;
  border-top: 1px solid #333333;
  border-bottom: 1px solid #333333;
  position: relative;
}

.hero-counters::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  width: 60px;
  height: 1px;
  background: #ffd700;
}

.hero-actions {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  margin-top: 60px;
  margin-bottom: 30px;
}

.btn {
  padding: 16px 36px;
  font-size: 1rem;
  font-weight: 400;
  border-radius: 0;
  border: 1px solid #ffffff;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  display: inline-block;
  text-align: center;
  font-family: 'Bodoni Moda', serif;
  background: transparent;
  color: #ffffff;
  letter-spacing: 0.05em;
  position: relative;
  overflow: hidden;
}

.btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: #ffffff;
  transition: left 0.3s ease;
  z-index: -1;
}

.btn:hover::before {
  left: 0;
}

.btn-primary {
  background: #ffffff;
  color: #000000;
  border-color: #ffd700;
}

.btn-primary::before {
  background: #ffd700;
}

.btn-primary:hover {
  color: #000000;
  border-color: #ffd700;
}

.btn-secondary:hover {
  color: #000000;
}

@media (max-width: 768px) {
  .hero-banner {
    padding: 100px 0 30px;
  }

  .hero-container {
    padding: 0 20px;
  }

  .hero-content {
    max-width: 100%;
  }

  .hero-gold-accent {
    width: 2px;
    height: 150px;
  }

  .hero-title {
    font-size: 2rem;
  }

  .hero-subtitle {
    font-size: 1.1rem;
  }

  .hero-counters {
    grid-template-columns: 1fr;
    gap: 30px;
    padding: 30px 0;
  }

  .hero-actions {
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-top: 60px;
    margin-bottom: 30px;
    width: 100%;
  }

  .btn {
    width: 100%;
    padding: 18px 36px;
    display: block;
  }
}
</style>