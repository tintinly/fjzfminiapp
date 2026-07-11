<template>
	<view>
		<view class="margin padding-sm bg-white border-radius" @longpress="copy">
			<text class="text-bold">{{company}}\n</text>
			<text>{{contact}}</text><text style="color: blue;"  @tap="callPhone" >{{phoneNumber}}</text><text>\n</text>
			<text>{{email}}\n</text>
			<text>{{address}}\n</text>
			<text>{{workTime}}\n</text>
		</view>
	
		<button  class="button btn-sunway-blue" open-type='contact'><text class="text-white">客服会话</text></button>
	<!-- 	<uni-group class="map-card" mode="card" >
			<view class="map">
				<map id="map"
				show-location="true" >     
				</map>
			</view>
		</uni-group> -->
		<!-- <button type="sucess" class="cu-btn"  @click="copy"> 测试</button> -->
	</view>
</template>

<script>
	export default {
		data() {
			return {
				company : 'xxxx检测技术有限公司',
				contact : '联系电话：', 
				phoneNumber : '0596-1111111',
				email : '公司邮箱：xxxx@163.com',
				address : '公司地址：xx省xx市xx区xx经济开发区xx路xx号',
				workTime : '办公时间：周一到周六，早上9:00到下午6:00'
			}
		},
		methods: {
			/*拨打电话*/
			callPhone(e){
				var phoneNumber = this.phoneNumber
			    wx.makePhoneCall({
					phoneNumber: phoneNumber
				});
			},
			copy(e) {
				var copyContent = this.company + '\n'+ this.contact + this.phoneNumber + '\n' + this.email + '\n' + this.address + '\n' + this.workTime;
				console.log(copyContent)
			
				uni.setClipboardData({
			 	    data: copyContent,
			    	success: function () {
						//调用方法成功
						console.log('copy success');
					}
				})
			}
		}
	}
</script>

<style>
	@import url(../customerservice/customerservice.css);
</style>
