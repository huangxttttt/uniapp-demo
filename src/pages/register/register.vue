<template>
  <view class="page">
    <view class="card">
      <view class="title">注册账号</view>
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
      <button class="btn primary" type="primary" @tap="submit">注册</button>
      <button class="btn ghost" @tap="reset">重置</button>
      <view class="hint">当前使用本地mock数据</view>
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
      users: [
        { account: 'demo', password: '123456' },
        { account: 'test', password: '888888' },
      ],
    }
  },
  methods: {
    submit() {
      const account = this.form.account.trim()
      const password = this.form.password.trim()
      if (!account || !password) {
        uni.showToast({ title: '请填写账号和密码', icon: 'none' })
        return
      }
      const exists = this.users.some((user) => user.account === account)
      if (exists) {
        uni.showToast({ title: '账号已存在', icon: 'none' })
        return
      }
      this.users.push({ account, password })
      this.form.password = ''
      uni.showToast({ title: '注册成功(本地mock)', icon: 'success' })
    },
    reset() {
      this.form.account = ''
      this.form.password = ''
    },
  },
}
</script>

<style>
.page {
  min-height: 100vh;
  padding: 40rpx 32rpx;
  background: linear-gradient(180deg, #f7f7fb 0%, #ffffff 60%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.card {
  width: 100%;
  max-width: 640rpx;
  padding: 40rpx 32rpx;
  background-color: #ffffff;
  border-radius: 24rpx;
  box-shadow: 0 16rpx 40rpx rgba(0, 0, 0, 0.08);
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
}

.btn {
  height: 88rpx;
  line-height: 88rpx;
  border-radius: 16rpx;
  font-size: 28rpx;
  margin-top: 16rpx;
}

.btn.primary {
  background-color: #2563eb;
  color: #ffffff;
}

.btn.ghost {
  background-color: transparent;
  color: #374151;
  border: 1rpx solid #d1d5db;
}

.hint {
  margin-top: 24rpx;
  font-size: 24rpx;
  color: #9ca3af;
  text-align: center;
}
</style>
