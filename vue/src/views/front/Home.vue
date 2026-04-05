<template>
  <div class="front-container">
    <!-- Hero Section - 轮播图 -->
    <div class="hero-section">
      <div class="carousel-wrapper">
        <el-carousel height="480px" indicator-position="outside" class="main-carousel">
          <el-carousel-item v-for="item in data.carouselList" :key="item.id">
            <div 
              class="carousel-item" 
              @click="router.push('/front/goodsDetail?id=' + item.goodsId)"
            >
              <img :src="item.img" alt="" class="carousel-image">
              <div class="carousel-overlay">
                <div class="carousel-content">
                  <h3 class="carousel-title">探索校园好物</h3>
                  <p class="carousel-subtitle">发现更多精彩商品</p>
                </div>
              </div>
            </div>
          </el-carousel-item>
        </el-carousel>
      </div>
      
      <!-- 推荐商品侧边栏 -->
      <div class="recommend-sidebar">
        <div class="sidebar-header">
          <div class="header-icon">❤️</div>
          <h3 class="sidebar-title">为你推荐</h3>
        </div>
        <div class="recommend-list">
          <div 
            class="recommend-item" 
            @click="router.push('/front/goodsDetail?id=' + item.id)"
            v-for="item in data.recommendGoods" 
            :key="item.id"
          >
            <img :src="item.img" alt="" class="recommend-image">
            <div class="recommend-info">
              <div class="recommend-name line2">{{ item.name }}</div>
              <div class="recommend-price">
                <span class="price-symbol">￥</span>
                <span class="price-value">{{ item.price }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 热销商品区域 -->
    <div class="section-card">
      <div class="section-header">
        <div class="header-left">
          <div class="header-icon">🔥</div>
          <h2 class="section-title">热销商品</h2>
        </div>
        <div 
          class="view-more" 
          @click="router.push('/front/goods')"
        >
          查看更多
          <el-icon><ArrowRight /></el-icon>
        </div>
      </div>
      
      <div class="goods-grid">
        <div 
          class="goods-card" 
          @click="router.push('/front/goodsDetail?id=' + item.id)"
          v-for="item in data.hotGoods" 
          :key="item.id"
        >
          <div class="goods-image-wrapper">
            <img :src="item.img" alt="" class="goods-image">
            <div class="goods-badge hot-badge">热销</div>
          </div>
          <div class="goods-info">
            <h3 class="goods-name line1">{{ item.name }}</h3>
            <div class="goods-meta">
              <div class="goods-price">
                <span class="price-symbol">￥</span>
                <span class="price-value">{{ item.price }}</span>
              </div>
              <div class="goods-sales">
                <el-icon><ShoppingCart /></el-icon>
                <span>销量：{{ item.saleCount }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 最新上架区域 -->
    <div class="section-card">
      <div class="section-header">
        <div class="header-left">
          <div class="header-icon">✨</div>
          <h2 class="section-title">最新上架</h2>
        </div>
        <div 
          class="view-more" 
          @click="router.push('/front/goods')"
        >
          查看更多
          <el-icon><ArrowRight /></el-icon>
        </div>
      </div>
      
      <div class="goods-grid">
        <div 
          class="goods-card" 
          @click="router.push('/front/goodsDetail?id=' + item.id)"
          v-for="item in data.newGoods" 
          :key="item.id"
        >
          <div class="goods-image-wrapper">
            <img :src="item.img" alt="" class="goods-image">
            <div class="goods-badge new-badge">新品</div>
          </div>
          <div class="goods-info">
            <h3 class="goods-name line1">{{ item.name }}</h3>
            <div class="goods-meta">
              <div class="goods-price">
                <span class="price-symbol">￥</span>
                <span class="price-value">{{ item.price }}</span>
              </div>
              <div class="goods-sales">
                <el-icon><ShoppingCart /></el-icon>
                <span>销量：{{ item.saleCount }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from "vue";
import request from "@/utils/request";
import router from "@/router";
import { ArrowRight, ShoppingCart } from "@element-plus/icons-vue";

const data = reactive({
  carouselList: [],
  hotGoods: [],
  newGoods: [],
  recommendGoods: [],
})

request.get('/carousel/selectAll').then(res => {
  data.carouselList = res.data
})

request.get('/goods/selectAll', {
  params: {
    status: '上架'
  }
}).then(res => {
  data.hotGoods = res.data.sort((v1, v2) => v2.saleCount - v1.saleCount).splice(0, 4)
})

request.get('/goods/selectAll', {
  params: {
    status: '上架'
  }
}).then(res => {
  data.newGoods = res.data.splice(0, 4)
})

request.get('/goods/selectAll', {
  params: {
    status: '上架'
  }
}).then(res => {
  data.recommendGoods = res.data.filter(v => v.recommend === '是').splice(0, 5)
})
</script>

<style scoped>
/* Hero Section */
.hero-section {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 24px;
  margin-bottom: 32px;
}

.carousel-wrapper {
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
}

.main-carousel :deep(.el-carousel__container) {
  border-radius: 24px;
  overflow: hidden;
}

.carousel-item {
  position: relative;
  width: 100%;
  height: 100%;
  cursor: pointer;
  overflow: hidden;
}

.carousel-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.carousel-item:hover .carousel-image {
  transform: scale(1.05);
}

.carousel-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.6), transparent);
  padding: 40px 30px 30px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.carousel-item:hover .carousel-overlay {
  opacity: 1;
}

.carousel-content {
  color: white;
}

.carousel-title {
  font-size: 24px;
  font-weight: 700;
  margin: 0 0 8px 0;
  letter-spacing: 0.5px;
}

.carousel-subtitle {
  font-size: 14px;
  margin: 0;
  opacity: 0.9;
}

/* Recommend Sidebar */
.recommend-sidebar {
  background: white;
  border-radius: 24px;
  padding: 24px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  height: 480px;
}

.sidebar-header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding-bottom: 16px;
  border-bottom: 2px solid rgba(139, 26, 26, 0.1);
}

.header-icon {
  font-size: 24px;
  line-height: 1;
}

.sidebar-title {
  font-size: 20px;
  font-weight: 700;
  color: #8B1A1A;
  margin: 0;
  letter-spacing: 0.5px;
}

.recommend-list {
  flex: 1;
  overflow-y: auto;
  padding: 16px 0;
}

.recommend-list::-webkit-scrollbar {
  width: 4px;
}

.recommend-list::-webkit-scrollbar-thumb {
  background: rgba(139, 26, 26, 0.2);
  border-radius: 2px;
}

.recommend-item {
  display: flex;
  gap: 12px;
  padding: 12px;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  margin-bottom: 8px;
}

.recommend-item:hover {
  background: rgba(139, 26, 26, 0.04);
  transform: translateX(4px);
}

.recommend-image {
  width: 70px;
  height: 70px;
  border-radius: 10px;
  object-fit: cover;
  flex-shrink: 0;
}

.recommend-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
}

.recommend-name {
  font-size: 13px;
  color: #1d1d1f;
  line-height: 1.5;
  font-weight: 500;
}

.recommend-price {
  color: #C41E3A;
  font-weight: 700;
}

.price-symbol {
  font-size: 12px;
}

.price-value {
  font-size: 18px;
}

/* Section Card */
.section-card {
  background: white;
  border-radius: 24px;
  padding: 32px;
  margin-bottom: 32px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
  padding-bottom: 16px;
  border-bottom: 2px solid rgba(139, 26, 26, 0.08);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.section-title {
  font-size: 24px;
  font-weight: 700;
  color: #1d1d1f;
  margin: 0;
  letter-spacing: 0.5px;
}

.view-more {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #8B1A1A;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 8px 16px;
  border-radius: 980px;
}

.view-more:hover {
  background: rgba(139, 26, 26, 0.08);
  gap: 10px;
}

.view-more .el-icon {
  font-size: 16px;
  transition: transform 0.3s ease;
}

.view-more:hover .el-icon {
  transform: translateX(4px);
}

/* Goods Grid */
.goods-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 24px;
}

.goods-card {
  background: white;
  border-radius: 18px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid rgba(0, 0, 0, 0.06);
}

.goods-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 48px rgba(139, 26, 26, 0.15);
  border-color: rgba(139, 26, 26, 0.2);
}

.goods-image-wrapper {
  position: relative;
  width: 100%;
  height: 260px;
  overflow: hidden;
  background: #f5f5f7;
}

.goods-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.goods-card:hover .goods-image {
  transform: scale(1.08);
}

.goods-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 6px 14px;
  border-radius: 980px;
  font-size: 12px;
  font-weight: 700;
  color: white;
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.hot-badge {
  background: linear-gradient(135deg, #FF6B6B 0%, #C41E3A 100%);
}

.new-badge {
  background: linear-gradient(135deg, #4FACFE 0%, #00F2FE 100%);
}

.goods-info {
  padding: 18px;
}

.goods-name {
  font-size: 15px;
  font-weight: 600;
  color: #1d1d1f;
  margin: 0 0 12px 0;
  line-height: 1.5;
}

.goods-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.goods-price {
  color: #C41E3A;
  font-weight: 700;
}

.goods-price .price-symbol {
  font-size: 14px;
}

.goods-price .price-value {
  font-size: 22px;
}

.goods-sales {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: #666;
}

.goods-sales .el-icon {
  font-size: 14px;
}

/* Responsive */
@media (max-width: 1200px) {
  .hero-section {
    grid-template-columns: 1fr;
  }
  
  .recommend-sidebar {
    height: auto;
    max-height: 480px;
  }
}

@media (max-width: 768px) {
  .goods-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
  
  .section-card {
    padding: 20px;
  }
  
  .section-title {
    font-size: 20px;
  }
}

@media (max-width: 480px) {
  .goods-grid {
    grid-template-columns: 1fr;
  }
}
</style>