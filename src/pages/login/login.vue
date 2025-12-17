<template>
  <view class="page">
    <view class="card">
      <view class="title">登录</view>
      <view class="field">
        <text class="label">账号</text>
        <input
          v-model="form.account"
          class="input"
          placeholder="请输入账号"
          maxlength="20"
        />
      </view>
      <view class="field">
        <text class="label">密码</text>
        <input
          v-model="form.password"
          class="input"
          placeholder="请输入密码"
          password
          maxlength="20"
        />
      </view>
      <button class="btn primary" type="primary" @tap="login">登录</button>
      <button class="btn ghost" @tap="goRegister">注册账号</button>
      <view class="hint">当前使用本地mock数据</view>

      <view class="user-list">
        <view class="list-title">可用账号 (mock)</view>
        <view class="chips">
          <view v-for="user in users" :key="user.account" class="chip">
            {{ user.account }}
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
      form: {
        account: '',
        password: '',
      },
      users: [],
    }
  },
  onShow() {
    this.users = this.getStoredUsers()
  },
  methods: {
    getStoredUsers() {
      const stored = uni.getStorageSync('mock_users')
      if (Array.isArray(stored) && stored.length > 0) {
        return stored
      }
      const defaults = [
        { account: 'demo', password: '123456' },
        { account: 'test', password: '888888' },
      ]
      uni.setStorageSync('mock_users', defaults)
      return defaults
    },
    login() {
      const account = this.form.account.trim()
      const password = this.form.password.trim()
      if (!account || !password) {
        uni.showToast({ title: '请填写账号和密码', icon: 'none' })
        return
      }
      const match = this.users.find(
        (user) => user.account === account && user.password === password
      )
      if (!match) {
        uni.showToast({ title: '账号或密码不正确', icon: 'none' })
        return
      }
      uni.setStorageSync('mock_user', { account })
      uni.showToast({ title: '登录成功', icon: 'success' })
      setTimeout(() => {
        uni.switchTab({ url: '/pages/profile/profile' })
      }, 500)
    },
    goRegister() {
      uni.navigateTo({ url: '/pages/register/register' })
    },
  },
}
</script>

<style>
.page {
  min-height: 100vh;
  padding: 40rpx 32rpx;
  background: linear-gradient(180deg, #eef2ff 0%, #ffffff 60%);
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}

.card {
  width: 100%;
  max-width: 640rpx;
  padding: 40rpx 32rpx;
  background-color: #ffffff;
  border-radius: 24rpx;
  box-shadow: 0 16rpx 40rpx rgba(0, 0, 0, 0.08);
  box-sizing: border-box;
}

.title {
  font-size: 36rpx;
  font-weight: 600;
  color: #1f2330;
  margin-bottom: 32rpx;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 24rpx;
}

.label {
  font-size: 26rpx;
  color: #6b7280;
  margin-bottom: 12rpx;
}

.input {
  height: 86rpx;
  padding: 0 24rpx;
  border-radius: 16rpx;
  border: 1rpx solid #e5e7eb;
  background-color: #fafafa;
  font-size: 28rpx;
  color: #111827;
  box-sizing: border-box;
}

.btn {
  height: 88rpx;
  line-height: 88rpx;
  border-radius: 16rpx;
  font-size: 28rpx;
  margin-top: 16rpx;
  width: 100%;
  box-sizing: border-box;
}

.btn.primary {
  background-color: #1d4ed8;
  color: #ffffff;
}

.btn.ghost {
  background-color: #ffffff;
  color: #374151;
  border: 1rpx solid #d1d5db;
}

.btn::after {
  border: none;
}

.hint {
  margin-top: 24rpx;
  font-size: 24rpx;
  color: #9ca3af;
  text-align: center;
}

.user-list {
  margin-top: 32rpx;
  border-top: 1rpx dashed #e5e7eb;
  padding-top: 24rpx;
}

.list-title {
  font-size: 24rpx;
  color: #6b7280;
  margin-bottom: 16rpx;
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
}

.chip {
  padding: 6rpx 16rpx;
  border-radius: 999rpx;
  font-size: 22rpx;
  color: #1d4ed8;
  background-color: #e0e7ff;
}
</style>
