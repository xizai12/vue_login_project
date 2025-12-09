<template>
  <div class="home">
    <h1>欢迎来到Vue登录系统</h1>

    <!-- 条件渲染：根据登录状态显示不同内容 -->
    <div v-if="!isLogin" class="not-logged-in">
      <!-- 状态2：未登录时显示 -->
      <p>您尚未登录，请先登录</p>
      <el-button type="primary" @click="goToLogin">登录</el-button>
    </div>

    <div v-else class="logged-in">
      <!-- 状态1：已登录时显示 -->
      <p>欢迎回来！您已成功登录</p>
      <el-button type="danger" @click="handleLogout">退出登录</el-button>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'
import { useStore } from 'vuex'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

export default {
  name: 'Home',
  setup() {
    const store = useStore()
    const router = useRouter()

    const isLogin = computed(() => store.getters.isLogin)

    const goToLogin = () => {
      router.push('/login')
    }

    const handleLogout = () => {
      store.commit('logout')
      ElMessage.success('退出登录成功')
    }

    return {
      isLogin,
      goToLogin,
      handleLogout
    }
  }
}
</script>

<style scoped>
.home {
  padding: 40px 20px;
  text-align: center;
}

h1 {
  color: #409eff;
  margin-bottom: 40px;
}

.not-logged-in, .logged-in {
  max-width: 600px;
  margin: 0 auto;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
}

.not-logged-in {
  background-color: #fef0f0;
  border: 1px solid #fbc4c4;
}

.logged-in {
  background-color: #f0f9ff;
  border: 1px solid #c6f6d5;
}

p {
  font-size: 16px;
  margin-bottom: 20px;
}

.not-logged-in p {
  color: #f56c6c;
}

.logged-in p {
  color: #67c23a;
}
</style>