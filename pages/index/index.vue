<template>
    <view class="container">
        <!-- Header -->
        <view class="header">
            <image class="logo" src="/static/ARK_Lab_logo.png"></image>
            <view class="title-section">
                <text class="main-title">{{ title }}</text>
                <text class="subtitle">欢迎您，{{ userName }}</text>
            </view>
        </view>

        <!-- Menu Grid -->
        <view class="menu-grid">
            <view class="menu-item" @click="go('/pages/assets/list')">
                <uni-icons type="list" size="34" color="#4cd964"></uni-icons>
                <text class="menu-text">所有资产</text>
            </view>
            <view class="menu-item" @click="go('/pages/borrow/borrow')">
                <uni-icons type="paperplane-filled" size="34" color="#ff9500"></uni-icons>
                <text class="menu-text">领用资产</text>
            </view>
            <view class="menu-item" @click="go('/pages/return/return')">
                <uni-icons type="undo-filled" size="34" color="#5856d6"></uni-icons>
                <text class="menu-text">归还资产</text>
            </view>
            <view class="menu-item" @click="go('/pages/transfer/transfer')">
                <uni-icons type="redo-filled" size="34" color="#00aaff"></uni-icons>
                <text class="menu-text">移交资产</text>
            </view>
            <view class="menu-item" @click="go('/pages/overview/overview')">
                <uni-icons type="eye-filled" size="34" color="#34c759"></uni-icons>
                <text class="menu-text">当前持有</text>
            </view>
			<view class="menu-item" @click="go('/pages/assets/add')">
                <uni-icons type="plus-filled" size="34" color="#007aff"></uni-icons>
                <text class="menu-text">添加资产</text>
            </view>
            <view class="menu-item" @click="go('/pages/admin/users')">
                <uni-icons type="person-filled" size="34" color="#8e8e93"></uni-icons>
                <text class="menu-text">管理注册人</text>
            </view>

            <!-- Logout Button -->
			<view class="menu-item logout-btn" @click="logout">
				<uni-icons type="person-filled" size="34" color="#fff"></uni-icons>
				<text class="menu-text logout-text">退出登录</text>
			</view>
        </view>

        <!-- Footer -->
        <view class="footer">
            <text class="footer-text">© 2025 Yuan XU</text>
        </view>
    </view>
</template>

<script>
export default {
    data() {
        return {
            title: '实验室资产管理',
            userName: '访客'
        }
    },
    onShow() {
        const name = uni.getStorageSync('realName');
        if (!name) {
            uni.reLaunch({ url: '/pages/register/register' });
        } else {
            this.userName = name;
        }
    },
    methods: {
        go(url) {
            const name = uni.getStorageSync('realName');
            if (!name) {
                uni.showToast({ title: '请先填写姓名', icon: 'none' });
                setTimeout(() => uni.navigateTo({ url: '/pages/register/register' }), 300);
                return;
            }
            uni.navigateTo({ url });
        },
        logout() {
            try { uni.removeStorageSync('realName') } catch(e) {}
            uni.showToast({ title: '已退出', icon: 'none' });
            setTimeout(() => uni.reLaunch({ url: '/pages/register/register' }), 300);
        }
    }
}
</script>

<style>
page {
    background: linear-gradient(to bottom, #fdfdfd, #f4f4f5);
}

.container {
    padding: 20rpx;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

/* Header */
.header {
    display: flex;
    align-items: center;
	flex-direction: column;
	gap: 20rpx;
    padding: 15rpx 15rpx;
}

.logo {
    height: 150rpx;
    width: 600rpx;
	padding-bottom: 20rpx;
}

.title-section {
    margin-left: 30rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
}

.main-title {
    font-size: 44rpx;
    font-weight: bold;
    color: #222;
}

.subtitle {
    font-size: 28rpx;
    color: #666;
    margin-top: 10rpx;
}

/* Menu */
.menu-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 28rpx;
}

.menu-item {
    background: #ffffff;
    border-radius: 24rpx;
    padding: 50rpx 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    box-shadow: 0 10rpx 26rpx rgba(0,0,0,0.06);
    transition: all 0.25s ease-in-out;
}

.menu-item:active {
    transform: scale(0.95);
    box-shadow: 0 6rpx 16rpx rgba(0,0,0,0.08);
}

.menu-text {
    font-size: 28rpx;
    color: #333;
    margin-top: 18rpx;
}

/* Logout special style */
.logout-btn {
    background: #ff3b30; /* 红色底 */
    box-shadow: 0 10rpx 26rpx rgba(255,0,0,0.15);
}

.logout-text {
    color: #fff;
}

/* Footer */
.footer {
    margin-top: 10rpx;
    text-align: center;
}

.footer-text {
    font-size: 24rpx;
    color: #999;
}
</style>
