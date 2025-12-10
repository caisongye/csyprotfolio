<template>
  <div class="image-container">
    <div 
      v-for="i in 33" 
      :key="i" 
      class="image-item"
      :ref="(el) => el && (imageRefs[i] = el)"
    >
      <img 
        v-if="visibleImages.includes(i)"
        :src="getImageUrl(i)" 
        :alt="`图片 ${i}`" 
        class="custom-img"
      />
      <div v-else class="img-placeholder"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue';

// 存储进入可视区的图片索引
const visibleImages = ref([]);
// 存储图片DOM元素的引用
const imageRefs = ref({});
// 可视区观察器实例
let observer = null;

// 获取本地assets目录下的图片地址
const getImageUrl = (index) => {
  return new URL(`./assets/${index}.jpg`, import.meta.url).href;
};

// 初始化Intersection Observer
const initObserver = () => {
  // 配置项：rootMargin可以提前加载（比如提前100px加载）
  const observerOptions = {
    root: null, // 基于视口监听
    rootMargin: '100px 0px', // 上下提前100px触发加载
    threshold: 0.01 // 图片进入可视区1%就触发
  };

  // 创建观察器
  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        // 获取当前元素对应的图片索引
        const index = Object.keys(imageRefs.value).find(key => imageRefs.value[key] === entry.target);
        if (index && !visibleImages.value.includes(Number(index))) {
          // 延迟加载（可选：添加小延迟，避免一次性加载过多）
          setTimeout(() => {
            visibleImages.value.push(Number(index));
          }, 100);
        }
        // 停止监听已加载的图片
        observer.unobserve(entry.target);
      }
    });
  }, observerOptions);

  // 遍历所有图片项，添加监听
  Object.values(imageRefs.value).forEach(el => {
    if (el) observer.observe(el);
  });
};

// 组件挂载后初始化监听
onMounted(() => {
  // 等待DOM渲染完成
  nextTick(() => {
    initObserver();
  });
});

// 组件卸载时销毁观察器，避免内存泄漏
onUnmounted(() => {
  if (observer) {
    observer.disconnect();
    observer = null;
  }
});
</script>

<style scoped>
/* 外层容器：确保图片列表整体居中，宽度为屏幕80% */
.image-container {
  width: 80vw; /* 核心：宽度占屏幕80%（视口宽度单位） */
  margin: 0 auto; /* 核心：水平居中 */
  padding: 0;
}

/* 每张图片的包裹项（可选：添加图片间距） */
.image-item {
  width: 100%; /* 继承外层80%屏幕宽度 */
  margin-bottom: 16px; /* 可选：图片之间的间距，可根据需求调整 */
}

/* 核心图片样式 */
.custom-img {
  width: 100%; /* 宽度占满父容器（即屏幕80%） */
  height: auto; /* 关键：高度按原图宽高比自动适配 */
  display: block; /* 消除图片默认的行内底部空白间隙 */
  object-fit: contain; /* 可选：确保图片完整显示（不裁剪、不拉伸） */
  /* 可选：添加淡入动画 */
  animation: fadeIn 0.3s ease-in-out;
}

/* 图片占位骨架（可选） */
.img-placeholder {
  width: 100%;
  height: 200px; /* 可根据你的图片平均高度调整 */
  background: #f5f5f5;
  border-radius: 4px;
  animation: skeleton-loading 1.5s infinite linear;
}

/* 骨架屏动画 */
@keyframes skeleton-loading {
  0% { background-color: #f5f5f5; }
  50% { background-color: #e5e5e5; }
  100% { background-color: #f5f5f5; }
}

/* 图片淡入动画 */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* 可选：响应式优化（小屏幕下调整宽度） */
@media (max-width: 768px) {
  .image-container {
    width: 90vw; /* 移动端占屏幕90%，体验更好 */
  }
  .img-placeholder {
    height: 150px; /* 移动端缩小占位高度 */
  }
}
</style>