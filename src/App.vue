<script setup>
import { ref } from 'vue'

const username = ref('')
const password = ref('')

const message = ref('')

async function login() {
  if (!username.value || !password.value) {
    message.value = '请输入用户名和密码'
    return
  }

  try {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        username: username.value,
        password: password.value
      })
    })

    const result = await response.json()

    if (!response.ok) {
      message.value = result.message || '登录失败'
      return
    }

    message.value = '登录请求成功！'
    console.log('后端返回数据：', result)

    // 根据后端实际返回结构保存 Token
    localStorage.setItem('token', result.data.token)

  } catch (error) {
    message.value = '服务器连接失败'
    console.error(error)
  }
}
</script>

<template>
  <div class="login-container">
    <div class="login-box">
      <h2>用户登录</h2>

      <form @submit.prevent="login">
        <div class="form-item">
          <label>用户名</label>
          <input
            v-model="username"
            type="text"
            placeholder="请输入用户名"
          />
        </div>

        <div class="form-item">
          <label>密码</label>
          <input
            v-model="password"
            type="password"
            placeholder="请输入密码"
          />
        </div>

        <button type="submit">登录</button>
      </form>

      <p>{{ message }}</p>
    </div>
  </div>
</template>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.login-box {
  width: 300px;
  padding: 30px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.form-item {
  margin-bottom: 15px;
}

.form-item label {
  display: block;
  margin-bottom: 5px;
}

.form-item input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

button {
  width: 100%;
  padding: 10px;
  cursor: pointer;
}

p {
  color: #e44;
}
</style>
