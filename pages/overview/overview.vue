<template>
    <view class="container">
        <view class="section">
            <view class="section-title">当前领用情况</view>
            <view v-if="adminMode" class="admin-tip">已进入管理模式</view>
            <view v-if="holding.length === 0" class="empty-tip">暂无领用记录</view>
            <view v-for="rec in holding" :key="rec._id" class="card">
                <image v-if="rec.image" :src="rec.image" class="card-img" mode="aspectFill" />
                <view v-else class="card-img-placeholder"></view>
                <view class="info-section">
                    <view class="card-header">
                        <text class="name">{{ rec.assetName }}</text>
                        <text class="quantity">x {{ rec.quantity }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">型号：{{ rec.model || '未知' }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">{{ rec.borrower }} · {{ rec.date }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">位置：{{ rec.location || '未知' }}</text>
                    </view>
                    <view v-if="rec.accessories" class="meta-row">
                        <text class="meta">附件：{{ rec.accessories }}</text>
                    </view>
                    <view v-if="adminMode" class="delete-action" @click="deleteHolding(rec)">
                        <text class="delete-text">删除</text>
                    </view>
                </view>
            </view>
        </view>
        
        <view class="section">
            <view class="section-title">库存（在老师办公室）</view>
             <view v-if="assets.length === 0" class="empty-tip">库存为空</view>
            <view v-for="a in assets" :key="a._id" class="card">
                <image v-if="a.images && a.images.length > 0" :src="a.images[0].url" class="card-img" mode="aspectFill" />
                <view v-else class="card-img-placeholder"></view>
                <view class="info-section">
                    <view class="card-header">
                        <text class="name">{{ a.name }}</text>
                        <text class="quantity">库存: {{ a.inStock || 0 }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">型号：{{ a.model }}</text>
                    </view>
                     <view class="meta-row">
                        <text class="meta">类别：{{ a.category }}</text>
                    </view>
                    <view v-if="adminMode" class="delete-action" @click="deleteAsset(a)">
                        <text class="delete-text">删除</text>
                    </view>
                </view>
            </view>
        </view>

        <view class="section">
            <view class="section-title">管理员</view>
            <view v-if="!adminMode" class="admin-bar">
                <input class="admin-input" v-model="adminPassInput" placeholder="输入管理员密码" password />
                <button class="admin-btn" type="primary" @click="verifyAdmin">进入管理模式</button>
            </view>
            <view v-else class="admin-bar">
                <button class="admin-btn" @click="exitAdmin">退出管理模式</button>
            </view>
        </view>
    </view>
</template>

<script>
    export default {
        data(){ return { holding: [], assets: [], adminMode: false, adminPassInput: '' }},
        onShow(){ this.load() },
        methods:{
            async load(){
                const db = uniCloud.database()
                const [r1, r2] = await Promise.all([
                    db.collection('borrow_records').where({ returned: false }).orderBy('createdAt','desc').get(),
                    db.collection('assets').orderBy('createdAt','desc').get()
                ])
                const assetsRaw = r2.result.data || []
                this.assets = assetsRaw
                    .filter(a => Number(a.inStock || 0) > 0)
                    .map(a=> ({...a, location: a.location || '老师办公室'}))
                
                const assetMap = {}
                for (const a of assetsRaw){ assetMap[a._id] = a }

                // [MODIFIED] 整合图片和附件的显示逻辑
                this.holding = (r1.result.data || []).map(rec => {
                    const assetInfo = assetMap[rec.assetId] || {};
                    
                    // 1. 优先获取领用记录(borrow)自己的照片
                    const borrowImage = (rec.photos && rec.photos.length > 0) ? rec.photos[0].url : null;
                    // 2. 如果没有，则获取资产库(assets)里的照片作为备用
                    const assetImage = (assetInfo.images && assetInfo.images.length > 0) ? assetInfo.images[0].url : null;
                    
                    return {
                        ...rec,
                        model: rec.model || assetInfo.model || '',
                        // 3. 优先使用 borrowImage，如果不存在，则使用 assetImage
                        image: borrowImage || assetImage || '',
                        // 4. 优先使用领用记录里的附件说明，否则使用资产库里的
                        accessories: rec.accessories || assetInfo.accessories || ''
                    };
                })
            },
            verifyAdmin(){
                const ADMIN_PASS = 'ArkLab123'
                if ((this.adminPassInput || '') === ADMIN_PASS){
                    this.adminMode = true
                    this.adminPassInput = ''
                    uni.showToast({ title:'已进入管理模式', icon:'none' })
                }else{
                    uni.showToast({ title:'密码错误', icon:'error' })
                }
            },
            exitAdmin(){ this.adminMode = false },
            async deleteHolding(rec){
                uni.showModal({ title:'确认删除', content:`删除领用记录：${rec.assetName} x${rec.quantity}（${rec.borrower}）？`, success: async (m)=>{
                    if (!m.confirm) return
                    try{
                        uni.showLoading({ title:'删除中' })
                        const db = uniCloud.database()
                        if (rec.assetId){
                            const curRes = await db.collection('assets').doc(rec.assetId).get()
                            const cur = (curRes.result.data && curRes.result.data[0] && curRes.result.data[0].inStock) || 0
                            const next = Number(cur||0) + Number(rec.quantity||0)
                            await db.collection('assets').doc(rec.assetId).update({ inStock: next })
                        }
                        await db.collection('borrow_records').doc(rec._id).remove()
                        uni.hideLoading(); uni.showToast({ title:'已删除', icon:'none' })
                        this.load()
                    }catch(e){ uni.hideLoading(); uni.showToast({ title:'删除失败', icon:'error' }) }
                }})
            },
            async deleteAsset(asset){
                uni.showModal({ title:'确认删除资产', content:`删除资产：${asset.name}（${asset.model}）？`, success: async (m)=>{
                    if (!m.confirm) return
                    try{
                        uni.showLoading({ title:'检查中' })
                        const db = uniCloud.database()
                        const ref = await db.collection('borrow_records').where({ assetId: asset._id, returned: false }).get()
                        if ((ref.result.data||[]).length>0){ uni.hideLoading(); uni.showToast({ title:'仍有未归还记录，不能删除', icon:'none' }); return }
                        await db.collection('assets').doc(asset._id).remove()
                        uni.hideLoading(); uni.showToast({ title:'已删除资产', icon:'none' })
                        this.load()
                    }catch(e){ uni.hideLoading(); uni.showToast({ title:'删除失败', icon:'error' }) }
                }})
            }
        }
    }
</script>

<style>
    page {
        background-color: #f4f4f5;
    }
    .container {
        padding: 24rpx;
    }
    .section {
        margin-bottom: 40rpx;
    }
    .section-title {
        font-size: 32rpx;
        font-weight: bold;
        color: #333;
        margin-bottom: 24rpx;
        padding-left: 12rpx;
    }
    .card {
        background: #fff;
        border-radius: 16rpx;
        padding: 24rpx;
        box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.06);
        margin-bottom: 20rpx;
        display: flex;
        align-items: center;
    }
    .card-img {
        width: 150rpx;
        height: 150rpx;
        border-radius: 12rpx;
        margin-right: 24rpx;
        flex-shrink: 0;
    }
    .card-img-placeholder {
        width: 150rpx;
        height: 150rpx;
        border-radius: 12rpx;
        margin-right: 24rpx;
        background-color: #f0f0f0;
        flex-shrink: 0;
    }
    .info-section {
        flex: 1;
        position: relative;
    }
    .card-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 8rpx;
    }
    .name {
        font-size: 32rpx;
        font-weight: 600;
        color: #333;
    }
    .quantity {
        font-size: 28rpx;
        color: #666;
        font-weight: 500;
        padding-right: 60rpx; /* Space for delete button */
    }
    .meta-row {
        margin-top: 6rpx;
    }
    .meta {
        color: #888;
        font-size: 26rpx;
        line-height: 1.5;
    }
    .delete-action {
        position: absolute;
        top: -10rpx;
        right: 0;
        padding: 10rpx;
    }
    .delete-text {
        font-size: 26rpx;
        color: #dd524d;
    }
    .admin-bar {
        display: flex;
        gap: 20rpx;
        align-items: center;
    }
    .admin-input {
        background-color: #fff;
        border: 1rpx solid #e5e5e5;
        border-radius: 12rpx;
        padding: 18rpx 24rpx;
        flex: 1;
        font-size: 28rpx;
    }
    .admin-btn {
        font-size: 28rpx;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    .admin-tip {
        color: #dd524d;
        font-size: 26rpx;
        margin-bottom: 16rpx;
        padding-left: 12rpx;
        font-weight: 500;
    }
    .empty-tip {
        color: #999;
        font-size: 28rpx;
        text-align: center;
        padding: 40rpx 0;
    }
</style>