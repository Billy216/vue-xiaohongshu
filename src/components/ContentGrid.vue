<template>
<!-- HTML 部分。用来展示布局 -->
    <div class="content-grid">
        <!-- 循环渲染每个内容卡片 -->
        <!-- v-for指令：循环渲染contentData数组中的每个元素 -->
        <div 
            v-for="item in contentData" 
            :key="item.id"
            class="content-card"
        >
        </div>

        <!-- 帖子封面图片 -->
        <!-- 如果帖子是纯图文，就展示一个图片 -->
        <div v-if="item.type === 'image'" class="card-image">
            <img src="item.image" alt="item.title">
        </div>
        <!-- 如果当前帖子是纯文本，就展示一个标题和简介 -->
        <div v-else-if="item.type === 'text'" class="card-text">
            <!-- 文本内容容器 -->
            <div class="text-content">
                <!-- 标题 - 使用插值语法显示数据 -->
                <h3>{{ item.title }}</h3>
                <!-- 内容描述 -->
                <p>{{ item.content }}</p>
            </div>
        </div>

        
        <div class="card-fotter">
            <!-- 帖子标题 -->
            <!-- ！！！作业！！！ -->

            <!-- 作者信息 -->
            <div class="author-info">
                <!-- 头像 -->
                <img :src="item.avatar" :alt="item.author" class="author-avatar" />
                <!-- 名字 -->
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
</template>

<script setup>
// JavaScript - 逻辑。
    // 定义组件的props（属性）
    const props = defineProps({
        // 内容数据数组 - 包含所有要显示的内容
        contentData: {
            type: Array,           // 类型为数组
            required: true        // 必传属性，父组件必须传递
        }
    })

    // likes=24000 -> 2w
    // 格式化点赞数显示 - 将数字转换为更易读的格式
    const formatLikes = (likes) => {
        // 如果点赞数大于等于10000，显示为万单位
        if (likes >= 10000) {
            return (likes / 10000).toFixed(1) + 'w'
        }
        // 否则直接显示数字
        return likes.toString()
    }
</script>

<style scoped>
/* CSS -- 控制样式 */
</style>