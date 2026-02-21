<template>
  <div class="nexus-about">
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
        <h1 class="page-title animate-on-scroll">{{ $t('about.pageTitle') }}</h1>
        <p class="page-subtitle animate-on-scroll">
          {{ $t('about.pageSubtitle') }}
        </p>
      </div>
    </section>

    <section class="mission-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.mission.title') }}</h2>
        </div>
        <div class="mission-content animate-on-scroll">
          <p class="mission-text">
            {{ $t('about.mission.text') }}
          </p>
        </div>
      </div>
    </section>

    <section class="leadership-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.leadership.title') }}</h2>
        </div>
        <div class="leader-card animate-on-scroll">
          <div class="leader-photo-container">
            <img 
              src="./components/chairman.png" 
              alt="Олег Евгеньевич Никитин" 
              class="leader-photo"
            />
          </div>
          <div class="leader-info">
            <h3 class="leader-name">{{ $t('about.leadership.name') }}</h3>
            <p class="leader-position">{{ $t('about.leadership.position') }}</p>
            <p class="leader-bio">
              {{ $t('about.leadership.bio') }}
            </p>
            <blockquote class="leader-quote">
              {{ $t('about.leadership.quote') }}
            </blockquote>
            <p class="leader-achievement">
              {{ $t('about.leadership.achievement') }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="history-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.history.title') }}</h2>
        </div>
        <div class="timeline">
          <div 
            v-for="index in 8" 
            :key="index"
            class="timeline-item animate-on-scroll"
          >
            <div class="timeline-marker"></div>
            <div class="timeline-content">
              <h3 class="timeline-title">{{ $t(`about.history.event${index}.title`) }}</h3>
              <p class="timeline-description">{{ $t(`about.history.event${index}.description`) }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="geography-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.geography.title') }}</h2>
        </div>
        
        <!-- КАРТА МИРА -->
        <div class="world-map-container animate-on-scroll">
          <img 
            src="./components/world-map.png" 
            alt="Global Presence Map" 
            class="world-map"
          />
        </div>
        
        <div class="geography-content">
          <p class="geography-text animate-on-scroll">
            {{ $t('about.geography.text') }}
          </p>
        </div>
      </div>
    </section>

    <section class="principles-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.principles.title') }}</h2>
          <p class="section-subtitle">
            {{ $t('about.principles.subtitle') }}
          </p>
        </div>
        <div class="principles-grid">
          <div 
            v-for="index in 3" 
            :key="index"
            class="principle-card animate-on-scroll"
          >
            <h3 class="principle-title">{{ $t(`about.principles.principle${index}.title`) }}</h3>
            <p class="principle-text">{{ $t(`about.principles.principle${index}.text`) }}</p>
          </div>
        </div>
      </div>
    </section>

    <section class="documents-section">
      <div class="container">
        <div class="section-header animate-on-scroll">
          <h2 class="section-title">{{ $t('about.documents.title') }}</h2>
          <p class="section-subtitle">
            {{ $t('about.documents.subtitle') }}
          </p>
        </div>
        <div class="documents-list">
          <a 
            v-for="index in 3" 
            :key="index"
            href="#" 
            class="document-link animate-on-scroll disabled"
          >
            <div class="doc-info">
              <span class="doc-name">{{ $t(`about.documents.doc${index}.name`) }}</span>
              <span class="doc-status">{{ $t(`about.documents.doc${index}.status`) }}</span>
            </div>
          </a>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2 class="cta-title animate-on-scroll">{{ $t('about.cta.title') }}</h2>
        <button class="cta-button animate-on-scroll" @click="openModal">
          {{ $t('about.cta.button') }}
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
  name: 'NexusAbout',
  components: {
    NexusHeader,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false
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

.nexus-about {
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
  font-size: 1.1rem;
  color: #999;
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.6;
}

.mission-content {
  max-width: 900px;
  margin: 0 auto;
}

.mission-text {
  font-size: 1.25rem;
  line-height: 1.8;
  color: #d4d4d4;
  text-align: center;
  font-weight: 400;
}

.leader-card {
  max-width: 1000px;
  margin: 0 auto;
  padding: 50px;
  border: 1px solid #333;
  background: linear-gradient(135deg, rgba(255, 215, 0, 0.03) 0%, rgba(255, 215, 0, 0.01) 100%);
  position: relative;
  display: flex;
  gap: 50px;
  align-items: flex-start;
}

.leader-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 3px;
  height: 100%;
  background: linear-gradient(180deg, #ffd700 0%, transparent 100%);
}

.leader-photo-container {
  flex-shrink: 0;
  width: 280px;
  height: 350px;
  overflow: hidden;
  border: 2px solid #ffd700;
  box-shadow: 0 8px 30px rgba(255, 215, 0, 0.15);
  position: relative;
}

.leader-photo-container::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border: 1px solid rgba(255, 215, 0, 0.3);
  pointer-events: none;
}

.leader-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
  display: block;
  filter: grayscale(20%) contrast(1.05);
  transition: filter 0.3s ease;
}

.leader-card:hover .leader-photo {
  filter: grayscale(0%) contrast(1.1);
}

.leader-info {
  flex: 1;
}

.leader-name {
  font-family: 'Bodoni Moda', serif;
  font-size: 2rem;
  color: #ffd700;
  margin: 0 0 10px;
  font-weight: 400;
}

.leader-position {
  font-size: 1.1rem;
  color: #aaa;
  margin: 0 0 25px;
  font-weight: 400;
}

.leader-bio {
  font-size: 1.05rem;
  line-height: 1.8;
  color: #d4d4d4;
  margin-bottom: 25px;
  font-weight: 400;
}

.leader-quote {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.15rem;
  font-style: italic;
  line-height: 1.7;
  color: #ffd700;
  border-left: 3px solid #ffd700;
  padding-left: 30px;
  margin: 25px 0;
}

.leader-achievement {
  font-size: 1.05rem;
  line-height: 1.8;
  color: #d4d4d4;
  margin-top: 25px;
  font-weight: 400;
}

.timeline {
  max-width: 900px;
  margin: 0 auto;
  position: relative;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 8px;
  top: 30px;
  bottom: 30px;
  width: 2px;
  background: linear-gradient(180deg, #ffd700 0%, rgba(255, 215, 0, 0.3) 100%);
}

.timeline-item {
  display: flex;
  gap: 30px;
  margin-bottom: 40px;
  position: relative;
}

.timeline-marker {
  width: 18px;
  height: 18px;
  background: #ffd700;
  border: 3px solid #000;
  border-radius: 50%;
  flex-shrink: 0;
  z-index: 1;
  margin-top: 5px;
  transition: all 0.3s ease;
}

.timeline-item:hover .timeline-marker {
  transform: scale(1.3);
  box-shadow: 0 0 15px rgba(255, 215, 0, 0.6);
}

.timeline-content {
  flex: 1;
}

.timeline-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.4rem;
  color: #ffd700;
  margin: 0 0 12px;
  font-weight: 400;
}

.timeline-description {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
  font-weight: 400;
}

/* СТИЛИ ДЛЯ КАРТЫ МИРА */
.world-map-container {
  max-width: 1200px;
  margin: 40px auto;
  padding: 30px;
  background: rgba(0, 0, 0, 0.5);
  border: 1px solid rgba(255, 215, 0, 0.2);
  border-radius: 8px;
  overflow: hidden;
  position: relative;
}

.world-map-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #ffd700, transparent);
}

.world-map {
  width: 100%;
  height: auto;
  display: block;
  opacity: 0.9;
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.world-map-container:hover .world-map {
  opacity: 1;
  transform: scale(1.02);
}

.geography-content {
  max-width: 1000px;
  margin: 40px auto 0;
}

.geography-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #d4d4d4;
  text-align: center;
  margin: 0;
  font-weight: 400;
}

.principles-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 35px;
}

.principle-card {
  padding: 40px 35px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  transition: all 0.3s ease;
  position: relative;
}

.principle-card::before {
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

.principle-card:hover {
  border-color: #ffd700;
  transform: translateY(-5px);
  background: rgba(255, 215, 0, 0.05);
}

.principle-card:hover::before {
  opacity: 1;
}

.principle-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.35rem;
  color: #ffd700;
  margin: 0 0 15px;
  font-weight: 400;
  line-height: 1.3;
}

.principle-text {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin: 0;
  font-weight: 400;
}

.documents-list {
  max-width: 700px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.document-link {
  display: flex;
  align-items: center;
  padding: 25px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  text-decoration: none;
  color: #fff;
  transition: all 0.3s ease;
  position: relative;
}

.document-link:not(.disabled):hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateX(10px);
}

.document-link.disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.doc-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.doc-name {
  font-size: 1.1rem;
  font-weight: 400;
  color: #fff;
}

.doc-status {
  font-size: 0.9rem;
  color: #999;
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
  margin: 0 auto 35px;
  line-height: 1.3;
  max-width: 900px;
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

  .timeline::before {
    left: 6px;
  }

  .timeline-item {
    gap: 25px;
    margin-bottom: 30px;
  }

  .timeline-marker {
    width: 14px;
    height: 14px;
    margin-top: 3px;
  }

  .leader-card {
    padding: 35px 25px;
    flex-direction: column;
    gap: 30px;
    align-items: center;
  }

  .leader-photo-container {
    width: 100%;
    max-width: 300px;
    height: 380px;
  }

  .leader-name {
    font-size: 1.6rem;
    text-align: center;
  }

  .leader-position {
    text-align: center;
  }

  .leader-quote {
    font-size: 1rem;
    padding-left: 20px;
    margin: 20px 0;
  }

  .world-map-container {
    padding: 20px;
    margin: 30px auto;
  }

  .geography-content {
    margin-top: 30px;
  }

  .principles-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .principle-card {
    padding: 35px 28px;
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
    padding: 70px 0 25px;
  }

  .page-title {
    font-size: 1.75rem;
  }

  .section-title {
    font-size: 1.5rem;
  }

  .section-header {
    margin-bottom: 25px;
  }

  .leader-card {
    padding: 28px 18px;
  }

  .leader-photo-container {
    max-width: 250px;
    height: 320px;
  }

  .leader-name {
    font-size: 1.4rem;
  }

  .world-map-container {
    padding: 15px;
    margin: 25px auto;
  }

  .principle-card {
    padding: 32px 24px;
  }

  .document-link {
    padding: 22px 18px;
  }

  .cta-title {
    font-size: 1.6rem;
    margin-bottom: 28px;
  }

  .cta-section {
    padding: 35px 0 60px;
  }
}
</style>