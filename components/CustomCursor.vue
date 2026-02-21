<template>
  <div class="custom-cursor-wrapper">
    <div 
      ref="cursorDot" 
      class="cursor-dot"
      :style="{ left: cursorX + 'px', top: cursorY + 'px' }"
    ></div>
    <div 
      ref="cursorOutline" 
      class="cursor-outline"
      :class="{ 'cursor-hover': isHovering }"
      :style="{ left: cursorOutlineX + 'px', top: cursorOutlineY + 'px' }"
    ></div>
  </div>
</template>

<script>
export default {
  name: 'CustomCursor',
  data() {
    return {
      cursorX: 0,
      cursorY: 0,
      cursorOutlineX: 0,
      cursorOutlineY: 0,
      isHovering: false
    }
  },
  mounted() {
    if (window.innerWidth > 768) {
      document.addEventListener('mousemove', this.handleMouseMove)
      document.addEventListener('mouseenter', this.handleMouseEnter)
      document.addEventListener('mouseleave', this.handleMouseLeave)
      
      // Добавляем обработчики для hover эффекта
      this.addHoverListeners()
    }
  },
  beforeUnmount() {
    document.removeEventListener('mousemove', this.handleMouseMove)
    document.removeEventListener('mouseenter', this.handleMouseEnter)
    document.removeEventListener('mouseleave', this.handleMouseLeave)
  },
  methods: {
    handleMouseMove(e) {
      this.cursorX = e.clientX
      this.cursorY = e.clientY
      
      // Плавное следование outline за cursor
      setTimeout(() => {
        this.cursorOutlineX = e.clientX
        this.cursorOutlineY = e.clientY
      }, 80)
    },
    handleMouseEnter() {
      this.$refs.cursorDot?.classList.add('cursor-visible')
      this.$refs.cursorOutline?.classList.add('cursor-visible')
    },
    handleMouseLeave() {
      this.$refs.cursorDot?.classList.remove('cursor-visible')
      this.$refs.cursorOutline?.classList.remove('cursor-visible')
    },
    addHoverListeners() {
      const hoverElements = 'a, button, .nav-link, .btn, .principle-card, .advantage-card, .membership-step'
      
      document.addEventListener('mouseover', (e) => {
        if (e.target.matches(hoverElements) || e.target.closest(hoverElements)) {
          this.isHovering = true
        }
      })
      
      document.addEventListener('mouseout', (e) => {
        if (e.target.matches(hoverElements) || e.target.closest(hoverElements)) {
          this.isHovering = false
        }
      })
    }
  }
}
</script>

<style scoped>
.custom-cursor-wrapper {
  pointer-events: none;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 10000;
  width: 100%;
  height: 100%;
}

.cursor-dot,
.cursor-outline {
  position: fixed;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.cursor-dot.cursor-visible,
.cursor-outline.cursor-visible {
  opacity: 1;
}

.cursor-dot {
  width: 6px;
  height: 6px;
  background: #ffd700;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  z-index: 10001;
}

.cursor-outline {
  width: 32px;
  height: 32px;
  border: 1px solid #ffd700;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: all 0.15s ease-out;
  z-index: 10000;
}

.cursor-outline.cursor-hover {
  width: 48px;
  height: 48px;
  background: rgba(255, 215, 0, 0.1);
}

@media (max-width: 768px) {
  .custom-cursor-wrapper {
    display: none;
  }
}
</style>