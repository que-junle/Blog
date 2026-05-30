<template>
  <div class="main-content" style="font-family:'思源黑',serif">
    <div style="display: flex; grid-gap: 10px ;align-items: flex-start;">

      <div style="width: 150px;" class="card">
        <div class="category-item" :class="{ 'category-item-active': item.name === current }" v-for="item in categoryList"
          :key="item.id" @click="selectCategory(item.name)">{{ item.name }}</div>
      </div>

      <div style="flex: 1;" class="card">
        <div class="blog-box" v-for="item in tableData" :key="item.id" v-if="total > 0">
          <div style="flex:1;width: 0;">
            <a :href="'/front/blogDetail?blogId=' + item.id" target="_blank"><div class="blog-title">{{ item.title }}</div></a>
            <div class="line1" style="color: #666;margin-bottom: 10px;font-size: 13px;">{{ item.descr }}</div>
            <div style="display: flex; font-size: 13px;">
              <div style="flex:1">
                <span style="color: #666; margin-right: 20px;"><i class="el-icon-user">{{ item.userName }}</i></span>
                <span style="color: #666; margin-right: 20px;"><i class="el-icon-browse">{{ item.readCount }}</i></span>
                <span style="color: #666;"><i class="el-icon-good">{{ item.likesCount }}</i></span>
              </div>
              <div style="width: fit-content;">
                <el-tag v-for="item in JSON.parse(item.tags || '[]')" :key="item" type="primary" style="margin-right: 5px">{{ item }}</el-tag>
              </div>
            </div>
          </div>
          <div style="width: 100px;">
            <img :src="item.cover" alt="" style="width: 100%; border-radius:5px ;height: 80px; ">
          </div>
        </div>

        <div v-if="total === 0" style="padding: 20px 0;text-align: center; font-size: 16px;color: #666;">暂无数据</div>

        <div style="margin-top:10px ;" v-if="total">
          <el-pagination background @current-change="handleCurrentChange" :current-page="pageNum"
            :page-sizes="[5, 10, 20]" :page-size="pageSize" layout="total, prev, pager, next" :total="total">
          </el-pagination>
        </div>
      </div>



      <div style="width: 260px; ">
        <div class="card" style="margin-bottom: 10px">
          <div style="font-size: 20px; font-weight: bold;margin-bottom: 10px">欢迎您!😊</div>
          <a href="/front/person"><div style="color: #666666">记得写下博客记录美好的一天</div></a>
        </div>

        <div class="card" style="margin-bottom: 10px">
          <div style="display: flex; align-items: center; padding-bottom: 10px; border-bottom: 1px solid #ddd">
            <div style="font-size: 20px; flex: 1">文章榜单</div>
            <div style="font-size: 12px; color: #666; cursor: pointer;" @click="refreshTop"><i class="el-icon-refresh"></i> 换一换</div>
          </div>
          <div>
            <div v-for="item in showList" :key="item.id" style="margin: 15px 0" class="line1">
              <a :href="'/front/blogDetail?blogId=' + item.id" target="_blank">
                <span style="width: 18px; display: inline-block; text-align: right; margin-right: 10px">
                  <span style="color: orangered" v-if="item.index === 1">{{ item.index }}</span>
                  <span style="color: goldenrod" v-else-if="item.index === 2">{{ item.index }}</span>
                  <span style="color: dodgerblue" v-else-if="item.index === 3">{{ item.index }}</span>
                  <span style="color: #666" v-else>{{ item.index }}</span>
                </span>
                <span style="color: #666;">{{ item.title }}</span>
              </a>
            </div>
          </div>
        </div>

        <div style="margin-bottom: 10px">
          <div v-for="item in topActivityList" :key="item.id" style="margin-bottom: 10px">
            <a :href="'/front/activityDetail?activityId=' + item.id" target="_blank"><img :src="item.cover" alt="" style="width: 100%; border-radius: 5px"></a>
          </div>
          xxx
        </div>

      </div>

    </div>
  </div>
</template>

<script>


import BlogList from "@/components/BlogList";
export default {
  components: {
    BlogList,
  },
  data() {
    return {
      current: '全部博客', //当前选中的分类名称
      categoryList: [],
      tableData: [],  // 所有的数据
      pageNum: 1,   // 当前的页码
      pageSize: 10,  // 每页显示的个数
      total: 0,
      topList: [],
      showList: [],
      lastIndex: 0,
      topActivityList: []
    }
  },
  mounted() {
    this.load()

    this.loadBlogs(1)

    this.refreshTop()

    this.loadTopActivity()
  },
  // methods：本页面所有的点击事件或者其他函数定义区
  methods: {
    loadTopActivity() {
      this.$request.get('/activity/selectTop').then(res => {
        this.topActivityList = res.data || []
      })
    },
    refreshTop(){
      this.$request.get('/blog/selectTop').then(res => {
        this.topList = res.data || []
        let i = 1
        this.topList.forEach(item => item.index = i++)

        // 0  5  0
        if (this.lastIndex === 20) {
          this.lastIndex = 0
        }
        this.showList = this.topList.slice(this.lastIndex, this.lastIndex+5)  // 0-5   5- 10  // 0-5
        this.lastIndex += 5  // 5  10  5
      })

    },
    selectCategory(categoryName) {
      this.current = categoryName

      this.loadBlogs(1)
    },
    load() {
      // 请求博客分类的数据
      this.$request.get('/category/selectAll').then(res => {
        this.categoryList = res.data || []
        this.categoryList.unshift({ name: '全部博客' })
      })
    },
    loadBlogs(pageNum) {
      if (pageNum) this.pageNum = pageNum
      this.$request.get('/blog/selectPage', {
        params: {
          pageNum: this.pageNum,
          pageSize: this.pageSize,
          categoryName: this.current === '全部博客' ? null : this.current,
        }
      }).then(res => {
        this.tableData = res.data?.list
        this.total = res.data?.total
      })
    },
    handleCurrentChange(pageNum) {
      this.load(pageNum)
    },
  }
}
</script>
<style>
.category-item {
  text-align: center;
  padding: 10px 0;
  font-size: 16px;
  cursor: pointer;
}

.category-item-active {
  background-color: #1890ff;
  color: #f9f4dc;
  border-radius: 5px;
}


.blog-box {
  display: flex;
  grid-gap: 10px;
  padding: 15px 0;
  border-bottom: 1px solid #ddd;
}
.blog-box:first-child{
  padding-top: 0;
}
.blog-title{
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 10px;
  cursor: pointer;
}
.blog-title:hover {
  color: #2a60c9;
}
a {
  color: rgba(14, 13, 13, 0.96);
}
</style>
