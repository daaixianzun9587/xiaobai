<template>
  <div class="app">
    <div class="bg-animation"></div>
    
    <!-- 导航栏 -->
    <nav class="navbar">
      <div class="logo">小白程序员</div>
      <ul class="nav-links">
        <li><a href="#home">首页</a></li>
        <li><a href="#about">关于我</a></li>
        <li><a href="#skills">技能</a></li>
        <li><a href="#projects">项目</a></li>
        <li><a href="#experience">经历</a></li>
        <li><a href="#contact">联系</a></li>
      </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
      <div class="hero-content">
        <div class="hero-avatar">👨‍💻</div>
        <h1>你好，我是小白程序员</h1>
        <p class="subtitle">一个热爱编程的前端开发者</p>
        <p class="typing-text">{{ typingText }}</p>
        <div class="hero-buttons">
          <a href="#projects" class="btn btn-primary">查看项目</a>
          <a href="#contact" class="btn btn-outline">联系我</a>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
      <h2 class="section-title">关于我</h2>
      <div class="about-content">
        <div class="about-text">
          <p>
            👋 你好！我是一名充满热情的前端开发者，热爱将创意转化为优雅的代码。
            我相信好的代码不仅仅是能运行，更应该是清晰、可维护且优雅的。
          </p>
          <p>
            🚀 我专注于使用现代前端技术栈（Vue3、React、TypeScript）构建用户友好的 Web 应用。
            我喜欢学习新技术，并且乐于分享我的知识和经验。
          </p>
          <p>
            💡 在工作之余，我喜欢阅读技术博客、参与开源项目，以及探索最新的前端发展趋势。
            我相信持续学习是成为优秀开发者的关键。
          </p>
        </div>
        <div class="about-stats">
          <div class="stat-item">
            <div class="stat-number">2+</div>
            <div class="stat-label">年开发经验</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">10+</div>
            <div class="stat-label">完成项目</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">∞</div>
            <div class="stat-label">学习热情</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section">
      <h2 class="section-title">技术栈</h2>
      <div class="skills-grid">
        <div class="skill-card">
          <div class="skill-icon">🎨</div>
          <h3>前端开发</h3>
          <p>精通现代前端技术，构建响应式、高性能的用户界面</p>
          <div class="skill-tags">
            <span class="skill-tag">Vue3</span>
            <span class="skill-tag">React</span>
            <span class="skill-tag">TypeScript</span>
            <span class="skill-tag">JavaScript</span>
          </div>
        </div>
        <div class="skill-card">
          <div class="skill-icon">✨</div>
          <h3>UI/UX 设计</h3>
          <p>注重用户体验，打造美观且易用的界面设计</p>
          <div class="skill-tags">
            <span class="skill-tag">CSS3</span>
            <span class="skill-tag">Sass</span>
            <span class="skill-tag">TailwindCSS</span>
            <span class="skill-tag">动画设计</span>
          </div>
        </div>
        <div class="skill-card">
          <div class="skill-icon">🛠️</div>
          <h3>工程化</h3>
          <p>熟悉现代前端工程化工具链，提升开发效率</p>
          <div class="skill-tags">
            <span class="skill-tag">Vite</span>
            <span class="skill-tag">Webpack</span>
            <span class="skill-tag">Git</span>
            <span class="skill-tag">npm</span>
          </div>
        </div>
        <div class="skill-card">
          <div class="skill-icon">🔧</div>
          <h3>后端基础</h3>
          <p>了解后端开发，能够进行全栈开发协作</p>
          <div class="skill-tags">
            <span class="skill-tag">Node.js</span>
            <span class="skill-tag">Express</span>
            <span class="skill-tag">MySQL</span>
            <span class="skill-tag">RESTful API</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="section">
      <h2 class="section-title">项目展示</h2>
      <div class="projects-grid">
        <div class="project-card" v-for="project in projects" :key="project.title">
          <div class="project-image">{{ project.icon }}</div>
          <div class="project-content">
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="skill-tags">
              <span class="skill-tag" v-for="tag in project.tags" :key="tag">{{ tag }}</span>
            </div>
            <div class="project-links">
              <a href="#" class="project-link">🔗 预览</a>
              <a href="#" class="project-link">📂 源码</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="section">
      <h2 class="section-title">学习经历</h2>
      <div class="timeline">
        <div class="timeline-item" v-for="(exp, index) in experiences" :key="index">
          <div class="timeline-dot"></div>
          <div class="timeline-content">
            <div class="timeline-date">{{ exp.date }}</div>
            <h3>{{ exp.title }}</h3>
            <p>{{ exp.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section">
      <h2 class="section-title">联系我</h2>
      <div class="contact-content">
        <p>如果你对我的项目感兴趣，或者想要一起交流技术，欢迎通过以下方式联系我！</p>
        <div class="contact-links">
          <a href="mailto:example@email.com" class="contact-link">
            <span class="contact-icon">📧</span>
            <span>Email</span>
          </a>
          <a href="https://github.com" target="_blank" class="contact-link">
            <span class="contact-icon">🐙</span>
            <span>GitHub</span>
          </a>
          <a href="#" class="contact-link">
            <span class="contact-icon">💬</span>
            <span>微信</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <p>© 2024 小白程序员 | 用 <span class="footer-heart">❤</span> 和代码构建</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 打字机效果
const typingText = ref('')
const phrases = [
  '热爱前端开发 💻',
  '追求代码之美 ✨',
  '永远保持学习 📚',
  '创造精彩应用 🚀'
]
let phraseIndex = 0
let charIndex = 0
let isDeleting = false

const typeEffect = () => {
  const currentPhrase = phrases[phraseIndex]
  
  if (isDeleting) {
    typingText.value = currentPhrase.substring(0, charIndex - 1)
    charIndex--
  } else {
    typingText.value = currentPhrase.substring(0, charIndex + 1)
    charIndex++
  }
  
  let typeSpeed = isDeleting ? 50 : 100
  
  if (!isDeleting && charIndex === currentPhrase.length) {
    typeSpeed = 2000
    isDeleting = true
  } else if (isDeleting && charIndex === 0) {
    isDeleting = false
    phraseIndex = (phraseIndex + 1) % phrases.length
    typeSpeed = 500
  }
  
  setTimeout(typeEffect, typeSpeed)
}

// 项目数据
const projects = ref([
  {
    icon: '🛒',
    title: '电商平台',
    description: '基于 Vue3 + Pinia 构建的现代电商平台，包含商品展示、购物车、订单管理等功能',
    tags: ['Vue3', 'Pinia', 'Element Plus']
  },
  {
    icon: '📝',
    title: '任务管理应用',
    description: '简洁高效的待办事项管理工具，支持拖拽排序、标签分类、数据持久化',
    tags: ['React', 'TypeScript', 'Tailwind']
  },
  {
    icon: '🌤️',
    title: '天气预报应用',
    description: '精美的天气预报应用，实时获取天气数据，支持多城市切换',
    tags: ['Vue3', 'API', 'CSS动画']
  }
])

// 经历数据
const experiences = ref([
  {
    date: '2024',
    title: '深入学习 Vue3',
    description: '系统学习 Vue3 组合式 API、Pinia 状态管理，完成多个实战项目'
  },
  {
    date: '2023',
    title: '前端进阶之路',
    description: '学习 TypeScript、React 框架，探索前端工程化最佳实践'
  },
  {
    date: '2022',
    title: '开启编程之旅',
    description: '学习 HTML、CSS、JavaScript 基础，踏入前端开发的大门'
  }
])

onMounted(() => {
  typeEffect()
  
  // 滚动动画
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
      }
    })
  }, { threshold: 0.1 })
  
  document.querySelectorAll('.fade-in').forEach(el => observer.observe(el))
})
</script>


