<template>
  <div class="nexus-tools">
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
        <h1 class="page-title animate-on-scroll">{{ $t('toolsPage.pageTitle') }}</h1>
        <p class="page-subtitle animate-on-scroll">
          {{ $t('toolsPage.pageSubtitle') }}
        </p>
      </div>
    </section>

    <section class="intro-section">
      <div class="container">
        <div class="intro-content animate-on-scroll">
          <p class="intro-text">
            {{ $t('toolsPage.intro') }}
          </p>
        </div>
      </div>
    </section>

    <section class="tools-section">
      <div class="container">
        <div class="tools-grid">
          <div 
            v-for="(tool, index) in tools" 
            :key="index"
            class="tool-card animate-on-scroll"
          >
            <div class="tool-number">{{ String(index + 1).padStart(2, '0') }}</div>
            <h3 class="tool-title">{{ $t(`toolsPage.tools.tool${index + 1}.title`) }}</h3>
            <p class="tool-essence">{{ $t(`toolsPage.tools.tool${index + 1}.essence`) }}</p>
            
            <div class="tool-details">
              <div class="detail-block">
                <h4 class="detail-title">{{ $t('toolsPage.detailTitles.howItWorks') }}</h4>
                <p class="detail-text">{{ $t(`toolsPage.tools.tool${index + 1}.howItWorks`) }}</p>
              </div>
              
              <div class="detail-block">
                <h4 class="detail-title">{{ $t('toolsPage.detailTitles.result') }}</h4>
                <p class="detail-text">{{ $t(`toolsPage.tools.tool${index + 1}.result`) }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="conclusion-section">
      <div class="container">
        <div class="conclusion-content">
          <h2 class="conclusion-title animate-on-scroll">
            {{ $t('toolsPage.conclusion.title') }}
          </h2>
          <p class="conclusion-text animate-on-scroll">
            {{ $t('toolsPage.conclusion.text') }}
          </p>
          <div class="conclusion-note animate-on-scroll">
            <p class="note-text">
              <strong>{{ $t('toolsPage.conclusion.noteLabel') }}</strong> {{ $t('toolsPage.conclusion.noteText') }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2 class="cta-title animate-on-scroll">
          {{ $t('toolsPage.cta.title') }}
        </h2>
        <router-link to="/nexus/membership" class="cta-button animate-on-scroll">
          {{ $t('toolsPage.cta.button') }}
        </router-link>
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
  name: 'NexusTools',
  components: {
    NexusHeader,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false,
      tools: [1, 2, 3, 4]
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

.nexus-tools {
  min-height: 100vh;
  background: transparent;
  color: #fff;
  padding-top: 30px;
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

.intro-section {
  padding: 30px 0;
}

.intro-content {
  max-width: 1000px;
  margin: 0 auto;
  text-align: center;
}

.intro-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #d4d4d4;
  font-weight: 400;
}

.tools-section {
  padding: 40px 0;
}

.tools-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(500px, 1fr));
  gap: 35px;
}

.tool-card {
  padding: 40px 35px;
  border: 1px solid #333;
  background: rgba(255, 215, 0, 0.02);
  position: relative;
  transition: all 0.3s ease;
}

.tool-card::before {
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

.tool-card:hover {
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
  transform: translateY(-5px);
}

.tool-card:hover::before {
  opacity: 1;
}

.tool-number {
  position: absolute;
  top: 20px;
  right: 20px;
  font-family: 'Bodoni Moda', serif;
  font-size: 48px;
  font-weight: 700;
  color: rgba(255, 215, 0, 0.1);
  line-height: 1;
}

.tool-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 1.35rem;
  color: #ffd700;
  margin: 0 0 15px;
  font-weight: 400;
  line-height: 1.3;
  padding-right: 70px;
}

.tool-essence {
  font-size: 1rem;
  line-height: 1.7;
  color: #ccc;
  margin-bottom: 25px;
  font-weight: 400;
}

.tool-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.detail-block {
  padding: 18px;
  background: rgba(0, 0, 0, 0.3);
  border-left: 2px solid #ffd700;
}

.detail-title {
  font-size: 0.85rem;
  font-weight: 700;
  color: #ffd700;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin: 0 0 10px;
}

.detail-text {
  font-size: 0.95rem;
  line-height: 1.7;
  color: #ddd;
  margin: 0;
}

.conclusion-section {
  padding: 40px 0;
}

.conclusion-content {
  max-width: 1000px;
  margin: 0 auto;
  text-align: center;
}

.conclusion-title {
  font-family: 'Bodoni Moda', serif;
  font-size: 2.5rem;
  color: #ffd700;
  margin: 0 0 25px;
  line-height: 1.3;
  font-weight: 400;
}

.conclusion-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #d4d4d4;
  margin-bottom: 30px;
  font-weight: 400;
}

.conclusion-note {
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
  text-align: left;
}

.note-text strong {
  color: #ffd700;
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
  display: inline-block;
  padding: 16px 40px;
  background: #ffd700;
  border: 2px solid #ffd700;
  color: #000000;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-decoration: none;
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

@media (max-width: 968px) {
  .tools-grid {
    grid-template-columns: 1fr;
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

  .intro-text {
    font-size: 1rem;
  }

  .tool-card {
    padding: 35px 28px;
  }

  .tool-number {
    font-size: 36px;
    top: 15px;
    right: 15px;
  }

  .tool-title {
    font-size: 1.2rem;
    padding-right: 60px;
  }

  .conclusion-title {
    font-size: 1.8rem;
  }

  .conclusion-text {
    font-size: 1rem;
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

  .tool-card {
    padding: 28px 20px;
  }

  .tool-title {
    font-size: 1.1rem;
  }

  .conclusion-note {
    padding: 22px 20px;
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