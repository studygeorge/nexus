<template>
  <teleport to="body">
    <transition name="modal-fade">
      <div v-if="isOpen" class="application-modal-overlay" @click.self="closeModal">
        <div class="application-modal-box">
          <div class="modal-decoration modal-decoration-top">
            <span class="decoration-line"></span>
          </div>
          
          <button class="modal-close" @click="closeModal" :disabled="isSubmitting">
            <span class="close-line close-line-1"></span>
            <span class="close-line close-line-2"></span>
          </button>
          
          <div class="modal-content">
            <!-- Заголовок -->
            <div class="modal-header">
              <div class="header-icon">
                <svg width="40" height="40" viewBox="0 0 40 40" fill="none">
                  <path d="M20 3L35 11.5V28.5L20 37L5 28.5V11.5L20 3Z" stroke="#ffd700" stroke-width="1.5"/>
                </svg>
              </div>
              <h2 class="modal-title">{{ $t('modal.title') }}</h2>
              <p v-if="!submitSuccess && !submitError" class="modal-subtitle">{{ $t('modal.subtitle') }}</p>
            </div>
            
            <!-- Сообщение об успехе -->
            <div v-if="submitSuccess" class="success-message">
              <div class="success-icon">✓</div>
              <p class="success-text">Заявка успешно отправлена! Мы свяжемся с вами в ближайшее время.</p>
              <button @click="closeModalWithReset" class="btn-ok">
                <span class="btn-text">Закрыть</span>
              </button>
            </div>

            <!-- Сообщение об ошибке -->
            <div v-else-if="submitError" class="error-message">
              <div class="error-icon">✕</div>
              <p class="error-text">{{ errorText }}</p>
              <button @click="resetSubmitStatus" class="btn-retry">
                <span class="btn-text">Попробовать снова</span>
              </button>
            </div>
            
            <!-- Форма -->
            <form v-else @submit.prevent="submitApplication" class="application-form">
              <div class="form-group">
                <label>{{ $t('modal.fullName') }}</label>
                <div class="input-wrapper">
                  <input 
                    v-model="formData.fullName" 
                    type="text" 
                    :placeholder="$t('modal.fullNamePlaceholder')"
                    required 
                    :disabled="isSubmitting"
                  />
                  <span class="input-border"></span>
                </div>
              </div>
              
              <div class="form-group">
                <label>{{ $t('modal.email') }}</label>
                <div class="input-wrapper">
                  <input 
                    v-model="formData.email" 
                    type="email" 
                    :placeholder="$t('modal.emailPlaceholder')"
                    required 
                    :disabled="isSubmitting"
                  />
                  <span class="input-border"></span>
                </div>
              </div>
              
              <div class="form-group">
                <label>{{ $t('modal.phone') }}</label>
                <div class="input-wrapper">
                  <input 
                    v-model="formData.phone" 
                    type="tel" 
                    :placeholder="$t('modal.phonePlaceholder')"
                    required 
                    :disabled="isSubmitting"
                  />
                  <span class="input-border"></span>
                </div>
              </div>
              
              <div class="form-group">
                <label>{{ $t('modal.message') }}</label>
                <div class="input-wrapper">
                  <textarea 
                    v-model="formData.message" 
                    rows="4" 
                    :placeholder="$t('modal.messagePlaceholder')"
                    :disabled="isSubmitting"
                  ></textarea>
                  <span class="input-border"></span>
                </div>
              </div>
              
              <div class="form-actions">
                <button type="button" @click="closeModal" class="btn-cancel" :disabled="isSubmitting">
                  <span class="btn-bg"></span>
                  <span class="btn-text">{{ $t('modal.cancel') }}</span>
                </button>
                <button type="submit" class="btn-submit" :disabled="isSubmitting">
                  <span class="btn-bg"></span>
                  <span class="btn-text">{{ isSubmitting ? 'Отправка...' : $t('modal.submit') }}</span>
                  <span v-if="!isSubmitting" class="btn-arrow">→</span>
                  <span v-else class="btn-spinner"></span>
                </button>
              </div>
            </form>
          </div>
          
          <div class="modal-decoration modal-decoration-bottom">
            <span class="decoration-line"></span>
          </div>
        </div>
      </div>
    </transition>
  </teleport>
</template>

<script>
export default {
  name: 'ApplicationModal',
  props: {
    isOpen: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      formData: {
        fullName: '',
        email: '',
        phone: '',
        message: ''
      },
      isSubmitting: false,
      submitSuccess: false,
      submitError: false,
      errorText: ''
    }
  },
  methods: {
    closeModal() {
      if (!this.isSubmitting) {
        this.$emit('close')
      }
    },
    closeModalWithReset() {
      this.resetForm()
      this.resetSubmitStatus()
      this.$emit('close')
    },
    resetSubmitStatus() {
      this.submitSuccess = false
      this.submitError = false
      this.errorText = ''
    },
    async submitApplication() {
      this.isSubmitting = true
      this.resetSubmitStatus()

      try {
        const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycby0hiefZQa8HtdR2mkYCHTGG3VjcVepYn0plGhcit0HyEQ6QlXEucXLcHPk3IOLxZPdgg/exec'
        
        const response = await fetch(SCRIPT_URL, {
          method: 'POST',
          mode: 'no-cors',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(this.formData)
        })

        console.log('Application submitted to Google Sheets:', this.formData)
        
        this.submitSuccess = true
        this.$emit('submit', this.formData)
        
        setTimeout(() => {
          if (this.submitSuccess) {
            this.closeModalWithReset()
          }
        }, 3000)

      } catch (error) {
        console.error('Submit error:', error)
        this.submitError = true
        this.errorText = 'Произошла ошибка при отправке. Пожалуйста, попробуйте позже.'
      } finally {
        this.isSubmitting = false
      }
    },
    resetForm() {
      this.formData = {
        fullName: '',
        email: '',
        phone: '',
        message: ''
      }
    }
  },
  watch: {
    isOpen: {
      immediate: true,
      handler(newVal) {
        if (newVal) {
          document.body.style.overflow = 'hidden'
          this.resetSubmitStatus()
        } else {
          document.body.style.overflow = ''
        }
      }
    }
  },
  beforeUnmount() {
    document.body.style.overflow = ''
  }
}
</script>

<style>
.application-modal-overlay {
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  width: 100vw !important;
  height: 100vh !important;
  background: rgba(0, 0, 0, 0.95) !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  z-index: 999999 !important;
  padding: 20px;
  backdrop-filter: blur(10px);
  box-sizing: border-box;
  margin: 0 !important;
}

.application-modal-box {
  background: #0a0a0a !important;
  border: 1px solid #ffd700;
  border-radius: 0;
  max-width: 550px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  box-sizing: border-box;
  animation: applicationModalZoomIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  box-shadow: 0 25px 50px rgba(255, 215, 0, 0.15);
}

@keyframes applicationModalZoomIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.application-modal-box .modal-decoration {
  position: absolute;
  left: 0;
  right: 0;
  height: 1px;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}

.application-modal-box .modal-decoration-top {
  top: 0;
}

.application-modal-box .modal-decoration-bottom {
  bottom: 0;
}

.application-modal-box .decoration-line {
  width: 100px;
  height: 1px;
  background: linear-gradient(90deg, transparent, #ffd700, transparent);
}

.application-modal-box .modal-close {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 36px;
  height: 36px;
  background: transparent;
  border: 1px solid #333333;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
}

.application-modal-box .modal-close:hover {
  border-color: #ffd700;
  transform: rotate(90deg);
}

.application-modal-box .modal-close:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.application-modal-box .close-line {
  position: absolute;
  width: 16px;
  height: 1px;
  background: #ffffff;
  transition: background 0.3s ease;
}

.application-modal-box .modal-close:hover .close-line {
  background: #ffd700;
}

.application-modal-box .close-line-1 {
  transform: rotate(45deg);
}

.application-modal-box .close-line-2 {
  transform: rotate(-45deg);
}

.application-modal-box .modal-content {
  padding: 50px 45px;
  background: transparent;
  width: 100%;
  box-sizing: border-box;
}

.application-modal-box .modal-header {
  text-align: center;
  margin-bottom: 35px;
}

.application-modal-box .header-icon {
  margin: 0 auto 20px;
  width: 40px;
  height: 40px;
  animation: headerIconFloat 3s ease-in-out infinite;
}

@keyframes headerIconFloat {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.application-modal-box .modal-title {
  font-size: 1.75rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 10px;
  letter-spacing: 0.03em;
  font-family: 'Bodoni Moda', serif;
}

.application-modal-box .modal-subtitle {
  font-size: 0.88rem;
  color: #999999;
  margin: 0;
  font-weight: 400;
  font-family: 'Bodoni Moda', serif;
}

.success-message,
.error-message {
  text-align: center;
  padding: 30px 20px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.success-icon,
.error-icon {
  width: 90px;
  height: 90px;
  margin: 0 auto 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3.5rem;
  font-weight: 400;
  animation: scaleIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.5);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.success-icon {
  background: rgba(255, 215, 0, 0.1);
  color: #ffd700;
  border: 2px solid #ffd700;
}

.error-icon {
  background: rgba(244, 67, 54, 0.1);
  color: #f44336;
  border: 2px solid #f44336;
}

.success-text,
.error-text {
  font-size: 1.1rem;
  color: #d4d4d4;
  margin: 0 0 35px;
  line-height: 1.6;
  font-family: 'Bodoni Moda', serif;
  text-align: center;
}

.btn-ok,
.btn-retry {
  padding: 14px 45px;
  font-size: 0.95rem;
  font-weight: 400;
  border-radius: 0;
  border: 1px solid #ffd700;
  cursor: pointer;
  font-family: 'Bodoni Moda', serif;
  letter-spacing: 0.05em;
  position: relative;
  overflow: hidden;
  background: #ffd700;
  color: #000000;
  transition: all 0.3s ease;
  display: inline-block;
}

.btn-ok:hover,
.btn-retry:hover {
  background: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(255, 215, 0, 0.4);
}

.application-modal-box .application-form {
  display: flex;
  flex-direction: column;
  gap: 22px;
  width: 100%;
}

.application-modal-box .form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  width: 100%;
}

.application-modal-box .form-group label {
  font-size: 0.85rem;
  font-weight: 400;
  color: #d4d4d4;
  letter-spacing: 0.05em;
  font-family: 'Bodoni Moda', serif;
}

.application-modal-box .input-wrapper {
  position: relative;
  width: 100%;
}

.application-modal-box .input-wrapper input,
.application-modal-box .input-wrapper textarea {
  width: 100% !important;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid #333333;
  border-radius: 0;
  padding: 13px 16px;
  font-size: 0.9rem;
  color: #ffffff;
  font-family: 'Bodoni Moda', serif;
  transition: all 0.3s ease;
  box-sizing: border-box !important;
}

.application-modal-box .input-wrapper input::placeholder,
.application-modal-box .input-wrapper textarea::placeholder {
  color: #666666;
}

.application-modal-box .input-wrapper input:focus,
.application-modal-box .input-wrapper textarea:focus {
  outline: none;
  border-color: #ffd700;
  background: rgba(255, 215, 0, 0.05);
}

.application-modal-box .input-wrapper input:disabled,
.application-modal-box .input-wrapper textarea:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.application-modal-box .input-wrapper textarea {
  resize: vertical;
  min-height: 90px;
}

.application-modal-box .input-border {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #ffd700;
  transition: width 0.4s ease;
  pointer-events: none;
}

.application-modal-box .input-wrapper input:focus + .input-border,
.application-modal-box .input-wrapper textarea:focus + .input-border {
  width: 100%;
}

.application-modal-box .form-actions {
  display: flex;
  gap: 12px;
  margin-top: 10px;
  width: 100%;
}

.application-modal-box .btn-cancel,
.application-modal-box .btn-submit {
  flex: 1;
  padding: 14px 28px;
  font-size: 0.9rem;
  font-weight: 400;
  border-radius: 0;
  border: 1px solid #333333;
  cursor: pointer;
  font-family: 'Bodoni Moda', serif;
  letter-spacing: 0.05em;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: all 0.3s ease;
  box-sizing: border-box;
}

.application-modal-box .btn-cancel:disabled,
.application-modal-box .btn-submit:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.application-modal-box .btn-bg {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  transition: left 0.4s ease;
  z-index: 0;
}

.application-modal-box .btn-text,
.application-modal-box .btn-arrow,
.application-modal-box .btn-spinner {
  position: relative;
  z-index: 1;
  transition: transform 0.3s ease;
}

.application-modal-box .btn-cancel {
  background: transparent;
  color: #ffffff;
}

.application-modal-box .btn-cancel .btn-bg {
  background: #ffffff;
}

.application-modal-box .btn-cancel:hover:not(:disabled) {
  color: #000000;
  border-color: #ffffff;
}

.application-modal-box .btn-cancel:hover:not(:disabled) .btn-bg {
  left: 0;
}

.application-modal-box .btn-submit {
  background: #ffffff;
  color: #000000;
  border-color: #ffd700;
}

.application-modal-box .btn-submit .btn-bg {
  background: #ffd700;
}

.application-modal-box .btn-submit:hover:not(:disabled) {
  border-color: #ffd700;
}

.application-modal-box .btn-submit:hover:not(:disabled) .btn-bg {
  left: 0;
}

.application-modal-box .btn-submit:hover:not(:disabled) .btn-arrow {
  transform: translateX(3px);
}

.btn-spinner {
  display: inline-block;
  width: 16px;
  height: 16px;
  border: 2px solid #000000;
  border-top-color: transparent;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.3s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .application-modal-overlay {
    padding: 15px;
  }

  .application-modal-box {
    max-height: 95vh;
    max-width: 100%;
  }

  .application-modal-box .modal-content {
    padding: 45px 35px;
  }

  .application-modal-box .modal-title {
    font-size: 1.5rem;
  }

  .application-modal-box .form-actions {
    flex-direction: column;
  }

  .application-modal-box .modal-close {
    top: 15px;
    right: 15px;
    width: 32px;
    height: 32px;
  }
}

@media (max-width: 480px) {
  .application-modal-overlay {
    padding: 10px;
  }

  .application-modal-box .modal-content {
    padding: 35px 25px;
  }

  .application-modal-box .modal-title {
    font-size: 1.3rem;
  }

  .application-modal-box .modal-subtitle {
    font-size: 0.82rem;
  }

  .application-modal-box .input-wrapper input,
  .application-modal-box .input-wrapper textarea {
    padding: 12px 14px;
    font-size: 0.88rem;
  }

  .application-modal-box .btn-cancel,
  .application-modal-box .btn-submit {
    padding: 13px 24px;
    font-size: 0.88rem;
  }

  .success-icon,
  .error-icon {
    width: 75px;
    height: 75px;
    font-size: 3rem;
  }

  .success-text,
  .error-text {
    font-size: 1rem;
  }
}

.application-modal-box::-webkit-scrollbar {
  width: 6px;
}

.application-modal-box::-webkit-scrollbar-track {
  background: #0a0a0a;
}

.application-modal-box::-webkit-scrollbar-thumb {
  background: #333333;
  transition: background 0.3s ease;
}

.application-modal-box::-webkit-scrollbar-thumb:hover {
  background: #ffd700;
}
</style>
