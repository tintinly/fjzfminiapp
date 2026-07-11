<template>
	<view>
		<view v-if="warning" class="topTip">
			<text class="cuIcon-warn text-yellow margin-right-sm"></text><text class="">未找到所属企业，请前往<text class="text-blue" @click="toPage('../mydetail/mydetail', true)">个人信息</text>中维护</text>
		</view>
		<sunway-search :mode="2" button="inside" @search="frontSearch($event)"></sunway-search>
		<view v-if="!projectListShow || projectListShow.length == 0" >
			<sunway-empty-data imgSrc="/static/image/cue/empty.svg"></sunway-empty-data>
		</view>
		<view v-else>
			<view class="margin bg-white box-radius" v-for="item in projectListShow"  @tap="toPage('../projectdetail/projectdetail?projId=' + item.projId)">
				<view class="flex flex-wrap padding-xs  solid-bottom align-center radius">
					<view class="text-cut" style="flex-basis: 70% ">
						<text class="cuIcon-form text-sm text-sunway-blue margin-right-xs"></text><text class="text-bold">{{item.projName}}</text>
					</view>
					<view style="flex-basis: 30%">
						<view class=" fr title-text-right-text padding-lr padding-xs">{{item.projNode}}</view>
					</view>
				</view>
				<view class="grid col-1 padding-sm" >
					<view class="margin-bottom-sm"><text class="text-grey">任务编号 ：{{item.projNo}}</text></view>
					<view class=""><text class="text-grey">下达时间 ：{{item.createdTime}}</text></view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	import selectproject from './selectproject.js';
	import { HTTP } from '../../common/http.js';
	export default {
		data () {
			return {
				projectList : [],
				projectListShow : [],
				clientContactId : getApp().globalData.userInfo.clientContactId,
				keyword : undefined
			}
		},
		computed : {
			warning(e) {
				return this.clientContactId == undefined || this.clientContactId == '';
			},
		},
		/**
		 * 生命周期函数--监听页面加载
		 */
		onLoad: function (options) {
			var _this = this;
			uni.$on('updateUserInfo',function(e) {
				_this.clientContactId = e.clientContactId
				if (_this.clientContactId != undefined && _this.clientContactId != '') {
					_this.loadData();
				};
			});
			_this.loadData();
		},
		onUnload() {
			uni.$off('updateUserInfo');
		},
		// onPullDownRefresh () {
		// 	    console.log('触发下拉刷新了')
		// },
		methods:{
			toPage : function (url){
				uni.navigateTo({
					url : url 
				})
			},
			viewReport : function(e){
				wx.request({
					url:  getApp().globalData.host + '/open/emc/module/bp/wechat/select-report',
					data : {
						projectId : e
					},
					method : getApp().globalData.method,
					success : (fileData) => {
						if(fileData.data != ''){
							this.downloadFile(fileData.data[0].downloadUrl);
						}else{
							wx.showToast({
								title: '所查看的报告尚未完成',
								icon: 'none',
								duration: 1500
							});
						}
					}
				})
			},
			
			downloadFile : function(downloadUrl){
				console.log(downloadUrl);
				console.log(getApp().globalData.host);
			  uni.downloadFile({
			    url: getApp().globalData.host  + downloadUrl,
			    success: function (res) {
			      console.log('downloadFile', res);
			      const filePath = res.tempFilePath
			      wx.openDocument({
			        filePath: filePath,
			        showMenu:true, //关键点
					success: function (res) {
			          wx.hideLoading()
			        },
			        fail: function (res) { 
						wx.showToast({
							title: 'pdf文件已失效',
							icon: 'none',
							duration: 2000
						});
			        },
			      })
			    }
			  });
			},
			loadData : function(e) {
				HTTP(`/open/emc/module/bp/wechat/select-project`,{
					clientNo : getApp().globalData.userInfo.clientNo
				}).then(res=>{
					var dataList = res.data;
					if(dataList.length == 0){
						this.projectList = []
						this.projectListShow = []
					}else{
						var projectList = [];
						for(var i = 0 ; i < dataList.length ; i++){
							projectList[projectList.length] = {
								projId : dataList[i].projId,
								projName : dataList[i].projName,
								projNode : dataList[i].projNode,
								projNo : dataList[i].projNo !== undefined ?  dataList[i].projNo : '无',
								createdTime : dataList[i].createdTime,
								fileList : dataList[i].projFile
							}
						}
						this.projectList = projectList;
						this.projectListShow = projectList
					}
				}).catch(err=>{
					this.projectList = []
					this.projectListShow = []
				});
			},
			frontSearch : function(e) {
				 var value = e;
				 //先清空展示的数据
				 this.projectListShow = [];
				 this.keyword = value;
				// value自动接收输入框中的内容
				if (!value || value == ''){
					//如果输入的值为空则加载所有的列表
					// this.loadData();
					this.projectListShow = this.projectList;
				}else {
					//然后开始循环全部数据
					for (var i = 0; i < this.projectList.length; i++) {
						//判断数据里面是否有符合输入的内容  不符合返回-1 只需要大于或等于0就是符合
						//（核心所在，其它都是根据需求来自己写）
						if (this.projectList[i].projName.indexOf(value) > -1) {
							this.projectListShow.push(this.projectList[i])
							continue
						}
						if (this.projectList[i].projNode.indexOf(value) > -1) {
							this.projectListShow.push(this.projectList[i])
							continue
						}
						if (this.projectList[i].projNo.indexOf(value) > -1) {
							this.projectListShow.push(this.projectList[i])
							continue
						}
						if (this.projectList[i].createdTime.indexOf(value) > -1) {
							this.projectListShow.push(this.projectList[i])
							continue
						}
					}
				}
			},
		},
	}
</script>

<style scoped>
	@import url(../selectproject/selectproject.css);
	@import url(../../common/uni-nvue.css);
	@import url(../../common/uni.css);
</style>