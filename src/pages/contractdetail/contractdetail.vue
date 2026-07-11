<template>
	<view>
		<view class="tab-tag">
			<view class="cu-capsule round">
				<view class="cu-tag " :class="[tabIndex===1 ? 'bg-blue' : 'line-blue']" @tap="switchTab" :data-id="1">
					合同详情
				</view>
				<view class="cu-tag " :class="[tabIndex===3 ? 'bg-blue' : 'line-blue']" @tap="switchTab" :data-id="2">
					附加费
				</view>
				<view class="cu-tag " :class="[tabIndex===4 ? 'bg-blue' : 'line-blue']" @tap="switchTab" :data-id="3">
					关联任务
				</view>
			</view>
		</view>
		<sunway-empty-data v-if="noData" imgSrc="/static/image/cue/empty.svg"></sunway-empty-data>
		
		<view v-if="tabIndex === 1">
			<!-- 中心内容 -->
			<view class="content-center" :style="'margin-top : ' + (navHeight + navBorder * 2) + 'px;'">
				<view class="bg-white margin-top margin-lr radius"  >
					<view class="padding-lr">
						<view class="solid-bottom padding-tb"  >
							<view class=""><text class="cuIcon-form  text-sunway-blue"></text> <text class="text-bold">合同信息</text></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同编号</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.contractNo}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同名称</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.contractName}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同类型</view></view>
							<view class="flex-treble fr"><view class="fr">{{contractCategory[contract.contractCategory]}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同状态</view></view>
							<view class="flex-treble fr"><view class="fr">{{contractStatus[contract.contractStatus]}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">支付情况</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.payments}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">支付说明</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.paymentInstructions}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">业务小类</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.businessSubclass}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">项目性质</view></view>
							<view class="flex-treble fr"><view class="fr">{{projNature[contract.projNature]}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">委托单位</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.entrustOrgName}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">单位地址</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.entrustOrgAddress}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">委托人</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.entrustor}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同签订额</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.sighPrice}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">变更金额</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.changePrice}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">总价</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.totalPrice}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">折扣(%)</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.discount}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">标准检测费用</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.standardTestCost}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">标准附加费用</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.additionalCost}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">费用总计</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.testTotalCost}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">合同额</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.totalPrice}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">税额比例（6%）</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.taxProportion}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">税额</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.tax}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">不含税总价</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.totalPriceWithoutTax}}</view></view>
						</view>
						<view class="flex dashed-bottom padding-tb-sm"  >
							<view class="flex-sub "><view class="text-grey fl">产值系数</view></view>
							<view class="flex-treble fr"><view class="fr">{{contract.outputCoefficient}}</view></view>
						</view>
						
					</view>
				</view>
				
				<sunway-bottom-btn-group v-show="source == 'detail'">
					<button class="button  bg-sunway-blue" @click="viewcontractReport(contract.ext$.contractpic)" >查看报价单</button>
				</sunway-bottom-btn-group>
				
			</view>
		</view>
		
		<view v-else-if="tabIndex===3">
			<view class="margin bg-white box-radius" v-for="item in projectList"  @tap="toPage('../projectdetail/projectdetail?projId=' + item.projId)">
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
		<view v-else-if="tabIndex===2">
			<view class="solid-bottom padding-tb"  >
				<view class=""><text class="cuIcon-form  text-sunway-blue"></text> <text class="text-bold">附加费信息</text></view>
			</view>
			<view class="margin bg-white box-radius" v-for="addFee in feeAdditionalList">
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">附加费名称</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.addFeeName}}</view></view>
				</view>
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">附加费单价</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.addFeePrice}}</view></view>
				</view>
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">数量</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.addNumber}}</view></view>
				</view>
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">费用金额</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.addFee}}</view></view>
				</view>
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">是否纳入产值</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.whetherOutput == '1' ? '是' : '否'}}</view></view>
				</view>
				<view class="flex dashed-bottom padding-tb-sm"  >
					<view class="flex-sub "><view class="text-grey fl">备注</view></view>
					<view class="flex-treble fr"><view class="fr">{{addFee.remark}}</view></view>
				</view>
			</view>
		</view>
		
	</view>
</template>

<script>
	import { HTTP } from '../../common/http.js';
	export default {
		data() {
			return {
				tabIndex : 1,
			
				contractId : '',
				contractImageList : [],
				contract : {},
				source : 'detail',
				projectList : [],
				feeAdditionalList : [],
				noData : false,
				contractCategory:{
					"virtual":"虚拟合同",
					"temp" : "临时合同",
					"formal" : "正式合同"
				},
				contractStatus : {
					"1" : "执行中",
					"2" : "完成",
					"3" : "终止"
				},
				projNature : {
					"maintain" : "项目维护（公司资源、老客户）",
					"selfDev": "自行开发（老客户新项目、新客户新项目）"
				},
			}
		},
		onLoad(e) {
			console.log(e)
			this.contractId = e.contractId,
			this.source = e.source,
			this.loadContractDetail()
		},
		methods: {
			toPage : function (url){
				uni.navigateTo({
					url : url 
				})
			},
			copy : function(e) {
				console.log(e)
				var copyContent = e;
				uni.setClipboardData({
				    data: copyContent,
					success: function () {
						//调用方法成功
						console.log('copy success');
					}
				})
			},
			ViewImage(e) {
				uni.previewImage({
					urls: this.contractImageList,
					current: e.currentTarget.dataset.url
				});
			},
			switchTab : function(e)	 {
				console.log(e)
				this.tabIndex = e.currentTarget.dataset.id ;
				if (this.tabIndex === 1) {
					this.noData = false;
					this.loadContractDetail();
				} else if (this.tabIndex === 2) {
					this.noData = true;
					this.projectList = [];
					this.selectProject();
				}
			},
			loadContractDetail : function() {
				HTTP(`/open/emc/module/bp/wechat/select-contract-detail`,{
					contractId : this.contractId
				}).then(res=>{
					this.contract = res.data.contract
					this.feeAdditionalList = res.data.feeAdditionalList
					var contract = this.contract
				}).catch(err=>{
				});
			},
			selectProject : function() {
				uni.showLoading({
					title : '查询中'
				})
				HTTP(`/open/emc/module/bp/wechat/select-project`,{
					// clientNo : getApp().globalData.userInfo.clientNo,
					contractId : this.contractId
				}).then(res=>{
					var dataList = res.data;
					var projectList = [];
					for(var i = 0 ; i < dataList.length ; i++){
						projectList[projectList.length] = {
							projId : dataList[i].projId,
							projName : dataList[i].projName,
							projNode : dataList[i].projNode,
							projNo : dataList[i].projNo !== undefined ?  dataList[i].projNo : '无',
							createdTime : dataList[i].createdTime,
						}
					}
					this.projectList = projectList;
					this.noData = this.projectList.length == 0;
				}).catch(err=>{
					this.projectList = [];
					this.noData = true;
				});
			}
		}
	}
</script>

<style>
	@import url(../contractdetail/contractdetail.css);
</style>
