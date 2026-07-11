<template>
	<view>
		<sunway-navbar :transparent="false" title="发票详情" ></sunway-navbar>
		
		<!-- 中心内容 -->
		<view class="content-center">
			
			<view class="bg-white margin-top margin-lr radius"  >
				<view class="padding-lr">
					<view class="solid-bottom padding-tb"  >
						<view class=""><text class="cuIcon-form  text-sunway-blue"></text> <text class="text-bold">发票信息</text></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开票抬头</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.invoicetitle}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">纳税人识别号</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.taxpayerno}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开票地址</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.billingaddress}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开票电话</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.billingphone}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开户银行</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.openbank}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开户行账号</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoice.ext$.openaccount}}</view></view>
					</view>
					<view class="flex dashed-bottom padding-tb-sm"  >
						<view class="flex-sub "><view class="text-grey fl">开票主体</view></view>
						<view class="flex-treble fr"><view class="fr">{{invoiceBodyCodes[invoice.ext$.invoicebody]}}</view></view>
					</view>
				</view>
			</view>
			
			<view v-if="!list || list.length == 0" >
				<sunway-empty-data imgSrc="/static/image/cue/empty.svg"></sunway-empty-data>
			</view>
			<view v-else>
				<view class="bg-white margin-top margin-lr radius " v-for="item in list" @tap="toPage('../invoicedetail/invoicedetail?invoiceId=' + item.id)">
					<view class="flex padding align-center" >
						<view class="flex-treble padding-right">
							<view class="">开票日期 ：{{item.drawingdate}}</view>
							<view class="margin-top-sm ">发票号码 ：{{item.invoicenum ? item.invoicenum: ''}}</view>
							<view class="margin-top-sm ">税率 ：{{item.taxrate ? item.taxrate : ''}}</view>
							<view class="margin-top-sm ">不含税金额 ：{{item.amountouttax ? item.amountouttax + '元' : ''}}</view>
							<view class="margin-top-sm ">含税金额 ：{{item.amountintax ? item.amountintax : ''}}</view>
							<view class="margin-top-sm ">税额 ：{{item.taxamount ? item.taxamount : ''}}</view>
							<view class="margin-top-sm ">开票类型 ：{{invoiceInfoType[item.invoiceinfotype]}}</view>
							<view class="margin-top-sm ">开票人 ：{{uploadByName}}</view>
						</view>
					</view>
				</view>
			</view>
			
			<sunway-bottom-btn-group>
				<button class="button  bg-sunway-blue" @click="viewInvoicePic(invoice.ext$.invoicepic)" >查看发票</button>
			</sunway-bottom-btn-group>
		</view>
	</view>
</template>

<script>
	import utils from '../../common/util.js';
	import { HTTP } from '../../common/http.js';
	export default {
		data() {
			return {
				pageInfo : {
					pageSize : 5,  // 每页数据量
					pageNum : 1,       // 当前第几页
					total : 0, // 总数据量
				},
				invoiceId : '',
				invoice : {},
				contract : {},
				uploadByName : '',
				wxOrderId : '',
				invoiceCategoryCodes : {
					'VAT-O' : '增值税普通发票',
					'VAT-S' : '增值税专用发票',
					'VAT-EO' : '增值税电子普通发票',
					'VAT-ES' : '增值税电子专用发票',
				},
				invoiceBodyCodes : {
					'ZFJC' : 'xx省xx检测技术有限公司',
					'DGHB' : 'xx省大观环保科技有限公司',
				},
				invoiceInfoType : {
					'normal' : '正常',
					'redPunch' : '红冲',
					'cancel' : '作废'
				},
				list : [],
			}
		},
		onLoad(e) {
			this.invoiceId = e.invoiceId
			this.selectInvoiceDetail(e.invoiceId)
			this.selectInvoiceInfo(e.invoiceId)
		},
		methods: {
			toPage : function (url){
				uni.navigateTo({
					url : url 
				})
			},
				
			back : function(e) {
			// 在C页面内 navigateBack，将返回A页面
				uni.navigateBack({
					delta: 1
				});
			},
			selectInvoiceDetail: function(invoiceId) {
				HTTP(`/open/emc/module/bp/wechat/select-invoice-detail`,{
					invoiceId : invoiceId,
				}).then(res=>{
					var invoice = res.data.invoice;
					this.invoice = invoice;
					var contract = res.data.contract;
					this.contract = contract;
					var uploadByName = res.data.uploadByName;
					this.uploadByName = uploadByName;
					var wxOrders = res.data.wxOrders;
					if (wxOrders != undefined && wxOrders.length > 0) {
						this.wxOrderId = wxOrders[0].id;
					}
				}).catch(err=>{
				});
			},
			selectInvoiceInfo: function(invoiceId){
				utils.tryLimsLogin().then(res =>{
					var header = {};
					header['Cookie'] = res;
					header['script-path'] = 'mdm.Invoice.server.LcdpEmcInvoiceInfoService.selectPaginationData'
					HTTP(`/secure/core/module/lcdp/resources/action/call-script`,{
						p : {
							f : {
								keyword_filter : JSON.stringify({
									keyword : invoiceId,
									filter : [ {
										filterColumn : 'invoiceid',
									}]
								})
							},
							n : this.pageInfo.pageNum,
							s : this.pageInfo.pageSize
						}
					}, header).then(res=>{
						var data = res.data;
						this.pageInfo.total = res.data.total
						this.list = res.data.rows;
					}).catch(err=>{
					});
				})
			},
			
			viewInvoicePic : function(downloadUrl){
				var _this = this;
				if (downloadUrl == undefined || downloadUrl == '') {
					wx.showToast({
						title: '暂无发票图片',
						icon: 'none',
						duration: 2000
					});
					return
				}
				uni.downloadFile({
					url: getApp().globalData.host  + downloadUrl,
					success: function (res) {
						console.log('downloadFile', res);
						const filePath = res.tempFilePath
						if (_this.isImg(filePath)) {
							wx.previewImage({
								urls : [filePath],
								current : filePath,
								fail: function (res) {
									wx.showToast({
										title: '发票图片已失效',
										icon: 'none',
										duration: 2000
									});
								},
							})
						} else if (_this.isDocument(filePath)) {
							wx.openDocument({
								filePath: filePath,
								showMenu:true, 
								success: function (res) {
									wx.hideLoading()
								},
								fail: function (res) { 
									wx.showToast({
										title: '发票pdf已失效',
										icon: 'none',
										duration: 2000
									});
							  },
							})
						} else {
							wx.showToast({
								title: '发票文件类型不支持查看',
								icon: 'none',
								duration: 2000
							});
						}
						
					},
					fail: function (res) {
						wx.showToast({
							title: '发票图片已失效',
							icon: 'none',
							duration: 2000
						});
					},
				});
			},
			isImg(url) {
			  var index = url.lastIndexOf(".")
			  var ext = url.substring(index + 1)
			  return ['png', 'jpg', 'jpeg', 'bmp', 'gif', 'webp', 'psd', 'svg', 'tiff'].indexOf(ext.toLowerCase()) !== -1
			},
			isDocument(url) {
			  var index = url.lastIndexOf(".")
			  var ext = url.substring(index + 1) 
			  return ['doc', 'docx', 'xls', 'xlsx', 'ppt', 'pptx', 'pdf'].indexOf(ext.toLowerCase()) !== -1
			}
		}
	}
</script>

<style>

	.nav-bar-top {
		z-index: 1;
		width: 100%;
		position:fixed;
		background-color: #3881ed;
		border-style :solid ;
		border-color: #3881ed;
		top : 0px  /* 使fixed位置生效 */
	}
	
	.nav-bar {
		width: 100%;
		position:fixed;
		display: flex;
		flex-direction: row;
		align-items: center;
		/* border: 2px solid; */
	}
	
	.nav-title {
			position:absolute;
			left: 50%;    /* 起始是在body中，横向距左50%的位置 */
			transform:translate(-50%); /* 水平、垂直都居中,也可以写成下面的方式 */
			text-align: center;
	}
	
	
	.back-button {
		position:absolute;
		left: 1%;    
	}
	
	.radius {
		border-radius: 16rpx;
	}
	
	.btn-group-bottom {
		z-index: 1;
		width: 100%;
		position: fixed;
		bottom : 0px;
		background-color: #ffffff;
		box-shadow: -20px 0px 5px rgba(39, 48, 57, 0.05);
	}
	
	.button{
		border-radius: 80rpx;
		/* margin: 20rpx 20rpx; */
		/* font-size: 35rpx; */
		/* background-color: cornflowerblue; */
	}
</style>
