<template>
	<view class="container">
		<view class="card">
			<view class="title">请输入姓名</view>
			<input class="input" type="text" placeholder="姓名，如 Zihan WANG" v-model="name" />
			<button class="btn" type="primary" @click="saveName" :disabled="!trimmedName">进入</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				name: ''
			}
		},
		onLoad() {
			const cached = uni.getStorageSync('realName')
			if (cached) {
				this.name = cached
			}
		},
		computed: {
			trimmedName() {
				return (this.name || '').trim()
			}
		},
		methods: {
			async saveName() {
				const n = this.trimmedName
				if (!n) {
					uni.showToast({ title: '请输入姓名', icon: 'none' })
					return
				}
				try {
					uni.setStorageSync('realName', n)
					// 可选：写入一个 users 集合，避免重复
					const db = uniCloud.database()
					await db.collection('users').add({ realName: n, createdAt: Date.now() })
				} catch (e) {
					// 忽略重复等错误，不阻塞进入
				} finally {
					uni.showToast({ title: '欢迎，' + n, icon: 'none' })
					setTimeout(() => {
						uni.reLaunch({ url: '/pages/index/index' })
					}, 300)
				}
			}
		}
	}
</script>

<style>
	.container {
		height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		background: #f7f7f7;
	}
	.card {
		width: 80%;
		background: #fff;
		border-radius: 12rpx;
		padding: 40rpx;
		box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.06);
	}
	.title {
		font-size: 32rpx;
		margin-bottom: 24rpx;
	}
	.input {
		border: 1rpx solid #ddd;
		border-radius: 8rpx;
		padding: 20rpx;
		margin-bottom: 24rpx;
	}
	.btn {
		background: #007AFF;
		color: #fff;
	}
</style> 