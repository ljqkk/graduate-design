<template>
  <div>
    <!-- Apple Design 风格导航栏 -->
    <div class="front-header">
      <div class="header-content">
        <div class="logo-section">
          <div class="logo-wrapper" @click="router.push('/front/home')">
            <div class="logo-icon">🎓</div>
            <div class="logo-text">
              <span class="logo-title">江西师大</span>
              <span class="logo-subtitle">校园购物商城</span>
            </div>
          </div>
        </div>
        
        <div class="nav-section">
          <el-menu 
            router 
            :default-active="router.currentRoute.value.path" 
            mode="horizontal"
            class="nav-menu"
          >
            <el-menu-item index="/front/home">
              <el-icon><HomeFilled /></el-icon>
              <span>首页</span>
            </el-menu-item>
            <el-menu-item index="/front/goods">
              <el-icon><ShoppingBag /></el-icon>
              <span>精选商品</span>
            </el-menu-item>
            <el-menu-item index="/front/cart">
              <el-icon><ShoppingCart /></el-icon>
              <span>购物车</span>
            </el-menu-item>
            <el-menu-item index="/front/userOrders">
              <el-icon><Document /></el-icon>
              <span>我的订单</span>
            </el-menu-item>
          </el-menu>
        </div>
        
        <div class="search-section" v-if="router.currentRoute.value.path !== '/front/goods'">
          <el-input 
            @keyup.enter="search" 
            prefix-icon="Search" 
            class="search-input" 
            v-model="data.goodsName" 
            placeholder="搜索商品..."
          ></el-input>
        </div>
        
        <div class="user-section">
          <el-dropdown>
            <div class="user-info">
              <img 
                class="user-avatar" 
                :src="data.user.avatar || 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png'" 
                alt=""
              >
              <span class="user-name">{{ data.user.name || '同学' }}</span>
              <el-icon class="dropdown-icon"><ArrowDown /></el-icon>
            </div>
            <template #dropdown>
              <el-dropdown-menu class="custom-dropdown">
                <el-dropdown-item @click.native="router.push('/front/userRecharge')">
                  <el-icon><Wallet /></el-icon>
                  <span>我的充值</span>
                </el-dropdown-item>
                <el-dropdown-item @click.native="router.push('/front/userCollect')">
                  <el-icon><Star /></el-icon>
                  <span>我的收藏</span>
                </el-dropdown-item>
                <el-dropdown-item @click.native="router.push('/front/userComment')">
                  <el-icon><ChatDotRound /></el-icon>
                  <span>我的评价</span>
                </el-dropdown-item>
                <el-dropdown-item divided @click.native="router.push('/front/person')">
                  <el-icon><User /></el-icon>
                  <span>个人信息</span>
                </el-dropdown-item>
                <el-dropdown-item @click.native="router.push('/front/password')">
                  <el-icon><Lock /></el-icon>
                  <span>修改密码</span>
                </el-dropdown-item>
                <el-dropdown-item divided @click.native="logout">
                  <el-icon><SwitchButton /></el-icon>
                  <span>退出登录</span>
                </el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </div>
    </div>

    <div class="front-main">
      <router-view @updateUser="updateUser" />
    </div>

    <Footer />
  </div>
</template>

<script setup>
import { reactive } from "vue";
import router from "@/router";
import {ElMessage} from "element-plus";
import Footer from "@/components/Footer.vue";
import { HomeFilled, ShoppingBag, ShoppingCart, Document, ArrowDown, Wallet, Star, ChatDotRound, User, Lock, SwitchButton } from "@element-plus/icons-vue";

const data = reactive({
  user: JSON.parse(localStorage.getItem('system-user') || '{}'),
  goodsName: null
})

const search = () => {
  if (data.goodsName) {
    router.push('/front/goods?name=' + data.goodsName)
    data.goodsName = null
  }
}

if (!data.user?.id) {
  ElMessage.error('请登录！')
  router.push('/login')
}

const logout = () => {
  localStorage.removeItem('system-user')
  router.push('/login')
  ElMessage.success('退出成功')
}

// 更新Front里面的user对象为最新值
const updateUser = () => {
  data.user = JSON.parse(localStorage.getItem('system-user') || '{}')
}
</script>

<style scoped>
/* Header Styles */
.front-header {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.05);
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 40px;
  height: 70px;
  display: flex;
  align-items: center;
  gap: 30px;
}

/* Logo Section */
.logo-section {
  flex-shrink: 0;
}

.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.logo-wrapper:hover {
  transform: scale(1.02);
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

/* Navigation Section */
.nav-section {
  flex: 1;
}

.nav-menu {
  border: none !important;
  background: transparent !important;
  justify-content: center;
}

.nav-menu :deep(.el-menu-item) {
  height: 70px;
  line-height: 70px;
  border: none !important;
  color: #1d1d1f;
  font-weight: 500;
  font-size: 15px;
  padding: 0 20px;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 6px;
}

.nav-menu :deep(.el-menu-item .el-icon) {
  font-size: 18px;
}

.nav-menu :deep(.el-menu-item:hover) {
  background: rgba(139, 26, 26, 0.05) !important;
  color: #8B1A1A !important;
}

.nav-menu :deep(.el-menu-item.is-active) {
  background: rgba(139, 26, 26, 0.08) !important;
  color: #8B1A1A !important;
  font-weight: 600;
}

.nav-menu :deep(.el-menu-item.is-active::after) {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 3px;
  background: linear-gradient(90deg, #8B1A1A, #C41E3A);
  border-radius: 2px;
}

/* Search Section */
.search-section {
  flex-shrink: 0;
}

.search-input {
  width: 280px;
}

.search-input :deep(.el-input__wrapper) {
  border-radius: 980px;
  padding: 10px 18px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  transition: all 0.3s ease;
  background: rgba(245, 245, 247, 0.8);
}

.search-input :deep(.el-input__wrapper:hover) {
  box-shadow: 0 4px 12px rgba(139, 26, 26, 0.1);
  background: rgba(255, 255, 255, 1);
}

.search-input :deep(.el-input__wrapper.is-focus) {
  box-shadow: 0 0 0 3px rgba(139, 26, 26, 0.1);
  background: rgba(255, 255, 255, 1);
}

/* User Section */
.user-section {
  flex-shrink: 0;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 6px 12px;
  border-radius: 980px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: rgba(245, 245, 247, 0.6);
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
  transition: all 0.3s ease;
}

.user-info:hover .user-avatar {
  border-color: #8B1A1A;
}

.user-name {
  color: #1d1d1f;
  font-weight: 500;
  font-size: 14px;
  max-width: 100px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.dropdown-icon {
  font-size: 12px;
  color: #666;
  transition: transform 0.3s ease;
}

.user-info:hover .dropdown-icon {
  transform: rotate(180deg);
}

/* Custom Dropdown */
.custom-dropdown {
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  border: 1px solid rgba(0, 0, 0, 0.05);
  padding: 8px 0;
}

.custom-dropdown :deep(.el-dropdown-menu__item) {
  padding: 10px 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  transition: all 0.2s ease;
}

.custom-dropdown :deep(.el-dropdown-menu__item:hover) {
  background: rgba(139, 26, 26, 0.05);
  color: #8B1A1A;
}

.custom-dropdown :deep(.el-dropdown-menu__item .el-icon) {
  font-size: 16px;
}

/* Main Content */
.front-main {
  background: #f5f5f7;
  min-height: calc(100vh - 70px);
}

/* Responsive */
@media (max-width: 1200px) {
  .header-content {
    padding: 0 20px;
    gap: 20px;
  }
  
  .search-input {
    width: 220px;
  }
}

@media (max-width: 992px) {
  .search-section {
    display: none;
  }
  
  .nav-menu :deep(.el-menu-item span) {
    display: none;
  }
}
</style>