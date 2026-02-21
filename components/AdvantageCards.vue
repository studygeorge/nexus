<template>
  <section class="advantage-cards">
    <div class="container">
      <div class="section-header animate-on-scroll">
        <h2 class="section-title">{{ $t('tools.title') }}</h2>
        <div class="title-underline"></div>
      </div>
      
      <div class="cards-grid">
        <div
          v-for="(tool, index) in tools"
          :key="tool.id"
          class="advantage-card animate-on-scroll"
          :style="{ transitionDelay: `${index * 0.15}s` }"
        >
          <div class="card-number">{{ String(index + 1).padStart(2, '0') }}</div>
          <div class="card-content">
            <h3 class="card-title">{{ tool.title }}</h3>
            <p class="card-description">{{ tool.description }}</p>
          </div>
          <div class="card-corner card-corner-tl"></div>
          <div class="card-corner card-corner-br"></div>
          <div class="card-shine"></div>
        </div>
      </div>
      
      <div class="cta-block animate-on-scroll">
        <div class="cta-line"></div>
        <p class="cta-text">{{ $t('tools.ctaText') }}</p>
        <button @click="openModal" class="btn-cta">
          <span class="btn-text">{{ $t('tools.ctaButton') }}</span>
          <span class="btn-arrow">→</span>
        </button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AdvantageCards',
  computed: {
    tools() {
      return [
        {
          id: 1,
          title: this.$t('tools.venture.title'),
          description: this.$t('tools.venture.description')
        },
        {
          id: 2,
          title: this.$t('tools.audit.title'),
          description: this.$t('tools.audit.description')
        },
        {
          id: 3,
          title: this.$t('tools.rotation.title'),
          description: this.$t('tools.rotation.description')
        },
        {
          id: 4,
          title: this.$t('tools.analytics.title'),
          description: this.$t('tools.analytics.description')
        }
      ]
    }
  },
  methods: {
    openModal() {
      this.$emit('open-application')
    }
  }
}
</script>

<style scoped>
.advantage-cards {
  padding: 0;
  background: transparent;
  position: relative;
}

.advantage-cards .container {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
  padding: 30px 20px 10px !important;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
  position: relative;
}

.section-title {
  font-size: 2.8rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 20px;
  letter-spacing: 0.05em;
  position: relative;
  display: inline-block;
}

.title-underline {
  width: 100px;
  height: 2px;
  background: linear-gradient(90deg, transparent, #ffd700, transparent);
  margin: 0 auto;
  position: relative;
}

.title-underline::after {
  content: '';
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  width: 6px;
  height: 6px;
  background: #ffd700;
  border-radius: 50%;
  top: -2px;
  animation: pulse 2s ease-in-out infinite;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 40px;
  margin-bottom: 60px;
}

.advantage-card {
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(10px);
  padding: 45px 35px;
  position: relative;
  border: 1px solid #1a1a1a;
  transition: all 0.5s ease;
  overflow: hidden;
}

.advantage-card::before {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, transparent, #ffd700, transparent);
  opacity: 0;
  transition: opacity 0.5s ease;
  z-index: -1;
}

.advantage-card:hover {
  transform: translateY(-10px);
  border-color: #ffd700;
  background: rgba(0, 0, 0, 0.85);
}

.advantage-card:hover::before {
  opacity: 0.1;
}

.card-number {
  font-size: 4rem;
  font-weight: 400;
  color: #ffd700;
  opacity: 0.1;
  position: absolute;
  top: 20px;
  right: 30px;
  transition: all 0.5s ease;
}

.advantage-card:hover .card-number {
  opacity: 0.3;
  transform: scale(1.1);
}

.card-content {
  position: relative;
  z-index: 1;
}

.card-title {
  font-size: 1.4rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 20px;
  letter-spacing: 0.03em;
  transition: color 0.3s ease;
}

.advantage-card:hover .card-title {
  color: #ffd700;
}

.card-description {
  font-size: 1rem;
  color: #b8b8b8;
  line-height: 1.8;
  margin: 0;
  font-weight: 400;
}

.card-corner {
  position: absolute;
  width: 20px;
  height: 20px;
  opacity: 0;
  transition: all 0.5s ease;
}

.card-corner-tl {
  top: -1px;
  left: -1px;
  border-top: 2px solid #ffd700;
  border-left: 2px solid #ffd700;
}

.card-corner-br {
  bottom: -1px;
  right: -1px;
  border-bottom: 2px solid #ffd700;
  border-right: 2px solid #ffd700;
}

.advantage-card:hover .card-corner {
  opacity: 1;
}

.card-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 50%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 215, 0, 0.1), transparent);
  transition: left 0.8s ease;
}

.advantage-card:hover .card-shine {
  left: 100%;
}

.cta-block {
  text-align: center;
  padding: 50px 0 10px;
  position: relative;
}

.cta-line {
  width: 100%;
  height: 1px;
  background: linear-gradient(90deg, transparent, #333333, transparent);
  margin-bottom: 40px;
  position: relative;
}

.cta-line::after {
  content: '';
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 8px;
  height: 8px;
  background: #ffd700;
  border-radius: 50%;
}

.cta-text {
  font-size: 1.3rem;
  color: #d4d4d4;
  margin: 0 0 40px;
  font-weight: 400;
  max-width: 700px;
  margin-left: auto;
  margin-right: auto;
}

.btn-cta {
  padding: 18px 45px;
  font-size: 1.05rem;
  font-weight: 400;
  border-radius: 0;
  border: 1px solid #ffffff;
  cursor: pointer;
  transition: all 0.4s ease;
  background: #ffffff;
  color: #000000;
  font-family: 'Bodoni Moda', serif;
  letter-spacing: 0.05em;
  position: relative;
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  gap: 15px;
}

.btn-cta::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  background: #ffd700;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: width 0.6s ease, height 0.6s ease;
  z-index: 0;
}

.btn-cta:hover::before {
  width: 300%;
  height: 300%;
}

.btn-text,
.btn-arrow {
  position: relative;
  z-index: 1;
  transition: transform 0.3s ease;
}

.btn-arrow {
  font-size: 1.3rem;
  transition: transform 0.3s ease;
}

.btn-cta:hover .btn-arrow {
  transform: translateX(5px);
}

.btn-cta:hover {
  border-color: #ffd700;
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(255, 215, 0, 0.3);
}

@media (max-width: 768px) {
  .advantage-cards {
    padding: 0;
  }

  .advantage-cards .container {
    padding: 0 20px 10px !important;
  }

  .section-title {
    font-size: 2rem;
  }

  .section-header {
    margin-bottom: 40px;
  }

  .cards-grid {
    grid-template-columns: 1fr;
    gap: 30px;
    margin-bottom: 40px;
  }

  .advantage-card {
    padding: 35px 25px;
  }

  .card-number {
    font-size: 3rem;
    top: 15px;
    right: 20px;
  }

  .card-title {
    font-size: 1.2rem;
  }

  .cta-block {
    padding: 40px 0 10px;
  }

  .cta-text {
    font-size: 1.1rem;
  }

  .btn-cta {
    width: 100%;
    justify-content: center;
  }
}
</style>