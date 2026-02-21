<template>
  <div class="nexus-home">
    <!-- Фоновое изображение под всем контентом -->
    <div class="background-image"></div>
    <div class="background-overlay"></div>
    
    <NexusHeader @open-form="openModal" />
    <HeroBanner @open-application="openModal" />
    <AdvantageCards @open-application="openModal" />
    <MembershipPath />
    <FinalCTA @open-application="openModal" />
    
    <!-- Декоративные элементы -->
    <div class="decorative-elements">
      <div class="gold-line gold-line-1"></div>
      <div class="gold-line gold-line-2"></div>
      <div class="gold-dot gold-dot-1"></div>
      <div class="gold-dot gold-dot-2"></div>
      <div class="gold-dot gold-dot-3"></div>
    </div>
    
    <!-- Модальное окно вынесено в конец -->
    <ApplicationModal :is-open="isModalOpen" @close="closeModal" @submit="handleSubmit" />
  </div>
</template>

<script>
import NexusHeader from './components/NexusHeader.vue'
import HeroBanner from './components/HeroBanner.vue'
import AdvantageCards from './components/AdvantageCards.vue'
import MembershipPath from './components/MembershipPath.vue'
import FinalCTA from './components/FinalCTA.vue'
import ApplicationModal from './components/ApplicationModal.vue'

export default {
  name: 'NexusHome',
  components: {
    NexusHeader,
    HeroBanner,
    AdvantageCards,
    MembershipPath,
    FinalCTA,
    ApplicationModal
  },
  data() {
    return {
      isModalOpen: false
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
  },
  methods: {
    openModal() {
      console.log('Opening modal from any component...')
      this.isModalOpen = true
      console.log('isModalOpen:', this.isModalOpen)
    },
    closeModal() {
      console.log('Closing modal...')
      this.isModalOpen = false
    },
    handleSubmit(formData) {
      console.log('Application data:', formData)
      // Здесь можно добавить отправку данных на сервер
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
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Bodoni+Moda:wght@400;500;600;700;800&display=swap');

.nexus-home {
  min-height: 100vh;
  background: transparent;
  color: #ffffff;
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

.nexus-home > section:not(.decorative-elements),
.nexus-home > div:not(.decorative-elements):not(.background-overlay):not(.background-image) {
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  position: relative;
  z-index: 2;
}

.decorative-elements {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
  margin: 0 !important;
  padding: 0 !important;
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
  0%, 100% {
    transform: translateX(-100%);
  }
  50% {
    transform: translateX(400%);
  }
}

@keyframes slideLeft {
  0%, 100% {
    transform: translateX(100%);
  }
  50% {
    transform: translateX(-400%);
  }
}

@keyframes pulse {
  0%, 100% {
    opacity: 0.3;
    transform: scale(1);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.5);
  }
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

.animate-on-scroll:nth-child(1) { transition-delay: 0s; }
.animate-on-scroll:nth-child(2) { transition-delay: 0.1s; }
.animate-on-scroll:nth-child(3) { transition-delay: 0.2s; }
.animate-on-scroll:nth-child(4) { transition-delay: 0.3s; }
.animate-on-scroll:nth-child(5) { transition-delay: 0.4s; }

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

  .hero-actions {
    display: flex !important;
    flex-direction: column !important;
    width: 100% !important;
    margin-left: 0 !important;
    margin-right: 0 !important;
    padding-left: 0 !important;
    padding-right: 0 !important;
  }

  .hero-actions .btn {
    width: 100% !important;
    max-width: 100% !important;
    margin-left: 0 !important;
    margin-right: 0 !important;
    display: block !important;
    box-sizing: border-box !important;
  }
}
</style>