<template>
  <div class="membership-step">
    <div class="step-number">{{ number }}</div>
    <div class="step-content">
      <h3 class="step-title">{{ title }}</h3>
      <p class="step-description">{{ description }}</p>
    </div>
    <div v-if="!isLast" class="step-connector"></div>
  </div>
</template>

<script>
export default {
  name: 'MembershipStep',
  props: {
    number: {
      type: Number,
      required: true
    },
    title: {
      type: String,
      required: true
    },
    description: {
      type: String,
      required: true
    },
    isLast: {
      type: Boolean,
      default: false
    }
  }
}
</script>

<style scoped>
.membership-step {
  display: flex;
  align-items: flex-start;
  gap: 30px;
  padding: 30px 0;
  position: relative;
}

.step-number {
  flex-shrink: 0;
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
  color: #1a1a2e;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.8rem;
  font-weight: 700;
  box-shadow: 0 4px 20px rgba(255, 215, 0, 0.3);
  transition: all 0.3s ease;
}

.membership-step:hover .step-number {
  transform: scale(1.1);
  box-shadow: 0 6px 30px rgba(255, 215, 0, 0.5);
}

.step-content {
  flex: 1;
  padding-top: 10px;
}

.step-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #ffd700;
  margin: 0 0 15px;
}

.step-description {
  font-size: 1rem;
  line-height: 1.7;
  color: #c5cae9;
  margin: 0;
}

.step-connector {
  position: absolute;
  left: 35px;
  top: 100px;
  width: 2px;
  height: calc(100% - 40px);
  background: linear-gradient(180deg, rgba(255, 215, 0, 0.5) 0%, rgba(255, 215, 0, 0.1) 100%);
}

@media (max-width: 768px) {
  .membership-step {
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 20px;
  }

  .step-number {
    width: 60px;
    height: 60px;
    font-size: 1.5rem;
  }

  .step-connector {
    display: none;
  }

  .step-title {
    font-size: 1.3rem;
  }
}
</style>