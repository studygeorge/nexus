<template>
  <div class="nexus-contacts">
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
        <h1 class="page-title animate-on-scroll">{{ $t('contacts.pageTitle') }}</h1>
        <p class="page-subtitle animate-on-scroll">
          {{ $t('contacts.pageSubtitle') }}
        </p>
      </div>
    </section>

    <section class="instruction-section">
      <div class="container">
        <div class="instruction-content animate-on-scroll">
          <h2 class="instruction-title">{{ $t('contacts.instruction.title') }}</h2>
          <p class="instruction-text">
            {{ $t('contacts.instruction.text') }}
          </p>
          <button class="instruction-button" @click="openModal">
            {{ $t('contacts.instruction.button') }}
          </button>
        </div>
      </div>
    </section>

    <section class="info-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('contacts.info.title') }}</h2>
          <p class="section-subtitle">
            {{ $t('contacts.info.subtitle') }}
          </p>
        </div>
        <div class="contacts-grid">
          <div class="contact-card animate-on-scroll">
            <h3 class="contact-title">{{ $t('contacts.info.address.title') }}</h3>
            <p class="contact-text" v-html="$t('contacts.info.address.text')"></p>
          </div>

          <div class="contact-card animate-on-scroll">
            <h3 class="contact-title">{{ $t('contacts.info.email.title') }}</h3>
            <p class="contact-text">
              <a :href="`mailto:${$t('contacts.info.email.text')}`" class="contact-link">
                {{ $t('contacts.info.email.text') }}
              </a>
            </p>
            <p class="contact-note">
              {{ $t('contacts.info.email.note') }}
            </p>
          </div>

          <div class="contact-card animate-on-scroll">
            <h3 class="contact-title">{{ $t('contacts.info.phone.title') }}</h3>
            <p class="contact-text">
              <a :href="`tel:${$t('contacts.info.phone.text').replace(/\s/g, '')}`" class="contact-link">
                {{ $t('contacts.info.phone.text') }}
              </a>
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="confidentiality-section">
      <div class="container">
        <div class="confidentiality-content">
          <h2 class="confidentiality-title animate-on-scroll">{{ $t('contacts.confidentiality.title') }}</h2>
          <p class="confidentiality-text animate-on-scroll">
            {{ $t('contacts.confidentiality.text') }}
          </p>
          <div class="confidentiality-features">
            <div class="feature-item animate-on-scroll">
              <span class="feature-icon">✓</span>
              <span class="feature-text">{{ $t('contacts.confidentiality.features.feature1') }}</span>
            </div>
            <div class="feature-item animate-on-scroll">
              <span class="feature-icon">✓</span>
              <span class="feature-text">{{ $t('contacts.confidentiality.features.feature2') }}</span>
            </div>
            <div class="feature-item animate-on-scroll">
              <span class="feature-icon">✓</span>
              <span class="feature-text">{{ $t('contacts.confidentiality.features.feature3') }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="map-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('contacts.map.title') }}</h2>
        </div>
        <div class="map-container">
          <div id="yandex-map" class="yandex-map animate-on-scroll"></div>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2 class="cta-title animate-on-scroll">{{ $t('contacts.cta.title') }}</h2>
        <p class="cta-text animate-on-scroll">
          {{ $t('contacts.cta.text') }}
        </p>
        <button class="cta-button animate-on-scroll" @click="openModal">
          {{ $t('contacts.cta.button') }}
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
  name: 'NexusContacts',
  components: {
    NexusHeader,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false,
      map: null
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
    },
    loadYandexMap() {
      if (window.ymaps) {
        this.initYandexMap()
      } else {
        const script = document.createElement('script')
        script.src = 'https://api-maps.yandex.ru/2.1/?apikey=YOUR_API_KEY&lang=ru_RU'
        script.async = true
        script.onload = () => {
          window.ymaps.ready(() => {
            this.initYandexMap()
          })
        }
        document.head.appendChild(script)
      }
    },
    initYandexMap() {
      if (!window.ymaps || this.map) return

      const coordinates = [53.904541, 27.561523]

      this.map = new window.ymaps.Map('yandex-map', {
        center: coordinates,
        zoom: 16,
        controls: ['zoomControl', 'fullscreenControl']
      })

      const placemark = new window.ymaps.Placemark(
        coordinates,
        {
          balloonContentHeader: 'Международная ассоциация «Нексус»',
          balloonContentBody: 'ул. Некрасова, 77<br>220004, Минск, Беларусь',
          balloonContentFooter: '<a href="tel:+79951530735">+7 995 153 07 35</a>',
          hintContent: 'Штаб-квартира «Нексус»'
        },
        {
          preset: 'islands#goldIcon',
          iconColor: '#ffd700'
        }
      )

      this.map.geoObjects.add(placemark)
      this.map.behaviors.disable('scrollZoom')
    }
  },
  mounted() {
    document.documentElement.style.backgroundColor = '#000000'
    document.body.style.backgroundColor = '#000000'
    this.initScrollAnimations()
    
    this.$nextTick(() => {
      setTimeout(() => {
        this.loadYandexMap()
      }, 500)
    })
  },
  beforeUnmount() {
    document.documentElement.style.backgroundColor = ''
    document.body.style.backgroundColor = ''
    
    if (this.map) {
      this.map.destroy()
      this.map = null
    }
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Bodoni+Moda:wght@400;500;600;700&display=swap');

.nexus-contacts {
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

.instruction-section {
  padding: 30px 0;
}

.instruction-content {
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
  padding: 50px 40px;
  border: 2px solid #ffd700;
  background: linear-gradient(135deg, rgba(255, 215, 0, 0.05) 0%, rgba(255, 215, 0, 0.02) 100%);
  position: relative;
}

.instruction-content::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, #ffd700 0%, transparent 100%);
}

.instruction-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2rem;
  color: #ffd700;
  margin: 0 0 20px;
  font-weight: 400;
}

.instruction-text {
  font-size: 1.05rem;
  line-height: 1.8;
  color: #d4d4d4;
  margin-bottom: 30px;
  font-weight: 400;
}

.instruction-button {
  padding: 14px 40px;
  background: #ffd700;
  border: none;
  color: #000;
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'Bodoni Moda', serif;
}

.instruction-button:hover {
  background: #ffed4e;
  transform: scale(1.05);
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

.contacts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 35px;
  max-width: 1100px;
  margin: 0 auto;
}

.contact-card {
  padding: 40px 35px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  text-align: center;
  transition: all 0.3s ease;
  position: relative;
}

.contact-card::before {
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

.contact-card:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateY(-5px);
}

.contact-card:hover::before {
  opacity: 1;
}

.contact-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.4rem;
  color: #ffd700;
  margin: 0 0 15px;
  font-weight: 400;
}

.contact-text {
  font-size: 1.05rem;
  line-height: 1.7;
  color: #d4d4d4;
  margin: 0;
}

.contact-link {
  color: #ffd700;
  text-decoration: none;
  transition: all 0.3s ease;
  border-bottom: 1px solid transparent;
}

.contact-link:hover {
  border-bottom-color: #ffd700;
}

.contact-note {
  font-size: 0.85rem;
  color: #999;
  margin-top: 12px;
  font-style: italic;
}

.confidentiality-section {
  padding: 40px 0;
}

.confidentiality-content {
  max-width: 1000px;
  margin: 0 auto;
  text-align: center;
}

.confidentiality-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2.5rem;
  color: #ffd700;
  margin: 0 0 25px;
  font-weight: 400;
  line-height: 1.3;
}

.confidentiality-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #d4d4d4;
  margin-bottom: 40px;
  font-weight: 400;
}

.confidentiality-features {
  display: flex;
  flex-direction: column;
  gap: 18px;
  max-width: 700px;
  margin: 0 auto;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 18px;
  padding: 18px 25px;
  background: rgba(255, 215, 0, 0.05);
  border: 1px solid #333;
  border-left: 4px solid #ffd700;
  transition: all 0.3s ease;
}

.feature-item:hover {
  background: rgba(255, 215, 0, 0.08);
  transform: translateX(10px);
}

.feature-icon {
  color: #ffd700;
  font-size: 20px;
  font-weight: 700;
  flex-shrink: 0;
}

.feature-text {
  font-size: 1rem;
  color: #d4d4d4;
  text-align: left;
}

.map-section {
  padding: 40px 0;
}

.map-container {
  max-width: 1200px;
  margin: 0 auto;
}

.yandex-map {
  width: 100%;
  height: 500px;
  border: 2px solid #333;
  border-radius: 0;
  position: relative;
  overflow: hidden;
}

.yandex-map::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, #ffd700 0%, transparent 100%);
  pointer-events: none;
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

:deep(.ymaps-2-1-79-controls__control) {
  background: rgba(0, 0, 0, 0.8) !important;
  border: 1px solid #ffd700 !important;
}

:deep(.ymaps-2-1-79-controls-button__text) {
  color: #ffd700 !important;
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

  .instruction-content {
    padding: 35px 28px;
  }

  .instruction-title {
    font-size: 1.6rem;
  }

  .contacts-grid {
    grid-template-columns: 1fr;
  }

  .confidentiality-title {
    font-size: 1.8rem;
  }

  .feature-item {
    padding: 15px 20px;
  }

  .yandex-map {
    height: 400px;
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

  .instruction-content {
    padding: 28px 20px;
  }

  .instruction-title {
    font-size: 1.4rem;
  }

  .contact-card {
    padding: 35px 28px;
  }

  .confidentiality-title {
    font-size: 1.6rem;
  }

  .feature-item {
    padding: 12px 18px;
    flex-direction: column;
    text-align: center;
  }

  .yandex-map {
    height: 350px;
  }

  .cta-title {
    font-size: 1.6rem;
  }
}
</style>