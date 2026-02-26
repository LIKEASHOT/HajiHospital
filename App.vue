<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/* 这是全局的样式文件或某一页面的样式 */
	.custom-tabbar {
	  position: fixed;
	  bottom: 0;
	  left: 0;
	  right: 0;
	  height: 60px;
	  background-color: #ffffff;
	  border-top-left-radius: 15px;
	  border-top-right-radius: 15px;
	  box-shadow: 0px -5px 15px rgba(0, 0, 0, 0.1);
	  display: flex;
	  justify-content: space-around;
	  align-items: center;
	  transition: all 0.3s ease;
	}
	
	.tab-item {
	  display: flex;
	  flex-direction: column;
	  align-items: center;
	  justify-content: center;
	  color: #999999;
	  font-size: 14px;
	  transition: all 0.3s ease;
	}
	
	.tab-item.selected {
	  color: #007aff;
	  font-weight: bold;
	  transform: scale(1.1);
	}
	
	.icon {
	  font-size: 20px;
	  margin-bottom: 5px;
	}
	
	.text {
	  margin-top: 5px;
	  font-size: 12px;
	}

</style>
