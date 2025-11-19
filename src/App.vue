<script setup>
// 使用组件第一步：导入组件
import Header from './components/Header.vue'
import Siderbar from './components/Siderbar.vue';
import CategoryTabs from './components/CategoryTabs.vue';
import { ref, reactive } from 'vue'

// 当前选中的分类 - 使用ref创建响应式数据
// ref用于基本数据类型，如字符串、数字、布尔值
const activeCategory = ref('推荐')

// 分类数据 - 定义所有可用的分类标签
// 这是一个静态数组，包含小红书常见的分
// 类
const categories = [
  '推荐', '学习', '生活', '美食', '穿搭', '旅行', '运动', '娱乐', '职场', '情感'
]
</script>

<template>
<!-- 使用组件第二部: 直接使用 -->
<!-- 应用根容器 - 整个应用的包装器 -->
<div class="app">
    <!-- 顶部导航栏组件 - 包含Logo、搜索框、用户操作 -->
    <Header />
    
    <!-- 主容器 - 使用flex布局，包含侧边栏和主内容区 -->
    <div class="main-container">
      <!-- 左侧导航栏组件 - 包含主要功能入口 -->
      <Siderbar></Siderbar>
      
      <!-- 主内容区域 - 包含分类标签和内容网格 -->
      <div class="content-area">
        <!-- 分类标签栏组件 - 传递数据和事件 -->
        <!-- :categories 是props传递，将categories数组传递给子组件 -->
        <!-- :active-category 是props传递，将当前激活的分类传递给子组件 -->
        <!-- @switch-category 是事件监听，监听子组件发出的switch-category事件 -->
        <CategoryTabs 
          :categories="categories" 
          :active-category="activeCategory"
          @switch-category="switchCategory"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 主容器样式 - 使用flex布局实现整体布局 */
.main-container {
  display: flex;      /* 使用flex布局，子元素水平排列 */
  width: 100%;        /* 宽度占满父容器 */
  padding-top: 60px;  /* 顶部内边距，为固定头部留出空间 */
  box-sizing: border-box; /* 包含内边距在宽度计算中 */
}

/* 内容区域样式 */
.content-area {
  flex: 1;            /* 占据剩余空间，让内容区域自适应 */
  margin-left: 80px;  /* 左侧外边距，为侧边栏留出空间 */
  padding: 0;         /* 无内边距 */
  background: white;   /* 背景色为白色 */
  min-width: 0;       /* 防止flex项目收缩，确保内容正常显示 */
}
</style>