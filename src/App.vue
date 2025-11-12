<script setup>
// 使用组件第一步：导入组件
import Header from './components/Header.vue'
import Siderbar from './components/Siderbar.vue';
import categoryTabs from './components/categoryTabs.vue';

// 当前选中的分类 - 使用ref创建响应式数据
// ref用于基本数据类型，如字符串、数字、布尔值
const activeCategory = ref('推荐')

// 分类数据 - 定义所有可用的分类标签
// 这是一个静态数组，包含小红书常见的分类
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

</style>