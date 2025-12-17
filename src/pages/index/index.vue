<template>
  <view class="page">
    <view class="hero">
      <view class="hero-title">精选好物</view>
      <view class="hero-sub">今日上新 · Mock 商品列表</view>
    </view>

    <view class="list">
      <view v-for="item in products" :key="item.id" class="card">
        <image class="cover" :src="item.cover" mode="aspectFill"></image>
        <view class="info">
          <view class="name">{{ item.name }}</view>
          <view class="desc">{{ item.desc }}</view>
          <view class="meta">
            <view class="price">¥{{ formatPrice(item.price) }}</view>
            <view v-if="item.oldPrice" class="old">¥{{ formatPrice(item.oldPrice) }}</view>
            <view class="tag">{{ item.tag }}</view>
          </view>
          <view class="footer">
            <text class="stock">库存 {{ item.stock }}</text>
            <button class="buy-btn" type="primary">立即购买</button>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      products: [
        {
          id: 1,
          name: '轻盈运动鞋',
          desc: '透气网面，缓震中底，日常通勤更舒适',
          price: 299,
          oldPrice: 399,
          tag: '热卖',
          stock: 128,
          cover: '/static/logo.png',
        },
        {
          id: 2,
          name: '静音无线耳机',
          desc: '主动降噪，双设备切换，通话更清晰',
          price: 499,
          oldPrice: 699,
          tag: '新品',
          stock: 56,
          cover: '/static/logo.png',
        },
        {
          id: 3,
          name: '智能保温杯',
          desc: '温度可视，保温 12 小时，轻便易携带',
          price: 169,
          oldPrice: 0,
          tag: '推荐',
          stock: 240,
          cover: '/static/logo.png',
        },
        {
          id: 4,
          name: '极简双肩包',
          desc: '大容量分区，耐磨防泼水，都市通勤风',
          price: 259,
          oldPrice: 329,
          tag: '限时',
          stock: 74,
          cover: '/static/logo.png',
        },
      ],
    }
  },
  methods: {
    formatPrice(value) {
      return Number(value).toFixed(2)
    },
  },
}
</script>

<style>
.page {
  min-height: 100vh;
  background: radial-gradient(circle at top, #f5f7ff 0%, #ffffff 70%);
  padding: 32rpx 24rpx 60rpx;
}

.hero {
  padding: 32rpx 24rpx;
  background: linear-gradient(135deg, #1d4ed8 0%, #38bdf8 100%);
  border-radius: 24rpx;
  color: #ffffff;
  box-shadow: 0 16rpx 32rpx rgba(29, 78, 216, 0.25);
}

.hero-title {
  font-size: 40rpx;
  font-weight: 600;
}

.hero-sub {
  margin-top: 8rpx;
  font-size: 24rpx;
  opacity: 0.9;
}

.list {
  margin-top: 28rpx;
  display: flex;
  flex-direction: column;
  gap: 24rpx;
}

.card {
  background-color: #ffffff;
  border-radius: 24rpx;
  display: flex;
  padding: 20rpx;
  box-shadow: 0 12rpx 28rpx rgba(15, 23, 42, 0.08);
}

.cover {
  width: 180rpx;
  height: 180rpx;
  border-radius: 16rpx;
  background-color: #f3f4f6;
  margin-right: 20rpx;
}

.info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 10rpx;
}

.name {
  font-size: 30rpx;
  color: #111827;
  font-weight: 600;
}

.desc {
  font-size: 24rpx;
  color: #6b7280;
}

.meta {
  display: flex;
  align-items: center;
  gap: 16rpx;
  flex-wrap: wrap;
}

.price {
  font-size: 30rpx;
  color: #ef4444;
  font-weight: 600;
}

.old {
  font-size: 22rpx;
  color: #9ca3af;
  text-decoration: line-through;
}

.tag {
  font-size: 22rpx;
  color: #2563eb;
  padding: 4rpx 12rpx;
  border-radius: 999rpx;
  background-color: #e0e7ff;
}

.footer {
  margin-top: 8rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.stock {
  font-size: 22rpx;
  color: #6b7280;
}

.buy-btn {
  height: 64rpx;
  line-height: 64rpx;
  padding: 0 24rpx;
  font-size: 24rpx;
  border-radius: 999rpx;
  background-color: #1d4ed8;
}
</style>
