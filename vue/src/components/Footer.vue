<template>
  <div class="footer-container">
    <div class="footer-content">
      <div class="footer-section">
        <div class="footer-logo">
          <div class="logo-icon">🎓</div>
          <div class="logo-text">
            <div class="logo-title">江西师范大学</div>
            <div class="logo-subtitle">校园购物商城</div>
          </div>
        </div>
        <p class="footer-description">
          为江西师范大学师生提供便捷的校园购物体验，打造智慧校园生活服务平台。
        </p>
      </div>
      
      <div class="footer-section">
        <h4 class="section-title">快速链接</h4>
        <ul class="footer-links">
          <li><a href="/front/home">首页</a></li>
          <li><a href="/front/goods">精选商品</a></li>
          <li><a href="/front/cart">购物车</a></li>
          <li><a href="/front/userOrders">我的订单</a></li>
        </ul>
      </div>
      
      <div class="footer-section">
        <h4 class="section-title">联系我们</h4>
        <ul class="contact-info">
          <li>
            <span class="contact-icon">📞</span>
            <span>联系电话：0791-8888-8888</span>
          </li>
          <li>
            <span class="contact-icon">📧</span>
            <span>邮箱：jxnu@jxnu.edu.cn</span>
          </li>
          <li>
            <span class="contact-icon">📍</span>
            <span>地址：江西省南昌市紫阳大道99号</span>
          </li>
        </ul>
      </div>
      
      <div class="footer-section">
        <h4 class="section-title">关注我们</h4>
        <div class="social-links">
          <div class="social-item">
            <div class="social-icon">💬</div>
            <span>微信公众号</span>
          </div>
          <div class="social-item">
            <div class="social-icon">📱</div>
            <span>官方微博</span>
          </div>
        </div>
      </div>
    </div>
    
    <div class="footer-bottom">
      <div class="bottom-content">
        <p>© 2026 江西师范大学校园购物商城. All Rights Reserved.</p>
        <p class="beian">
          <span>赣ICP备XXXXXXXX号</span>
          <span class="divider">|</span>
          <span>赣公网安备 XXXXXXXXXXXXX号</span>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.footer-container {
  background: linear-gradient(135deg, #1d1d1f 0%, #2d2d2f 100%);
  color: white;
  margin-top: 60px;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 60px 40px 40px;
  display: grid;
  grid-template-columns: 2fr 1fr 1.5fr 1fr;
  gap: 50px;
}

.footer-section {
  display: flex;
  flex-direction: column;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 18px;
}

.logo-icon {
  font-size: 42px;
  line-height: 1;
  filter: drop-shadow(0 2px 8px rgba(255, 255, 255, 0.1));
}

.logo-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.logo-title {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 1px;
  background: linear-gradient(135deg, #fff 0%, #e0e0e0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.logo-subtitle {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
  font-weight: 500;
  letter-spacing: 0.5px;
}

.footer-description {
  color: rgba(255, 255, 255, 0.7);
  font-size: 14px;
  line-height: 1.8;
  margin: 0;
  max-width: 350px;
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  margin: 0 0 20px 0;
  color: white;
  letter-spacing: 0.5px;
  position: relative;
  padding-bottom: 12px;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 30px;
  height: 2px;
  background: linear-gradient(90deg, #8B1A1A, #C41E3A);
  border-radius: 1px;
}

.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-links li a {
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  font-size: 14px;
  transition: all 0.3s ease;
  display: inline-block;
}

.footer-links li a:hover {
  color: white;
  transform: translateX(4px);
}

.contact-info {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.contact-info li {
  display: flex;
  align-items: center;
  gap: 10px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 14px;
}

.contact-icon {
  font-size: 18px;
  flex-shrink: 0;
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.social-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
  cursor: pointer;
}

.social-item:hover {
  background: rgba(139, 26, 26, 0.2);
  transform: translateX(4px);
}

.social-icon {
  font-size: 20px;
}

.social-item span {
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
}

/* Footer Bottom */
.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding: 24px 40px;
}

.bottom-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.bottom-content p {
  margin: 0;
  color: rgba(255, 255, 255, 0.5);
  font-size: 13px;
}

.beian {
  display: flex;
  align-items: center;
  gap: 12px;
}

.divider {
  color: rgba(255, 255, 255, 0.3);
}

/* Responsive */
@media (max-width: 1200px) {
  .footer-content {
    grid-template-columns: repeat(2, 1fr);
    gap: 40px;
  }
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    padding: 40px 20px 30px;
    gap: 30px;
  }
  
  .footer-bottom {
    padding: 20px;
  }
  
  .bottom-content {
    flex-direction: column;
    text-align: center;
  }
  
  .beian {
    flex-direction: column;
    gap: 8px;
  }
  
  .divider {
    display: none;
  }
}
</style>