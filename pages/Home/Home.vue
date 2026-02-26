<template>
	
	<view class="container">
		
		<!-- 客户卡片列表 -->
		 <div class="plan-list">
		 <!-- 搜索框和添加按钮 -->
			<view class="search-bar">
			  <input 
				type="text" 
				placeholder="搜索宠物或客户" 
				v-model="searchQuery" 
				@input="filterClients" 
			  />
			  <!-- 添加按钮，使用图片 -->
				<image class="add-icon" 
						src="/static/add-icon.png" 
						alt="添加" 
						@click="openAddPopup" />
			</view>
			<!-- 客户卡片 -->
		      <view 
		        class="client-card" 
		        v-for="client in filteredClients" 
		        :key="client.client_id"
		        @click="openEditPopup(client)"
		      >
		        <view class="card-header">
		          <view class="client-name">{{ client.name  }}</view>
		          <view class="client-id">ID: {{ client.client_id}}</view>
		        </view>
		        <view class="card-body">
		          <view class="info-row">
		            <text class="label">手机：</text>{{ client.phone }}
		          </view>
		          <view class="info-row">
		            <text class="label">宠物：</text>{{ client.pets }}
		          </view>
		        </view>
		      </view>
		    </div>
		 <!-- 添加客户弹窗 -->
		    <uni-popup ref="popup" type="center">
		       <view class="modal">
		         <view class="modal-content">
		           <view class="modal-header">
		             <text class="modal-title">添加客户</text>
		           </view>
		           <view class="modal-body">
		             <!-- 姓名输入框 -->
		             <view class="input-group">
		               <text class="label">姓名</text>
		               <input 
		                 type="text" 
		                 v-model="newClient.name" 
		                 class="input" 
		                 placeholder="请输入客户姓名" 
		               />
		             </view>
		   
		             <!-- 手机号码输入框 -->
		             <view class="input-group">
		               <text class="label">手机号码</text>
		               <input 
		                 type="text" 
		                 v-model="newClient.phone" 
		                 class="input" 
		                 placeholder="请输入手机号码" 
		               />
		             </view>
		   
		             <!-- 宠物信息输入框 -->
		             <view class="input-group">
		               <text class="label">宠物</text>
		               <input 
		                 type="text" 
		                 v-model="newClient.pets" 
		                 class="input" 
		                 placeholder="请输入宠物信息" 
		               />
		             </view>
		           </view>
		   
		           <!-- 弹窗底部按钮 -->
		           <view class="modal-footer">
		             <button class="modal-button" @click="addClient">提交</button>
		             <button class="modal-button cancel" @click="closeAddPopup">取消</button>
		           </view>
		         </view>
		       </view>
		     </uni-popup>
			 <!-- 编辑客户弹窗 -->
			     <uni-popup ref="editPopup" type="center">
			       <view class="modal">
			         <view class="modal-content">
			           <view class="modal-header">
			             <text class="modal-title">编辑客户</text>
			           </view>
			           <view class="modal-body">
			             <view class="input-group">
			               <text class="label">姓名</text>
			               <input 
			                 type="text" 
			                 v-model="editClient.name" 
			                 class="input" 
			                 placeholder="请输入客户姓名" 
			               />
			             </view>
			             <view class="input-group">
			               <text class="label">手机号码</text>
			               <input 
			                 type="text" 
			                 v-model="editClient.phone" 
			                 class="input" 
			                 placeholder="请输入手机号码" 
			               />
			             </view>
			             <view class="input-group">
			               <text class="label">宠物</text>
			               <input 
			                 type="text" 
			                 v-model="editClient.pets" 
			                 class="input" 
			                 placeholder="请输入宠物信息" 
			               />
			             </view>
			           </view>
			           <view class="modal-footer">
			             <button class="modal-button" @click="updateClient">保存</button>
						 <button class="modal-button delete" @click="deleteClient">删除</button>
			             <button class="modal-button cancel" @click="closeEditPopup">取消</button>
			           </view>
			         </view>
			       </view>
			     </uni-popup>
	</view>
</template>
  
<script setup>
import { ref, onMounted, computed } from 'vue';
import{onPullDownRefresh} from '@dcloudio/uni-app';
const clients = ref([]);// 初始化客户数据为数组
const searchQuery = ref('');// 初始化搜索框内容为空
const showAddDialog = ref(false);
const newClient = ref({
  name: '',
  phone: '',
  pets: ''
});
const editClient = ref({ client_id: '', name: '', phone: '', pets: '' }); // 编辑客户信息

// 打开添加弹窗
const popup = ref(null);
const editPopup = ref(null); // 编辑弹窗
const openAddPopup = () => {
const editPopup = ref(null); // 编辑弹窗
  popup.value.open();
};

const closeAddPopup = () => {
  popup.value.close(); 
};
// 打开编辑弹窗
const openEditPopup = (client) => {
  editClient.value = { ...client }; // 克隆客户数据到编辑对象
  editPopup.value.open();
};
// 关闭编辑弹窗
const closeEditPopup = () => editPopup.value.close();


// 添加客户
const addClient = async () => {
  // 检查输入是否完整
  if (!newClient.value.name || !newClient.value.phone || !newClient.value.pets) {
    uni.showToast({
      title: '请输入完整信息',
      icon: 'none',
      duration: 2000, // 提示2秒
    });
    return; // 阻止继续执行
  }

  try {
    // 发送请求到后端
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/clients', // 替换为后端地址
      method: 'POST',
      data: newClient.value, // 包含 name, phone, pets
    });

    if (res.statusCode === 200) {
      // 添加成功后重新获取客户数据
      fetchClients();
	  // 通知 Home 页面添加客户事件 
	  uni.$emit("addClient");
      closeAddPopup();
      newClient.value = { name: '', phone: '', pets: '' }; // 清空输入框
      uni.showToast({
        title: '客户和宠物添加成功',
        icon: 'success',
        duration: 2000, // 提示2秒
      });
    } else {
      console.error('添加客户失败:', res.data?.message || '未知错误');
      uni.showToast({
        title: '添加失败，请重试',
        icon: 'none',
        duration: 2000, // 提示2秒
      });
    }
  } catch (err) {
    console.error('API 请求失败:', err);
    uni.showToast({
      title: '网络错误，请稍后再试',
      icon: 'none',
      duration: 2000, // 提示2秒
    });
  }
};
// 更新客户信息
const updateClient = async () => {
  try {
    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/clients/${editClient.value.client_id}`,
      method: 'PUT',
      data: editClient.value,
    });
    if (res.statusCode === 200) {
      uni.showToast({ title: '更新成功', icon: 'success' });
      fetchClients();
      closeEditPopup();
    } else {
      uni.showToast({ title: '更新失败', icon: 'none' });
    }
  } catch (err) {
    console.error('更新客户失败:', err);
  }
};

// 过滤后的客户数据，动态计算
const filteredClients = computed(() => {
  if (!searchQuery.value) return clients.value; // 如果没有搜索内容，返回所有客户
  return clients.value.filter(client => 
    client.name.includes(searchQuery.value) || 
    client.phone.includes(searchQuery.value) || 
    (client.pets && client.pets.includes(searchQuery.value)) // 确保 pets 不为 null
  );
});

// 获取客户数据
const fetchClients = async () => {
  try {
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/clients', // 替换为后端地址
      method: 'GET', // GET 请求
      timeout: 10000, // 超时时间
    });

    // 检查请求是否成功
    if (res.statusCode === 200) {
      if (Array.isArray(res.data)) {
        clients.value = res.data; // 更新客户数据
        console.log("客户数据:", clients.value);
      } else {
        console.error("返回数据不是数组:", res.data);
      }
    } else {  
      console.error('获取客户数据失败:', res.data?.message || '未知错误');
    }
  } catch (err) {
    // console.error('API 请求失败:', err);
  }
};
//删除客户
const deleteClient = async () => {
  uni.showModal({
    title: '确认删除',
    content: '确定要删除该客户及其宠物吗？',
    success: async (res) => {
      if (res.confirm) {
        try {
          const response = await uni.request({
            url: `http://192.168.56.1:3000/api/clients/${editClient.value.client_id}`,
            method: 'DELETE',
          });
          if (response.statusCode === 200) {
			  // 通知 Home 页面删除客户事件
			  uni.$emit("deleteClient");
            uni.showToast({ title: '删除成功', icon: 'success' });
            fetchClients();
            closeEditPopup();
          } else {
            uni.showToast({ title: '删除失败', icon: 'none' });
          }
        } catch (err) {
          console.error('删除客户失败:', err);
          uni.showToast({ title: '网络错误', icon: 'none' });
        }
      }
    },
  });
};
// 页面挂载时获取客户数据
onMounted(() => {
  fetchClients();
});
 
onPullDownRefresh(async () => {
	fetchClients();
	uni.stopPullDownRefresh();
});

</script>

<style>
/* 主容器样式 */
.container {
	padding: 15px;
	background-color: #e9e2ff; /* 淡紫色背景 */
	min-height: 100vh;
	box-sizing: border-box;
	font-family: 'Arial', sans-serif;
}

/* 搜索框样式 */
.search-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.search-bar input {
  width: 80%;
  padding: 10px 15px;
  border: 1px solid #ccc;
  border-radius: 25px;
  font-size: 16px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  outline: none;
}

/* 添加按钮的样式 */
.add-icon {
  width: 30px;
  height: 30px;
  cursor: pointer;
} 

/* 客户卡片列表 */
.plan-list {
	display: flex;
	flex-direction: column;
	gap: 15px;
	max-height: 100vh; /* 设置滚动区域高度 */
	overflow-y: auto; /* 启用垂直滚动 */
}

/* 单个客户卡片样式 */
.client-card { 
	
    background-image: url('/static/background2.png'); /* 设置背景图片 */
    background-size: cover; /* 背景图片填充整个卡片 */
    background-position: 20% 80%; /* 背景图片居中 */
    background-repeat: no-repeat; /* 背景图片不重复 */
    border-radius: 15px;
/*    box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08); /* 柔和的阴影 */ 
    padding: 15px;
    transition: transform 0.2s, box-shadow 0.2s;
}


/* 卡片头部样式 */
.card-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 10px;
}
.client-id {
	font-size: 14px;
	color: #999;
}
.client-name {
	font-size: 17px;
	font-weight: bold;
	color: #333;
} 

/* 卡片主体内容 */
.card-body {
	padding-left: 10px;
}
.info-row {
	font-size: 14px;
	color: #555;
	margin-bottom: 5px;
}
.label {
	font-weight: bold;
	color: #333;
}

/* 图标样式 */
.icon {
	font-size: 20px;
	margin-bottom: 5px;
}

/* 标签文字样式 */
.label {
	font-size: 12px;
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
  border-radius: 15px; /* 弹窗圆角 */
  width: 85%; /* 设置弹窗宽度 */
  max-width: 500px; /* 限制最大宽度 */
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1); /* 阴影效果 */
  margin-right: 40px;
}

/* 弹窗标题 */
.modal-header {
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  color: #333;
  margin-bottom: 20px;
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
/* 删除按钮样式 */
.modal-button.delete {
  background-color: #ff7559;
  color: white;
  border-radius: 5px;
}
.modal-button.cancel:hover {
  background-color: #e0e0e0;
}

</style>
