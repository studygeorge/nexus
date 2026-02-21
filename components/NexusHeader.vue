<template>
  <header 
    class="nexus-header" 
    :class="{ 'scrolled': isScrolled, 'hidden': isHeaderHidden }"
  >
    <div class="header-container">
      <router-link to="/nexus" class="logo">
        <img src="./nexuslogo.png" alt="Nexus" class="logo-image" />
      </router-link>

      <nav class="nav-menu" :class="{ 'mobile-open': isMobileMenuOpen }">
        <router-link 
          v-for="item in menuItems" 
          :key="item.id"
          :to="item.path"
          class="nav-link"
          @click="closeMobileMenu"
        >
          {{ $t(`header.${item.key}`) }}
        </router-link>
        
        <div class="language-switcher">
          <button 
            :class="['lang-btn', { active: currentLocale === 'ru' }]"
            @click="changeLanguage('ru')"
          >
            RU
          </button>
          <span class="lang-divider">/</span>
          <button 
            :class="['lang-btn', { active: currentLocale === 'en' }]"
            @click="changeLanguage('en')"
          >
            EN
          </button>
        </div>

        <button @click="openApplicationForm" class="btn-apply">
          {{ $t('header.apply') }}
        </button>
      </nav>

      <button 
        class="mobile-menu-toggle" 
        @click="toggleMobileMenu"
        aria-label="Меню"
      >
        <span class="burger-line" :class="{ 'open': isMobileMenuOpen }"></span>
        <span class="burger-line" :class="{ 'open': isMobileMenuOpen }"></span>
        <span class="burger-line" :class="{ 'open': isMobileMenuOpen }"></span>
      </button>
    </div>
  </header>
</template>

<script>
import { useI18n } from 'vue-i18n'
import { computed, ref, onMounted, onBeforeUnmount } from 'vue'

export default {
  name: 'NexusHeader',
  setup(props, { emit }) {
    const { locale } = useI18n()
    
    const isScrolled = ref(false)
    const isHeaderHidden = ref(false)
    const isMobileMenuOpen = ref(false)
    const lastScrollY = ref(0)
    
    const currentLocale = computed(() => locale.value)
    
    const menuItems = [
      { id: 1, key: 'home', path: '/nexus' },
      { id: 2, key: 'about', path: '/nexus/about' },
      { id: 3, key: 'tools', path: '/nexus/tools' },
      { id: 4, key: 'membership', path: '/nexus/membership' },
      { id: 5, key: 'news', path: '/nexus/news' },
      { id: 6, key: 'contacts', path: '/nexus/contacts' }
    ]

    const handleScroll = () => {
      const currentScrollY = window.scrollY
      
      isScrolled.value = currentScrollY > 50
      
      if (currentScrollY > lastScrollY.value && currentScrollY > 100) {
        isHeaderHidden.value = true
      } else {
        isHeaderHidden.value = false
      }
      
      lastScrollY.value = currentScrollY
    }

    const toggleMobileMenu = () => {
      isMobileMenuOpen.value = !isMobileMenuOpen.value
      
      // Блокировка прокрутки body при открытом меню
      if (isMobileMenuOpen.value) {
        document.body.style.overflow = 'hidden'
      } else {
        document.body.style.overflow = ''
      }
    }

    const closeMobileMenu = () => {
      isMobileMenuOpen.value = false
      document.body.style.overflow = ''
    }

    const openApplicationForm = () => {
      emit('open-form')
      closeMobileMenu()
    }

    const changeLanguage = (lang) => {
      locale.value = lang
      localStorage.setItem('nexus-locale', lang)
      closeMobileMenu()
    }

    onMounted(() => {
      window.addEventListener('scroll', handleScroll)
      
      // Восстановление языка из localStorage
      const savedLocale = localStorage.getItem('nexus-locale')
      if (savedLocale) {
        locale.value = savedLocale
      }
    })

    onBeforeUnmount(() => {
      window.removeEventListener('scroll', handleScroll)
      document.body.style.overflow = ''
    })

    return {
      isScrolled,
      isHeaderHidden,
      isMobileMenuOpen,
      currentLocale,
      menuItems,
      toggleMobileMenu,
      closeMobileMenu,
      openApplicationForm,
      changeLanguage
    }
  }
}
</script>

<style scoped>
.nexus-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 25px 0;
  transition: all 0.4s ease;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(10px);
  transform: translateY(0);
  border-bottom: 1px solid transparent;
}

.nexus-header.hidden {
  transform: translateY(-100%);
}

.nexus-header.scrolled {
  padding: 20px 0;
  background: rgba(0, 0, 0, 0.95);
  border-bottom-color: #333333;
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  cursor: pointer;
  transition: opacity 0.3s ease;
  display: flex;
  align-items: center;
  text-decoration: none;
}

.logo:hover {
  opacity: 0.7;
}

.logo-image {
  height: 40px;
  width: auto;
  object-fit: contain;
  transition: all 0.3s ease;
}

.nexus-header.scrolled .logo-image {
  height: 35px;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 35px;
}

.nav-link {
  color: #ffffff;
  font-size: 0.95rem;
  font-weight: 400;
  text-decoration: none;
  transition: color 0.3s ease;
  position: relative;
  letter-spacing: 0.05em;
  font-family: 'Bodoni Moda', serif;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background: #FFD700;
  transition: width 0.3s ease;
}

.nav-link:hover {
  color: #FFD700;
}

.nav-link:hover::after,
.nav-link.router-link-active::after {
  width: 100%;
}

.nav-link.router-link-active {
  color: #FFD700;
}

.language-switcher {
  display: flex;
  align-items: center;
  gap: 8px;
}

.lang-btn {
  padding: 0;
  background: transparent;
  border: none;
  color: #666666;
  font-size: 0.85rem;
  font-weight: 400;
  cursor: pointer;
  transition: color 0.3s ease;
  font-family: 'Bodoni Moda', serif;
  letter-spacing: 0.05em;
}

.lang-btn.active {
  color: #ffffff;
}

.lang-btn:not(.active):hover {
  color: #FFD700;
}

.lang-divider {
  color: #333333;
  font-size: 0.85rem;
}

.btn-apply {
  padding: 12px 28px;
  background: #ffffff;
  color: #000000;
  border: 1px solid #ffffff;
  border-radius: 0;
  font-size: 0.9rem;
  font-weight: 400;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'Bodoni Moda', serif;
  letter-spacing: 0.05em;
}

.btn-apply:hover {
  background: #FFD700;
  color: #000000;
  border-color: #FFD700;
}

.mobile-menu-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: transparent;
  border: none;
  padding: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 1001;
}

.burger-line {
  width: 24px;
  height: 1px;
  background: #ffffff;
  transition: all 0.3s ease;
  display: block;
}

.burger-line.open:nth-child(1) {
  transform: translateY(6px) rotate(45deg);
}

.burger-line.open:nth-child(2) {
  opacity: 0;
}

.burger-line.open:nth-child(3) {
  transform: translateY(-6px) rotate(-45deg);
}

@media (max-width: 968px) {
  .header-container {
    padding: 0 20px;
  }

  .mobile-menu-toggle {
    display: flex;
  }

  .nav-menu {
    position: fixed;
    top: 0;
    right: -100%;
    width: 300px;
    height: 100vh;
    background: rgba(0, 0, 0, 0.98);
    backdrop-filter: blur(10px);
    flex-direction: column;
    gap: 0;
    padding: 100px 0 40px;
    transition: right 0.4s ease;
    border-left: 1px solid #333333;
    overflow-y: auto;
    z-index: 999;
  }

  .nav-menu.mobile-open {
    right: 0;
  }

  .nav-link {
    width: 100%;
    padding: 20px 40px;
    text-align: center;
    border-bottom: 1px solid #1a1a1a;
    font-size: 1rem;
  }

  .nav-link::after {
    display: none;
  }

  .language-switcher {
    width: 100%;
    justify-content: center;
    padding: 20px;
    border-bottom: 1px solid #1a1a1a;
  }

  .lang-btn {
    font-size: 0.95rem;
  }

  .btn-apply {
    width: calc(100% - 80px);
    margin: 20px 40px;
  }

  .logo-image {
    height: 35px;
  }
}

@media (max-width: 480px) {
  .nexus-header {
    padding: 20px 0;
  }

  .nexus-header.scrolled {
    padding: 15px 0;
  }

  .nav-menu {
    width: 250px;
    padding: 80px 0 30px;
  }

  .nav-link {
    padding: 18px 30px;
    font-size: 0.95rem;
  }

  .btn-apply {
    width: calc(100% - 60px);
    margin: 20px 30px;
  }

  .logo-image {
    height: 30px;
  }

  .nexus-header.scrolled .logo-image {
    height: 28px;
  }
}
</style>