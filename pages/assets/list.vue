<template>
    <view class="container">
        <view class="search-bar">
            <input class="search-input" v-model="keyword" placeholder="搜索资产名称 / 型号" @input="load" />
        </view>

        <scroll-view scroll-x class="chip-container" :show-scrollbar="false">
            <view class="chip" :class="{active: selectedCategory === ''}" @click="setCategory('')">全部</view>
            <view v-for="c in categories" :key="c" class="chip" :class="{active: selectedCategory === c}" @click="setCategory(c)">{{ c }}</view>
        </scroll-view>

        <view v-if="list.length === 0" class="empty-state">
            <text class="empty-text">暂无资产记录</text>
        </view>

        <block v-else>
            <view v-for="item in list" :key="item._id" class="card" @click="openDetail(item)">
                <view class="card-header">
                    <text class="name">{{ item.name }}</text>
                    <text class="category">{{ item.category }}</text>
                </view>
                <view class="meta-row">
                    <text class="meta">型号：{{ item.model }}</text>
                </view>
                <view class="meta-row">
                    <text class="meta">库存：{{ item.inStock || 0 }} / 总量：{{ item.quantity }}</text>
                </view>
                <view class="meta-row">
                    <text class="meta">价格：{{ (item.price || item.price===0) ? (item.price + ' 元') : '未知' }}</text>
                </view>
                
                <scroll-view scroll-x class="image-scroller" v-if="(item.images||[]).length">
                    <image v-for="(img, idx) in item.images" :key="idx" :src="img.url" class="thumb-img" mode="aspectFill" />
                </scroll-view>
                
                <view class="actions" @click.stop>
                    <button class="action-btn primary" @click="goBorrow(item)" :disabled="(item.inStock||0) <= 0">
                        去领用
                    </button>
                    <button class="action-btn" v-if="isOccupied(item)" @click="goTransfer(item)">
                        去移交
                    </button>
                </view>
            </view>
        </block>
    </view>
</template>

<script>
    export default {
        data(){
            return {
                keyword: '',
                list: [],
                // [新增] 分类筛选所需数据
                categories: ['相机','架子','硬件','耗材','电脑','显示器','投影仪','其他'],
                selectedCategory: '' // 空字符串代表“全部”
            }
        },
        onShow(){ this.load() },
        methods:{
            async load(){
                const db = uniCloud.database();
                const _ = db.command; // 获取数据库查询指令

                // [修改] 构建组合查询条件
                let conditions = [];

                // 1. 添加关键词查询条件
                if (this.keyword.trim()){
                    conditions.push(_.or([
                        { name: new RegExp(this.keyword, 'i') },
                        { model: new RegExp(this.keyword, 'i') }
                    ]));
                }

                // 2. 添加分类筛选查询条件
                if (this.selectedCategory) {
                    conditions.push({
                        category: this.selectedCategory
                    });
                }
                
                // 3. 组合最终的 where 对象
                let where = {};
                if (conditions.length > 0) {
                    where = _.and(conditions);
                }

                const res = await db.collection('assets').where(where).orderBy('createdAt','desc').get();
                this.list = res.result.data || [];
            },
            // [新增] 设置当前选中的分类并重新加载数据
            setCategory(category) {
                this.selectedCategory = category;
                this.load();
            },
            isOccupied(asset){
                const stock = Number(asset.inStock || 0);
                const total = Number(asset.quantity || 0);
                return total > stock;
            },
            goBorrow(asset){
                const q = encodeURIComponent(JSON.stringify({ assetId: asset._id, assetName: asset.name }));
                uni.navigateTo({ url: `/pages/borrow/borrow?asset=${q}` });
            },
            goTransfer(asset){
                const q = encodeURIComponent(JSON.stringify({ assetId: asset._id, assetName: asset.name }));
                uni.navigateTo({ url: `/pages/transfer/transfer?asset=${q}` });
            },
            openDetail(asset){
                uni.navigateTo({ url: `/pages/assets/detail?id=${asset._id}` });
            }
        }
    }
</script>

<style>
    page { background-color: #f4f4f5; }
    .container { padding: 24rpx; }
    
    .search-bar {
        display: flex;
        align-items: center;
        background-color: #fff;
        border-radius: 30rpx;
        padding: 12rpx 24rpx;
        margin-bottom: 24rpx;
        box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.05);
    }
    .search-input {
        flex: 1;
        font-size: 28rpx;
    }

    /* [新增] 分类筛选栏样式 */
    .chip-container {
        white-space: nowrap;
        margin-bottom: 24rpx;
    }
    .chip {
        display: inline-block;
        padding: 10rpx 24rpx;
        font-size: 26rpx;
        background-color: #fff;
        border-radius: 30rpx;
        margin-right: 20rpx;
        color: #555;
        transition: all 0.2s;
    }
    .chip.active {
        background-color: #007aff;
        color: #fff;
    }

    .card {
        background: #fff;
        border-radius: 16rpx;
        padding: 30rpx;
        margin-bottom: 24rpx;
        box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.06);
        border-left: 8rpx solid #007aff;
        transition: transform 0.2s ease-in-out;
    }
    .card:active {
        transform: scale(0.98);
    }

    .card-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 16rpx;
    }
    .name {
        font-size: 34rpx;
        font-weight: bold;
        color: #333;
    }
    .category {
        font-size: 24rpx;
        color: #fff;
        background-color: #007aff;
        padding: 4rpx 12rpx;
        border-radius: 20rpx;
    }

    .meta-row {
        display: flex;
        align-items: center;
        margin-top: 10rpx;
    }
    .meta {
        color: #666;
        font-size: 26rpx;
        /* [修改] 移除为图标留出的边距 */
        margin-left: 0;
    }

    .image-scroller {
        white-space: nowrap;
        margin-top: 20rpx;
    }
    .thumb-img {
        width: 180rpx;
        height: 180rpx;
        border-radius: 12rpx;
        margin-right: 16rpx;
        display: inline-block;
    }

    .actions {
        margin-top: 24rpx;
        padding-top: 24rpx;
        border-top: 1rpx solid #f0f0f0;
        display: flex;
        gap: 20rpx;
    }
    .action-btn {
        margin: 0;
        font-size: 26rpx;
        border-radius: 30rpx !important;
        display: flex;
        align-items: center;
        justify-content: center;
        flex: 1;
    }
    .action-btn.primary {
        background-color: #007aff !important;
        color: #fff !important;
    }
    .action-btn[disabled] {
        background-color: #e5e5e5 !important;
        color: #aaa !important;
    }
    button::after {
        border: none;
    }
    
    .empty-state {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        padding-top: 200rpx;
    }
    .empty-text {
        font-size: 28rpx;
        color: #999;
        margin-top: 20rpx;
    }
</style>