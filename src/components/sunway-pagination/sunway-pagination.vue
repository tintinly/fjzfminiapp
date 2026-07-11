<template>
	<view>
		<view style="display: flex; margin-top: 20rpx;  justify-content: center;">
			<view class="pageUpBtn" v-if="curPageNum > 1" @click="pageChangeClick('previous', curPageNum)">上一页</view>
			<view v-if="totalNum !== '0'"
				style="font-size: 15px; margin-top: 8rpx; margin-left: 8rpx; margin-right: 8rpx; text-align: center;">
				{{'第 ' + (curPageNum) + ' / ' + (Math.ceil(totalNum/pageCount)) + ' 页' + '&nbsp;&nbsp;  共 ' + totalNum + ' 条数据' }}
			</view>

			<view class="pageUpBtn" v-if="curPageNum < (Math.ceil(totalNum/pageCount))" @click="pageChangeClick('next', curPageNum)" >下一页</view>
		</view>
	</view>
</template>

<script>
	export default {
		props: {

			//  分页单页数据数量
			pageCount: {
				type: [Number, String],
				default: 5
			},
			// 数据总数
			totalNum: {

				type: [Number, String],
				default: 0
			},
			// 当前页码
			curPageNum: {

				type: [Number, String],
				default: 1
			}


		},
		data() {
			
			return{
				
			}
		},
		methods: {

			pageChangeClick(tag, curPageNum) {

				this.$emit('pageClick', tag, curPageNum)

			},

		}
	}
</script>

<style scoped>
	.pageUpBtn {

		margin-left: 0rpx;
		background-color: white;
		border-radius: 10rpx;
		border-width: 2rpx;
		border-color: #999999;
		padding: 10rpx 15rpx;
		color: #333333;
		font-size: 20px;
	}
</style>