<template>
  <div style="padding: 20px; max-width: 800px; margin: 0 auto;">
    <h2>用户管理系统</h2>

    <!-- 添加用户表单 -->
    <el-form :model="newUser" label-width="80px" style="margin-bottom: 20px;">
      <el-row :gutter="20">
        <el-col :span="6">
          <el-form-item label="用户名">
            <el-input v-model="newUser.username" placeholder="请输入用户名"></el-input>
          </el-form-item>
        </el-col>
        <el-col :span="6">
          <el-form-item label="密码">
            <el-input v-model="newUser.password" type="password" placeholder="请输入密码"></el-input>
          </el-form-item>
        </el-col>
        <el-col :span="6">
          <el-form-item label="年龄">
            <el-input v-model.number="newUser.age" type="number" placeholder="请输入年龄"></el-input>
          </el-form-item>
        </el-col>
        <el-col :span="6" style="margin-top: 24px;">
          <el-button type="primary" @click="addUser">添加用户</el-button>
        </el-col>
      </el-row>
    </el-form>

    <!-- 用户列表 -->
    <el-table :data="userList" border style="width: 100%;" stripe>
      <el-table-column prop="id" label="ID" align="center"></el-table-column>
      <el-table-column prop="username" label="用户名" align="center"></el-table-column>
      <el-table-column prop="password" label="密码" align="center"></el-table-column>
      <el-table-column prop="age" label="年龄" align="center"></el-table-column>
      <el-table-column label="操作" align="center">
        <template #default="scope">
          <el-button type="danger" size="small" @click="deleteUser(scope.row.id)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

// 后端接口地址
const baseUrl = 'http://localhost:8080/api/users'

// 用户列表
const userList = ref([])
// 新增用户信息
const newUser = ref({
  username: '',
  password: '',
  age: ''
})

// 页面加载时查询所有用户
onMounted(() => {
  getAllUsers()
})

// 查询所有用户
const getAllUsers = async () => {
  try {
    const res = await axios.get(baseUrl)
    userList.value = res.data
  } catch (err) {
    console.error('查询用户失败：', err)
    alert('查询用户失败，请检查后端是否启动！')
  }
}

// 添加用户
const addUser = async () => {
  if (!newUser.value.username) {
    alert('用户名不能为空！')
    return
  }
  try {
    await axios.post(baseUrl, newUser.value)
    // 重置表单
    newUser.value = { username: '', password: '', age: '' }
    // 重新查询列表
    getAllUsers()
    alert('用户添加成功！')
  } catch (err) {
    console.error('添加用户失败：', err)
    alert('添加用户失败！')
  }
}

// 删除用户
const deleteUser = async (id) => {
  if (!confirm('确定要删除这个用户吗？')) {
    return
  }
  try {
    await axios.delete(`${baseUrl}/${id}`)
    // 重新查询列表
    getAllUsers()
    alert('用户删除成功！')
  } catch (err) {
    console.error('删除用户失败：', err)
    alert('删除用户失败！')
  }
}
</script>

<style scoped>
h2 {
  text-align: center;
  margin-bottom: 30px;
  color: #303133;
}
</style>