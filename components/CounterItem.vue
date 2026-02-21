<template>
  <div class="counter-item">
    <div class="counter-value">
      <span class="counter-prefix">{{ prefix }}</span>
      <span class="counter-number">{{ animatedValue }}</span>
      <span class="counter-suffix">{{ suffix }}</span>
    </div>
    <div class="counter-label">{{ label }}</div>
    <div class="counter-accent"></div>
  </div>
</template>

<script>
export default {
  name: 'CounterItem',
  props: {
    value: {
      type: Number,
      required: true
    },
    label: {
      type: String,
      required: true
    },
    prefix: {
      type: String,
      default: ''
    },
    suffix: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      animatedValue: 0
    }
  },
  mounted() {
    this.animateCounter()
  },
  methods: {
    animateCounter() {
      const duration = 2000
      const steps = 60
      const increment = this.value / steps
      let current = 0

      const timer = setInterval(() => {
        current += increment
        if (current >= this.value) {
          this.animatedValue = this.value
          clearInterval(timer)
        } else {
          this.animatedValue = Math.floor(current)
        }
      }, duration / steps)
    }
  }
}
</script>

<style scoped>
.counter-item {
  text-align: center;
  position: relative;
  padding-bottom: 15px;
}

.counter-accent {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 2px;
  background: #ffd700;
  opacity: 0;
  transition: opacity 0.5s ease, width 0.5s ease;
}

.counter-item:hover .counter-accent {
  opacity: 1;
  width: 60px;
}

.counter-value {
  font-size: 2.5rem;
  font-weight: 400;
  color: #ffffff;
  margin-bottom: 8px;
  line-height: 1;
  letter-spacing: 0.02em;
}

.counter-number {
  color: #ffd700;
}

.counter-label {
  font-size: 0.9rem;
  color: #b8b8b8;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  font-weight: 400;
}

@media (max-width: 768px) {
  .counter-value {
    font-size: 2rem;
  }

  .counter-label {
    font-size: 0.85rem;
  }
}
</style>
