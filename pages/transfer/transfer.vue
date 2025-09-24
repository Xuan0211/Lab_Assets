<template>
    <view class="container">
        <view class="form-group">
            <view class="form-item">
                <text class="item-label">移交日期</text>
                <view class="item-content">
                    <picker class="picker" mode="date" :value="date" @change="e=>date=e.detail.value">
                        <view>{{ date }}</view>
                    </picker>
                </view>
            </view>
            <view class="form-item" @click="openAssetSelector">
                <text class="item-label">移交物资</text>
                <view class="item-content">
                    <input class="input" :value="assetName" placeholder="请选择物资" disabled />
                    <button class="select-btn" size="mini" type="default">选择</button>
                </view>
            </view>
            <view class="form-item">
                <text class="item-label">当前持有人</text>
                 <view class="item-content">
                    <input class="input" :value="fromPerson" placeholder="选择物资后自动识别" disabled />
                </view>
            </view>
            <view class="form-item" @click="openUserSelector">
                <text class="item-label">移交给</text>
                <view class="item-content">
                    <input class="input" v-model="toPerson" placeholder="请选择接收人" disabled />
                    <button class="select-btn" size="mini" type="default">选择</button>
                </view>
            </view>
        </view>
        
        <view class="form-group">
             <view class="form-item">
                <text class="item-label">移交数量</text>
                <view class="item-content">
                    <input class="input" type="number" v-model.number="quantity" placeholder="请输入移交数量" />
                </view>
            </view>
             <view class="form-item">
                <text class="item-label">存放地点</text>
                <view class="item-content">
                    <input class="input" v-model="location" placeholder="请输入存放地点" />
                </view>
            </view>
        </view>

        <view class="form-group">
            <view class="form-item textarea-item">
                <text class="item-label">备注信息</text>
                <view class="item-content">
                    <textarea class="textarea" v-model="accessories" placeholder="比如东西有什么配件，like 充电器，数据线，背带..." />
                </view>
            </view>
            
            <view class="group-title">拍照/图片 (可选, 但强烈推荐)</view> 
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
            <button class="save-btn" type="primary" @click="submit">提交移交</button>
        </view>

        <uni-popup ref="assetPopup" type="bottom" background-color="#fff">
            <view class="selector-content">
                <view class="selector-header">
                    <text class="selector-title">选择物资</text>
                    <text class="selector-close" @click="closeAssetSelector">关闭</text>
                </view>
                <view class="selector-search">
                    <input class="search-input" placeholder="搜索名称/型号" v-model="assetKeyword" @input="loadAssets" />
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
                            <view class="item-meta">{{ a.model }}</view>
                        </view>
                    </view>
                </scroll-view>
            </view>
        </uni-popup>
        
        <uni-popup ref="userPopup" type="bottom" background-color="#fff">
            <view class="selector-content">
                <view class="selector-header">
                    <text class="selector-title">选择接收人</text>
                    <text class="selector-close" @click="closeUserSelector">关闭</text>
                </view>
                <view class="selector-search">
                    <input class="search-input" placeholder="搜索姓名" v-model="userKeyword" @input="loadUsers" />
                </view>
                <scroll-view scroll-y class="selector-list">
                    <view v-if="users.length === 0" class="empty-state">
                        <text>没有找到用户</text>
                    </view>
                    <view v-for="u in users" :key="u._id" class="selector-item" @click="pickUser(u)">
                        <view class="item-img-placeholder user-avatar"></view>
                        <view class="item-info">
                            <view class="item-name">{{ u.realName }}</view>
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
                date: today(),
                fromPerson: '',
                toPerson: '',
                assetId: '',
                assetName: '',
                quantity: 1,
                location: '',
                accessories: '', 
                images: [],
                assetKeyword: '',
                assets: [],
                userKeyword: '',
                users: [],
            }
        },
        onLoad(){ 
            // 页面加载时不再默认设置 fromPerson，将在选择物资后自动填充
        },
        methods:{
            // --- 图片操作和上传方法 (逻辑正确，无需修改) ---
            removeImage(index) { 
                this.images.splice(index, 1); 
            }, 
            
            chooseImage(){ 
                const count = 3 - this.images.length; 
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
                if (!this.images || this.images.length === 0) return [];
                const uploaded = [];
                for (let i = 0; i < this.images.length; i++) {
                    const item = this.images[i];
                    const filePath = item.path || item.tempFilePath;
                    if (!filePath) { console.warn(`第 ${i + 1} 张图片缺少路径`); continue; }
                    try {
                        const res = await uniCloud.uploadFile({
                            filePath: filePath,
                            cloudPath: `transfers/${Date.now()}-${Math.random().toString(36).slice(2)}.jpg`, 
                        });
                        if (res.fileID) { uploaded.push({ fileID: res.fileID, url: res.fileID }); } 
                        else { throw new Error('上传成功但未返回 fileID'); }
                    } catch (err) {
                        uni.showToast({ title: `第 ${i + 1} 张图片上传失败`, icon: 'none' });
                        console.error(`上传图片错误:`, err);
                        return null;
                    }
                }
                return uploaded;
            },
            
            // --- 物资选择相关方法 ---
            openAssetSelector(){ this.assetKeyword=''; this.loadAssets(); this.$refs.assetPopup.open(); },
            closeAssetSelector(){ this.$refs.assetPopup.close(); },
            
            // ##################################################
            // ##  主要修改点：重写 loadAssets 方法 ##
            // ##################################################
            async loadAssets() {
                const db = uniCloud.database();
                const _ = db.command;
                const $ = db.command.aggregate; // 用于字段比较

                // 核心过滤条件：只选择那些已被领用的物资 (总数量 > 库存数量)
                const occupiedCondition = _.expr($.gt(['$quantity', '$inStock']));
                
                let finalWhere;

                if (this.assetKeyword.trim()) {
                    // 如果有搜索关键词，则合并“已被领用”和“关键词”两个条件
                    const keywordCondition = _.or([
                        { name: new RegExp(this.assetKeyword, 'i') },
                        { model: new RegExp(this.assetKeyword, 'i') }
                    ]);
                    finalWhere = _.and([occupiedCondition, keywordCondition]);
                } else {
                    // 如果没有关键词，则只使用“已被领用”的条件
                    finalWhere = occupiedCondition;
                }

                try {
                    const res = await db.collection('assets').where(finalWhere).orderBy('createdAt', 'desc').limit(50).get();
                    this.assets = res.result.data || [];
                } catch (e) {
                    console.error("加载可移交物资失败:", e);
                    uni.showToast({ title: '加载物资失败', icon: 'none' });
                    this.assets = [];
                }
            },
            // ##################################################
            // ##  修改结束 ##
            // ##################################################

            async pickAsset(a){ 
                this.assetId = a._id;
                this.assetName = a.name;
                const db = uniCloud.database();
                // 查找该物资当前未归还的记录，以确定持有人
                const res = await db.collection('borrow_records').where({ assetId: a._id, returned: false }).get();
                if (res.result.data && res.result.data.length > 0) {
                    this.fromPerson = res.result.data[0].borrower; // 默认取第一条记录的持有人
                } else {
                    this.fromPerson = '未知或已全部归还'; 
                }
                this.closeAssetSelector();
            },
            
            // --- 用户选择相关方法 ---
            openUserSelector(){ this.userKeyword=''; this.loadUsers(); this.$refs.userPopup.open(); },
            closeUserSelector(){ this.$refs.userPopup.close(); },
            async loadUsers(){
                const db = uniCloud.database();
                let where = {}
                if (this.userKeyword.trim()) {
                    where = { realName: new RegExp(this.userKeyword,'i') }
                }
                const r = await db.collection('users').where(where).orderBy('createdAt','desc').limit(50).get();
                const rows = r.result.data || [];
                // 按姓名去重，确保列表干净
                const map = {};
                for (const u of rows){
                    const key = (u.realName || '').trim();
                    if(!key) continue;
                    if(!map[key]) map[key] = u
                }
                this.users = Object.values(map)
            },
            pickUser(u){ this.toPerson = u.realName; this.closeUserSelector(); },
            
            // --- 确保用户存在的方法 ---
            async ensureUserExists(name){
                if (!name || !name.trim()) return;
                const db = uniCloud.database();
                const nameTrimmed = name.trim();
                const check = await db.collection('users').where({ realName: nameTrimmed }).count();
                if (check.result.total === 0) {
                    console.log(`用户 "${nameTrimmed}" 不存在，将自动创建。`);
                    await db.collection('users').add({
                        realName: nameTrimmed,
                        createdAt: Date.now()
                    });
                }
            },

            // --- 提交逻辑 ---
            async submit(){
                if (!this.assetId){ uni.showToast({ title:'请选择要移交的物资', icon:'none' }); return }
                if (!this.fromPerson.trim() || this.fromPerson === '未知或已全部归含'){ uni.showToast({ title:'无法识别当前持有人', icon:'none' }); return }
                if (!this.toPerson.trim()){ uni.showToast({ title:'请指定移交对象', icon:'none' }); return }
                if (!this.quantity || this.quantity <= 0){ uni.showToast({ title:'请填写正确的移交数量', icon:'none' }); return }
                if (!this.location.trim()){ uni.showToast({ title:'请填写移交后存放地点', icon:'none' }); return }
                if (this.fromPerson.trim() === this.toPerson.trim()){ uni.showToast({ title:'不能移交给自己', icon:'none' }); return }

                try{
                    uni.showLoading({ title:'提交中...', mask: true });
                    // 确保接收人存在于用户库中
                    await this.ensureUserExists(this.toPerson);
                    const db = uniCloud.database();
                    const _ = db.command; 
                    
                    // 检查当前持有人是否有足够的数量可供移交
                    const holdRes = await db.collection('borrow_records').where({ returned: false, assetId: this.assetId, borrower: this.fromPerson }).get();
                    const totalHoldings = (holdRes.result.data || []).reduce((sum, record) => sum + Number(record.quantity || 0), 0);
                    if (this.quantity > totalHoldings){ 
                        uni.hideLoading(); 
                        uni.showToast({ title:`超出可移交数量(持有${totalHoldings})`, icon:'none' }); 
                        return;
                    }

                    const photos = await this.uploadAll();
                    if (photos === null) {
                        uni.hideLoading();
                        return;
                    }

                    // 1. 为接收人创建一条新的领用记录，并标记来源
                    await db.collection('borrow_records').add({
                        borrower: this.toPerson, assetId: this.assetId, assetName: this.assetName, date: this.date,
                        quantity: this.quantity, location: this.location, accessories: this.accessories, photos,
                        returned: false, createdAt: Date.now(), transferFrom: this.fromPerson
                    });
                    
                    // 2. 扣除或核销原持有人的领用记录
                    let quantityToDeduct = this.quantity;
                    const recordsToUpdate = await db.collection('borrow_records').where({ returned:false, assetId: this.assetId, borrower: this.fromPerson }).orderBy('createdAt','asc').get();
                    for (const record of (recordsToUpdate.result.data || [])){
                        if (quantityToDeduct <= 0) break;
                        const recordQuantity = Number(record.quantity || 0);
                        if (recordQuantity > quantityToDeduct){ 
                            await db.collection('borrow_records').doc(record._id).update({ quantity: _.inc(-quantityToDeduct) }); 
                            quantityToDeduct = 0;
                        } else { 
                            await db.collection('borrow_records').doc(record._id).update({ returned:true, returnDate: new Date().toISOString(), locationAfter: '移交' }); 
                            quantityToDeduct -= recordQuantity;
                        }
                    }
                    
                    uni.hideLoading(); 
                    uni.showToast({ title:'已移交', icon:'success' });
                    setTimeout(()=> uni.navigateBack(), 800);

                } catch(e){ 
                    uni.hideLoading(); 
                    uni.showToast({ title:'提交失败', icon:'none' }); 
                    console.error("Submit failed:", e);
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

    /* 选择器弹窗统一样式 */
    .selector-content { background-color: #fff; padding: 20rpx; border-top-left-radius: 20rpx; border-top-right-radius: 20rpx; height: 70vh; display: flex; flex-direction: column; }
    .selector-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20rpx; }
    .selector-title { font-size: 32rpx; font-weight: bold; color: #333; }
    .selector-close { font-size: 30rpx; color: #007aff; padding: 10rpx; }
    .selector-search { margin-bottom: 20rpx; }
    .selector-search .search-input { background-color: #f5f5f5; border-radius: 30rpx; padding: 10rpx 30rpx; font-size: 28rpx; }
    .selector-list { flex: 1; overflow: hidden; }
    .selector-item { display: flex; align-items: center; padding: 20rpx 0; border-bottom: 1px solid #f0f0f0; }
    .selector-item:last-child { border-bottom: none; }
    .item-img, .item-img-placeholder { width: 100rpx; height: 100rpx; border-radius: 10rpx; margin-right: 20rpx; background-color: #f0f0f0; flex-shrink: 0; }
    .user-avatar { border-radius: 50%; }
    .item-info { display: flex; flex-direction: column; }
    .item-name { font-size: 30rpx; color: #333; margin-bottom: 8rpx; }
    .item-meta { font-size: 26rpx; color: #888; }
    .empty-state { text-align: center; padding: 80rpx 0; color: #999; font-size: 28rpx; }
</style>