<template>
  <view class="container">
    <!-- 宠物卡片列表 -->
       <div class="plan-list">
         <!-- 搜索框 -->
         <view class="search-bar">
           <input
             type="text"
             placeholder="搜索宠物或客户"
             v-model="searchQuery"
             @input="filterPets"
           />
         </view>
   
         <view
           class="pet-card"
           v-for="pet in filteredPets"
           :key="pet.pet_id"
           @click="openEditPopup(pet)"
         >
           <view class="card-header">
             <image
               class="pet-avatar"
               :src="pet.avatar || '/static/default-avatar.jpg'"
               alt="头像"
             />
             <view class="pet-info">
               <view class="pet-name">{{ pet.name }}</view>
               <view class="client-name">
                 <text class="client-name-label">主人：</text>{{ pet.client_name }}
               </view>
             </view>
           </view>
   
           <view class="card-body">
             <!-- 第一行: ID 和 年龄 -->
             <div class="pet-info-row">
               <text class="pet-info-row-label">ID:</text>{{ pet.pet_id }}
			   <text class="pet-info-row-label">Age:</text>{{ pet.age }}
             </div>
   
             <!-- 第二行: 物种, 品种, 性别 -->
             <div class="pet-info-row">
				            
               <text class="pet-info-row-label">物种:</text>{{ pet.species }}
               <text class="pet-info-row-label">品种:</text>{{ pet.breed }}
               <text class="pet-info-row-label">性别:</text>{{ pet.gender }}
             </div>
           </view>
		   <!-- 添加预约按钮 -->
		           <view class="card-footer">
		             <image
		               class="add-appointment-icon"
		               src="/static/add_appointment.png"
		               @click.stop="openAddAppointmentPopup(pet)"
		             />
		           </view>
         </view>
       </div>
	 <!-- 编辑宠物弹窗 -->
	 <uni-popup ref="editPopup" type="center">
	   <view class="modal">
	     <view class="modal-header">
	       <text class="modal-title">编辑宠物</text>
	     </view>
	     <!-- 内容区支持滚动 -->
	     <view class="modal-body">
	       <!-- 宠物名字 -->
	       <view class="input-group">
	         <text class="label">名字：</text>
	         <input 
	           type="text" 
	           v-model="editPet.name" 
	           class="input" 
	           placeholder="请输入宠物名字" 
	         />
	       </view>
	       <!-- 宠物物种 -->
	       <view class="input-group">
	         <text class="label">物种：</text>
	         <input 
	           type="text" 
	           v-model="editPet.species" 
	           class="input" 
	           placeholder="请输入物种" 
	         />
	       </view>
	       <!-- 宠物品种 -->
	       <view class="input-group">
	         <text class="label">品种：</text>
	         <input 
	           type="text" 
	           v-model="editPet.breed" 
	           class="input" 
	           placeholder="请输入品种" 
	         />
	       </view>
	       <!-- 宠物年龄 -->
	       <view class="input-group">
	         <text class="label">年龄：</text>
	         <input 
	           type="number" 
	           v-model="editPet.age" 
	           class="input" 
	           placeholder="请输入年龄" 
	         />
	       </view>
	       <!-- 宠物性别 -->
	       <view class="input-group">
	        <text class="label">性别：</text>
	         <radio-group 
	           @change="onGenderChange" 
	           class="gender-radio-group"
	         >
	           <label class="radio-label">
	             <radio :checked="editPet.gender === '雄性'" value="雄性" class="radio" /> 雄性
	           </label>
	           <label class="radio-label">
	             <radio :checked="editPet.gender === '雌性'" value="雌性" class="radio" /> 雌性
	           </label>
	         </radio-group>
	       </view>
	       <!-- 上传头像 -->
	       <view class="input-group">
	         <button @click="uploadAvatar" class="upload-button">上传头像</button>
	         <image v-if="editPet.avatar" :src="fullAvatarUrl" class="uploaded-avatar" />
	       </view>
	     </view>
	     <!-- 固定按钮区 -->
	     <view class="modal-footer">
	       <button class="modal-button" @click="updatePet">保存</button>
	       <button class="modal-button cancel" @click="closeEditPopup">取消</button>
	     </view>
	   </view>
	 </uni-popup>
	 <!-- 添加预约弹窗 -->
	     <uni-popup ref="addAppointmentPopup" type="center">
	       <view class="modal">
	         <view class="modal-header">
	           <text class="modal-title">添加预约</text>
	         </view>
	         <view class="modal-body">
	           <view class="input-group">
	             <text class="label">预约时间：</text>
	             <input
	               type="datetime-local"
	               v-model="newAppointment.appointment_time"
	               class="input"
	             />
	           </view>
	           <view class="input-group">
	             <text class="label">预约原因：</text>
	             <textarea
	               v-model="newAppointment.reason"
	               class="textarea"
	               placeholder="请输入预约原因"
	             />
	           </view>
	         </view>
	         <view class="modal-footer">
	           <button class="modal-button" @click="addAppointment">提交</button>
	           <button class="modal-button cancel" @click="closeAddAppointmentPopup">取消</button>
	         </view>
	       </view>
	     </uni-popup>
  </view> 
</template>


<script setup>
import { ref, onMounted, computed } from 'vue';
const pets = ref([]);// 宠物数据
const searchQuery = ref('');// 搜索框内容
const editPopup = ref(null);
const editPet = ref({
  pet_id: '',
  name: '',
  species: '',
  breed: '',
  age: null,
  gender: '',
  avatar: '',
});
const addAppointmentPopup = ref(null);
const newAppointment = ref({
  pet_id: null,
  client_id: null,
  appointment_time: '',
  reason: '',
});

// 打开添加预约弹窗
const openAddAppointmentPopup = (pet) => {
  newAppointment.value = {
    pet_id: pet.pet_id, // 从宠物信息获取 pet_id
    client_id: pet.client_id, // 从宠物信息获取 client_id
    appointment_time: '',
    reason: '',
  };
  console.log('初始化预约数据:', newAppointment.value);

  addAppointmentPopup.value.open();
};
// 关闭添加预约弹窗
const closeAddAppointmentPopup = () => {
  addAppointmentPopup.value.close();
};

// 添加预约
const addAppointment = async () => {
  try {
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/appointments',
      method: 'POST',
      data: newAppointment.value,
    });

    if (res.statusCode === 200) {
		// 通知添加预约事件 
		uni.$emit("addAppointment");
      uni.showToast({ title: '预约成功', icon: 'success' });
      closeAddAppointmentPopup();
    } else {
      console.error('预约失败:', res.data);
      uni.showToast({
        title: `预约失败: ${res.data.message || '未知错误'}`,
        icon: 'none',
      });
    }
  } catch (err) {
    console.error('网络请求失败:', err);
    uni.showToast({ title: '网络错误，请稍后重试', icon: 'none' });
  }
}; 


const onGenderChange = (event) => {
  editPet.value.gender = event.detail.value;
};
//正常显示宠物头像
const fullAvatarUrl = computed(() => {
  return editPet.value.avatar 
    ? editPet.value.avatar.startsWith('http') 
      ? editPet.value.avatar 
      : `http://192.168.56.1:3000/${editPet.value.avatar}`
    : null;
});
 
// 获取宠物数据
const fetchPets = async () => {
  try {
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/pets', // 替换为后端地址
      method: 'GET',
      timeout: 10000, 
    });
 
    if (res.statusCode === 200) {
      // 更新宠物数据
      pets.value = res.data.map(pet => ({ 
        pet_id: pet.pet_id,
        name: pet.name,
        avatar: pet.avatar ,
        species: pet.species || '',
        breed: pet.breed || '',
        age: pet.age || null,
        gender: pet.gender || '',
        client_name: pet.client_name || '',
		client_id:pet.client_id
      }));
       
      console.log('宠物数据:', pets.value);
    } else {
      console.error('获取宠物数据失败:', res.data?.message || '未知错误');
    }
  } catch (err) { 
    console.error('API 请求失败:', err);
  }
};

 
// 筛选后的宠物数据
const filteredPets = computed(() => {
  if (!searchQuery.value) return pets.value; // 无搜索内容返回所有
  return pets.value.filter((pet) => 
    pet.name.includes(searchQuery.value) || 
    pet.client_name.includes(searchQuery.value)
  );
});
// 打开编辑弹窗
const openEditPopup = (pet) => {
  // 确保 pet 数据完整
  editPet.value = {
    pet_id: pet.pet_id || '',
    name: pet.name || '',
    species: pet.species || '',
    breed: pet.breed || '',
    age: pet.age || '',
    gender: pet.gender || '',
    avatar: pet.avatar || '/static/default-avatar.jpg', // 如果没有头像，显示默认图片
  };

  editPopup.value.open();
};


// 关闭编辑弹窗
const closeEditPopup = () => {
  editPopup.value.close();
};

// 上传头像
const uploadAvatar = async () => {
  uni.chooseImage({
    count: 1,
    success: async (chooseResult) => {
      const filePath = chooseResult.tempFilePaths[0];
      try {
        const uploadRes = await uni.uploadFile({
          url: 'http://192.168.56.1:3000/upload',
          filePath,
          name: 'file',
        });
        const data = JSON.parse(uploadRes.data);
        if (data.success) {
          editPet.value.avatar = data.imageUrl;
          uni.showToast({ title: '头像上传成功', icon: 'success' });
        }
      } catch (err) {
        console.error('头像上传失败:', err);
        uni.showToast({ title: '上传失败', icon: 'none' });
      }
    },
  });
};

// 更新宠物信息
const updatePet = async () => {
  try {
    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/pets/${editPet.value.pet_id}`,
      method: 'PUT',
      data: editPet.value,
    });
    console.log('上传的宠物数据:', editPet.value);
    if (res.statusCode === 200) {
      fetchPets();
      closeEditPopup();
      uni.showToast({ title: '更新成功', icon: 'success' });
    }
  } catch (err) {
    console.error('更新宠物信息失败:', err);
  }
};
// 页面加载时获取数据
onMounted(() => {
  fetchPets();
    // 监听添加客户的通知
    uni.$on("addClient", fetchPets);
	// 监听删除客户的通知
	uni.$on("deleteClient", fetchPets);
});

</script>


<style>
/* 主容器样式 */
.container {
  padding: 15px;
  background-color: #e9e2ff;
  min-height: 100vh;
  box-sizing: border-box;
  font-family: 'Arial', sans-serif;
}

/* 搜索框样式 */
.search-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 15px;
}

.search-bar input {
  width: 90%;
  padding: 10px 15px;
  border: 1px solid #ccc;
  border-radius: 25px;
  font-size: 16px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  outline: none;
}

/* 宠物卡片列表 */
.plan-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
  max-height: 100vh;
  overflow-y: auto;
}

/* 单个宠物卡片 */
.pet-card {
	background-image: url('/static/pet_background.png'); /* 设置背景图片 */
	background-size: cover; /* 背景图片填充整个卡片 */
	background-position: 20% 80%; /* 背景图片居中 */
	background-repeat: no-repeat; /* 背景图片不重复 */
  background-color: #fff;
  border-radius: 15px;
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08);
  padding: 15px;
  display: flex;
  flex-direction: column;
  position: relative;

}

.pet-card:hover {

  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.12);
}

/* 卡片头部样式 */
.card-header {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}

.pet-avatar {
  width: 50px;
  height: 50px;
  border-radius: 10%;
  object-fit: cover;
  margin-right: 10px;
}

.pet-info {
  display: flex;
  flex-direction: column;
  width: calc(100% - 60px);
}

.pet-name {
  font-size: 18px;
  font-weight: bold;
  color: #333;
}

.client-name {
  color: #555;
  font-size: 14px;

  position: absolute;
  top: 15px;
  right: 15px;
  font-weight: normal;
}
.client-name-label{
	font-weight: bold;
	color: #555;
}
/* 卡片主体内容 */
.card-body {
  padding-left: 10px;
}

/* 宠物信息行 */
.pet-info-row {
  display: flex;
  flex-direction: row; /* 横向排列 */
  justify-content: flex-start;
  flex-wrap: wrap; /* 超出一行后换行 */
  margin-bottom: 10px;
  font-size: 14px;
  color: #555;
}

.pet-info-row-label {
  font-size: 14px;

  margin-left: 10px; /* 间隔 */
  font-weight: bold;
}


.label {
  font-weight: bold;
  color: #333;
  margin-right: 5px; /* 给label添加间距 */
}
/* 上传按钮样式 */
.upload-button {
  background-color: #497aff;
  color: #fff;
   flex: 1;
   padding: 8px 17px;
   font-size: 16px;
   border-radius: 10px;
   border: none;
   cursor: pointer;
   transition: background-color 0.3s ease;
   width: 200px;
}

/* 上传的头像 */
.uploaded-avatar {
  width: 100px;
  height: 100px;
  border-radius: 8px;
  object-fit: cover;
  border: 1px solid #ccc;
  margin-top: 10px;
  margin-left: 72px;
}
/* 弹窗背景样式 */
.uni-popup {
  background: rgba(0, 0, 0, 0.3); /* 半透明背景 */
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 10px; /* 弹窗居中对齐 */
}

/* 弹窗容器 */
.modal {
  background-color: #fff;
  padding: 25px;
  border-radius: 15px;
  width: 83%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  max-height: 90vh; /* 限制高度 */
  margin-right: 1px;
}

/* 弹窗标题 */
.modal-header {
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  color: #333;
  margin-bottom: 10px;
}

/* 可滚动内容区 */
.modal-body {
  flex: 1; /* 占用弹窗的可用高度 */
  overflow-y: auto;
  margin-bottom: 15px; /* 与按钮区分隔 */
  padding-right: 5px; /* 避免滚动条遮挡内容 */
}
/* 输入框组样式 */
.input-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

/* 输入框标签 */
.label {
  font-size: 14px;
  color: #666;
  margin-bottom: 5px;
}

/* 输入框样式 */
.input {
  padding: 12px;
  font-size: 16px;
  border-radius: 8px;
  border: 1px solid #ccc;
  background-color: #f9f9f9;
  outline: none;
  transition: border 0.3s ease, background-color 0.3s ease;
}

/* 聚焦时输入框样式 */
.input:focus {
  border-color: #007aff;
  background-color: #ffffff;
}

/* 弹窗底部按钮区 */
.modal-footer {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

/* 按钮样式 */
.modal-button {
  flex: 1;
  padding: 8px 17px;
  font-size: 16px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

/* 提交按钮样式 */
.modal-button {
  background-color: #9b82ff;
  color: white;
  border-radius: 5px;
}

.modal-button:hover {
  background-color:  #9b82ff; /* 悬停效果 */ 
}

/* 取消按钮样式 */
.modal-button.cancel { 
  background-color: #f5f5f5;
  color: #333;
}
.gender-radio-group {
  display: flex;
  gap: 15px;
  margin-top: 5px;
  margin-left: 5px; 
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
  color: #333;
}

.radio {
  transform: scale(1.2);
}
.add-appointment-icon {
  position: absolute;
  bottom: 15px;
  right: 10px;
  width: 35px;
  height: 35px;
  cursor: pointer;

}
/* 文本域样式 */
.textarea {
  width: 240px;
  padding: 12px;
  font-size: 16px;
  border-radius: 8px;
  border: 1px solid #ccc;
  background-color: #f9f9f9;
  outline: none;
  resize: none;
  height: 80px; /* 减小高度 */
  transition: border 0.3s ease, background-color 0.3s ease;
}
</style>
 