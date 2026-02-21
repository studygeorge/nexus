<template>
  <div 
    class="section-honeycomb"
    :class="side"
    v-show="isVisible"
  >
    <div 
      v-for="(hex, index) in hexagons" 
      :key="index"
      class="section-hex"
      :style="hexStyle(hex, index)"
    >
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid meet">
        <defs>
          <linearGradient :id="`gradient-${side}-${sectionId}-${index}`" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" style="stop-color:#d4af37;stop-opacity:0.4" />
            <stop offset="50%" style="stop-color:#ffd700;stop-opacity:0.6" />
            <stop offset="100%" style="stop-color:#c5b358;stop-opacity:0.4" />
          </linearGradient>
          <filter :id="`glow-${side}-${sectionId}-${index}`">
            <feGaussianBlur stdDeviation="2" result="coloredBlur"/>
            <feMerge>
              <feMergeNode in="coloredBlur"/>
              <feMergeNode in="SourceGraphic"/>
            </feMerge>
          </filter>
        </defs>
        <polygon
          points="50,2 93,27 93,73 50,98 7,73 7,27"
          class="hex-shape metallic"
          :fill="`url(#gradient-${side}-${sectionId}-${index})`"
          :filter="`url(#glow-${side}-${sectionId}-${index})`"
        />
      </svg>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MobileHoneycomb',
  props: {
    side: {
      type: String,
      required: true,
      validator: (value) => ['left', 'right'].includes(value)
    },
    sectionId: {
      type: String,
      default: 'section'
    }
  },
  data() {
    return {
      hexagons: [],
      isVisible: false,
      observer: null
    }
  },
  mounted() {
    this.generateHexagons()
    this.setupIntersectionObserver()
  },
  beforeUnmount() {
    if (this.observer) {
      this.observer.disconnect()
    }
  },
  methods: {
    generateHexagons() {
      const hexagons = []
      const hexSize = 42
      const verticalSpacing = hexSize * 0.87
      const horizontalSpacing = hexSize * 0.76
      const rows = 14
      const cols = 3
      
      for (let row = 0; row < rows; row++) {
        for (let col = 0; col < cols; col++) {
          const xOffset = row % 2 === 0 ? 0 : horizontalSpacing / 2
          
          hexagons.push({
            x: col * horizontalSpacing + xOffset,
            y: row * verticalSpacing,
            size: hexSize,
            delay: (row + col) * 0.04
          })
        }
      }
      
      this.hexagons = hexagons
    },
    hexStyle(hex) {
      return {
        left: `${hex.x}px`,
        top: `${hex.y}px`,
        width: `${hex.size}px`,
        height: `${hex.size}px`,
        animationDelay: `${hex.delay}s`
      }
    },
    setupIntersectionObserver() {
      this.observer = new IntersectionObserver(
        (entries) => {
          entries.forEach(entry => {
            if (entry.isIntersecting && !this.isVisible) {
              this.isVisible = true
            }
          })
        },
        {
          threshold: 0.1,
          rootMargin: '50px'
        }
      )
      
      this.observer.observe(this.$el)
    }
  }
}
</script>

<style scoped>
.section-honeycomb {
  position: absolute;
  width: 140px;
  height: 100%;
  min-height: 600px;
  pointer-events: none;
  z-index: 2;
}

.section-honeycomb.left {
  left: -15px;
}

.section-honeycomb.right {
  right: -15px;
}

.section-hex {
  position: absolute;
  opacity: 0;
  animation: fadeInHex 0.6s ease-out forwards;
  transform-origin: center;
}

.section-hex svg {
  width: 100%;
  height: 100%;
  display: block;
}

.hex-shape.metallic {
  stroke: rgba(255, 215, 0, 0.7);
  stroke-width: 1.2;
  transition: all 0.3s ease;
}

@keyframes fadeInHex {
  from {
    opacity: 0;
    transform: scale(0.6) rotate(-20deg);
  }
  to {
    opacity: 1;
    transform: scale(1) rotate(0deg);
  }
}

@media (max-width: 768px) {
  .section-honeycomb {
    width: 120px;
  }

  .section-honeycomb.left {
    left: -10px;
  }

  .section-honeycomb.right {
    right: -10px;
  }
}

@media (max-width: 480px) {
  .section-honeycomb {
    width: 100px;
  }
}
</style>