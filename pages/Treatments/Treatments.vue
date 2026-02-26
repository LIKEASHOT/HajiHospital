<template>
  <view class="container">
    <!-- 搜索框 -->
    <view class="search-bar">
      <input
        type="text"
        placeholder="搜索宠物或客户"
        v-model="searchQuery"
        @input="filterTreatments"
        class="search-input"
      />
	  <!-- 统计按钮 -->
		<view class="stats-icon" @click="openStatsPopup">
		  <image src="/static/count1.png" class="stats-image" />
		</view>
    </view>

    <!-- 治疗卡片列表 -->
    <div class="plan-list">
      <view
        class="treatment-card"
        v-for="treatment in filteredTreatments"
        :key="treatment.treatment_id" 
        @click="openEditTreatmentPopup(treatment)"
      >
        <!-- 卡片内容 -->
        <view class="card-content">
          <!-- 右上角宠物头像 -->
          <view class="avatar-container">
            <image
              class="pet-avatar"
              :src="treatment.pet_avatar || '/static/default-avatar.jpg'"
              alt="宠物头像"
            />
          </view>
          <view class="info-row">
            <text class="label">治疗ID：</text>{{ treatment.treatment_id }}
          </view>
          <view class="info-row">
            <text class="label">宠物名字：</text>{{ treatment.pet_name }}
          </view>
          <view class="info-row">
            <text class="label">宠物主人：</text>{{ treatment.client_name }}
          </view>
          <view class="info-row">
            <text class="label">诊断结果：</text>{{ treatment.diagnosis }}
          </view>
          <view class="info-row">
            <text class="label">治疗方案：</text>{{ treatment.treatment_plan }}
          </view>
          <view class="info-row">
            <text class="label">就诊日期：</text>{{ formatDate(treatment.treatment_date) }}
          </view>
          <view class="info-row">
            <text class="label">治疗金额：</text>{{ treatment.cost }} 元
          </view>
        </view>
      </view>
    </div>

    <!-- 编辑弹窗 -->
    <uni-popup ref="editTreatmentPopup" type="center">
      <view class="modal">
        <view class="modal-header">
          <text class="modal-title">编辑治疗方案</text>
        </view>
        <view class="modal-body">
          <view class="input-group">
            <text class="label">诊断结果：</text>
            <textarea
              v-model="selectedTreatment.diagnosis"
              class="textarea"
              placeholder="请输入诊断结果"
            />
          </view>
          <view class="input-group">
            <text class="label">治疗方案：</text>
            <textarea
              v-model="selectedTreatment.treatment_plan"
              class="textarea"
              placeholder="请输入治疗方案"
            />
          </view>
          <view class="input-group">
            <text class="label">治疗金额：</text>
            <input
              type="number"
              v-model="selectedTreatment.cost"
              class="input"
              placeholder="请输入治疗金额"
            />
          </view>
        </view>
        <view class="modal-footer">
          <button class="modal-button" @click="saveTreatment">保存</button>
          <button class="modal-button cancel" @click="closeEditTreatmentPopup">
            取消
          </button>
        </view>
      </view>
    </uni-popup>
	<!-- 统计弹窗 -->
	<uni-popup ref="statsPopup" type="center">
	  <view class="modal">
		<view class="modal-header">
		  <text class="modal-title">统计信息</text>
		</view>
		<view class="modal-body">
		  <!-- 每个统计项的卡片效果 -->
		  <view class="stats-item">
			<view class="stats-label">客户总数：</view>
			<view class="stats-value">{{ stats.totalClients }}</view>
		  </view>
		  <view class="stats-item">
			<view class="stats-label">预约总数：</view>
			<view class="stats-value">{{ stats.totalAppointments }}</view>
		  </view>
		  <view class="stats-item">
			<view class="stats-label">治疗成功宠物数：</view>
			<view class="stats-value">{{ stats.totalTreatments }}</view>
		  </view>
		  <view class="stats-item">
			<view class="stats-label">总收入：</view>
			<view class="stats-value">{{ stats.totalIncome }} 元</view>
		  </view>
		</view>
		<view class="modal-footer">
		  <button class="modal-button" @click="closeStatsPopup">关闭</button>
		</view>
	  </view>
	</uni-popup>
  </view>
</template>


<script setup>
	
import { ref, computed, onMounted } from "vue";
const treatments = ref([]); // 治疗记录数据
const searchQuery = ref(""); // 搜索框输入
const selectedTreatment = ref(null); // 当前选中的治疗记录
const editTreatmentPopup = ref(null); // 编辑弹窗
const stats = ref({
  totalClients: 0,
  totalAppointments: 0,
  totalTreatments: 0,
  totalIncome: 0,
}); // 统计数据
const statsPopup = ref(null); // 统计弹窗引用
// 打开编辑弹窗
const openEditTreatmentPopup = (treatment) => {
  selectedTreatment.value = { ...treatment }; // 深拷贝数据以防止直接修改原始记录
  editTreatmentPopup.value.open(); 
};
// 打开统计弹窗
const openStatsPopup = async () => {
  await fetchStats();
  statsPopup.value.open();
};

// 关闭统计弹窗
const closeStatsPopup = () => {
  statsPopup.value.close();
};
// 获取统计数据
const fetchStats = async () => {
  try {
    const res = await uni.request({
      url: "http://192.168.56.1:3000/api/stats",
      method: "GET",
    });

    if (res.statusCode === 200) {
      stats.value = res.data;
      console.log("统计数据:", stats.value);
    } else {
      console.error("获取统计数据失败:", res.data?.message || "未知错误");
    }
  } catch (err) {
    console.error("API 请求失败:", err);
  }
};
// 关闭编辑弹窗
const closeEditTreatmentPopup = () => {
  editTreatmentPopup.value.close();
};
// 更新治疗记录
const saveTreatment = async () => {
  try {
    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/treatments/${selectedTreatment.value.treatment_id}`,
      method: "PUT",
      data: selectedTreatment.value,
    });

    if (res.statusCode === 200) {
      uni.showToast({ title: "保存成功", icon: "success" });
      closeEditTreatmentPopup();
      fetchTreatments(); // 刷新治疗记录
    } else {
      console.error("保存治疗记录失败:", res.data);
      uni.showToast({ title: "保存失败", icon: "none" });
    }
  } catch (err) {
    console.error("保存治疗记录失败:", err);
    uni.showToast({ title: "网络错误", icon: "none" });
  }
};
// 获取治疗记录
const fetchTreatments = async () => {
  try {
    const res = await uni.request({
      url: "http://192.168.56.1:3000/api/treatments",
      method: "GET",
      timeout: 10000,
    });

    if (res.statusCode === 200) {
      treatments.value = res.data;
      console.log("治疗数据:", treatments.value);
    } else {
      console.error("获取治疗记录失败:", res.data?.message || "未知错误");
    }
  } catch (err) {
    console.error("API 请求失败:", err);
  }
};


// 筛选治疗记录
const filteredTreatments = computed(() => {
  return treatments.value.filter(
    (treatment) =>
      treatment.pet_name.includes(searchQuery.value) ||
      treatment.client_name.includes(searchQuery.value)
  );
});

// 格式化时间
const formatDate = (timestamp) => {
  return timestamp; // 直接返回后端的格式化时间
};

// 页面挂载时获取数据
onMounted(() => {
  fetchTreatments();
   // 监听添加治疗方案的通知
    uni.$on("addTreatment", fetchTreatments);
});
</script>
<style>
/* 主容器样式 */
.container {
  padding: 15px;
  background-color: #e9e2ff; /* 淡紫色背景 */
  min-height: 100vh;
  box-sizing: border-box;
  font-family: "Arial", sans-serif;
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

/* 治疗卡片列表 */
.plan-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

/* 单个治疗卡片 */
.treatment-card {
  background-color: #fff;
  border-radius: 15px;
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08);
  padding: 15px;
  display: flex;
  flex-direction: column;
  position: relative; /* 确保头像定位在卡片内部 */
  background-image: url('/static/treat_background.png'); /* 设置背景图片 */
  background-size: cover; /* 背景图片填充整个卡片 */
  background-position: 100% 40%; /* 背景图片居中 */
  background-repeat: no-repeat; /* 背景图片不重复 */
}

.card-content {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.info-row {
  font-size: 14px;
  color: #555;
}
 
.label {
  font-weight: bold;
  margin-right: 5px;
  margin-left: 15px;
}
/* 宠物头像样式 */ 
.avatar-container {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 40px;
  height: 40px;
  border-radius: 90%;
  overflow: hidden;
  width: 50px;
  height: 50px;
  border-radius: 10%;
  object-fit: cover;
  margin-right: 10px;
}

.pet-avatar {
 width: 50px;
 height: 50px; 
 border-radius: 10%;
 object-fit: cover;
 margin-right: 10px;
}
/* 弹窗容器 */
.modal {
  background-color: #fff;
  padding: 25px;
  border-radius: 15px;
  width: 85%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  max-height: 88vh; /* 限制高度 */
  position: relative; /* 必须设置相对定位，用于固定按钮 */
  overflow: hidden; /* 避免内容溢出 */
}

/* 弹窗标题 */
.modal-header {
  font-size: 22px;
  font-weight: bold;
  color: #4b4b4b;
  margin-bottom: 20px;
  text-align: center;
  border-bottom: 2px solid #e0e0e0;
  padding-bottom: 10px;
}
/* 每一项统计的卡片 */
.stats-item {
	margin-top: 1px;
  width: 220px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #f7f7f7;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.1);
}

/* 统计标签 */
.stats-label {
  margin-top: 1px;
  font-size: 16px;
  color: #5f5f5f;
  font-weight: bold;
}

/* 统计值 */
.stats-value {
  font-size: 18px;
  color: #2e2e2e;
  font-weight: bold;
  background-color: #9b82ff;
  color: white;
  padding: 5px 10px;
  border-radius: 20px;
}
/* 弹窗内容区 */
.modal-body {
  flex: 1; /* 让内容区占据剩余空间 */

  margin-bottom: 15px; /* 与按钮区分隔 */
  padding-right: 10px; /* 避免滚动条遮挡内容 */
}
/* 信息组样式 */
.info-group {
  display: flex;
  align-items: center;
  margin-bottom: 1px; /* 增加上下间隔 */
  font-size: 14px;
  color: #666;
}

/* 输入框组样式 */
.input-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px; /* 控制组间距 */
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
  height: 55px; /* 减小高度 */
  transition: border 0.3s ease, background-color 0.3s ease;
}

/* 聚焦时文本域样式 */
.textarea:focus {
  border-color: #007aff;
  background-color: #ffffff;
}

/* 弹窗底部按钮区 */
.modal-footer {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding-top: 10px; /* 与内容区分隔 */
  position: sticky; /* 固定在底部 */
  bottom: 0;
  background-color: #fff; /* 区分按钮背景 */
  z-index: 10; /* 保证按钮区浮在内容之上 */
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

/* 保存按钮样式 */
.modal-button {
  background-color: #9b82ff;
  color: white;
  border-radius: 5px;
}

.modal-button:hover {
  background-color: #856fd6; /* 悬停效果 */
}

/* 取消按钮样式 */
.modal-button.cancel {
  background-color: #f5f5f5;
  color: #333;
}

.modal-button.cancel:hover {
  background-color: #e0e0e0;
}

/* 撤销按钮样式 */
.modal-button.delete {
  background-color: #ff7559;
  color: white;
  border-radius: 5px;
}

.modal-button.delete:hover {
  background-color: #e05242;
}
.treatment-icon {
  position: absolute; /* 相对于 card-footer */
  bottom: 0;
  right: 0;
  width: 35px;
  height: 35px;
  cursor: pointer;
}
.card-footer {
  position: relative; /* 确保按钮定位基于这个容器 */
  display: flex;
  justify-content: flex-end; /* 将按钮放在右下角 */
  margin-top: 10px;
}
.stats-icon {
  width: 40px;
  height: 40px;
  margin-left: 10px;
  cursor: pointer;
}

.stats-image {
  width: 100%;
  height: 100%;
}

.stats-item {
  font-size: 16px;
  color: #555;
  margin-bottom: 15px;
}

.modal-footer {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

</style>
