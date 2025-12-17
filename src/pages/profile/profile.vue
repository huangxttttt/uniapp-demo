<template>
  <view class="page">
    <view class="card" @tap="handleProfileTap">
      <view class="avatar">{{ avatarText }}</view>
      <view class="info">
        <view class="name">{{ displayName }}</view>
        <view class="level">{{ displayLevel }}</view>
      </view>
    </view>

    <view class="stats">
      <view class="stat">
        <view class="value">{{ displayStats.points }}</view>
        <view class="label">积分</view>
      </view>
      <view class="stat">
        <view class="value">{{ displayStats.coupons }}</view>
        <view class="label">优惠券</view>
      </view>
      <view class="stat">
        <view class="value">{{ displayStats.orders }}</view>
        <view class="label">订单</view>
      </view>
    </view>

    <view class="section">
      <view class="section-title">常用功能</view>
      <view class="list">
        <view
          v-for="item in quickItems"
          :key="item.id"
          class="item"
          @tap="handleItemTap(item)"
        >
          <text class="item-name">{{ item.name }}</text>
          <view class="item-right">
            <text class="item-value">{{ item.value }}</text>
            <text class="item-arrow">></text>
          </view>
        </view>
      </view>
    </view>

    <view class="section">
      <view class="section-title">设置</view>
      <view class="list">
        <view
          v-for="item in settingItems"
          :key="item.id"
          class="item"
          @tap="handleItemTap(item)"
        >
          <text class="item-name">{{ item.name }}</text>
          <view class="item-right">
            <text class="item-value">{{ item.value }}</text>
            <text class="item-arrow">></text>
          </view>
        </view>
      </view>
    </view>

    <button v-if="loggedIn" class="logout-btn" @tap="logout">退出登录</button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      loggedIn: false,
      profile: {
        name: 'Mock 用户',
        level: '黄金会员',
        points: 1280,
        coupons: 6,
        orders: 24,
      },
      quickItems: [
        { id: 1, name: '收货地址', value: '已绑定 2 个' },
        { id: 2, name: '我的订单', value: '查看全部' },
        { id: 3, name: '优惠券', value: '6 张可用' },
      ],
      settingItems: [
        { id: 4, name: '账户安全', value: '已开启' },
        { id: 5, name: '客服与帮助', value: '常见问题' },
        { id: 6, name: '关于我们', value: '版本 1.0.0' },
      ],
    }
  },
  computed: {
    displayName() {
      return this.loggedIn ? this.profile.name : '未登录'
    },
    displayLevel() {
      return this.loggedIn ? this.profile.level : '点击登录'
    },
    avatarText() {
      return this.loggedIn ? this.profile.name.slice(0, 1) : '未'
    },
    displayStats() {
      if (this.loggedIn) {
        return this.profile
      }
      return {
        points: 0,
        coupons: 0,
        orders: 0,
      }
    },
  },
  onShow() {
    this.syncUser()
  },
  methods: {
    syncUser() {
      const user = uni.getStorageSync('mock_user')
      if (user && user.account) {
        this.loggedIn = true
        this.profile.name = user.account
      } else {
        this.loggedIn = false
        this.profile.name = 'Mock 用户'
      }
    },
    handleProfileTap() {
      if (!this.loggedIn) {
        this.goLogin()
      }
    },
    goLogin() {
      uni.navigateTo({ url: '/pages/login/login' })
    },
    handleItemTap(item) {
      if (!this.loggedIn && item.name === '我的订单') {
        this.goLogin()
        return
      }
      uni.showToast({ title: '功能开发中', icon: 'none' })
    },
    logout() {
      uni.removeStorageSync('mock_user')
      this.syncUser()
      uni.showToast({ title: '已退出登录', icon: 'none' })
    },
  },
}
</script>

<style>
.page {
  min-height: 100vh;
  padding: 32rpx 24rpx 60rpx;
  background: radial-gradient(circle at top, #eff6ff 0%, #ffffff 70%);
}

.card {
  display: flex;
  align-items: center;
  padding: 24rpx;
  border-radius: 24rpx;
  background-color: #ffffff;
  box-shadow: 0 14rpx 30rpx rgba(15, 23, 42, 0.08);
}

.avatar {
  width: 88rpx;
  height: 88rpx;
  border-radius: 50%;
  background: #1d4ed8;
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 36rpx;
  font-weight: 600;
}

.info {
  margin-left: 20rpx;
}

.name {
  font-size: 30rpx;
  color: #111827;
  font-weight: 600;
}

.level {
  margin-top: 6rpx;
  font-size: 24rpx;
  color: #6b7280;
}

.stats {
  margin-top: 24rpx;
  display: flex;
  justify-content: space-between;
  background-color: #ffffff;
  padding: 20rpx;
  border-radius: 20rpx;
  box-shadow: 0 10rpx 24rpx rgba(15, 23, 42, 0.08);
}

.stat {
  flex: 1;
  text-align: center;
}

.value {
  font-size: 28rpx;
  color: #1d4ed8;
  font-weight: 600;
}

.label {
  margin-top: 6rpx;
  font-size: 22rpx;
  color: #6b7280;
}

.section {
  margin-top: 24rpx;
}

.section-title {
  font-size: 24rpx;
  color: #6b7280;
  margin: 0 6rpx 12rpx;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.item {
  background-color: #ffffff;
  padding: 20rpx 24rpx;
  border-radius: 18rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 10rpx 24rpx rgba(15, 23, 42, 0.08);
}

.item-name {
  font-size: 26rpx;
  color: #111827;
}

.item-value {
  font-size: 22rpx;
  color: #6b7280;
}

.item-right {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.item-arrow {
  font-size: 24rpx;
  color: #cbd5f5;
}

.logout-btn {
  margin-top: 32rpx;
  height: 84rpx;
  line-height: 84rpx;
  border-radius: 16rpx;
  font-size: 28rpx;
  color: #ef4444;
  background-color: #ffffff;
  border: 1rpx solid #fee2e2;
}
</style>
