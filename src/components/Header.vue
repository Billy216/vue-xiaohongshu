<template>
    <!-- HTML 部分。用来展示布局 -->
    <header class="header-container">

         <!-- Logo区域 - 包含小红书Logo -->
        <div class="logo">
            <!-- 小红书Logo图片 - 使用相对路径引用assets中的图片 -->
            <img src="/src/assets/xiaohongshu.png" alt="小红书" class="logo-image" />
        </div>

    </header>
</template>
    
<script setup>
// JavaScript - 逻辑。
</script>

<style scoped>
/* CSS -- 控制样式 */
/* 头部导航栏样式 */
.header {
  position: fixed;        /* 固定定位 */
  top: 0;                 /* 距离顶部0像素 */
  left: 0;                /* 距离左边0像素 */
  right: 0;               /* 距离右边0像素 */
  background: white;      /* 背景色为白色 */
  border-bottom: 1px solid #e8e8e8; /* 底部边框，颜色为浅灰色 */
  z-index: 1000;         /* 层级，确保在其他元素之上 */
  height: 60px;           /* 固定高度60像素 */
}

/* Logo区域样式 */
.logo {
  display: flex;         /* 使用flex布局 */
  align-items: center;    /* 垂直居中对齐 */
  justify-content: flex-start; /* 左对齐 */
}

/* Logo图片样式 */
.logo-image {
  height: 30px;           /* 高度35像素 */
  width: auto;            /* 宽度自适应，保持比例 */
  object-fit: contain;    /* 保持图片比例，完整显示 */
  transition: all 0.3s ease; /* 过渡动画，所有属性变化0.3秒 */
  cursor: pointer;        /* 鼠标指针样式为手型 */
}
</style>