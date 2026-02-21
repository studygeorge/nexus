<template>
  <section class="final-cta">
    <div class="container">
      <div class="cta-wrapper animate-on-scroll">
        <div class="cta-decoration cta-decoration-top">
          <span class="decoration-corner decoration-corner-tl"></span>
          <span class="decoration-corner decoration-corner-tr"></span>
        </div>
        
        <div class="cta-content">
          <div class="cta-icon">
            <div class="icon-square icon-square-outer"></div>
            <div class="icon-square icon-square-middle"></div>
            <div class="icon-square icon-square-inner"></div>
            <div class="icon-dot"></div>
          </div>
          
          <h2 class="cta-title">{{ $t('finalCta.title') }}</h2>
          
          <div class="title-separator">
            <span class="separator-line"></span>
            <span class="separator-dot"></span>
            <span class="separator-line"></span>
          </div>
          
          <p class="cta-text">{{ $t('finalCta.text') }}</p>
          
          <button @click="openApplication" class="btn-apply">
            <span class="btn-background"></span>
            <span class="btn-border"></span>
            <span class="btn-content">
              <span class="btn-text">{{ $t('finalCta.button') }}</span>
              <span class="btn-icon">
                <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                  <path d="M4 10H16M16 10L11 5M16 10L11 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                </svg>
              </span>
            </span>
          </button>
        </div>
        
        <div class="cta-decoration cta-decoration-bottom">
          <span class="decoration-corner decoration-corner-bl"></span>
          <span class="decoration-corner decoration-corner-br"></span>
        </div>
        
        <div class="cta-glow"></div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'FinalCTA',
  methods: {
    openApplication() {
      this.$emit('open-application')
    }
  }
}
</script>

<style scoped>
.final-cta {
  padding: 10px 0 0;
  background: #000000;
  position: relative;
  overflow: hidden;
}

.final-cta::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(255, 215, 0, 0.05) 0%, transparent 70%);
  transform: translate(-50%, -50%);
  pointer-events: none;
}

.final-cta .container {
  max-width: 900px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
  padding: 0 20px !important;
  padding-top: 0 !important;
  padding-bottom: 0 !important;
}

.cta-wrapper {
  position: relative;
  padding: 70px 50px;
  background: #000000;
  border: 1px solid #1a1a1a;
  transition: all 0.5s ease;
}

.cta-wrapper:hover {
  border-color: #ffd700;
  transform: translateY(-5px);
  box-shadow: 0 20px 60px rgba(255, 215, 0, 0.2);
}

.cta-decoration {
  position: absolute;
  left: 0;
  right: 0;
}

.cta-decoration-top {
  top: 0;
}

.cta-decoration-bottom {
  bottom: 0;
}

.decoration-corner {
  position: absolute;
  width: 30px;
  height: 30px;
  opacity: 0;
  transition: all 0.5s ease;
}

.decoration-corner-tl {
  top: -1px;
  left: -1px;
  border-top: 2px solid #ffd700;
  border-left: 2px solid #ffd700;
}

.decoration-corner-tr {
  top: -1px;
  right: -1px;
  border-top: 2px solid #ffd700;
  border-right: 2px solid #ffd700;
}

.decoration-corner-bl {
  bottom: -1px;
  left: -1px;
  border-bottom: 2px solid #ffd700;
  border-left: 2px solid #ffd700;
}

.decoration-corner-br {
  bottom: -1px;
  right: -1px;
  border-bottom: 2px solid #ffd700;
  border-right: 2px solid #ffd700;
}

.cta-wrapper:hover .decoration-corner {
  opacity: 1;
}

.cta-content {
  text-align: center;
  position: relative;
  z-index: 1;
}

.cta-icon {
  width: 70px;
  height: 70px;
  margin: 0 auto 35px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-square {
  position: absolute;
  border: 1px solid #ffd700;
  transition: all 0.6s ease;
}

.icon-square-outer {
  width: 70px;
  height: 70px;
  opacity: 0.3;
}

.icon-square-middle {
  width: 50px;
  height: 50px;
  opacity: 0.5;
  transform: rotate(0deg);
}

.icon-square-inner {
  width: 30px;
  height: 30px;
  opacity: 0.7;
}

.icon-dot {
  width: 8px;
  height: 8px;
  background: #ffd700;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.cta-wrapper:hover .icon-square-outer {
  opacity: 0.6;
  width: 80px;
  height: 80px;
}

.cta-wrapper:hover .icon-square-middle {
  transform: rotate(45deg);
  opacity: 0.8;
}

.cta-wrapper:hover .icon-square-inner {
  opacity: 1;
  width: 35px;
  height: 35px;
}

.cta-title {
  font-size: 2.5rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 25px;
  line-height: 1.3;
  letter-spacing: 0.03em;
  transition: color 0.3s ease;
}

.cta-wrapper:hover .cta-title {
  color: #ffd700;
}

.title-separator {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
}

.separator-line {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, transparent, #ffd700);
  transition: width 0.5s ease;
}

.separator-line:last-child {
  background: linear-gradient(90deg, #ffd700, transparent);
}

.cta-wrapper:hover .separator-line {
  width: 80px;
}

.separator-dot {
  width: 6px;
  height: 6px;
  background: #ffd700;
  border-radius: 50%;
  transition: transform 0.5s ease;
}

.cta-wrapper:hover .separator-dot {
  transform: scale(1.5);
}

.cta-text {
  font-size: 1.15rem;
  color: #d4d4d4;
  margin: 0 0 40px;
  line-height: 1.8;
  font-weight: 400;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.btn-apply {
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
  font-family: 'Bodoni Moda', serif;
  position: relative;
  display: inline-block;
}

.btn-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: #ffffff;
  transition: all 0.4s ease;
}

.btn-apply:hover .btn-background {
  background: #ffd700;
}

.btn-border {
  position: absolute;
  top: -3px;
  left: -3px;
  right: -3px;
  bottom: -3px;
  border: 1px solid #ffd700;
  opacity: 0;
  transition: all 0.4s ease;
}

.btn-apply:hover .btn-border {
  opacity: 1;
  top: -6px;
  left: -6px;
  right: -6px;
  bottom: -6px;
}

.btn-content {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 20px 50px;
  color: #000000;
  letter-spacing: 0.05em;
  font-size: 1.05rem;
  font-weight: 400;
  z-index: 1;
}

.btn-icon {
  display: flex;
  align-items: center;
  transition: transform 0.3s ease;
}

.btn-apply:hover .btn-icon {
  transform: translateX(5px);
}

.cta-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 215, 0, 0.1) 0%, transparent 50%);
  transform: translate(-50%, -50%);
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
}

.cta-wrapper:hover .cta-glow {
  opacity: 1;
}

@media (max-width: 768px) {
  .final-cta {
    padding: 10px 0 0;
  }

  .final-cta .container {
    padding: 0 20px !important;
    padding-top: 0 !important;
    padding-bottom: 0 !important;
  }

  .cta-wrapper {
    padding: 50px 30px;
  }

  .cta-icon {
    width: 60px;
    height: 60px;
  }

  .icon-square-outer {
    width: 60px;
    height: 60px;
  }

  .icon-square-middle {
    width: 42px;
    height: 42px;
  }

  .icon-square-inner {
    width: 24px;
    height: 24px;
  }

  .cta-title {
    font-size: 1.8rem;
  }

  .cta-text {
    font-size: 1rem;
    margin-bottom: 35px;
  }

  .btn-content {
    padding: 18px 40px;
    font-size: 1rem;
  }

  .decoration-corner {
    width: 20px;
    height: 20px;
  }
}
</style>