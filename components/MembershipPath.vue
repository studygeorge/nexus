<template>
  <section class="membership-path">
    <div class="container">
      <div class="section-header animate-on-scroll">
        <h2 class="section-title">{{ $t('membership.title') }}</h2>
        <div class="title-decoration">
          <span class="decoration-line"></span>
          <span class="decoration-dot"></span>
          <span class="decoration-line"></span>
        </div>
        <p class="section-intro">{{ $t('membership.intro') }}</p>
      </div>
      
      <div class="steps-timeline">
        <div
          v-for="(step, index) in steps"
          :key="step.id"
          class="membership-step animate-on-scroll"
          :style="{ transitionDelay: `${index * 0.15}s` }"
        >
          <div class="step-connector" v-if="index < steps.length - 1">
            <div class="connector-line"></div>
            <div class="connector-glow"></div>
          </div>
          
          <div class="step-number-wrapper">
            <div class="step-number">
              <span>{{ index + 1 }}</span>
              <div class="number-ring"></div>
              <div class="number-pulse"></div>
            </div>
          </div>
          
          <div class="step-content">
            <h3 class="step-title">{{ step.title }}</h3>
            <p class="step-description">{{ step.description }}</p>
            <div class="step-accent"></div>
          </div>
        </div>
      </div>

      <div class="section-conclusion animate-on-scroll">
        <div class="conclusion-line"></div>
        <p class="conclusion-text">{{ $t('membership.conclusion') }}</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'MembershipPath',
  computed: {
    steps() {
      return [
        {
          id: 1,
          title: this.$t('membership.steps.step1.title'),
          description: this.$t('membership.steps.step1.description')
        },
        {
          id: 2,
          title: this.$t('membership.steps.step2.title'),
          description: this.$t('membership.steps.step2.description')
        },
        {
          id: 3,
          title: this.$t('membership.steps.step3.title'),
          description: this.$t('membership.steps.step3.description')
        },
        {
          id: 4,
          title: this.$t('membership.steps.step4.title'),
          description: this.$t('membership.steps.step4.description')
        },
        {
          id: 5,
          title: this.$t('membership.steps.step5.title'),
          description: this.$t('membership.steps.step5.description')
        }
      ]
    }
  }
}
</script>

<style scoped>
.membership-path {
  padding: 0 20px 80px;
  background: transparent;
  position: relative;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-title {
  font-size: 2.8rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 25px;
  letter-spacing: 0.05em;
  text-align: center;
}

.title-decoration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin: 0 auto 30px;
}

.decoration-line {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, transparent, #ffd700);
}

.decoration-line:last-child {
  background: linear-gradient(90deg, #ffd700, transparent);
}

.decoration-dot {
  width: 6px;
  height: 6px;
  background: #ffd700;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

.section-intro {
  font-size: 1.15rem;
  color: #d4d4d4;
  text-align: center;
  margin: 0 auto;
  line-height: 1.8;
  font-weight: 400;
  max-width: 800px;
}

.steps-timeline {
  display: flex;
  flex-direction: column;
  gap: 0;
  position: relative;
}

.membership-step {
  display: flex;
  gap: 40px;
  background: transparent;
  padding: 40px 0;
  align-items: flex-start;
  position: relative;
  border-left: 1px solid #1a1a1a;
  margin-left: 50px;
}

.membership-step:hover {
  border-left-color: #ffd700;
}

.step-connector {
  position: absolute;
  left: -1px;
  top: 100%;
  width: 1px;
  height: 40px;
  overflow: hidden;
}

.connector-line {
  width: 100%;
  height: 100%;
  background: #1a1a1a;
  position: relative;
}

.connector-glow {
  position: absolute;
  top: -20px;
  left: -2px;
  width: 5px;
  height: 20px;
  background: linear-gradient(180deg, #ffd700, transparent);
  opacity: 0;
  animation: glowMove 3s ease-in-out infinite;
}

@keyframes glowMove {
  0%, 100% {
    opacity: 0;
    top: -20px;
  }
  50% {
    opacity: 1;
    top: 50%;
  }
}

.step-number-wrapper {
  flex-shrink: 0;
  margin-left: -75px;
  position: relative;
  z-index: 2;
}

.step-number {
  width: 50px;
  height: 50px;
  border: 2px solid #333333;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  font-weight: 400;
  color: #ffffff;
  letter-spacing: 0.02em;
  position: relative;
  background: transparent;
  transition: all 0.4s ease;
}

.membership-step:hover .step-number {
  border-color: #ffd700;
  color: #ffd700;
  transform: scale(1.1);
  background: rgba(255, 215, 0, 0.1);
}

.number-ring {
  position: absolute;
  top: -8px;
  left: -8px;
  right: -8px;
  bottom: -8px;
  border: 1px solid #ffd700;
  opacity: 0;
  transition: all 0.4s ease;
}

.membership-step:hover .number-ring {
  opacity: 0.5;
  top: -12px;
  left: -12px;
  right: -12px;
  bottom: -12px;
}

.number-pulse {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 100%;
  height: 100%;
  border: 2px solid #ffd700;
  border-radius: 0;
  transform: translate(-50%, -50%);
  opacity: 0;
  animation: numberPulse 2s ease-out infinite;
}

.membership-step:hover .number-pulse {
  animation-play-state: running;
}

@keyframes numberPulse {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.8;
  }
  100% {
    transform: translate(-50%, -50%) scale(1.8);
    opacity: 0;
  }
}

.step-content {
  flex: 1;
  padding-right: 40px;
  position: relative;
}

.step-title {
  font-size: 1.4rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 16px;
  letter-spacing: 0.03em;
  transition: color 0.3s ease;
}

.membership-step:hover .step-title {
  color: #ffd700;
}

.step-description {
  font-size: 1rem;
  color: #b8b8b8;
  line-height: 1.8;
  margin: 0;
  font-weight: 400;
}

.step-accent {
  position: absolute;
  bottom: -20px;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #ffd700, transparent);
  transition: width 0.5s ease;
}

.membership-step:hover .step-accent {
  width: 120px;
}

.section-conclusion {
  margin-top: 60px;
  text-align: center;
  position: relative;
}

.conclusion-line {
  width: 100%;
  height: 1px;
  background: linear-gradient(90deg, transparent, #333333, transparent);
  margin-bottom: 30px;
  position: relative;
}

.conclusion-line::before,
.conclusion-line::after {
  content: '';
  position: absolute;
  top: 50%;
  width: 6px;
  height: 6px;
  background: #ffd700;
  border-radius: 50%;
  transform: translateY(-50%);
}

.conclusion-line::before {
  left: 0;
}

.conclusion-line::after {
  right: 0;
}

.conclusion-text {
  font-size: 1.2rem;
  color: #d4d4d4;
  line-height: 1.8;
  font-weight: 400;
  max-width: 700px;
  margin: 0 auto;
}

@media (max-width: 768px) {
  .membership-path {
    padding: 0 20px 60px;
  }

  .section-title {
    font-size: 2rem;
  }

  .section-header {
    margin-bottom: 40px;
  }

  .section-intro {
    font-size: 1rem;
  }

  .membership-step {
    gap: 20px;
    padding: 30px 0;
    margin-left: 30px;
  }

  .step-number-wrapper {
    margin-left: -55px;
  }

  .step-number {
    width: 40px;
    height: 40px;
    font-size: 1.1rem;
  }

  .step-content {
    padding-right: 0;
  }

  .step-title {
    font-size: 1.2rem;
  }

  .step-description {
    font-size: 0.95rem;
  }

  .section-conclusion {
    margin-top: 40px;
  }

  .conclusion-text {
    font-size: 1.05rem;
  }
}
</style>