<template>
	<view>
		<sunway-search :mode="2" button="inside" @search="frontSearch($event)"></sunway-search>
		<sunway-pagination title="标题文字" show-icon="true" :pageCount="pageInfo.pageSize" :totalNum="pageInfo.total" :curPageNum="pageInfo.pageNum" @pageClick="pageChange"></sunway-pagination>
		<view v-if="!list || list.length == 0" >
			<sunway-empty-data imgSrc="/static/image/cue/empty.svg"></sunway-empty-data>
		</view>
		<view class="bg-white margin-top margin-lr radius " v-for="item in list" >
			<view class="flex padding align-center" >
				<view class="flex-treble padding-right">
					<view class="">回款单号 ：{{item.paymentno}}</view>
					<view class="margin-top-sm ">到款名称 ：{{item.paymentname}}</view>
					<view class="margin-top-sm ">到款银行 ：{{item.paybank}}</view>
					<view class="margin-top-sm ">款项名称 ：{{item.payitem}}</view>
					<view class="margin-top-sm ">金额 ：{{item.payamount ? item.payamount + '元' : ''}}</view>
					<view class="margin-top-sm ">备注 ：{{item.remark ? item.remark + '元' : ''}}</view>
				</view>
				<view class="flex-sub ">
					<view>{{item.processstatus == 'done' ? '已审核' : '待审核'}}<uni-icons custom-prefix="iconfont" type="icon-xiangyoujiantou" size="10px"></uni-icons></view>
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
				keyword : undefined,
				pageInfo : {
					pageSize : 10,  // 每页数据量
					pageNum : 1,       // 当前第几页
					total : 0, // 总数据量
				},
				list : []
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
			frontSearch : function(e) {
				var value = e;
				this.keyword = value;
				//先清空数据
				this.list = [];
				this.pageInfo.pageNum = 1;
				this.pageInfo.total = 0;
				this.loadData();
			},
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
				utils.tryLimsLogin().then(res=>{
					var header = {};
					header['Cookie'] = res;
					header['script-path'] = 'mdm.Payment.server.LcdpEmcPaymentService.selectSearchablePagination'
					HTTP(`/secure/core/module/lcdp/resources/action/call-script`,{
						p : {
							f : {
								keyword_filter : JSON.stringify({
									keyword : keyword,
									filter : [ {
										filterColumn : 'paymentno',
									}, {
										filterColumn : 'paymentname',
									}, {
										filterColumn : 'paybank',
									}, {
										filterColumn : 'payitem',
									}, {
										filterColumn : 'payamount',
									}, {
										filterColumn : 'remark',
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
			toPage : function (url){
				uni.navigateTo({
					url : url 
				})
			},
		}
	}
</script>

<style>

</style>
