<template>
  <div class="nexus-news">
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
      <div class="container">
        <h1 class="page-title animate-on-scroll">{{ $t('news.pageTitle') }}</h1>
        <p class="page-subtitle animate-on-scroll">
          {{ $t('news.pageSubtitle') }}
        </p>
      </div>
    </section>

    <section class="news-section">
      <div class="container">
        <div class="news-grid">
          <article 
            v-for="(item, index) in newsItems" 
            :key="index"
            class="news-card animate-on-scroll"
            :class="`category-${item}`"
          >
            <div class="news-category">
              <span class="category-label">{{ $t(`news.categories.${item}`) }}</span>
            </div>
            <div class="news-content">
              <h2 class="news-title">{{ $t(`news.items.item${index + 1}.title`) }}</h2>
              <p class="news-description">{{ $t(`news.items.item${index + 1}.description`) }}</p>
            </div>
            <div class="news-footer">
              <span class="news-date">{{ $t(`news.items.item${index + 1}.date`) }}</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2 class="cta-title animate-on-scroll">{{ $t('news.cta.title') }}</h2>
        <p class="cta-text animate-on-scroll">
          {{ $t('news.cta.text') }}
        </p>
        <button class="cta-button animate-on-scroll" @click="openModal">
          {{ $t('news.cta.button') }}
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
  name: 'NexusNews',
  components: {
    NexusHeader,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false,
      newsItems: ['event', 'infrastructure', 'workshop', 'analytics', 'summit']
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

.nexus-news {
  min-height: 100vh;
  background: transparent;
  color: #fff;
  padding-top: 30px;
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

.hero-section {
  min-height: auto;
  display: flex;
  align-items: center;
  padding: 100px 0 30px;
  position: relative;
  text-align: center;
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

.news-section {
  padding: 40px 0;
}

.news-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
  gap: 30px;
}

.news-card {
  display: flex;
  flex-direction: column;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.news-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 100%;
  background: #ffd700;
  transform: scaleY(0);
  transform-origin: top;
  transition: transform 0.3s ease;
}

.news-card:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateY(-5px);
}

.news-card:hover::before {
  transform: scaleY(1);
}

.news-category {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 18px 25px;
  background: rgba(0, 0, 0, 0.3);
  border-bottom: 1px solid #333;
}

.category-label {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #ffd700;
}

.news-content {
  flex: 1;
  padding: 30px 25px;
}

.news-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.3rem;
  color: #ffd700;
  margin: 0 0 15px;
  font-weight: 400;
  line-height: 1.4;
}

.news-description {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
}

.news-footer {
  padding: 18px 25px;
  border-top: 1px solid #333;
  background: rgba(0, 0, 0, 0.2);
}

.news-date {
  font-size: 0.85rem;
  color: #999;
  font-style: italic;
}

.cta-section {
  text-align: center;
  padding: 60px 0;
}

.cta-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2.5rem;
  color: #ffd700;
  margin: 0 0 15px;
  line-height: 1.3;
  font-weight: 400;
}

.cta-text {
  font-size: 1.1rem;
  color: #ccc;
  max-width: 700px;
  margin: 0 auto 35px;
  line-height: 1.7;
}

.cta-button {
  padding: 16px 36px;
  background: #ffffff;
  border: 1px solid #ffd700;
  color: #000000;
  font-size: 1rem;
  font-weight: 400;
  letter-spacing: 0.05em;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  font-family: 'Bodoni Moda', serif;
}

.cta-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: #ffd700;
  transition: left 0.3s ease;
  z-index: -1;
}

.cta-button:hover::before {
  left: 0;
}

.cta-button:hover {
  border-color: #ffd700;
}

@media (max-width: 968px) {
  .news-grid {
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  }
}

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
    padding: 80px 0 30px;
  }

  .page-title {
    font-size: 2rem;
    margin-bottom: 15px;
  }

  .page-subtitle {
    font-size: 1.1rem;
  }

  .news-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .news-category {
    padding: 15px 20px;
  }

  .news-content {
    padding: 25px 20px;
  }

  .news-title {
    font-size: 1.2rem;
  }

  .news-footer {
    padding: 15px 20px;
  }

  .cta-title {
    font-size: 1.8rem;
  }

  .cta-section {
    padding: 40px 0;
  }
}

@media (max-width: 480px) {
  section {
    padding: 25px 0;
  }

  .hero-section {
    padding: 70px 0 25px;
  }

  .page-title {
    font-size: 1.75rem;
  }

  .news-category {
    padding: 12px 18px;
  }

  .news-content {
    padding: 22px 18px;
  }

  .news-title {
    font-size: 1.1rem;
  }

  .news-description {
    font-size: 0.95rem;
  }

  .news-footer {
    padding: 12px 18px;
  }

  .cta-title {
    font-size: 1.6rem;
  }
}
</style>