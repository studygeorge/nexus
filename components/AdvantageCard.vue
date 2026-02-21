<template>
  <div class="advantage-card">
    <div class="card-icon">
      <component :is="iconComponent" />
    </div>
    <h3 class="card-title">{{ title }}</h3>
    <p class="card-description">{{ description }}</p>
  </div>
</template>

<script>
import VentureIcon from './icons/VentureIcon.vue'
import AuditIcon from './icons/AuditIcon.vue'
import RotationIcon from './icons/RotationIcon.vue'
import AnalyticsIcon from './icons/AnalyticsIcon.vue'

export default {
  name: 'AdvantageCard',
  components: {
    VentureIcon,
    AuditIcon,
    RotationIcon,
    AnalyticsIcon
  },
  props: {
    icon: {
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
  },
  computed: {
    iconComponent() {
      const iconMap = {
        venture: 'VentureIcon',
        audit: 'AuditIcon',
        rotation: 'RotationIcon',
        analytics: 'AnalyticsIcon'
      }
      return iconMap[this.icon]
    }
  }
}
</script>

<style scoped>
.advantage-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 215, 0, 0.15);
  border-radius: 20px;
  padding: 50px 35px;
  transition: all 0.4s ease;
  position: relative;
  overflow: hidden;
}

.advantage-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #ffd700, #ffed4e);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.4s ease;
}

.advantage-card:hover::before {
  transform: scaleX(1);
}

.advantage-card:hover {
  transform: translateY(-10px);
  border-color: rgba(255, 215, 0, 0.4);
  box-shadow: 0 15px 50px rgba(255, 215, 0, 0.15);
  background: rgba(255, 255, 255, 0.05);
}

.card-icon {
  width: 90px;
  height: 90px;
  margin: 0 auto 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(255, 215, 0, 0.15) 0%, rgba(255, 215, 0, 0.05) 100%);
  border-radius: 50%;
  transition: all 0.4s ease;
}

.advantage-card:hover .card-icon {
  transform: scale(1.1) rotate(5deg);
  background: linear-gradient(135deg, rgba(255, 215, 0, 0.25) 0%, rgba(255, 215, 0, 0.1) 100%);
}

.card-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #ffd700;
  margin: 0 0 20px;
  text-align: center;
}

.card-description {
  font-size: 1rem;
  line-height: 1.7;
  color: #c5cae9;
  margin: 0;
  text-align: center;
}

@media (max-width: 768px) {
  .advantage-card {
    padding: 35px 25px;
  }

  .card-title {
    font-size: 1.3rem;
  }
}
</style>
