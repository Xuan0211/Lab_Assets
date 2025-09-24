<template>
    <view class="container">
        <view class="form-group">
            <view class="form-item">
                <text class="item-label">领用日期</text>
                <view class="item-content">
                    <picker class="picker" mode="date" :value="date" @change="e=>date=e.detail.value">
                        <view>{{ date }}</view>
                    </picker>
                </view>
            </view>
            <view class="form-item">
                <text class="item-label">领用人</text>
                <view class="item-content">
                    <input class="input" v-model="borrower" placeholder="请输入领用人姓名" />
                </view>
            </view>
            <view class="form-item" @click="openSelector">
                <text class="item-label">领用物资</text>
                <view class="item-content">
                    <input class="input" v-model="assetName" placeholder="请选择领用物资" disabled/>
                    <button class="select-btn" size="mini" type="default">选择</button>
                </view>
            </view>
        </view>

        <view class="form-group">
            <view class="form-item">
                <text class="item-label">领用数量</text>
                <view class="item-content">
                    <input class="input" type="number" v-model.number="quantity" placeholder="请输入数量" />
                </view>
            </view>
            <view class="form-item">
                <text class="item-label">存放地点</text>
                <view class="item-content">
                    <input class="input" v-model="location" placeholder="例如：工位、实验室" />
                </view>
            </view>
            <view class="form-item textarea-item">
                <text class="item-label">附件信息</text>
                <view class="item-content">
                    <textarea class="textarea" v-model="accessories" placeholder="比如东西有什么配件，like 充电器，数据线..." />
                </view>
            </view>
        </view>

        <view class="form-group">
            <view class="group-title">拍照/图片 (可选, 强烈推荐)</view>
            <view class="uploader">
                <view class="thumb-item" v-for="(img, idx) in images" :key="idx">
                    <image :src="img.path || img.url" class="thumb-img" mode="aspectFill" @click="preview(idx)" />
                    <view class="thumb-del" @click="removeImage(idx)">×</view>
                </view>
                <view v-if="images.length < 3" class="thumb-add" @click="chooseImage">
                    <text class="add-text">添加图片</text>
                </view>
            </view>
        </view>
        <view class="action-area">
            <button class="save-btn" type="primary" @click="submit">提交领用</button>
        </view>

        <uni-popup ref="assetPopup" type="bottom" background-color="#fff">
            <view class="selector-content">
                <view class="selector-header">
                    <text class="selector-title">选择资产</text>
                    <text class="selector-close" @click="closeSelector">关闭</text>
                </view>
                <view class="selector-search">
                    <input class="search-input" placeholder="搜索名称/型号" v-model="selKeyword" @input="loadAssets" />
                </view>
                <scroll-view scroll-y class="selector-list">
                    <view v-if="assets.length === 0" class="empty-state">
                        <text>没有可用的物资</text>
                    </view>
                    <view v-for="a in assets" :key="a._id" class="selector-item" @click="pickAsset(a)">
                        <image v-if="(a.images||[])[0]" :src="a.images[0].url" class="item-img" mode="aspectFill" />
                        <view v-else class="item-img-placeholder"></view>
                        <view class="item-info">
                            <view class="item-name">{{ a.name }}</view>
                            <view class="item-meta">{{ a.model }} · 库存: {{ a.inStock || 0 }}</view>
                        </view>
                    </view>
                </scroll-view>
            </view>
        </uni-popup>
    </view>
</template>

<script>
    function today(){ const d=new Date(); return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}` }
    
    export default {
        data(){
            return {
                date: today(), borrower: '', assetId: '', assetName: '', quantity: 1, location: '', accessories: '',
                images: [],
                selKeyword: '', assets: []
            }
        },
        onLoad(query){
            this.borrower = uni.getStorageSync('realName') || ''
            if (query && query.asset){
                try{ const a = JSON.parse(decodeURIComponent(query.asset)); this.assetId=a.assetId; this.assetName=a.assetName }catch(e){}
            }
        },
        methods:{
            // --- MODIFICATION START: 引入与参考代码一致的图片操作和上传方法 ---
            removeImage(index) { 
                this.images.splice(index, 1); 
            },
            
            chooseImage(){ 
                const count = 3 - this.images.length; // 限制为3张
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
                const urls = this.images.map(it=>it.path || it.url) 
                uni.previewImage({ urls, current: i }) 
            },

            async uploadAll() {
                if (!this.images || this.images.length === 0) {
                    return [];
                }
                const uploaded = [];
                for (let i = 0; i < this.images.length; i++) {
                    const item = this.images[i];
                    const filePath = item.path || item.tempFilePath;

                    if (!filePath) {
                        console.warn(`第 ${i + 1} 张图片缺少有效路径，已跳过`);
                        continue;
                    }

                    try {
                        const res = await uniCloud.uploadFile({
                            filePath: filePath,
                            // cloudPath 目录修改为 borrows
                            cloudPath: `borrows/${Date.now()}-${Math.random().toString(36).slice(2)}.jpg`, 
                        });

                        if (res.fileID) {
                            uploaded.push({ fileID: res.fileID, url: res.fileID });
                        } else {
                            throw new Error('上传成功但未返回 fileID');
                        }

                    } catch (err) {
                        uni.showToast({
                            title: `第 ${i + 1} 张图片上传失败`,
                            icon: 'none'
                        });
                        console.error(`上传第 ${i + 1} 张图片时发生错误:`, err);
                        return null; // 返回 null 作为失败信号
                    }
                }
                return uploaded;
            },
            // --- MODIFICATION END ---
            
            // 资产选择相关方法未做改动
            async loadAssets(){
                const db = uniCloud.database();
                const _ = db.command;
                let baseCondition = { inStock: _.gt(0) };
                let where = baseCondition;
                if (this.selKeyword.trim()){
                    where = _.and([
                        baseCondition,
                        _.or([
                            { name: new RegExp(this.selKeyword, 'i') },
                            { model: new RegExp(this.selKeyword, 'i') }
                        ])
                    ]);
                }
                const r = await db.collection('assets').where(where).orderBy('createdAt','desc').limit(50).get();
                this.assets = r.result.data || [];
            },
            openSelector(){ 
                this.selKeyword=''; 
                this.loadAssets();
                this.$refs.assetPopup.open();
            },
            closeSelector(){ 
                this.$refs.assetPopup.close();
            },
            pickAsset(a){ 
                this.assetId = a._id; 
                this.assetName = a.name; 
                this.closeSelector();
            },

            async submit(){
                // 校验逻辑不变
                if (!this.borrower.trim()){ uni.showToast({ title:'请填写领用人姓名', icon:'none' }); return }
                if (!this.assetName.trim()){ uni.showToast({ title:'请选择或填写领用物资', icon:'none' }); return }
                if (!this.quantity || this.quantity <= 0){ uni.showToast({ title:'请填写正确的领用数量', icon:'none' }); return }
                
                try{
                    uni.showLoading({ title:'提交中...', mask: true });
                    const db = uniCloud.database();
                    
                    if (this.assetId){
                        const curRes = await db.collection('assets').doc(this.assetId).get();
                        const asset = (curRes.result.data && curRes.result.data[0]) || null;
                        const inStock = Number(asset && asset.inStock || 0);
                        if (this.quantity > inStock){
                            uni.hideLoading(); 
                            uni.showToast({ title: `库存不足，剩余${inStock}`, icon:'none' }); 
                            return;
                        }
                    }
                    
                    // 调用已替换的 uploadAll 方法，后续逻辑无需改变
                    const photos = await this.uploadAll();
                    if (photos === null) {
                        uni.hideLoading();
                        return;
                    }

                    await db.collection('borrow_records').add({
                        borrower: this.borrower, assetId: this.assetId || null, assetName: this.assetName, date: this.date,
                        quantity: this.quantity, location: this.location, accessories: this.accessories, photos,
                        returned: false, createdAt: Date.now()
                    });

                    if (this.assetId){
                        const curRes2 = await db.collection('assets').doc(this.assetId).get();
                        const cur = (curRes2.result.data && curRes2.result.data[0] && curRes2.result.data[0].inStock) || 0;
                        const next = Math.max(0, Number(cur || 0) - Number(this.quantity || 0));
                        await db.collection('assets').doc(this.assetId).update({ inStock: next });
                    }

                    uni.hideLoading();
                    uni.showToast({ 
                        title:'提交成功', 
                        icon:'success'
                    });
                    
                    setTimeout(()=> {
                        uni.navigateTo({
                            url: '/pages/index/index'
                        });
                    }, 800);

                } catch(e){ 
                    uni.hideLoading(); 
                    uni.showToast({ title:'提交失败，请稍后重试', icon:'none' }); 
                    console.error("提交失败:", e);
                }
            }
        }
    }
</script>
<style>
    @import url("../../common.css");
    
    .form-item { display: flex; align-items: center; justify-content: space-between; }
    .item-label { font-size: 30rpx; color: #333; width: 180rpx; flex-shrink: 0; }
    .item-content { display: flex; align-items: center; flex: 1; }
    .item-content .input { text-align: right; padding-right: 0; }
    .item-content .picker { flex: 1; text-align: right; }
    .textarea-item { flex-direction: column; align-items: flex-start; }
    .textarea-item .item-label { width: auto; margin-bottom: 16rpx; }
    .textarea-item .item-content { width: 100%; }
    .textarea-item .textarea { width: 100%; background-color: #f8f8f8; padding: 16rpx; border-radius: 12rpx; margin-top: 0; }
    .select-btn { margin: 0 0 0 20rpx; flex-shrink: 0; }
    .input[disabled] { background-color: transparent; color: #333; opacity: 1; }
    .thumb-del { font-size: 40rpx; line-height: 40rpx; color: white; text-align: center; }
    .add-text { font-size: 28rpx; color: #aaa; }

    .selector-content {
        background-color: #fff;
        padding: 20rpx;
        border-top-left-radius: 20rpx;
        border-top-right-radius: 20rpx;
        height: 70vh; 
        display: flex;
        flex-direction: column;
    }

    .selector-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20rpx;
    }
    
    .selector-title {
        font-size: 32rpx;
        font-weight: bold;
        color: #333;
    }
    
    .selector-close {
        font-size: 30rpx;
        color: #007aff;
        padding: 10rpx;
    }

    .selector-search {
        margin-bottom: 20rpx;
    }
    .selector-search .search-input {
        background-color: #f5f5f5;
        border-radius: 30rpx;
        padding: 10rpx 30rpx;
        font-size: 28rpx;
    }
    
    .selector-list {
        flex: 1;
        overflow: hidden;
    }
    
    .selector-item {
        display: flex;
        align-items: center;
        padding: 20rpx 0;
        border-bottom: 1px solid #f0f0f0;
    }
    .selector-item:last-child {
        border-bottom: none;
    }
    
    .item-img {
        width: 100rpx;
        height: 100rpx;
        border-radius: 10rpx;
        margin-right: 20rpx;
        background-color: #eee;
    }

    .item-img-placeholder {
        width: 100rpx;
        height: 100rpx;
        border-radius: 10rpx;
        margin-right: 20rpx;
        background-color: #f0f0f0;
    }
    
    .item-info {
        display: flex;
        flex-direction: column;
    }
    
    .item-name {
        font-size: 30rpx;
        color: #333;
        margin-bottom: 8rpx;
    }
    
    .item-meta {
        font-size: 26rpx;
        color: #888;
    }

    .empty-state {
        text-align: center;
        padding: 80rpx 0;
        color: #999;
        font-size: 28rpx;
    }
</style>