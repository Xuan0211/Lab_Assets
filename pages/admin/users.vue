<template>
	<view class="container">
		<view class="section">
			<view class="title">管理员认证</view>
			<view v-if="!adminMode" class="row">
				<input class="input flex" v-model="adminPassInput" placeholder="输入管理员密码" password />
				<button size="mini" type="primary" @click="verifyAdmin">进入</button>
			</view>
			<view v-else>
				<view class="meta">已进入管理模式</view>
				<button size="mini" @click="exitAdmin">退出管理模式</button>
			</view>
		</view>

		<view class="section" v-if="adminMode">
			<view class="title">注册人列表</view>
			<input class="input" v-model="keyword" placeholder="搜索姓名" @input="load" />
			<view v-for="u in users" :key="u._id || u.realName" class="card">
				<view class="row">
					<text class="name">{{ u.realName }}</text>
					<view class="actions"><button size="mini" type="warn" @click="deleteUser(u)">删除</button></view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data(){ return { adminMode:false, adminPassInput:'', keyword:'', users:[] } },
		onShow(){ this.adminMode=false; this.users=[] },
		methods:{
			verifyAdmin(){
				const ADMIN_PASS = 'ArkLab123'
				if ((this.adminPassInput||'')===ADMIN_PASS){ this.adminMode=true; this.load() } else { uni.showToast({ title:'密码错误', icon:'none' }) }
			},
			exitAdmin(){ this.adminMode=false },
			async load(){
				const db = uniCloud.database(); let where = {}
				if (this.keyword.trim()) where = { realName: new RegExp(this.keyword,'i') }
				const r = await db.collection('users').where(where).orderBy('createdAt','desc').limit(500).get()
				const rows = r.result.data || []
				const map = {}
				for (const u of rows){ const key=(u.realName||'').trim(); if(!key) continue; if(!map[key]) map[key]=u }
				this.users = Object.values(map)
			},
			async deleteUser(u){
				uni.showModal({ title:'确认删除注册人', content:`删除 ${u.realName} ？`, success: async (m)=>{
					if(!m.confirm) return
					try{
						uni.showLoading({ title:'检查中' })
						const db = uniCloud.database()
						const ref = await db.collection('borrow_records').where({ borrower: u.realName, returned: false }).get()
						if ((ref.result.data||[]).length>0){ uni.hideLoading(); uni.showToast({ title:'有未归还记录，不能删除', icon:'none' }); return }
						// 删除该姓名的所有 users 文档
						const all = await db.collection('users').where({ realName: u.realName }).get()
						for (const row of (all.result.data||[])){
							await db.collection('users').doc(row._id).remove()
						}
						uni.hideLoading(); uni.showToast({ title:'已删除', icon:'none' }); this.load()
					}catch(e){ uni.hideLoading(); uni.showToast({ title:'删除失败', icon:'none' }) }
				}})
			}
		}
	}
</script>

<style>
	.container{ padding:24rpx; }
	.section{ margin-bottom: 24rpx; }
	.title{ font-size: 28rpx; color:#333; margin: 12rpx 0; }
	.input{ border:1rpx solid #ddd; border-radius:8rpx; padding: 16rpx; }
	.card{ background:#fff; border-radius:12rpx; padding: 16rpx; box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.04); margin-top: 12rpx; }
	.row{ display:flex; justify-content: space-between; align-items:center; }
	.name{ font-size: 28rpx; }
	.actions{ display:flex; gap: 8rpx; }
</style> 