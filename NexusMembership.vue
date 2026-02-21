<template>
  <div class="nexus-membership">
    <div class="background-image"></div>
    <div class="background-overlay"></div>
    
    <div class="decorative-elements">
      <div class="gold-line gold-line-1"></div>
      <div class="gold-line gold-line-2"></div>
      <div class="gold-dot gold-dot-1"></div>
      <div class="gold-dot gold-dot-2"></div>
      <div class="gold-dot gold-dot-3"></div>
    </div>

    <NexusHeader @open-form="openModal" />

    <section class="hero-section">
      <div class="hero-image-container animate-on-scroll">
        <img 
          src="./components/membership-hero.png" 
          alt="Membership" 
          class="hero-image"
        />
        <div class="hero-overlay"></div>
      </div>
      <div class="container hero-content">
        <h1 class="page-title animate-on-scroll">{{ $t('membershipPage.pageTitle') }}</h1>
        <p class="page-subtitle animate-on-scroll">
          {{ $t('membershipPage.pageSubtitle') }}
        </p>
      </div>
    </section>

    <section class="benefits-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('membershipPage.benefits.title') }}</h2>
          <p class="section-subtitle">
            {{ $t('membershipPage.benefits.subtitle') }}
          </p>
        </div>
        <div class="benefits-grid">
          <div 
            v-for="index in 4" 
            :key="index"
            class="benefit-card animate-on-scroll"
          >
            <h3 class="benefit-title">{{ $t(`membershipPage.benefits.benefit${index}.title`) }}</h3>
            <p class="benefit-text">{{ $t(`membershipPage.benefits.benefit${index}.text`) }}</p>
          </div>
        </div>
      </div>
    </section>

    <section class="filter-section">
      <div class="container">
        <div class="filter-content animate-on-scroll">
          <h2 class="filter-title">{{ $t('membershipPage.filter.title') }}</h2>
          <ul class="filter-list">
            <li 
              v-for="index in 4" 
              :key="index"
              class="filter-item"
            >
              <span class="filter-icon">✕</span>
              <span class="filter-text">{{ $t(`membershipPage.filter.item${index}`) }}</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <section class="process-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('membershipPage.process.title') }}</h2>
          <p class="section-subtitle">
            {{ $t('membershipPage.process.subtitle') }}
          </p>
        </div>
        <div class="process-steps">
          <div 
            v-for="index in 5" 
            :key="index"
            class="step-card animate-on-scroll"
          >
            <div class="step-number">{{ index }}</div>
            <div class="step-content">
              <h3 class="step-title">{{ $t(`membershipPage.process.step${index}.title`) }}</h3>
              <p class="step-description">{{ $t(`membershipPage.process.step${index}.description`) }}</p>
            </div>
          </div>
        </div>
        <div class="process-note animate-on-scroll">
          <p class="note-text">
            <strong>{{ $t('membershipPage.process.noteLabel') }}</strong> {{ $t('membershipPage.process.noteText') }}
          </p>
        </div>
      </div>
    </section>

    <section class="faq-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('membershipPage.faq.title') }}</h2>
        </div>
        <div class="faq-list">
          <div 
            v-for="index in 7" 
            :key="index"
            class="faq-item"
            :class="{ 'active': faqs[index - 1] }"
          >
            <div class="faq-question" @click="toggleFaq(index - 1)">
              <h3 class="question-text">{{ $t(`membershipPage.faq.faq${index}.question`) }}</h3>
              <span class="faq-toggle">{{ faqs[index - 1] ? '−' : '+' }}</span>
            </div>
            <div v-show="faqs[index - 1]" class="faq-answer">
              <p class="answer-text">{{ $t(`membershipPage.faq.faq${index}.answer`) }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2 class="cta-title animate-on-scroll">{{ $t('membershipPage.cta.title') }}</h2>
        <button class="cta-button animate-on-scroll" @click="openModal">
          {{ $t('membershipPage.cta.button') }}
        </button>
      </div>
    </section>

    <ApplicationModal 
      :is-open="isModalOpen" 
      @close="closeModal" 
      @submit="handleSubmit"
    />
  </div>
</template>

<script>
import NexusHeader from './components/NexusHeader.vue'
import ApplicationModal from './components/ApplicationModal.vue'

export default {
  name: 'NexusMembership',
  components: {
    NexusHeader,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false,
      faqs: [false, false, false, false, false, false, false]
    }
  },
  methods: {
    openModal() {
      this.isModalOpen = true
    },
    closeModal() {
      this.isModalOpen = false
    },
    handleSubmit(formData) {
      console.log('Application submitted:', formData)
    },
    toggleFaq(index) {
      this.faqs[index] = !this.faqs[index]
    },
    initScrollAnimations() {
      const observerOptions = {
        threshold: 0.1,
        rootMargin: '0px 0px -100px 0px'
      }

      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('animate-in')
          }
        })
      }, observerOptions)

      this.$nextTick(() => {
        const elements = document.querySelectorAll('.animate-on-scroll')
        elements.forEach(el => observer.observe(el))
      })
    }
  },
  mounted() {
    document.documentElement.style.backgroundColor = '#000000'
    document.body.style.backgroundColor = '#000000'
    this.initScrollAnimations()
  },
  beforeUnmount() {
    document.documentElement.style.backgroundColor = ''
    document.body.style.backgroundColor = ''
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Bodoni+Moda:wght@400;500;600;700&display=swap');

.nexus-membership {
  min-height: 100vh;
  background: transparent;
  color: #fff;
  padding-top: 80px;
  padding-bottom: 80px;
  width: 100%;
  overflow-x: hidden;
  position: relative;
}

.background-image {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('./components/nexus.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  z-index: 0;
  pointer-events: none;
  filter: blur(8px) brightness(0.4);
}

.background-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  z-index: 1;
  pointer-events: none;
}

.decorative-elements {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.gold-line {
  position: absolute;
  background: linear-gradient(90deg, transparent, #ffd700, transparent);
  height: 1px;
  opacity: 0.3;
}

.gold-line-1 {
  width: 30%;
  top: 20%;
  left: 0;
  animation: slideRight 15s ease-in-out infinite;
}

.gold-line-2 {
  width: 25%;
  top: 60%;
  right: 0;
  animation: slideLeft 12s ease-in-out infinite;
}

.gold-dot {
  position: absolute;
  width: 4px;
  height: 4px;
  background: #ffd700;
  border-radius: 50%;
  opacity: 0.5;
  animation: pulse 3s ease-in-out infinite;
}

.gold-dot-1 {
  top: 15%;
  left: 10%;
  animation-delay: 0s;
}

.gold-dot-2 {
  top: 45%;
  right: 15%;
  animation-delay: 1s;
}

.gold-dot-3 {
  bottom: 25%;
  left: 20%;
  animation-delay: 2s;
}

@keyframes slideRight {
  0%, 100% { transform: translateX(-100%); }
  50% { transform: translateX(400%); }
}

@keyframes slideLeft {
  0%, 100% { transform: translateX(100%); }
  50% { transform: translateX(-400%); }
}

@keyframes pulse {
  0%, 100% { opacity: 0.3; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.5); }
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

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 40px;
  position: relative;
  z-index: 2;
}

section {
  padding: 40px 0;
  position: relative;
  z-index: 2;
}

/* НОВЫЕ СТИЛИ ДЛЯ HERO-СЕКЦИИ С ИЗОБРАЖЕНИЕМ */
.hero-section {
  min-height: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 50px 0 30px;
  position: relative;
  text-align: center;
  gap: 40px;
}

.hero-image-container {
  width: 100%;
  max-width: 1200px;
  height: 400px;
  position: relative;
  overflow: hidden;
  border: 2px solid #ffd700;
  box-shadow: 0 10px 40px rgba(255, 215, 0, 0.2);
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
  filter: brightness(0.85) contrast(1.1);
  transition: all 0.5s ease;
}

.hero-image-container:hover .hero-image {
  filter: brightness(1) contrast(1.15);
  transform: scale(1.05);
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    180deg,
    rgba(0, 0, 0, 0.1) 0%,
    rgba(0, 0, 0, 0.3) 100%
  );
  pointer-events: none;
}

.hero-content {
  z-index: 3;
}

.page-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 3.5rem;
  font-weight: 400;
  margin: 0 auto 20px;
  letter-spacing: 0.02em;
  color: #ffffff;
  line-height: 1.3;
  max-width: 900px;
}

.page-subtitle {
  font-size: 1.3rem;
  color: #d4d4d4;
  max-width: 900px;
  margin: 0 auto;
  line-height: 1.6;
  font-weight: 400;
}

.section-header {
  text-align: center;
  margin-bottom: 40px;
  padding-bottom: 20px;
  border-bottom: 1px solid #333;
  position: relative;
}

.section-header::before {
  content: '';
  position: absolute;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  width: 60px;
  height: 1px;
  background: #ffd700;
}

.section-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2.5rem;
  font-weight: 400;
  color: #ffd700;
  margin: 0 0 15px;
  line-height: 1.2;
  letter-spacing: 0.02em;
}

.section-subtitle {
  font-size: 1.05rem;
  color: #999;
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.6;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 35px;
}

.benefit-card {
  padding: 40px 35px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  transition: all 0.3s ease;
  position: relative;
}

.benefit-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, #ffd700 0%, transparent 100%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.benefit-card:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateY(-5px);
}

.benefit-card:hover::before {
  opacity: 1;
}

.benefit-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.3rem;
  color: #ffd700;
  margin: 0 0 15px;
  font-weight: 400;
  line-height: 1.3;
}

.benefit-text {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
}

.filter-section {
  padding: 30px 0;
}

.filter-content {
  max-width: 900px;
  margin: 0 auto;
  padding: 50px 40px;
  border: 2px solid #8b0000;
  background: rgba(0, 0, 0, 0.5);
}

.filter-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.8rem;
  color: #ff6b6b;
  margin: 0 0 30px;
  text-align: center;
  font-weight: 400;
}

.filter-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.filter-item {
  display: flex;
  align-items: flex-start;
  gap: 18px;
  padding: 18px 0;
  border-bottom: 1px solid rgba(139, 0, 0, 0.3);
}

.filter-item:last-child {
  border-bottom: none;
}

.filter-icon {
  color: #ff6b6b;
  font-size: 20px;
  font-weight: 700;
  flex-shrink: 0;
}

.filter-text {
  font-size: 1rem;
  line-height: 1.6;
  color: #ddd;
}

.process-steps {
  max-width: 1000px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.step-card {
  display: flex;
  gap: 25px;
  padding: 35px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  transition: all 0.3s ease;
}

.step-card:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateX(10px);
}

.step-number {
  flex-shrink: 0;
  width: 55px;
  height: 55px;
  background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
  color: #000;
  font-family: 'Bodoni Moda', serif;
  font-size: 1.6rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.step-content {
  flex: 1;
}

.step-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.3rem;
  color: #ffd700;
  margin: 0 0 12px;
  font-weight: 400;
}

.step-description {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
}

.process-note {
  max-width: 1000px;
  margin: 40px auto 0;
  padding: 25px 35px;
  background: rgba(255, 215, 0, 0.05);
  border: 1px solid #333;
  border-left: 4px solid #ffd700;
}

.note-text {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
}

.note-text strong {
  color: #ffd700;
}

.faq-list {
  max-width: 1000px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.faq-item {
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  transition: all 0.3s ease;
}

.faq-item:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
}

.faq-item.active {
  border-color: #ffd700;
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 28px;
  gap: 18px;
  cursor: pointer;
  user-select: none;
}

.question-text {
  font-size: 1.05rem;
  color: #fff;
  margin: 0;
  font-weight: 400;
  flex: 1;
}

.faq-toggle {
  font-size: 28px;
  color: #ffd700;
  font-weight: 300;
  line-height: 1;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.faq-answer {
  padding: 0 28px 25px;
}

.answer-text {
  font-size: 1rem;
  line-height: 1.8;
  color: #ccc;
  margin: 0;
}

.cta-section {
  text-align: center;
  padding: 60px 0 80px;
  position: relative;
  z-index: 3;
}

.cta-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2.5rem;
  color: #ffd700;
  margin: 0 0 35px;
  line-height: 1.3;
  font-weight: 400;
}

.cta-button {
  padding: 16px 40px;
  background: #ffd700;
  border: 2px solid #ffd700;
  color: #000000;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  font-family: 'Bodoni Moda', serif;
  z-index: 10;
}

.cta-button:hover {
  background: #ffed4e;
  border-color: #ffed4e;
  transform: scale(1.05);
  box-shadow: 0 0 20px rgba(255, 215, 0, 0.5);
}

/* АДАПТИВНОСТЬ */
@media (max-width: 768px) {
  .background-image {
    background-attachment: scroll;
    background-size: cover;
    background-position: center center;
    filter: blur(6px) brightness(0.4);
  }

  .decorative-elements {
    display: none;
  }

  .container {
    padding: 0 20px;
  }

  section {
    padding: 30px 0;
  }

  .hero-section {
    padding: 50px 0 30px;
    gap: 30px;
  }

  .hero-image-container {
    height: 280px;
    max-width: 100%;
  }

  .page-title {
    font-size: 2rem;
    margin-bottom: 15px;
  }

  .page-subtitle {
    font-size: 1.1rem;
  }

  .section-title {
    font-size: 1.8rem;
  }

  .section-subtitle {
    font-size: 1rem;
  }

  .section-header {
    margin-bottom: 30px;
    padding-bottom: 15px;
  }

  .benefits-grid {
    grid-template-columns: 1fr;
  }

  .filter-content {
    padding: 35px 28px;
  }

  .filter-title {
    font-size: 1.5rem;
  }

  .step-card {
    flex-direction: column;
    padding: 28px 22px;
  }

  .step-number {
    width: 48px;
    height: 48px;
    font-size: 1.4rem;
  }

  .faq-question {
    padding: 18px 22px;
  }

  .question-text {
    font-size: 1rem;
  }

  .faq-answer {
    padding: 0 22px 22px;
  }

  .cta-title {
    font-size: 1.8rem;
  }

  .cta-section {
    padding: 40px 0 60px;
  }
}

@media (max-width: 480px) {
  section {
    padding: 25px 0;
  }

  .hero-section {
    padding: 40px 0 25px;
  }

  .hero-image-container {
    height: 220px;
  }

  .page-title {
    font-size: 1.75rem;
  }

  .filter-content {
    padding: 28px 20px;
  }

  .filter-title {
    font-size: 1.4rem;
  }

  .step-card {
    padding: 25px 18px;
  }

  .process-note {
    padding: 22px 20px;
  }

  .faq-question {
    padding: 15px 18px;
  }

  .faq-answer {
    padding: 0 18px 20px;
  }

  .cta-title {
    font-size: 1.6rem;
  }

  .cta-section {
    padding: 35px 0 60px;
  }
}
</style>