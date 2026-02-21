<template>
  <div class="principle-card">
    <div class="principle-number">{{ number }}</div>
    <h4 class="principle-title">{{ title }}</h4>
    <p class="principle-description">{{ description }}</p>
    <div class="principle-hover-line"></div>
  </div>
</template>

<script>
export default {
  name: 'PrincipleCard',
  props: {
    number: {
      type: String,
      required: true
    },
    title: {
      type: String,
      required: true
    },
    description: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.principle-card {
  padding: 35px 25px;
  border: 1px solid #222222;
  position: relative;
  transition: all 0.4s ease;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(10px);
}

.principle-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 0;
  height: 100%;
  background: rgba(255, 215, 0, 0.03);
  transition: width 0.4s ease;
  z-index: 0;
}

.principle-card:hover {
  border-color: #ffd700;
  transform: translateY(-5px);
  background: rgba(0, 0, 0, 0.85);
}

.principle-card:hover::before {
  width: 100%;
}

.principle-number {
  font-size: 3rem;
  font-weight: 400;
  color: #ffd700;
  opacity: 0.2;
  margin-bottom: 15px;
  position: relative;
  z-index: 1;
}

.principle-title {
  font-size: 1.2rem;
  font-weight: 400;
  color: #ffffff;
  margin: 0 0 16px;
  letter-spacing: 0.03em;
  position: relative;
  z-index: 1;
}

.principle-description {
  font-size: 0.95rem;
  color: #b8b8b8;
  line-height: 1.7;
  margin: 0;
  font-weight: 400;
  position: relative;
  z-index: 1;
}

.principle-hover-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #ffd700;
  transition: width 0.4s ease;
}

.principle-card:hover .principle-hover-line {
  width: 100%;
}

@media (max-width: 768px) {
  .principle-card {
    padding: 25px 20px;
  }

  .principle-number {
    font-size: 2.5rem;
  }
}
</style>ы