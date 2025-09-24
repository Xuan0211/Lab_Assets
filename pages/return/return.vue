<template>
    <view class="container">
        <view class="search-bar">
            <input class="search-input" v-model="selKeyword" placeholder="搜索资产名称 / 领用人" @input="load" />
        </view>
        <scroll-view scroll-x class="chip-container" :show-scrollbar="false">
            <view class="chip" :class="{active: selectedCategory===''}" @click="setCategory('')">全部</view>
            <view v-for="c in categories" :key="c" class="chip" :class="{active: selectedCategory===c}" @click="setCategory(c)">{{ c }}</view>
        </scroll-view>

        <view v-if="displayedRecords.length === 0" class="empty-state">
            <text class="empty-text">全部归还完毕</text>
        </view>
        
        <view v-else>
            <view v-for="rec in displayedRecords" :key="rec._id" class="card">
                <image v-if="rec.image" :src="rec.image" class="card-img" mode="aspectFill" />
                <view v-else class="card-img-placeholder"></view>

                <view class="info-section">
                    <view class="card-header">
                        <text class="name">{{ rec.assetName }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">型号: {{ rec.model || '未知' }}</text>
                    </view>
                    <view class="meta-row">
                        <text class="meta">数量: {{ rec.quantity }} · 位置: {{ rec.location || '未知' }}</text>
                    </view>
					<view class="meta-row">
						<text class="meta">{{ rec.borrower }} ·  {{ (rec.date || '').slice(0,10) }}</text>
					</view>
                    <view class="actions">
                        <button class="action-btn" size="mini" type="primary" @click="openConfirm(rec)">归还</button>
                    </view>
                </view>
            </view>
        </view>

        <view v-if="confirmRec" class="selector-mask" @click.self="closeConfirm">
            <view class="selector-content">
                <view class="selector-header">
                    <text class="selector-title">确认归还</text>
                     <text class="selector-close" @click="closeConfirm">关闭</text>
                </view>
                <view class="confirm-info">
                    <view class="confirm-name">{{ confirmRec.assetName }}</view>
                    <view class="confirm-meta">数量: {{ confirmRec.quantity }}</view>
                </view>
                <view class="form-group" style="box-shadow: none; padding: 0; margin: 20rpx 0;">
                     <view class="form-item">
                        <text class="item-label" style="width: 150rpx;">归还人</text>
                        <view class="item-content">
                             <input class="input" v-model="returnedBy" placeholder="请输入归还人姓名" />
                        </view>
                    </view>
                </view>
                <view class="confirm-actions">
                    <button class="confirm-btn" @click="closeConfirm">取消</button>
                    <button class="confirm-btn primary" @click="confirmReturn">确认归还</button>
                </view>
            </view>
        </view>
    </view>
</template>

<script>
    export default {
        data(){ return { records: [], selKeyword:'', categories:['相机','架子','硬件','耗材','电脑','显示器','投影仪','其他'], selectedCategory:'', confirmRec:null, returnedBy:'' } },
        onShow(){ this.load() },
        computed:{
            displayedRecords(){
                if (!this.selectedCategory) return this.records;
                return this.records.filter(r => (r.category||'') === this.selectedCategory);
            }
        },
        methods:{
            async load(){
                const db = uniCloud.database(); const _ = db.command;
                let where = { returned: false };
                if (this.selKeyword.trim()){
                    where = _.and(where, _.or({ assetName: new RegExp(this.selKeyword,'i') }, { borrower: new RegExp(this.selKeyword,'i') }));
                }
                
                // [修改] 查询 assets 时增加 images 字段
                const [res, assetsRes] = await Promise.all([
                    db.collection('borrow_records').where(where).orderBy('createdAt','desc').get(),
                    db.collection('assets').field('_id,model,category,images').get()
                ]);

                const assetMap = {};
                for (const a of (assetsRes.result.data||[])){ assetMap[a._id] = a; }

                this.records = (res.result.data || []).map(r => {
                    const assetInfo = assetMap[r.assetId] || {};
                    return {
                        ...r,
                        model: r.model || assetInfo.model || '',
                        category: r.category || assetInfo.category || '',
                        // [新增] 关联资产的第一张图片
                        image: (assetInfo.images && assetInfo.images.length > 0) ? assetInfo.images[0].url : ''
                    };
                });
            },
            setCategory(c){ this.selectedCategory = c; },
            openConfirm(rec){ this.confirmRec = rec; this.returnedBy = (uni.getStorageSync('realName') || ''); },
            closeConfirm(){ this.confirmRec = null; },
            async confirmReturn(){
                if (!this.returnedBy.trim()){ uni.showToast({ title: '请填写归还人', icon:'none' }); return; }
                const rec = this.confirmRec; if (!rec) return;
                try{
                    uni.showLoading({ title:'处理中' });
                    const db = uniCloud.database();
                    await db.collection('borrow_records').doc(rec._id).update({ returned: true, returnDate: new Date().toISOString(), locationAfter: '老师办公室', returnedBy: this.returnedBy });
                    if (rec.assetId){
                        const curRes = await db.collection('assets').doc(rec.assetId).get();
                        const cur = (curRes.result.data && curRes.result.data[0] && curRes.result.data[0].inStock) || 0;
                        const next = Number(cur || 0) + Number(rec.quantity || 0);
                        await db.collection('assets').doc(rec.assetId).update({ inStock: next, location: '老师办公室' });
                    }
                    uni.hideLoading(); uni.showToast({ title:'已归还', icon:'none' });
                    this.closeConfirm(); this.load();
                }catch(e){ uni.hideLoading(); uni.showToast({ title:'失败', icon:'none' }); }
            }
        }
    }
</script>

<style>
    @import url("../../common.css");
    /* 页面专属样式 */
    .container { padding: 24rpx; }
    .search-input { margin-left: 0; }
    .chip-container { white-space: nowrap; margin-bottom: 24rpx; }
    .chip { display: inline-block; padding: 10rpx 24rpx; font-size: 26rpx; background-color: #fff; border-radius: 30rpx; margin-right: 20rpx; color: #555; transition: all 0.2s; }
    .chip.active { background-color: #007aff; color: #fff; }

    /* [修改] 卡片布局调整 */
    .card {
        background: #fff;
        border-radius: 16rpx;
        padding: 24rpx;
        margin-bottom: 24rpx;
        box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.06);
        display: flex; /* 1. 设置为flex布局 */
        align-items: center; /* 2. 垂直居中 */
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
        flex: 1; /* 占据剩余所有空间 */
        position: relative;
        padding-right: 120rpx; /* 为右侧按钮留出空间 */
    }
    .card-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8rpx; }
    .name { font-size: 32rpx; font-weight: bold; color: #333; }
    .meta-date { font-size: 24rpx; color: #999; }
    .meta-row { margin-top: 6rpx; }
    .meta { color: #666; font-size: 26rpx; }
    
    .actions { position: absolute; right: 0; top: 50%; transform: translateY(-50%); }
    .action-btn { margin: 0; }
    
    .confirm-info { text-align: center; padding: 20rpx 0 30rpx; }
    .confirm-name { font-size: 36rpx; font-weight: bold; }
    .confirm-meta { font-size: 28rpx; color: #888; margin-top: 10rpx; }
    .confirm-actions { display: flex; gap: 20rpx; margin-top: 20rpx; }
    .confirm-btn { flex: 1; margin: 0; }
    .confirm-btn.primary { background-color: #007aff !important; color: #fff !important; }

    .selector-close { color: #007aff; }

    .empty-state text {
        color: #999;
    }
</style>