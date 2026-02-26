<template>
  <view class="container">
    <!-- 搜索框 -->
    <view class="search-bar">
      <input
        type="text"
        placeholder="搜索宠物或客户"
        v-model="searchQuery"
        @input="filterAppointments"
        class="search-input"
      />
	  <!-- 日历图标 -->
	        <view class="calendar-icon" @click="openCalendarPopup">
	          <image src="/static/calender.png" class="icon" alt="日历" />
	        </view>
	   <!-- 筛选框 -->
	        <div class="filter">
	          <uni-data-select
	            v-model="selectedStatus"
	            :localdata="statusOptions"
	            @change="filterAppointments"
	            :clear="false"
	            placeholder="筛选状态"
	            class="filter-select"
	          ></uni-data-select>
	        </div>
    </view>

    <!-- 预约卡片列表 -->
    <div class="plan-list">
      <view
        class="appointment-card"
        v-for="appointment in filteredAppointments"
        :key="appointment.appointment_id"
		@click="openDetailPopup(appointment)"
      >
        <!-- 卡片内容 -->
        <view class="card-content">
			<!-- 右上角宠物头像 -->
			  <view class="avatar-container">
				<image
				  class="pet-avatar"
				  :src="appointment.pet_avatar || '/static/default-avatar.jpg'"
				  alt="宠物头像"
				/>
			  </view>
          <view class="info-row">
            <text class="label">编号：</text>{{ appointment.appointment_id }}
          </view>
          <view class="info-row">
            <text class="label">宠物：</text>{{ appointment.pet_name }}
          </view>
          <view class="info-row">
            <text class="label">主人：</text>{{ appointment.client_name }}
          </view>
          <view class="info-row">
            <text class="label">时间：</text>{{ formatYearMonthTime(appointment.appointment_time) }}
          </view>
          <view class="info-row">
            <text class="label">状态：</text>{{ appointment.status }}
          </view> 
          <view class="info-row">
            <text class="label">原因：</text>{{ appointment.reason }}
          </view>
		  <!-- 添加治疗按钮 -->
			<view class="card-footer">
			  <image
				class="treatment-icon"
				src="/static/healing.png"
				@click.stop="openTreatmentPopup(appointment)"
			  />
			</view>
        </view> 
      </view>
    </div>
	<!-- 预约详情弹窗 -->
	    <uni-popup ref="detailPopup" type="center">
	      <view class="modal">
	        <view class="modal-header">
	          <text class="modal-title">预约详情</text>
	        </view>
	        <view class="modal-body">
	          <!-- 宠物详细信息 -->
	          <view class="info-group">
	            <text class="label">年龄：</text>{{ selectedPet.age}}
	          </view>
	          <view class="info-group">
	            <text class="label">物种：</text>{{  selectedPet.species }}
	          </view>
	          <view class="info-group">
	            <text class="label">品种：</text>{{  selectedPet.breed  }}
	          </view>
	          <view class="info-group">
	            <text class="label">性别：</text>{{ selectedPet.gender }}
	          </view>
	          <!-- 修改预约时间 -->
	          <view class="input-group">
	            <text class="label">预约时间：</text>
	            <input
	              type="datetime-local"
	              v-model="selectedAppointment.appointment_time"
	              class="input"
	            />
	          </view>
	          <!-- 修改预约原因 -->
	          <view class="input-group">
	            <text class="label">预约原因：</text>
	            <textarea
	              v-model="selectedAppointment.reason"
	              class="textarea"
	              placeholder="请输入预约原因"
	            />
	          </view>
	        </view>
	        <view class="modal-footer">
	          <button class="modal-button" @click="saveChanges">保存</button>
	          <button class="modal-button delete" @click="resetChanges">撤销</button>
	          <button class="modal-button cancel" @click="closeDetailPopup">取消</button>
	        </view>
	      </view>
	    </uni-popup>
		 <!-- 治疗方案弹窗 -->
		    <uni-popup ref="treatmentPopup" type="center">
		      <view class="modal">
		        <view class="modal-header">
		          <text class="modal-title">治疗方案</text>
		        </view>
		        <view class="modal-body">
		          <view class="input-group">
		            <text class="label">诊断信息：</text>
		            <textarea
		              v-model="newTreatment.diagnosis"
		              class="textarea"
		              placeholder="请输入诊断信息"
		            />
		          </view>
		          <view class="input-group">
		            <text class="label">治疗方案：</text>
		            <textarea
		              v-model="newTreatment.treatment_plan"
		              class="textarea"
		              placeholder="请输入治疗方案"
		            />
		          </view>
		          <view class="input-group">
		            <text class="label">治疗金额：</text>
		            <input
		              type="number"
		              v-model="newTreatment.cost"
		              class="input"
		              placeholder="请输入治疗金额"
		            />
		          </view>
		        </view>
		        <view class="modal-footer">
		          <button class="modal-button" @click="addTreatment">确认</button>
		          <button class="modal-button cancel" @click="closeTreatmentPopup">
		            取消
		          </button>
		        </view>
		      </view>
		    </uni-popup>
			<!-- 日历弹窗 -->
			<uni-popup ref="calendarPopup" type="center">
			      <view class="modal1">
			        <view class="modal-header">
			          <text class="modal-title">预约日历</text>
			        </view>
			        <view class="modal-body">
			          <uni-calendar
			            :selected="calendarDates"
			            @change="handleCalendarDateChange"
			            is-range="false"
			          ></uni-calendar>
			        </view>
			        <view class="modal-footer">
			          <button class="modal-button" @click="closeCalendarPopup">关闭</button>
			        </view>
			      </view>
			    </uni-popup>
			 <!-- 当日预约弹窗 -->
			<uni-popup ref="dailyAppointmentsPopup" type="center">
			  <view class="modal2">
				<view class="modal-header">
				  <text class="modal-title">当天预约</text>
				</view>
				<view class="modal-body1">
				  <div class="plan-list">
					<view
					  class="appointment-card"
					  v-for="appointment in dailyAppointments"
					  :key="appointment.appointment_id"
					>
					  <!-- 卡片内容 -->
					  <view class="card-content2">
						<view class="info-row">
						  <text class="label">编号：</text>{{ appointment.appointment_id }}
						</view>
						<view class="info-row">
						  <text class="label">宠物：</text>{{ appointment.pet_name }}
						</view>
						<view class="info-row">
						  <text class="label">主人：</text>{{ appointment.client_name }}
						</view>
						<view class="info-row">
						  <text class="label">时间：</text>{{ formatTime(appointment.appointment_time) }}
						</view>
						<view class="info-row">
						  <text class="label">原因：</text>{{ appointment.reason }}
						</view>
					  </view>
					</view>
				  </div>
				</view>
				<view class="modal-footer">
				  <button class="modal-button" @click="closeDailyAppointmentsPopup">
					关闭
				  </button>
				</view>
			  </view>
			</uni-popup>
  </view>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
const appointments = ref([]);// 预约数据
const searchQuery = ref('');// 搜索框内容 
const detailPopup = ref(null);
const selectedAppointment = ref({});
const selectedPet = ref({});
const selectedStatus = ref(''); // 筛选状态
const treatmentPopup = ref(null); // 治疗弹窗
// 日历相关数据
const calendarPopup = ref(null); // 日历弹窗
const calendarDates = ref([]); // 标记有预约的日期
const dailyAppointmentsPopup = ref(null); // 当日预约弹窗
const dailyAppointments = ref([]); // 当前选中日期的预约数据
const selectedDate = ref(null); // 当前选中的日期
const statusOptions = ref([
  { value: '', text: '全状态' },
  { value: '已安排', text: '已安排' },
  { value: '已取消', text: '已取消' },
  { value: '已完成', text: '已完成' },
]);
// 初始化治疗方案数据
const newTreatment = ref({
  pet_id: null,
  client_id: null,
  diagnosis: "",
  treatment_plan: "",
  treatment_date: "", // 治疗日期（与预约日期一致）
  cost: 0,
  appointment_id: null, // 添加预约ID
});
// 打开日历弹窗
const openCalendarPopup = async () => {
  await fetchAppointmentsForCalendar();
  calendarPopup.value.open();
};

// 关闭日历弹窗
const closeCalendarPopup = () => {
  calendarPopup.value.close();
};
// 打开当天预约弹窗
const openDailyAppointmentsPopup = () => {
  dailyAppointmentsPopup.value.open();
  
};

// 关闭当天预约弹窗
const closeDailyAppointmentsPopup = () => {
  dailyAppointmentsPopup.value.close();
};
// 点击日期筛选预约数据并打开预约弹窗
const handleCalendarDateChange = async ({ year, month, date }) => {
  const selected = `${year}-${String(month).padStart(2, '0')}-${String(date).padStart(2, '0')}`;
  selectedDate.value = selected;    
  await fetchAppointmentsForDate(selected);

  // closeCalendarPopup();
  openDailyAppointmentsPopup();
};
// 格式化时间，只返回 HH:mm 格式
const formatTime = (datetime) => {
  if (!datetime) return '';
  const date = new Date(datetime);
  const hours = String(date.getHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  return `${hours}:${minutes}`;
};
// 根据日期获取预约数据
const fetchAppointmentsForDate = async (date) => {
  try {
    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/appointments/date/${date}`,
      method: 'GET',
    }); 
    if (res.statusCode === 200) {
      dailyAppointments.value = res.data;
    } else {
      console.error('获取指定日期预约失败:', res.data?.message || '未知错误');
    }
  } catch (err) {
    console.error('API 请求失败:', err);
  }
};
// 获取用于日历标记的预约数据
const fetchAppointmentsForCalendar = async () => {
  try {
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/appointments/calendar',
      method: 'GET',
      timeout: 10000,
    });
    if (res.statusCode === 200) {
      calendarDates.value = res.data.map((item) => ({
        date: item.appointment_date,
        info: `预约: ${item.count}`,
      }));
    } else {
      console.error('获取日历预约数据失败:', res.data?.message || '未知错误');
    }
  } catch (err) {
    console.error('API 请求失败:', err);
  }
};

// 获取预约数据
const fetchAppointments = async () => {
  try {
    const res = await uni.request({
      url: 'http://192.168.56.1:3000/api/appointments', // 替换为后端地址
      method: 'GET',
      timeout: 10000,
    });
 
    if (res.statusCode === 200) {
      appointments.value = res.data;
	  console.log('预约数据:',appointments.value);
    } else { 
      console.error('获取预约数据失败:', res.data?.message || '未知错误');
    }
  } catch (err) {
    console.error('API 请求失败:', err);
  }
};

// 筛选后的预约数据
const filteredAppointments = computed(() => {
  return appointments.value.filter((appointment) => {
    const matchesSearch =
      appointment.pet_name.includes(searchQuery.value) ||
      appointment.client_name.includes(searchQuery.value);

    const matchesStatus =
      !selectedStatus.value || appointment.status === selectedStatus.value;

    return matchesSearch && matchesStatus;
  });
});
// 触发筛选（可选）
const filterAppointments = () => {
  // console.log('筛选条件:', selectedStatus.value);
};

// 打开详情弹窗
const openDetailPopup = async (appointment) => {
  selectedAppointment.value = { 
    ...appointment,
    appointment_time: formatDatetimeLocal(appointment.appointment_time), // 转换时间格式
  };
 
  try {
    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/pets/${appointment.pet_id}`,
      method: 'GET',
      timeout: 10000,
    });

    if (res.statusCode === 200) {
      selectedPet.value = res.data;
      detailPopup.value.open();
    } else {
      console.error('获取宠物数据失败:', res.data?.message || '未知错误');
    }
  } catch (err) {
    console.error('API 请求失败:', err);
  }
};

// 格式化日期为 datetime-local 可接受的格式
const formatDatetimeLocal = (datetime) => {
  if (!datetime) return '';
  const date = new Date(datetime);
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  const hours = String(date.getHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  return `${year}-${month}-${day}T${hours}:${minutes}`;
};

// 格式化时间为 "YYYY-MM HH:mm"
const formatYearMonthTime = (datetime) => {
  if (!datetime) return '';
    const date = new Date(datetime);
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0'); // 月份从 0 开始
    const day = String(date.getDate()).padStart(2, '0');
    const hours = String(date.getHours()).padStart(2, '0');
    const minutes = String(date.getMinutes()).padStart(2, '0');
    return `${year}-${month}-${day} ${hours}:${minutes}`;
};

// 关闭详情弹窗
const closeDetailPopup = () => {
  detailPopup.value.close();
};

// 保存修改
const saveChanges = async () => {
  try {
    const updatedAppointment = {
      ...selectedAppointment.value,
      appointment_time: restoreTimestamp(selectedAppointment.value.appointment_time), // 还原时间格式
    };

    const res = await uni.request({
      url: `http://192.168.56.1:3000/api/appointments/${updatedAppointment.appointment_id}`,
      method: 'PUT',
      data: updatedAppointment,
    });

    if (res.statusCode === 200) {
      uni.showToast({ title: '保存成功', icon: 'success' });
      closeDetailPopup();
      fetchAppointments();
    }
  } catch (err) {
    console.error('保存失败:', err);
  }
};

// 还原 datetime-local 为 TIMESTAMP
const restoreTimestamp = (datetimeLocal) => {
  if (!datetimeLocal) return '';
  return datetimeLocal.replace('T', ' ') + ':00';
};

// 撤销修改（更新状态为“已取消”）
const resetChanges = async () => {
  // 显示确认弹窗
  uni.showModal({
    title: '确认撤销',
    content: '确认要撤销这条预约吗？',
    success: async (res) => {
      if (res.confirm) {
        // 用户确认撤销操作
        try {
          const res = await uni.request({
            url: `http://192.168.56.1:3000/api/appointments/${selectedAppointment.value.appointment_id}`,
            method: 'PATCH', // 使用 PATCH 表示部分更新
            data: { status: '已取消' }, // 仅更新状态字段
          });

          if (res.statusCode === 200) {
            uni.showToast({ title: '撤销成功', icon: 'success' });
            fetchAppointments(); // 刷新预约列表
            closeDetailPopup();
          } else {
            console.error('撤销失败:', res.data);
            uni.showToast({ 
              title: `撤销失败: ${res.data.message || '未知错误'}`,
              icon: 'none',
            });
          }
        } catch (err) {
          console.error('撤销请求失败:', err);
          uni.showToast({ title: '网络错误，请稍后重试', icon: 'none' });
        }
      } else {
        // 用户取消撤销操作
        console.log('用户取消了撤销操作');
      }
    },
  });
};
// 打开治疗方案弹窗时赋值
const openTreatmentPopup = (appointment) => {
  newTreatment.value = {
    pet_id: appointment.pet_id,
    client_id: appointment.client_id,
    diagnosis: "",
    treatment_plan: "",
    treatment_date: appointment.appointment_time.split("T")[0], // 取预约日期的年月日
    cost: 0,
    appointment_id: appointment.appointment_id, // 传递预约ID
  };
  treatmentPopup.value.open();
};
// 添加治疗方案
const addTreatment = async () => {
  try {
    const res = await uni.request({
      url: "http://192.168.56.1:3000/api/treatments",
      method: "POST",
      data: newTreatment.value, // 直接传递 newTreatment 中的数据
    });

    if (res.statusCode === 201) {
      uni.showToast({ title: "治疗方案添加成功", icon: "success" });
      closeTreatmentPopup();
	  // 通知页面添加治疗方案事件 
	  uni.$emit("addTreatment");
      fetchAppointments(); // 刷新预约列表
    } else {
      console.error("添加治疗方案失败:", res.data);
      uni.showToast({
        title: "添加失败",
        icon: "none",
      });
    }
  } catch (err) {
    console.error("添加治疗方案失败:", err);
    uni.showToast({ title: "网络错误", icon: "none" });
  }
};


// 关闭治疗弹窗
const closeTreatmentPopup = () => {
  treatmentPopup.value.close();
};

// 页面挂载时获取数据
onMounted(() => {
  fetchAppointments();
  // 监听添加预约的通知
    uni.$on("addAppointment", fetchAppointments);
});
// 格式化时间
const formatDate = (timestamp) => {
  const date = new Date(timestamp);
  return date.toLocaleString();
};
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
.filter-select {
  width: 100%; /* 筛选框宽度 */
  /* border: 2px solid #82548a; */
  border-radius: 5px; /* 设置边框圆角 */
}
/* 预约卡片列表 */
.plan-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

/* 单个预约卡片 */
.appointment-card {
  background-color: #fff;
  border-radius: 15px;
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08);
  padding: 15px;
  display: flex;
  flex-direction: column;
  position: relative; /* 确保卡片内的绝对定位相对卡片 */
  background-image: url('/static/treatments_background.png'); /* 设置背景图片 */
  background-size: cover; /* 背景图片填充整个卡片 */
  background-position: 50% 50%; /* 背景图片居中 */
  background-repeat: no-repeat; /* 背景图片不重复 */
}

.card-content {
	margin-right: 10px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.card-content2{
	width: 240px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.info-row {
  font-size: 14px;
  color: #555;
  margin-left: 25px;
}

.label {
  font-weight: bold;
  margin-right: 5px;
  
}
/* 弹窗容器 */
.modal {
   align-items: center;
  background-color: #fff;
  padding: 25px;
  border-radius: 15px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  max-height: 88vh; /* 限制高度 */
  position: relative; /* 必须设置相对定位，用于固定按钮 */
  overflow: hidden; /* 避免内容溢出 */
  margin-right: 1px;
}
/* 弹窗容器 */
.modal1 {
	height: 900px;
  margin-left: 15px;
  background-color: #fff;
  padding: 25px;
  border-radius: 15px;
  width: 80%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  max-height: 88vh; /* 限制高度 */
  position: relative; /* 必须设置相对定位，用于固定按钮 */
  overflow: hidden; /* 避免内容溢出 */
}
.modal2 {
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
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  color: #333;
  margin-bottom: 20px;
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
  height: 60px; /* 减小高度 */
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
  border-radius: 1px;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s ease;
  width: 80px;
}

/* 保存按钮样式 */
.modal-button {
  background-color: #9b82ff;
  color: white;
  border-radius: 2px;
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
/* 日历图标样式 */
.calendar-icon {
  width: 60px;
  height: 40px;
  margin-left: 10px;
  cursor: pointer;
}

.icon {
  width: 100%;
  height: 100%;
}

/* 日历弹窗样式 */
.modal {
  background-color: #ffffff;
  padding: 20px;
  border-radius: 15px;
  width: 85%;
  max-width: 500px;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.1);
}

.modal-title {
  font-size: 18px;
  font-weight: bold;
  text-align: center;
  color: #333;
  margin-bottom: 15px;
}

.modal-body {
  padding: 10px;
}
/* 当日预约弹窗内容设置滚动 */
.modal-body1 {
  max-height: 60vh; /* 设置最大高度为视口高度的 60% */
  overflow-y: auto; /* 启用垂直滚动条 */
  padding-right: 10px; /* 避免内容被滚动条遮挡 */
}
.modal-footer {
  text-align: center; 
  margin-top: 15px;
}

.modal-button {
  padding: 8px 20px;
  background-color: #9b82ff;
  color: white;
  border-radius: 5px;
  font-size: 14px;
  cursor: pointer;
}

</style>
