<template>
	<view>
		<sunway-search :mode="2" button="inside" @search="frontSearch($event)"></sunway-search>
		<sunway-pagination title="标题文字" show-icon="true" :pageCount="pageInfo.pageSize" :totalNum="pageInfo.total" :curPageNum="pageInfo.pageNum" @pageClick="pageChange"></sunway-pagination>
		<view v-if="!list || list.length == 0" >
			<sunway-empty-data imgSrc="/static/image/cue/empty.svg"></sunway-empty-data>
		</view>
		<view v-else>
			<view class="bg-white margin-top margin-lr radius " v-for="item in list" @tap="toPage('../invoicedetail/invoicedetail?invoiceId=' + item.id)">
				<view class="flex padding align-center" >
					<view class="flex-treble padding-right">
						<view class="">合同名称 ：{{item.contractname}}</view>
						<view class="margin-top-sm ">合同金额 ：{{item.totalprice ? item.totalprice + '元' : ''}}</view>
						<view class="margin-top-sm ">发票类型 ：{{invoiceCategoryCodes[item.invoicecategory]}}</view>
						<view class="margin-top-sm ">开票金额 ：{{item.invoiceamount ? item.invoiceamount + '元' : ''}}</view>
						<view class="margin-top-sm ">流程编号 ：{{item.sysno ? item.sysno : ''}}</view>
					</view>
					<view class="flex-sub ">
						<view>开票成功<uni-icons custom-prefix="iconfont" type="icon-xiangyoujiantou" size="10px"></uni-icons></view>
					</view>
				</view>
			</view>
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
				list : [],
				keyword : undefined,
				invoiceCategoryCodes : {
					'VAT-O' : '增值税普通发票',
					'VAT-S' : '增值税专用发票',
					'VAT-EO' : '增值税电子普通发票',
					'VAT-ES' : '增值税电子专用发票',
				}
			}
		},
		onLoad () {
			this.loadData();
		},
		/* onReachBottom(){
			let dataSize = this.pageInfo.pageNum * this.pageInfo.pageSize
			if(dataSize < this.pageInfo.total){
				//当前条数小于总条数 则增加请求页数
				this.pageInfo.pageNum ++;
				this.loadData() // 调用加载数据方法
			}else{
				// console.log('已加载全部数据')
			}
		},
		onPullDownRefresh () {
			this.list = []
			this.pageInfo = {
				pageSize : 10,
				pageNum : 1,
				total : 0
			};
			this.loadData()
			setTimeout(() => {
			  uni.stopPullDownRefresh ();
			}, 1000);
		}, */
		methods: {
			pageChange(e){
				if (e == 'previous') {
					this.pageInfo.pageNum = this.pageInfo.pageNum - 1;
				} else if (e == 'next') {
					this.pageInfo.pageNum = this.pageInfo.pageNum + 1;
				}
				this.loadData();
			},
			loadData(){
				var keyword = this.keyword;
				var invoicecategoryKeyword;
				var invoiceCategoryCodes = this.invoiceCategoryCodes;
				// 开票类型关键字的特殊处理
				for (let key in invoiceCategoryCodes) {
					if (invoiceCategoryCodes[key].indexOf(keyword) > -1) {
						invoicecategoryKeyword = key;
					}
				}
				
				utils.tryLimsLogin().then(res=>{
					var header = {};
					header['Cookie'] = res;
					header['script-path'] = 'mdm.Invoice.server.LcdpEmcInvoiceService.selectSearchablePagination'
					HTTP(`/secure/core/module/lcdp/resources/action/call-script`,{
						p : {
							f : {
								keyword_filter : JSON.stringify({
									keyword : keyword,
									filter : [ {
										filterColumn : 'contractname',
									}, {
										filterColumn : 'totalprice',
									}, {
										filterColumn : 'invoicecategory',
										filterKeyword : invoicecategoryKeyword
									}, {
										filterColumn : 'invoiceamount',
									},{
										filterColumn : 'sysno',
									} ]
								})
							},
							n : this.pageInfo.pageNum,
							s : this.pageInfo.pageSize
						}
					}, header).then(res=>{
						var data = res.data;
						this.pageInfo.total = res.data.total
						//新数据push到列表中
						// const newlist = res.data.rows
						// this.list.push(...newlist)
						this.list = res.data.rows;
					}).catch(err=>{
					});
				}).catch(err=>{
					uni.navigateTo({
						url: '../limslogin/limslogin',
					});
				});
			},
			frontSearch : function(e) {
				var value = e;
				this.keyword = value;
				//先清空数据
				this.list = [];
				this.pageInfo.pageNum = 1;
				this.pageInfo.total = 0;
				this.loadData();
			},
			toPage : function (url){
				console.log("url"+url);
				uni.navigateTo({
					url : url 
				})
			},
		}
	}
</script>

<style>

</style>
