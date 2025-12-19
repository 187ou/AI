<template>
  <a-layout-header class="header-container">
    <a-row :wrap="false" align="middle" class="header-content">
      <!-- 左侧：Logo和标题 -->
      <a-col :flex="isMobile ? '80px' : '200px'" class="logo-col">
        <RouterLink to="/" class="logo-container">
          <img class="logo-img" src="../assets/logo.png" alt="Logo" />
          <h1 class="site-title" v-show="!isMobile">应用生成</h1>
        </RouterLink>
      </a-col>

      <!-- 中间：导航菜单 -->
      <a-col flex="auto" class="menu-col">
        <a-menu
          v-model:selectedKeys="selectedKeys"
          mode="horizontal"
          :items="menuItems"
          @click="handleMenuClick"
          class="main-menu"
        />
      </a-col>

      <!-- 右侧：用户操作区域 -->
      <a-col class="user-col">
        <div class="user-actions">
          <!-- 已登录状态 -->
          <a-dropdown v-if="loginUserStore.loginUser.id">
            <a-space size="middle" class="user-info">
              <a-avatar :src="loginUserStore.loginUser.userAvatar" size="small" />
              <span class="user-name">{{ loginUserStore.loginUser.userName ?? '无名' }}</span>
            </a-space>
            <template #overlay>
              <a-menu>
                <a-menu-item @click="doLogout">
                  <LogoutOutlined />
                  <span>退出登录</span>
                </a-menu-item>
              </a-menu>
            </template>
          </a-dropdown>

          <!-- 未登录状态 -->
          <a-button type="primary" href="/user/login" v-else size="middle">登录</a-button>
        </div>
      </a-col>
    </a-row>
  </a-layout-header>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted, h } from 'vue'
import { useRouter } from 'vue-router'
import type { MenuProps } from 'ant-design-vue'
import { message } from 'ant-design-vue'
import { useLoginUserStore } from '@/stores/loginUser.ts'
import { userLogout } from '@/api/userController.ts'
// 导入图标组件
import { LogoutOutlined, HomeOutlined, UserOutlined, AppstoreOutlined } from '@ant-design/icons-vue'

// 初始化核心实例
const loginUserStore = useLoginUserStore()
const router = useRouter()

// 当前选中菜单
const selectedKeys = ref<string[]>(['/'])

// 响应式：判断是否为移动端（优化视觉适配）
const isMobile = ref(false)
const checkMobile = () => {
  isMobile.value = window.innerWidth < 768
}

// 监听路由变化，更新选中菜单
router.afterEach((to) => {
  selectedKeys.value = [to.path]
})

// 监听窗口大小变化（响应式处理）
onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
})
onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
})

// 原始菜单配置（精简冗余属性）
const originMenuItems: MenuProps['items'] = [
  {
    key: '/',
    icon: () => h(HomeOutlined),
    label: '主页',
  },
  {
    key: '/admin/userManage',
    icon: () => h(UserOutlined),
    label: '用户管理',
  },
  {
    key: '/admin/appManage',
    icon: () => h(AppstoreOutlined),
    label: '应用管理',
  },
]

// 过滤菜单：根据用户权限显示/隐藏管理员菜单
const menuItems = computed<MenuProps['items']>(() => {
  const { loginUser } = loginUserStore
  return originMenuItems.filter((item) => {
    if (item && item.key && item.key.toString().startsWith('/admin')) {
      return loginUser?.id && loginUser.userRole === 'admin'
    }
    return true
  })
})


// 处理菜单点击跳转
const handleMenuClick: MenuProps['onClick'] = (e) => {
  const key = e.key as string
  selectedKeys.value = [key]
  router.push(key)
}

// 退出登录（增加异常捕获，优化逻辑）
const doLogout = async () => {
  try {
    const res = await userLogout()
    if (res.data.code === 0) {
      loginUserStore.setLoginUser({ userName: '未登录' })
      message.success('退出登录成功')
      await router.push('/user/login')
    } else {
      message.error(`退出登录失败：${res.data.message}`)
    }
  } catch (error) {
    message.error('退出登录失败：网络异常，请稍后重试')
    console.error('退出登录异常：', error)
  }
}
</script>

<style scoped>
/* 核心容器：大气的布局基础 */
.header-container {
  background: #ffffff;
  padding: 0 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08); /* 增加阴影提升层次感 */
  position: sticky;
  top: 0;
  z-index: 100; /* 固定头部，防止被内容覆盖 */
}

.header-content {
  height: 64px; /* 统一头部高度，更协调 */
}

/* Logo区域：精简布局，优化间距 */
.logo-col {
  padding-right: 16px;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 12px; /* 统一间距单位，更规范 */
  text-decoration: none; /* 去掉链接下划线 */
  height: 100%;
}

.logo-img {
  height: 40px; /* 调整Logo大小，更精致 */
  width: 40px;
  object-fit: contain; /* 防止Logo变形 */
}

.site-title {
  margin: 0;
  font-size: 18px;
  color: #165dff; /* 改用Antd主色调，更统一 */
  font-weight: 600; /* 加粗标题，更醒目 */
}

/* 菜单区域：优化样式，去掉冗余边框 */
.menu-col {
  padding: 0 16px;
}

.main-menu {
  height: 100%;
}

/* 深度选择器覆盖Antd默认样式（去掉!important，更规范） */
:deep(.ant-menu-horizontal) {
  border-bottom: none;
  line-height: 64px; /* 与头部高度对齐 */
}

:deep(.ant-menu-item) {
  font-size: 14px;
  padding: 0 16px; /* 增加菜单项间距，更舒展 */
}

/* 用户区域：优化布局，提升交互感 */
.user-col {
  padding-left: 16px;
}

.user-actions {
  display: flex;
  align-items: center;
  height: 100%;
}

.user-info {
  cursor: pointer;
  transition: color 0.2s;
}

.user-info:hover {
  color: #165dff; /* 与主色调统一，提升交互反馈 */
}

.user-name {
  font-size: 14px;
}

/* 响应式适配：小屏幕下优化显示 */
@media (max-width: 768px) {
  .header-container {
    padding: 0 16px;
  }

  :deep(.ant-menu-item) {
    padding: 0 12px;
  }
}
</style>
