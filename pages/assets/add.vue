<template> 
    <view class="container"> 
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
                <text class="item-label">入库数量</text> 
                <view class="item-content"> 
                    <input class="input" type="number" v-model.number="form.quantity" placeholder="请输入数量" /> 
                </view> 
            </view> 
        </view> 

        <view class="form-group"> 
             <view class="form-item"> 
                <text class="item-label">资产价格</text> 
                <view class="item-content"> 
                    <input class="input" type="number" v-model="form.price" placeholder="选填，未知可留空" /> 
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
            <view class="form-item textarea-item"> 
                <text class="item-label">附件信息</text> 
                <view class="item-content"> 
                    <textarea class="textarea" v-model="form.accessories" placeholder="比如：充电器、数据线、镜头盖... (选填)" /> 
                </view> 
            </view> 
        </view> 

        <view class="form-group"> 
            <view class="group-title">资产图片 (可选, 推荐上传)</view> 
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
             <button class="save-btn" type="primary" @click="saveAsset_borrow">保存并去领用</button> 
             <button class="save-btn" type="default" @click="saveAsset">保存</button> 
        </view> 
    </view> 
</template> 

<script> 
    export default { 
        data() { 
            return { 
                categories: ['相机','架子','硬件','耗材','电脑','显示器','投影仪','其他'], 
                form: { name:'', model:'', quantity:1, price:'', category:'', accessories:'', images:[] }, 
                images: [] // {path, file} 
            } 
        }, 
        methods: { 
            onCatChange(e){ 
                this.form.category = this.categories[e.detail.value] 
            }, 
            removeImage(index) { 
                this.images.splice(index, 1); 
            }, 
            chooseImage(){ 
                const count = 6 - this.images.length; 
                if (count <= 0) return; 
				
				// --- MODIFIED START: 使用官方API并启用压缩 ---
                uni.chooseImage({ 
                    count, 
					sizeType: ['compressed'], // 优先使用压缩图
					sourceType: ['album', 'camera'], // 允许从相册选择或拍照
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
				// --- MODIFIED END ---
            }, 
            preview(i){ 
                const urls = this.images.map(it=>it.path || it.url) 
                uni.previewImage({ urls, current: i }) 
            }, 
            async uploadAll() {
                const uploaded = [];
                // --- MODIFICATION START: 改为使用 for 循环以便获取索引，方便错误提示 ---
                for (let i = 0; i < this.images.length; i++) {
                    const item = this.images[i];
                    const filePath = item.path || item.tempFilePath; // 优先确保获取到文件路径

                    // 如果路径不存在，则跳过本次上传
                    if (!filePath) {
                        console.warn(`第 ${i + 1} 张图片缺少有效路径，已跳过`);
                        continue;
                    }

                    try {
                        // --- MODIFICATION: 统一只使用 filePath 进行上传，这是兼容性最好的方式 ---
                        const res = await uniCloud.uploadFile({
                            filePath: filePath,
                            // cloudPath 的命名可以更具唯一性，避免潜在冲突
                            cloudPath: `assets/${Date.now()}-${Math.random().toString(36).slice(2)}.jpg`, 
                        });

                        // uniCloud 的新版返回结构更简洁，直接使用 res.fileID
                        if (res.fileID) {
                            uploaded.push({
                                fileID: res.fileID,
                                url: res.fileID // 通常直接用 fileID 作为后续引用的标识
                            });
                        } else {
                            // 兼容老版本或者异常情况
                            throw new Error('上传成功但未返回 fileID');
                        }

                    } catch (err) {
                        // --- MODIFICATION: 增加详细的错误反馈 ---
                        uni.showToast({
                            title: `第 ${i + 1} 张图片上传失败`,
                            icon: 'none'
                        });
                        console.error(`上传第 ${i + 1} 张图片时发生错误:`, err);
                        
                        // 遇到错误直接中断上传，并返回 null，让主函数知道上传失败
                        return null; 
                    }
                }
                // --- MODIFICATION END ---
                return uploaded;
            },
            async saveAsset(){ 
                if (!this.form.name.trim()) { 
                    uni.showToast({ title: '请输入资产名称', icon: 'none' }); return; 
                } 
                if (!this.form.model.trim()) { 
                    uni.showToast({ title: '请输入资产型号', icon: 'none' }); return; 
                } 
                if (!this.form.quantity || this.form.quantity <= 0) { 
                    uni.showToast({ title: '请输入正确的数量', icon: 'none' }); return; 
                } 
                if (!this.form.category) { 
                    uni.showToast({ title: '请选择资产大类', icon: 'none' }); return; 
                } 
                 
                try{ 
                    uni.showLoading({ title:'保存中...' });
                    
                    // 调用修改后的上传函数
                    const images = await this.uploadAll();
                    
                    // --- MODIFICATION: 检查上传是否中途失败 ---
                    if (images === null) {
                        uni.hideLoading();
                        // 上传函数内部已经提示了哪张图片失败，这里可以不再重复提示
                        return; 
                    }
                    
                    const db = uniCloud.database();
                    const priceFinal = this.form.price === '' ? null : Number(this.form.price);
                    const data = { ...this.form, price: (isNaN(priceFinal) ? null : priceFinal), images, createdAt: Date.now(), location: '老师办公室', inStock: this.form.quantity };
                    await db.collection('assets').add(data);
                    
                    uni.hideLoading();
                    uni.showToast({ 
                        title: '保存成功！', 
                        icon: 'success',
                        duration: 2800
                    });
                    
                }catch(e){ 
                    uni.hideLoading(); 
                    uni.showToast({ title: '保存失败，请重试', icon:'none' });
                    console.error('保存资产失败:', e); // 在控制台打印详细错误
                } 
            },
            async saveAsset_borrow(){ 
                if (!this.form.name.trim()) { 
                    uni.showToast({ title: '请输入资产名称', icon: 'none' }); return; 
                } 
                if (!this.form.model.trim()) { 
                    uni.showToast({ title: '请输入资产型号', icon: 'none' }); return; 
                } 
                if (!this.form.quantity || this.form.quantity <= 0) { 
                    uni.showToast({ title: '请输入正确的数量', icon: 'none' }); return; 
                } 
                if (!this.form.category) { 
                    uni.showToast({ title: '请选择资产大类', icon: 'none' }); return; 
                } 
                 
                try{ 
                    uni.showLoading({ title:'保存中...' });
                    
                    // 调用修改后的上传函数
                    const images = await this.uploadAll();
                    
                    // --- MODIFICATION: 检查上传是否中途失败 ---
                    if (images === null) {
                        uni.hideLoading();
                        // 上传函数内部已经提示了哪张图片失败，这里可以不再重复提示
                        return; 
                    }
                    
                    const db = uniCloud.database();
                    const priceFinal = this.form.price === '' ? null : Number(this.form.price);
                    const data = { ...this.form, price: (isNaN(priceFinal) ? null : priceFinal), images, createdAt: Date.now(), location: '老师办公室', inStock: this.form.quantity };
                    await db.collection('assets').add(data);
                    
                    uni.hideLoading();
                    uni.showToast({ 
                        title: '保存成功！3秒后将自动跳转领用界面', 
                        icon: 'success',
                        duration: 2800
                    });
                    setTimeout(()=>{ 
                        uni.navigateTo({ url: '/pages/borrow/borrow' });
                    }, 3000);
                    
                }catch(e){ 
                    uni.hideLoading(); 
                    uni.showToast({ title: '保存失败，请重试', icon:'none' });
                    console.error('保存资产失败:', e); // 在控制台打印详细错误
                } 
            } 
        } 
    } 
</script> 

<style> 
    @import url("../../common.css"); 
     
    /* 样式与移交/领用页保持一致 */ 
    .form-item { 
        display: flex; 
        align-items: center; 
        justify-content: space-between; 
    } 
     
    .item-label { 
        font-size: 30rpx; 
        color: #333; 
        width: 180rpx; 
        flex-shrink: 0; 
    } 

    .item-content { 
        display: flex; 
        align-items: center; 
        flex: 1; 
    } 
     
    .item-content .input { 
        text-align: right; 
        padding-right: 0; 
    } 
     
    .item-content .picker { 
        flex: 1; 
        text-align: right; 
    } 
     
    .item-content .picker .placeholder { 
        color: #999; 
        text-align: right; 
    } 
     
    .textarea-item { 
        flex-direction: column; 
        align-items: flex-start; 
    } 

    .textarea-item .item-label { 
        width: auto; 
        margin-bottom: 16rpx; 
    } 
     
    .textarea-item .item-content { 
        width: 100%; 
    } 

    .textarea-item .textarea { 
        width: 100%; 
        background-color: #f8f8f8; 
        padding: 16rpx; 
        border-radius: 12rpx; 
        margin-top: 0; 
        height: 160rpx; 
    } 

    .thumb-del { 
        font-size: 40rpx; 
        line-height: 40rpx; 
        color: white; 
        text-align: center; 
    } 
     
    .add-text { 
        font-size: 28rpx; 
        color: #aaa; 
    } 
</style>