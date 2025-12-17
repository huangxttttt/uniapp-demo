<template>
  <view class="page">
    <view class="title">菜单</view>
    <view class="list">
      <view v-for="item in menus" :key="item.id" class="item">
        <view class="name">{{ item.name }}</view>
        <view class="desc">{{ item.desc }}</view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      menus: [
        { id: 1, name: '优惠专区', desc: '限时折扣与秒杀活动' },
        { id: 2, name: '新品推荐', desc: '每日上新热卖单品' },
        { id: 3, name: '热销榜单', desc: '大家都在买的精选商品' },
        { id: 4, name: '会员福利', desc: '专属权益与积分兑换' },
      ],
    }
  },
}
</script>

<style>
.page {
  min-height: 100vh;
  padding: 32rpx 24rpx 60rpx;
  background: linear-gradient(180deg, #f8fafc 0%, #ffffff 60%);
}

.title {
  font-size: 36rpx;
  font-weight: 600;
  color: #111827;
  margin-bottom: 24rpx;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.item {
  background-color: #ffffff;
  border-radius: 20rpx;
  padding: 20rpx 24rpx;
  box-shadow: 0 10rpx 24rpx rgba(15, 23, 42, 0.08);
}

.name {
  font-size: 28rpx;
  color: #111827;
  font-weight: 600;
}

.desc {
  margin-top: 8rpx;
  font-size: 24rpx;
  color: #6b7280;
}
</style>
