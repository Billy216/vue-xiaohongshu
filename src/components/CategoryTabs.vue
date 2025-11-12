<template>
<!-- HTML 部分。用来展示布局 -->
    <!-- 分类标签容器 -->
    <div class="category-tabs">
        <!-- 标签列表容器 -->
        <div class="tabs-container">
            <!-- 循环渲染每个分类标签 -->
            <!-- v-for指令：循环渲染数组中的每个元素 -->
            <!--  -->
            <div 
              v-for="category in categories" 
              :key="category"
              class="tab-item"
              :class="{ active: category === activeCategory }"
              @click="handleTabClick(category)"
            >
                {{ category }}
            </div>
        </div>
  </div>
</template>

<script setup>
// JavaScript - 逻辑。
// 定义组件的props（属性）- 父组件传递的数据
const props = defineProps({
    // 分类数组 - 包含所有可用的分类
    categories: {
        type: Array,    // 类型为数组
        required: true  // 必传属性，父组件必须传递
    },
    // 当前激活的分类 - 用于高亮显示
    activeCategory: {
        type: String,   // 类型为字符串
        required: true  // 必传属性，父组件必须传递
    }
})

// 定义组件的事件 - 子组件向父组件发送的事件
const emit = defineEmits(['switch-category'])

// 处理标签点击事件
const handleTabClick = (category) => {
    // 向父组件发送切换分类事件
    // emit('事件名', 传递的数据)
    emit('switch-category', category)
}
</script>

<style scoped>

/* 分类标签容器样式 */
.category-tabs {
  margin-bottom: 20px;    /* 底部外边距20像素 */
  background: transparent; /* 透明背景 */
  padding: 16px 30px 16px 20px; /* 内边距：上16px，右30px，下16px，左20px */
  width: 100%;            /* 宽度占满父容器 */
}

/* 标签列表容器样式 */
.tabs-container {
  display: flex;          /* 使用flex布局，标签水平排列 */
  gap: 24px;              /* 子元素间距24像素 */
  padding: 0;             /* 无内边距 */
  overflow-x: auto;       /* 水平滚动，当标签过多时可以滚动 */
  scrollbar-width: none;  /* 隐藏滚动条（Firefox） */
  -ms-overflow-style: none; /* 隐藏滚动条（IE） */
}

/* 隐藏滚动条（Webkit浏览器，如Chrome、Safari） */
.tabs-container::-webkit-scrollbar {
  display: none;
}

/* 标签项样式 */
.tab-item {
  padding: 8px 0;         /* 上下内边距8像素 */
  cursor: pointer;        /* 鼠标指针样式为手型 */
  font-size: 14px;        /* 字体大小14像素 */
  font-weight: 500;       /* 字体粗细为中等 */
  color: #666;            /* 字体颜色为灰色 */
  white-space: nowrap;    /* 不换行，保持标签在一行 */
  transition: all 0.2s;  /* 过渡动画，所有属性变化0.2秒 */
  background: transparent; /* 透明背景 */
  border-bottom: 2px solid transparent; /* 底部边框透明，为激活状态预留 */
}

/* 标签项悬停效果 */
.tab-item:hover {
  color: #333;            /* 悬停时字体颜色为深灰色 */
}

/* 激活状态的标签项 */
.tab-item.active {
  color: #ff2442;         /* 激活时字体颜色为红色 */
  border-bottom-color: #ff2442; /* 激活时底部边框颜色为红色 */
}

/* 激活状态悬停效果 */
.tab-item.active:hover {
  color: #ff2442;         /* 激活状态悬停时保持红色 */
}

</style>