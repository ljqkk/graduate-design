<template>
  <div class="manager-container">
    <!-- Apple Design 风格顶部栏 -->
    <div class="manager-header">
      <div class="header-content">
        <div class="logo-section">
          <div class="logo-icon">🎓</div>
          <div class="logo-text">
            <span class="logo-title">江西师范大学</span>
            <span class="logo-subtitle">后台管理系统</span>
          </div>
        </div>
        
        <div class="user-section">
          <div class="user-info">
            <img 
              class="user-avatar" 
              :src="data.user.avatar || 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png'" 
              alt=""
            >
            <span class="user-name">{{ data.user.name || '管理员' }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="manager-body">
      <!-- Apple Design 风格侧边栏 -->
      <div class="sidebar">
        <el-menu
          router
          :default-active="router.currentRoute.value.path"
          :default-openeds="['user', 'info']"
          class="sidebar-menu"
        >
          <el-menu-item index="/manager/home" class="menu-item-home">
            <el-icon><HomeFilled /></el-icon>
            <span>系统首页</span>
          </el-menu-item>
          
          <el-menu-item index="/manager/dataManager">
            <el-icon><TrendCharts /></el-icon>
            <span>数据统计</span>
          </el-menu-item>
          
          <el-divider class="menu-divider" />
          
          <el-sub-menu index="info" class="submenu">
            <template #title>
              <el-icon><Memo /></el-icon>
              <span>信息管理</span>
            </template>
            <el-menu-item index="/manager/orders">
              <el-icon><Document /></el-icon>
              <span>订单信息</span>
            </el-menu-item>
            <el-menu-item index="/manager/category">
              <el-icon><Menu /></el-icon>
              <span>商品分类</span>
            </el-menu-item>
            <el-menu-item index="/manager/goods">
              <el-icon><Goods /></el-icon>
              <span>商品信息</span>
            </el-menu-item>
            <el-menu-item index="/manager/carousel">
              <el-icon><Picture /></el-icon>
              <span>轮播图信息</span>
            </el-menu-item>
            <el-menu-item index="/manager/comment">
              <el-icon><ChatDotRound /></el-icon>
              <span>订单评价</span>
            </el-menu-item>
            <el-menu-item index="/manager/collect">
              <el-icon><Star /></el-icon>
              <span>用户收藏</span>
            </el-menu-item>
            <el-menu-item index="/manager/recharge">
              <el-icon><Wallet /></el-icon>
              <span>用户充值</span>
            </el-menu-item>
          </el-sub-menu>
          
          <el-divider class="menu-divider" />
          
          <el-sub-menu index="user" class="submenu">
            <template #title>
              <el-icon><User /></el-icon>
              <span>用户管理</span>
            </template>
            <el-menu-item index="/manager/user">
              <el-icon><User /></el-icon>
              <span>普通用户</span>
            </el-menu-item>
            <el-menu-item index="/manager/admin">
              <el-icon><UserFilled /></el-icon>
              <span>管理员信息</span>
            </el-menu-item>
          </el-sub-menu>
          
          <el-divider class="menu-divider" />
          
          <el-menu-item index="/manager/person">
            <el-icon><User /></el-icon>
            <span>个人信息</span>
          </el-menu-item>
          
          <el-menu-item index="/manager/password">
            <el-icon><Lock /></el-icon>
            <span>修改密码</span>
          </el-menu-item>
          
          <el-divider class="menu-divider" />
          
          <el-menu-item @click="logout" class="menu-item-logout">
            <el-icon><SwitchButton /></el-icon>
            <span>退出系统</span>
          </el-menu-item>
        </el-menu>
      </div>
      
      <!-- 主内容区域 -->
      <div class="main-content">
        <router-view @updateUser="updateUser" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from "vue";
import router from "@/router";
import {ElMessage} from "element-plus";
import { HomeFilled, TrendCharts, Memo, Document, Menu, Goods, Picture, ChatDotRound, Star, Wallet, User, UserFilled, Lock, SwitchButton } from "@element-plus/icons-vue";

const data = reactive({
  user: JSON.parse(localStorage.getItem('system-user') || '{}')
})

if (!data.user?.id) {
  ElMessage.error('请登录！')
  router.push('/login')
}

const updateUser = () => {
  data.user = JSON.parse(localStorage.getItem('system-user') || '{}')
}

const logout = () => {
  router.push('/login')
  ElMessage.success('退出成功')
  localStorage.removeItem('system-user')
}
</script>

<style scoped>
.manager-container {
  min-height: 100vh;
  background: #f5f5f7;
}

/* Header Styles */
.manager-header {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.header-content {
  max-width: 100%;
  padding: 0 30px;
  height: 70px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  font-size: 36px;
  line-height: 1;
  filter: drop-shadow(0 2px 8px rgba(139, 26, 26, 0.2));
}

.logo-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.logo-title {
  font-size: 18px;
  font-weight: 700;
  color: #8B1A1A;
  letter-spacing: 1px;
  line-height: 1.2;
}

.logo-subtitle {
  font-size: 11px;
  color: #666;
  font-weight: 500;
  letter-spacing: 0.5px;
}

.user-section {
  display: flex;
  align-items: center;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 16px;
  border-radius: 980px;
  background: rgba(245, 245, 247, 0.6);
  transition: all 0.3s ease;
}

.user-info:hover {
  background: rgba(139, 26, 26, 0.08);
}

.user-avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid rgba(139, 26, 26, 0.2);
}

.user-name {
  color: #1d1d1f;
  font-weight: 500;
  font-size: 14px;
}

/* Body Layout */
.manager-body {
  display: flex;
  min-height: calc(100vh - 70px);
}

/* Sidebar Styles */
.sidebar {
  width: 240px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-right: 1px solid rgba(0, 0, 0, 0.05);
  overflow-y: auto;
  transition: all 0.3s ease;
}

.sidebar-menu {
  border: none !important;
  background: transparent !important;
  padding: 12px 0;
}

.sidebar-menu :deep(.el-menu-item) {
  height: 48px;
  line-height: 48px;
  margin: 4px 12px;
  border-radius: 10px;
  color: #1d1d1f;
  font-weight: 500;
  font-size: 14px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  display: flex;
  align-items: center;
  gap: 12px;
}

.sidebar-menu :deep(.el-menu-item .el-icon) {
  font-size: 18px;
  color: #666;
  transition: all 0.3s ease;
}

.sidebar-menu :deep(.el-menu-item:hover) {
  background: rgba(139, 26, 26, 0.06) !important;
  color: #8B1A1A !important;
}

.sidebar-menu :deep(.el-menu-item:hover .el-icon) {
  color: #8B1A1A;
}

.sidebar-menu :deep(.el-menu-item.is-active) {
  background: linear-gradient(135deg, rgba(139, 26, 26, 0.1) 0%, rgba(196, 30, 58, 0.1) 100%) !important;
  color: #8B1A1A !important;
  font-weight: 600;
  box-shadow: 0 2px 8px rgba(139, 26, 26, 0.1);
}

.sidebar-menu :deep(.el-menu-item.is-active .el-icon) {
  color: #8B1A1A;
}

.menu-item-home {
  margin-bottom: 8px;
}

.menu-item-logout {
  color: #C41E3A !important;
}

.menu-item-logout:hover {
  background: rgba(196, 30, 58, 0.1) !important;
}

.menu-divider {
  margin: 12px 20px;
  border-color: rgba(0, 0, 0, 0.06);
}

.submenu :deep(.el-sub-menu__title) {
  height: 48px;
  line-height: 48px;
  margin: 4px 12px;
  border-radius: 10px;
  color: #1d1d1f;
  font-weight: 500;
  font-size: 14px;
  transition: all 0.3s ease;
}

.submenu :deep(.el-sub-menu__title:hover) {
  background: rgba(139, 26, 26, 0.06) !important;
  color: #8B1A1A !important;
}

.submenu :deep(.el-sub-menu__icon-arrow) {
  color: #666;
  transition: transform 0.3s ease;
}

.submenu :deep(.el-menu) {
  background: transparent !important;
  padding: 4px 0;
}

.submenu :deep(.el-menu .el-menu-item) {
  height: 42px;
  line-height: 42px;
  padding-left: 52px !important;
  margin: 2px 12px;
  font-size: 13px;
}

/* Main Content */
.main-content {
  flex: 1;
  padding: 24px;
  background: #f5f5f7;
  overflow-y: auto;
  min-height: calc(100vh - 70px);
}

/* Scrollbar Styles */
.sidebar::-webkit-scrollbar {
  width: 6px;
}

.sidebar::-webkit-scrollbar-track {
  background: transparent;
}

.sidebar::-webkit-scrollbar-thumb {
  background: rgba(139, 26, 26, 0.2);
  border-radius: 3px;
}

.sidebar::-webkit-scrollbar-thumb:hover {
  background: rgba(139, 26, 26, 0.3);
}

/* Responsive */
@media (max-width: 768px) {
  .sidebar {
    width: 200px;
  }
  
  .logo-subtitle {
    display: none;
  }
}
</style>