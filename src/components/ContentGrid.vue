<template>
  <!-- 内容网格容器 -->
  <div class="content-grid">
    <!-- 循环渲染每个内容卡片 -->
    <!-- v-for指令：循环渲染contentData数组中的每个元素 -->
    <div 
      v-for="item in contentData" 
      :key="item.id"
      class="content-card"
    >
      <!-- 图片类型内容 -->
      <!-- v-if指令：条件渲染，只有当item.type为'image'时才显示 -->
      <div v-if="item.type === 'image'" class="card-image">
        <!-- 内容图片 - 使用动态绑定显示图片 -->
        <img :src="item.image" :alt="item.title" />
      </div>
      
      <!-- 文本类型内容 -->
      <!-- v-else-if指令：条件渲染，当item.type为'text'时显示 -->
      <div v-else-if="item.type === 'text'" class="card-text">
        <!-- 文本内容容器 -->
        <div class="text-content">
          <!-- 标题 - 使用插值语法显示数据 -->
          <h3>{{ item.title }}</h3>
          <!-- 内容描述 -->
          <p>{{ item.content }}</p>
        </div>
      </div>
      
      <!-- 卡片底部信息 -->
      <div class="card-footer">
        <div class="title">
          <span class="title-name">{{ item.title }}</span>
        </div>
        <!-- 作者信息 -->
         <div class="author-wrapper">
          <div class="author-info">
            <!-- 作者头像 -->
            <img :src="item.avatar" :alt="item.author" class="author-avatar" />
            <!-- 作者名称 -->
            <span class="author-name">{{ item.author }}</span>
          </div>
        
          <!-- 卡片操作按钮 -->
          <div class="card-actions">
            <!-- 点赞按钮 -->
            <!-- @click指令：监听点击事件，调用toggleLike函数 -->
            <button class="action-btn like-btn" @click="toggleLike(item)">
              <!-- 点赞图标 -->
              <img src="/src/assets/icons/like.png" alt="点赞" class="action-icon" />
              <!-- 点赞数 - 使用formatLikes函数格式化显示 -->
              <span>{{ formatLikes(item.likes) }}</span>
            </button>
          </div>
         </div>
        
      </div>
    </div>
  </div>
</template>

<script setup>
// 导入Vue的组件API
import { defineProps } from 'vue'

// 定义组件的props（属性）
const props = defineProps({
  // 内容数据数组 - 包含所有要显示的内容
  contentData: {
    type: Array,           // 类型为数组
    required: true        // 必传属性，父组件必须传递
  }
})

// 格式化点赞数显示 - 将数字转换为更易读的格式
const formatLikes = (likes) => {
  // 如果点赞数大于等于10000，显示为万单位
  if (likes >= 10000) {
    return (likes / 10000).toFixed(1) + 'w'
  }
  // 否则直接显示数字
  return likes.toString()
}

// 处理点赞功能 - 用户点击点赞按钮时调用
const toggleLike = (item) => {
  // 这里可以添加点赞逻辑
  // 例如：发送API请求、更新数据库等
  console.log('点赞:', item.title)
}
</script>

<style scoped>
/* 内容网格样式 - 使用CSS Grid布局 */
.content-grid {
  display: grid;                    /* 使用CSS Grid布局 */
  grid-template-columns: repeat(5, 1fr); /* 5列等宽网格 */
  gap: 16px;                        /* 网格间距16像素 */
  padding: 20px 30px 20px 20px;     /* 内边距：上20px，右30px，下20px，左20px */
  width: 100%;                      /* 宽度占满父容器 */
  box-sizing: border-box;           /* 包含内边距在宽度计算中 */
}

/* 内容卡片样式 */
.content-card {
  background: transparent;          /* 透明背景 */
  border-radius: 0;                 /* 无圆角 */
  overflow: hidden;                 /* 隐藏溢出内容 */
  box-shadow: none;                 /* 无阴影 */
  transition: none;                 /* 无过渡动画 */
  cursor: pointer;                  /* 鼠标指针样式为手型 */
  display: flex;                    /* 使用flex布局 */
  flex-direction: column;           /* 垂直方向排列 */
  width: 100%;                     /* 宽度占满父容器 */
}

/* 卡片悬停效果 */
.content-card:hover {
  transform: none;                  /* 无变换 */
  box-shadow: none;                 /* 无阴影 */
}

/* 卡片图片样式 */
.card-image {
  position: relative;               /* 相对定位 */
  width: 100%;                     /* 宽度占满父容器 */
  border-radius: 8px;              /* 圆角8像素 */
  overflow: hidden;                 /* 隐藏溢出内容 */
  margin-bottom: 8px;               /* 底部外边距8像素 */
}

/* 卡片图片样式 */
.card-image img {
  width: 100%;                     /* 宽度占满父容器 */
  height: auto;                    /* 高度自适应，保持比例 */
  display: block;                  /* 块级显示 */
  object-fit: cover;               /* 覆盖整个区域，保持比例 */
}

/* 卡片文本样式 */
.card-text {
  padding: 12px;                    /* 内边距12像素 */
  background: #f8f9fa;             /* 背景色为浅灰色 */
  border-radius: 8px;               /* 圆角8像素 */
  margin-bottom: 8px;               /* 底部外边距8像素 */
}

/* 文本内容标题样式 */
.text-content h3 {
  font-size: 16px;                  /* 字体大小16像素 */
  font-weight: 500;                 /* 字体粗细为中等 */
  color: #333;                      /* 字体颜色为深灰色 */
  margin-bottom: 8px;               /* 底部外边距8像素 */
  line-height: 1.3;                 /* 行高1.3倍 */
  display: -webkit-box;             /* 使用webkit盒子模型 */
  -webkit-line-clamp: 2;            /* 限制显示2行 */
  -webkit-box-orient: vertical;     /* 垂直方向 */
  overflow: hidden;                 /* 隐藏溢出内容 */
}

/* 文本内容段落样式 */
.text-content p {
  font-size: 14px;                  /* 字体大小14像素 */
  color: #666;                      /* 字体颜色为灰色 */
  line-height: 1.4;                 /* 行高1.4倍 */
  display: -webkit-box;             /* 使用webkit盒子模型 */
  -webkit-line-clamp: 2;            /* 限制显示2行 */
  -webkit-box-orient: vertical;     /* 垂直方向 */
  overflow: hidden;                 /* 隐藏溢出内容 */
}

/* 卡片底部样式 */
.card-footer {
  padding: 12px;                   /* 上下内边距8像素 */
}

/* 标题 */
.title{
  margin-bottom: 8px;
}

.author-wrapper{
  display: flex;                    /* 使用flex布局 */
  justify-content: space-between;   /* 两端对齐 */
  align-items: center;              /* 垂直居中对齐 */
}

/* 作者信息样式 */
.author-info {
  display: flex;                    /* 使用flex布局 */
  align-items: center;              /* 垂直居中对齐 */
  gap: 8px;                        /* 子元素间距8像素 */
}

/* 作者头像样式 */
.author-avatar {
  width: 24px;                     /* 宽度24像素 */
  height: 24px;                    /* 高度24像素 */
  border-radius: 50%;              /* 圆形，50%的圆角 */
  object-fit: cover;               /* 覆盖整个区域，保持比例 */
}

/* 作者名称样式 */
.author-name {
  font-size: 13px;                 /* 字体大小13像素 */
  color: #333;                     /* 字体颜色为深灰色 */
  font-weight: 500;                /* 字体粗细为中等 */
}

/* 卡片操作区域样式 */
.card-actions {
  display: flex;                   /* 使用flex布局 */
  gap: 8px;                       /* 子元素间距8像素 */
}

/* 操作按钮样式 */
.action-btn {
  display: flex;                   /* 使用flex布局 */
  align-items: center;             /* 垂直居中对齐 */
  gap: 4px;                       /* 子元素间距4像素 */
  background: none;                /* 无背景 */
  border: none;                    /* 无边框 */
  color: #666;                     /* 字体颜色为灰色 */
  font-size: 12px;                 /* 字体大小12像素 */
  cursor: pointer;                 /* 鼠标指针样式为手型 */
  padding: 4px 6px;               /* 内边距：上下4像素，左右6像素 */
  border-radius: 4px;              /* 圆角4像素 */
  transition: all 0.2s;            /* 过渡动画，所有属性变化0.2秒 */
}

/* 操作图标样式 */
.action-icon {
  width: 16px;                     /* 宽度16像素 */
  height: 16px;                    /* 高度16像素 */
  object-fit: contain;             /* 保持比例 */
}

/* 操作按钮悬停效果 */
.action-btn:hover {
  background: #f5f5f5;             /* 悬停时背景色为浅灰色 */
  color: #333;                     /* 悬停时字体颜色为深灰色 */
}

/* 点赞按钮悬停效果 */
.like-btn:hover {
  color: #ff2442;                  /* 悬停时字体颜色为红色 */
}

</style>