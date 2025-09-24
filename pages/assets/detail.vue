<template>
    <view class="container">
        <template v-if="asset">
            <view class="header-card">
                <scroll-view scroll-x class="image-scroller" v-if="previewImages.length">
                    <image v-for="(src, idx) in previewImages" :key="idx" :src="src" class="banner-img" mode="aspectFill" @click="preview(idx)" />
                </scroll-view>
                <view class="info-content">
                    <view class="title">编辑资产信息</view>
                    <view class="meta">总量：{{ asset.quantity }}（不可修改） · 库存：{{ asset.inStock || 0 }}</view>
                </view>
            </view>

            <view class="form-group">
                <view class="form-item">
                    <text class="item-label">资产名称</text>
                    <view class="item-content">
                        <input class="input" v-model="form.name" placeholder="请输入资产名称" />
                    </view>
                </view>
                <view class="form-item">
                    <text class="item-label">资产型号</text>
                    <view class="item-content">
                        <input class="input" v-model="form.model" placeholder="请输入型号" />
                    </view>
                </view>
                 <view class="form-item">
                    <text class="item-label">所属大类</text>
                    <view class="item-content">
                        <picker class="picker" :range="categories" @change="onCatChange">
                            <view :class="{'placeholder': !form.category}">{{ form.category || '请选择资产大类' }}</view>
                        </picker>
                    </view>
                </view>
                <view class="form-item">
                    <text class="item-label">资产价格</text>
                    <view class="item-content">
                        <input class="input" type="number" v-model="form.price" placeholder="选填，未知可留空" />
                    </view>
                </view>
                 <view class="form-item textarea-item">
                    <text class="item-label">附件信息</text>
                    <view class="item-content">
                        <textarea class="textarea" v-model="form.accessories" placeholder="比如：充电器、数据线、镜头盖... (选填)" />
                    </view>
                </view>
            </view>

            <view class="form-group">
                <view class="group-title">图片管理</view>
                <view class="uploader">
                    <view class="thumb-item" v-for="(img, idx) in images" :key="idx">
                        <image :src="img.path || img.url" class="thumb-img" mode="aspectFill" @click="preview(idx)" />
                        <view class="thumb-del" @click="removeImage(idx)">×</view>
                    </view>
                    <view v-if="images.length < 6" class="thumb-add" @click="chooseImage">
                        <text class="add-text">添加图片</text>
                    </view>
                </view>
            </view>
            <view class="action-area">
                <button class="save-btn" type="primary" @click="save">保存修改</button>
            </view>
            
            <view class="form-group history-section" v-if="history.length > 0">
                <view class="group-title">历史借用记录</view>
                <uni-collapse accordion>
                    <uni-collapse-item v-for="(item, index) in history" :key="index">
                        <template v-slot:title>
                            <view class="history-title">
                                <text class="borrower-name">{{ item.borrower }}</text>
                                <text class="date-range">{{ item.date.substring(0, 10) }} ~ {{ item.returnDate ? item.returnDate.substring(0, 10) : '至今' }}</text>
                            </view>
                        </template>

                        <view class="history-content">
                            <view class="history-detail-item" v-if="item.photos && item.photos.length">
                                <text class="detail-label">借用图片</text>
                                <view class="detail-value">
                                     <scroll-view scroll-x class="history-image-scroller">
                                        <image v-for="(photo, pIndex) in item.photos" :key="pIndex" 
                                               :src="photo.url" 
                                               class="history-img" 
                                               mode="aspectFill" 
                                               @click="previewHistoryImage(item.photos, pIndex)" />
                                    </scroll-view>
                                </view>
                            </view>
                             <view class="history-detail-item">
                                <text class="detail-label">借 用 人</text>
                                <text class="detail-value">{{ item.borrower }}</text>
                            </view>
                            <view class="history-detail-item">
                                <text class="detail-label">借用时间</text>
                                <text class="detail-value">{{ item.date }}</text>
                            </view>
                            <view class="history-detail-item">
                                <text class="detail-label">数    量</text>
                                <text class="detail-value">{{ item.quantity }}</text>
                            </view>
                            <view class="history-detail-item" v-if="item.location">
                                <text class="detail-label">借用地点</text>
                                <text class="detail-value">{{ item.location }}</text>
                            </view>
                            <view class="history-detail-item" v-if="item.transferFrom">
                                <text class="detail-label">移 交 人</text>
                                <text class="detail-value">{{ item.transferFrom }}</text>
                            </view>
                            <view class="history-detail-item" v-if="item.accessories">
                                <text class="detail-label">附    件</text>
                                <text class="detail-value text-wrap">{{ item.accessories }}</text>
                            </view>
                            <view class="separator"></view>
                            <view class="history-detail-item">
                                <text class="detail-label">归还状态</text>
                                <text class="detail-value" :class="{ 'returned-text': item.returned }">{{ item.returned ? '已归还' : '未归还' }}</text>
                            </view>
                            <template v-if="item.returned">
                                <view class="history-detail-item">
                                    <text class="detail-label">归还时间</text>
                                    <text class="detail-value">{{ item.returnDate.substring(0, 10)}}</text>
                                </view>
                                <view class="history-detail-item" v-if="item.returnedBy">
                                    <text class="detail-label">归 还 人</text>
                                    <text class="detail-value">{{ item.returnedBy }}</text>
                                </view>
                                <view class="history-detail-item" v-if="item.locationAfter">
                                    <text class="detail-label">归还地点</text>
                                    <text class="detail-value">{{ item.locationAfter }}</text>
                                </view>
                            </template>
                        </view>
                    </uni-collapse-item>
                </uni-collapse>
            </view>
            <view v-else-if="historyLoaded" class="no-history-tip">
                暂无历史借用记录
            </view>
            </template>
        <view v-else class="loading-tip">加载中...</view>
    </view>
</template>

<script>
    export default {
        data(){
            return {
                id: '',
                asset: null,
                categories: ['相机','架子','硬件','耗材','电脑','显示器','投影仪','其他'],
                form: { name:'', model:'', category:'', price:'', accessories:'' },
                images: [], 
                // --- 新增数据 ---
                history: [], // 存储历史记录
                historyLoaded: false, // 标记历史记录是否已加载
            }
        },
        onLoad(q){ 
            this.id = q && q.id || ''; 
            this.load();
            this.loadHistory(); // 在页面加载时，同时加载历史记录
        },
        computed:{
            previewImages(){
                return (this.images || []).map(item => item.path || item.url);
            }
        },
        methods:{
            async load(){
                if (!this.id) return;
                try {
                    const db = uniCloud.database();
                    const r = await db.collection('assets').doc(this.id).get();
                    this.asset = (r.result.data && r.result.data[0]) || null;
                    if (this.asset){
                        this.form = {
                            name: this.asset.name || '',
                            model: this.asset.model || '',
                            category: this.asset.category || '',
                            price: (this.asset.price || this.asset.price === 0) ? String(this.asset.price) : '',
                            accessories: this.asset.accessories || ''
                        };
                        this.images = this.asset.images || [];
                    }
                } catch (e) {
                    console.error("Failed to load asset:", e);
                    uni.showToast({ title: '加载失败', icon: 'none' });
                }
            },

            // --- 新增：加载历史记录的方法 ---
            async loadHistory(){
                if (!this.id) return;
                try {
                    const db = uniCloud.database();
                    const res = await db.collection('borrow_records')
                                        .where({ assetId: this.id })
                                        .orderBy('date', 'desc') // 按借用日期降序排列
                                        .get();
                    this.history = res.result.data || [];
                } catch (e) {
                    console.error("Failed to load borrow history:", e);
                    uni.showToast({ title: '历史记录加载失败', icon: 'none' });
                } finally {
                    this.historyLoaded = true;
                }
            },
            
            // --- 新增：预览历史记录中的图片 ---
            previewHistoryImage(photos, index) {
                const urls = photos.map(p => p.url);
                uni.previewImage({
                    urls: urls,
                    current: index
                });
            },
            
            // 以下是原有的方法，保持不变
            onCatChange(e){ 
                this.form.category = this.categories[e.detail.value];
            },

            removeImage(index) { 
                this.images.splice(index, 1); 
            },
             
            chooseImage(){ 
                const count = 6 - this.images.length; 
                if (count <= 0) return; 
                
                uni.chooseImage({ 
                    count, 
                    sizeType: ['compressed'],
                    sourceType: ['album', 'camera'],
                    success: (res)=>{ 
                        let tempFiles = []; 
                        if (res.tempFiles && res.tempFiles.length){ 
                            tempFiles = res.tempFiles.map(f=>({ path: f.path || f.tempFilePath, file: f.file })) 
                        } else if (res.tempFilePaths && res.tempFilePaths.length){ 
                            tempFiles = res.tempFilePaths.map(p=>({ path: p })) 
                        } 
                        this.images = this.images.concat(tempFiles); 
                    } 
                }) 
            },
             
            preview(i){ 
                uni.previewImage({ urls: this.previewImages, current: i }) 
            },

            async uploadAll() {
                const finalImages = [];
                for (let i = 0; i < this.images.length; i++) {
                    const item = this.images[i];
                    if (item.fileID || (item.url && !item.url.startsWith('blob:') && !item.url.startsWith('wxfile:'))) {
                        finalImages.push({
                            fileID: item.fileID || item.url,
                            url: item.fileID || item.url
                        });
                        continue;
                    }
                    const filePath = item.path;
                    if (!filePath) {
                        console.warn(`第 ${i + 1} 张图片缺少有效路径，已跳过`);
                        continue;
                    }
                    try {
                        const res = await uniCloud.uploadFile({
                            filePath: filePath,
                            cloudPath: `assets/${Date.now()}-${Math.random().toString(36).slice(2)}.jpg`
                        });
                        if (res.fileID) {
                            finalImages.push({ fileID: res.fileID, url: res.fileID });
                        } else {
                            throw new Error('上传成功但未返回 fileID');
                        }
                    } catch (err) {
                        uni.showToast({ title: `第 ${i + 1} 张图片上传失败`, icon: 'none' });
                        console.error(`上传第 ${i + 1} 张图片时发生错误:`, err);
                        return null;
                    }
                }
                return finalImages;
            },
            
            async save(){
                if (!this.form.name.trim()) {
                    uni.showToast({ title: '请输入资产名称', icon: 'none' }); return;
                }
                if (!this.form.model.trim()) {
                    uni.showToast({ title: '请输入资产型号', icon: 'none' }); return;
                }
                if (!this.form.category) {
                    uni.showToast({ title: '请选择资产大类', icon: 'none' }); return;
                }
                uni.showLoading({ title:'保存中...', mask: true });
                try{
                    const uploadedImages = await this.uploadAll();
                    if (uploadedImages === null) {
                        uni.hideLoading();
                        return;
                    }
                    const priceFinal = this.form.price === '' ? null : Number(this.form.price);
                    const data = {
                        name: this.form.name,
                        model: this.form.model,
                        category: this.form.category,
                        price: (isNaN(priceFinal) ? null : priceFinal),
                        accessories: this.form.accessories,
                        images: uploadedImages
                    };
                    const db = uniCloud.database();
                    await db.collection('assets').doc(this.id).update(data);
                    uni.hideLoading();
                    uni.showToast({ title:'已保存', icon:'success' });
                    this.load(); 
                } catch(e) {
                    uni.hideLoading(); 
                    console.error("Save failed:", e);
                    uni.showToast({ title:'保存失败，请稍后重试', icon:'none' });
                }
            }
        }
    }
</script>

<style>
    /* 原有样式 */
    @import url("../../common.css");
    
    .container { padding-bottom: 48rpx; }
    .header-card { background: #fff; border-radius: 16rpx; margin-bottom: 24rpx; overflow: hidden; box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.05); }
    .image-scroller { white-space: nowrap; padding: 24rpx; }
    .banner-img { width: 300rpx; height: 220rpx; border-radius: 12rpx; margin-right: 20rpx; display: inline-block; }
    .info-content { padding: 0 30rpx 30rpx; }
    .title { font-size: 36rpx; font-weight: bold; }
    .meta { color: #888; font-size: 26rpx; margin-top: 8rpx; }
    .loading-tip { text-align: center; color: #999; padding-top: 100rpx; }
    .form-item { display: flex; align-items: center; justify-content: space-between; }
    .item-label { font-size: 30rpx; color: #333; width: 180rpx; flex-shrink: 0; }
    .item-content { display: flex; align-items: center; flex: 1; }
    .item-content .input { text-align: right; padding-right: 0; }
    .item-content .picker { flex: 1; text-align: right; }
    .item-content .picker .placeholder { color: #999; text-align: right; }
    .textarea-item { flex-direction: column; align-items: flex-start; }
    .textarea-item .item-label { width: auto; margin-bottom: 16rpx; }
    .textarea-item .item-content { width: 100%; }
    .textarea-item .textarea { width: 100%; background-color: #f8f8f8; padding: 16rpx; border-radius: 12rpx; margin-top: 0; height: 160rpx; }
    .thumb-del { font-size: 40rpx; line-height: 40rpx; color: white; text-align: center; }
    .add-text { font-size: 28rpx; color: #aaa; }
    .action-area { margin-top: 32rpx; }


    /* =========== 新增：历史记录区域样式 =========== */
    .history-section {
        margin-top: 32rpx;
    }

    /* 折叠项标题 */
    .history-title {
        display: flex;
        justify-content: space-between;
        align-items: center;
        width: 100%;
    }
    .borrower-name {
        font-size: 30rpx;
        color: #333;
        font-weight: 500;
    }
    .date-range {
        font-size: 26rpx;
        color: #888;
    }
    
    /* 折叠项展开内容 */
    .history-content {
        padding: 16rpx 0;
    }
    
    .history-detail-item {
        display: flex;
        align-items: flex-start;
        padding: 16rpx 0;
        font-size: 28rpx;
    }

    .detail-label {
        width: 140rpx; /* 约4个汉字宽度 */
        color: #888;
        flex-shrink: 0;
    }

    .detail-value {
        flex: 1;
        color: #333;
        word-break: break-all;
    }
    
    .detail-value.text-wrap {
        white-space: pre-wrap; /* 用于显示附件中的换行 */
    }

    .returned-text {
        color: #18b566;
        font-weight: bold;
    }

    /* 借用图片 */
    .history-image-scroller {
        white-space: nowrap;
    }
    .history-img {
        width: 150rpx;
        height: 150rpx;
        border-radius: 8rpx;
        margin-right: 16rpx;
        display: inline-block;
        background-color: #f0f0f0;
    }
    
    /* 分隔线 */
    .separator {
        height: 1px;
        background-color: #f0f0f0;
        margin: 16rpx 0;
    }

    /* 无历史记录提示 */
    .no-history-tip {
        text-align: center;
        color: #999;
        font-size: 28rpx;
        padding: 60rpx 0;
    }

    /* 覆盖uni-collapse-item的内边距，使其与form-group对齐 */
    .uni-collapse-item__title {
        padding-left: 0;
        padding-right: 0;
    }
    .uni-collapse-item__wrap-content {
        padding-left: 0;
        padding-right: 0;
    }
</style>