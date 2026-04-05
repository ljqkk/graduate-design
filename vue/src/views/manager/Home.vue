<template>
  <div class="dashboard-container">
    <!-- 欢迎区域 -->
    <div class="hero-section">
      <div class="hero-content">
        <h1 class="hero-title">江西师范大学校园购物商城</h1>
        <p class="hero-subtitle">管理员控制台</p>
        <div class="welcome-text">欢迎您，{{ data.user.username || '管理员' }}</div>
      </div>
      <div class="hero-decoration">
        <div class="decoration-circle circle-1"></div>
        <div class="decoration-circle circle-2"></div>
        <div class="decoration-circle circle-3"></div>
      </div>
    </div>

    <!-- 统计卡片区域 -->
    <div class="stats-grid">
      <div class="stat-card" v-for="(stat, index) in stats" :key="index">
        <div class="stat-icon" :style="{ background: stat.color }">
          <span class="icon-emoji">{{ stat.icon }}</span>
        </div>
        <div class="stat-info">
          <div class="stat-value">{{ stat.value }}</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
        <div class="stat-trend" :class="stat.trend">
          <el-icon><component :is="stat.trendIcon" /></el-icon>
        </div>
      </div>
    </div>

    <!-- 快捷操作区域 -->
    <div class="quick-actions">
      <h2 class="section-title">快捷操作</h2>
      <div class="action-grid">
        <div 
          class="action-card" 
          v-for="(action, index) in actions" 
          :key="index" 
          @click="handleAction(action.path)"
        >
          <div class="action-icon">{{ action.icon }}</div>
          <div class="action-label">{{ action.label }}</div>
        </div>
      </div>
    </div>

    <!-- 系统信息区域 -->
    <div class="info-section">
      <div class="info-card">
        <div class="info-header">
          <div class="header-icon">📢</div>
          <h3 class="info-title">系统公告</h3>
        </div>
        <div class="info-content">
          <div class="info-item">
            <div class="info-dot"></div>
            <p>欢迎使用江西师范大学校园购物商城管理系统</p>
          </div>
          <div class="info-item">
            <div class="info-dot"></div>
            <p>您可以通过左侧菜单访问各个功能模块</p>
          </div>
          <div class="info-item">
            <div class="info-dot"></div>
            <p>如有问题请联系技术支持</p>
          </div>
        </div>
      </div>
      
      <div class="info-card">
        <div class="info-header">
          <div class="header-icon">✨</div>
          <h3 class="info-title">最近更新</h3>
        </div>
        <div class="info-content">
          <div class="info-item">
            <div class="info-dot success"></div>
            <p>系统已更新至最新版本</p>
          </div>
          <div class="info-item">
            <div class="info-dot success"></div>
            <p>性能优化完成</p>
          </div>
          <div class="info-item">
            <div class="info-dot success"></div>
            <p>安全补丁已应用</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, onMounted } from "vue";
import { useRouter } from "vue-router";
import request from "@/utils/request";
import { ArrowUp, ArrowDown } from "@element-plus/icons-vue";

const router = useRouter();

const data = reactive({
  user: JSON.parse(localStorage.getItem('system-user') || '{}'),
})

const stats = reactive([
  { 
    label: '商品总数', 
    value: '0', 
    icon: '📦', 
    color: 'linear-gradient(135deg, #8B1A1A 0%, #C41E3A 100%)',
    trend: 'up',
    trendIcon: 'ArrowUp'
  },
  { 
    label: '订单数量', 
    value: '0', 
    icon: '📋', 
    color: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    trend: 'up',
    trendIcon: 'ArrowUp'
  },
  { 
    label: '用户数量', 
    value: '0', 
    icon: '👥', 
    color: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
    trend: 'up',
    trendIcon: 'ArrowUp'
  },
  { 
    label: '今日收入', 
    value: '¥0', 
    icon: '💰', 
    color: 'linear-gradient(135deg, #43e97b 0%, #38f9d7 100%)',
    trend: 'stable',
    trendIcon: 'ArrowUp'
  }
])

const actions = [
  { label: '商品管理', icon: '📦', path: '/manager/goods' },
  { label: '订单管理', icon: '📋', path: '/manager/orders' },
  { label: '用户管理', icon: '👥', path: '/manager/user' },
  { label: '分类管理', icon: '🏷️', path: '/manager/category' },
  { label: '轮播图管理', icon: '🖼️', path: '/manager/carousel' },
  { label: '评论管理', icon: '💬', path: '/manager/comment' }
]

const handleAction = (path) => {
  router.push(path)
}

// 获取统计数据
const fetchStats = async () => {
  try {
    // 这里可以根据实际的API接口来获取数据
    // const goodsRes = await request.get('/goods/count')
    // const ordersRes = await request.get('/orders/count')
    // const usersRes = await request.get('/user/count')
    // stats[0].value = goodsRes.data
    // stats[1].value = ordersRes.data
    // stats[2].value = usersRes.data
  } catch (error) {
    console.error('获取统计数据失败', error)
  }
}

onMounted(() => {
  fetchStats()
})
</script>

<style scoped>
.dashboard-container {
  padding: 24px;
  max-width: 1400px;
  margin: 0 auto;
}

/* Hero Section */
.hero-section {
  background: linear-gradient(135deg, #8B1A1A 0%, #C41E3A 100%);
  border-radius: 24px;
  padding: 60px 50px;
  margin-bottom: 32px;
  box-shadow: 0 20px 60px rgba(139, 26, 26, 0.3);
  text-align: center;
  color: white;
  position: relative;
  overflow: hidden;
}

.hero-content {
  position: relative;
  z-index: 2;
}

.hero-title {
  font-size: 42px;
  font-weight: 700;
  margin: 0 0 12px 0;
  letter-spacing: -0.5px;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.hero-subtitle {
  font-size: 20px;
  font-weight: 400;
  margin: 0 0 20px 0;
  opacity: 0.95;
}

.welcome-text {
  font-size: 16px;
  opacity: 0.9;
  margin-top: 10px;
}

.hero-decoration {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
}

.decoration-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  animation: float 20s infinite ease-in-out;
}

.circle-1 {
  width: 300px;
  height: 300px;
  top: -100px;
  right: -50px;
  animation-delay: 0s;
}

.circle-2 {
  width: 200px;
  height: 200px;
  bottom: -80px;
  left: -60px;
  animation-delay: 5s;
}

.circle-3 {
  width: 150px;
  height: 150px;
  top: 50%;
  right: 20%;
  animation-delay: 10s;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -30px) scale(1.1); }
  66% { transform: translate(-20px, 20px) scale(0.9); }
}

/* Stats Grid */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
  margin-bottom: 40px;
}

.stat-card {
  background: white;
  border-radius: 20px;
  padding: 28px;
  display: flex;
  align-items: center;
  gap: 20px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: v-bind('stats[0].color');
  opacity: 0;
  transition: opacity 0.3s ease;
}

.stat-card:nth-child(1)::before { background: linear-gradient(135deg, #8B1A1A 0%, #C41E3A 100%); }
.stat-card:nth-child(2)::before { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
.stat-card:nth-child(3)::before { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
.stat-card:nth-child(4)::before { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); }

.stat-card:hover::before {
  opacity: 1;
}

.stat-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 48px rgba(0, 0, 0, 0.12);
}

.stat-icon {
  width: 64px;
  height: 64px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.icon-emoji {
  font-size: 32px;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
}

.stat-info {
  flex: 1;
}

.stat-value {
  font-size: 36px;
  font-weight: 700;
  color: #1d1d1f;
  line-height: 1;
  margin-bottom: 8px;
  letter-spacing: -0.5px;
}

.stat-label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.stat-trend {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
}

.stat-trend.up {
  background: rgba(67, 233, 123, 0.1);
  color: #43e97b;
}

.stat-trend.down {
  background: rgba(255, 107, 107, 0.1);
  color: #FF6B6B;
}

.stat-trend.stable {
  background: rgba(79, 172, 254, 0.1);
  color: #4FACFE;
}

/* Quick Actions */
.quick-actions {
  margin-bottom: 40px;
}

.section-title {
  font-size: 28px;
  font-weight: 700;
  color: #1d1d1f;
  margin: 0 0 24px 0;
  letter-spacing: -0.3px;
}

.action-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 20px;
}

.action-card {
  background: white;
  border-radius: 18px;
  padding: 28px 24px;
  text-align: center;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.action-card::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(139, 26, 26, 0.05);
  transform: translate(-50%, -50%);
  transition: width 0.6s ease, height 0.6s ease;
}

.action-card:hover::after {
  width: 300px;
  height: 300px;
}

.action-card:hover {
  transform: translateY(-6px) scale(1.02);
  box-shadow: 0 12px 48px rgba(139, 26, 26, 0.15);
  border-color: rgba(139, 26, 26, 0.2);
}

.action-icon {
  font-size: 40px;
  margin-bottom: 14px;
  position: relative;
  z-index: 1;
}

.action-label {
  font-size: 15px;
  font-weight: 600;
  color: #1d1d1f;
  position: relative;
  z-index: 1;
}

/* Info Section */
.info-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 24px;
}

.info-card {
  background: white;
  border-radius: 20px;
  padding: 32px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
}

.info-card:hover {
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.info-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 2px solid rgba(139, 26, 26, 0.08);
}

.header-icon {
  font-size: 24px;
}

.info-title {
  font-size: 20px;
  font-weight: 700;
  color: #1d1d1f;
  margin: 0;
}

.info-content {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.info-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.info-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #8B1A1A;
  margin-top: 6px;
  flex-shrink: 0;
}

.info-dot.success {
  background: #43e97b;
}

.info-content p {
  margin: 0;
  color: #666;
  font-size: 14px;
  line-height: 1.6;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-title {
    font-size: 28px;
  }
  
  .hero-subtitle {
    font-size: 16px;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .action-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .info-section {
    grid-template-columns: 1fr;
  }
  
  .dashboard-container {
    padding: 16px;
  }
}

@media (max-width: 480px) {
  .action-grid {
    grid-template-columns: 1fr;
  }
}
</style>
