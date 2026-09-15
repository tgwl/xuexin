<template>
  <div class="education-page">
    <!-- 顶部导航栏 -->
    <van-nav-bar title="教育信息" left-arrow @click-left="goBack">
      <template #right>
        <van-icon name="question-o" size="20" @click="showHelpDialog" style="padding: 0 12px" />
      </template>
    </van-nav-bar>

    <!-- 空状态展示 -->
    <div v-if="list.length === 0" class="empty-container">
      <van-empty image="search" description="暂无学历或学籍信息">
        <van-button
          round
          type="primary"
          size="small"
          @click="openForm('xl')"
          style="margin-top: 16px"
        >
          添加第一条信息
        </van-button>
      </van-empty>
    </div>

    <!-- 列表展示 -->
    <div v-else class="draggable-list">
      <div
        v-for="(item, index) in list"
        :key="item.id"
        class="draggable-item"
        :class="{ 'is-dragging': isDragging && dragStartIndex === index }"
      >
        <van-swipe-cell :left-width="0" :right-width="130">
          <!-- 主内容区域（支持拖拽） -->
          <div
            class="education-card"
            :class="item.type === 'xl' ? 'border-xl' : 'border-xj'"
            @touchstart="handleLongPressStart($event, index)"
            @touchmove="handleTouchMove"
            @touchend="handleTouchEnd"
            @touchcancel="handleTouchCancel"
          >
            <div class="card-header">
              <span class="school-name">{{ item.schoolName }}</span>
              <van-tag :type="item.type === 'xl' ? 'primary' : 'success'" size="medium" round>
                {{ item.type === 'xl' ? '学历' : '学籍' }}
              </van-tag>
            </div>

            <div class="card-body">
              <div class="info-row">
                <van-icon name="graduation-cap" color="#969799" size="14" />
                <span class="info-text">{{ item.educationLevel }} · {{ item.major }}</span>
              </div>
              <div class="info-row">
                <van-icon name="clock-o" color="#969799" size="14" />
                <van-tag plain :type="item.type === 'xl' ? 'primary' : 'success'" size="small">
                  {{ item.studyForm }}
                </van-tag>
              </div>
            </div>

            <!-- 拖拽提示图标 (仅视觉) -->
            <div class="drag-hint">
              <van-icon name="apps-o" color="#dcdee0" size="18" />
            </div>
          </div>

          <!-- 右侧滑出按钮 -->
          <template #right>
            <div class="swipe-actions">
              <van-button square type="warning" class="action-btn" @click="quickEdit(index)">
                <van-icon name="edit" /> 修改
              </van-button>
              <van-button square type="danger" class="action-btn" @click="quickDelete(index)">
                <van-icon name="delete-o" /> 删除
              </van-button>
            </div>
          </template>
        </van-swipe-cell>
      </div>
    </div>

    <!-- 表单弹窗 -->
    <van-popup v-model:show="showForm" position="bottom" :style="{ height: '65%' }" round>
      <div class="popup-header">
        <span class="popup-title">{{
          editingIndex !== null ? '编辑教育信息' : '添加教育信息'
        }}</span>
        <van-icon name="cross" size="20" @click="showForm = false" />
      </div>

      <van-form @submit="onFormSubmit" class="popup-form">
        <van-cell-group inset>
          <van-field
            v-model="currentForm.schoolName"
            name="schoolName"
            label="学校名称"
            placeholder="请输入学校名称"
            left-icon="school-o"
            :rules="[{ required: true, message: '请输入学校名称' }]"
          />
          <van-field
            v-model="currentForm.educationLevel"
            name="educationLevel"
            label="学历层次"
            placeholder="例如：本科、专科、硕士"
            left-icon="medal-o"
            :rules="[{ required: true, message: '请输入学历层次' }]"
          />
          <van-field
            v-model="currentForm.major"
            name="major"
            label="专业"
            placeholder="请输入专业名称"
            left-icon="notes-o"
            :rules="[{ required: true, message: '请输入专业' }]"
          />
          <van-field
            v-model="currentForm.studyForm"
            name="studyForm"
            label="学习形式"
            placeholder="例如：普通全日制、成人教育"
            left-icon="clock-o"
            :rules="[{ required: true, message: '请输入学习形式' }]"
          />
        </van-cell-group>

        <div class="form-actions">
          <van-button
            v-if="editingIndex !== null"
            type="danger"
            plain
            @click="deleteItem(editingIndex)"
            class="action-btn-delete"
          >
            删除
          </van-button>
          <van-button
            block
            type="primary"
            native-type="submit"
            class="action-btn-submit"
            :class="{ 'full-width': editingIndex === null }"
          >
            {{ editingIndex !== null ? '保存修改' : '确认添加' }}
          </van-button>
        </div>
      </van-form>
    </van-popup>

    <!-- 底部加号按钮区域 -->
    <div class="add-buttons-container">
      <div class="add-buttons">
        <van-button
          round
          type="primary"
          icon="plus"
          size="large"
          @click="openForm('xl')"
          class="add-btn xl-btn"
        >
          添加学历
        </van-button>
        <van-button
          round
          type="success"
          icon="plus"
          size="large"
          @click="openForm('xj')"
          class="add-btn xj-btn"
        >
          添加学籍
        </van-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { showToast, showDialog } from 'vant'

// ===== 返回 =====
const goBack = () => {
  history.back()
}

// ===== 数据 =====
const list = ref([])

// 表单相关
const showForm = ref(false)
const editingIndex = ref(null)
const currentFormType = ref('xl')
const currentForm = reactive({
  schoolName: '',
  educationLevel: '',
  major: '',
  studyForm: '',
})

// ===== 拖拽与长按状态 =====
let isDragging = false
let dragStartIndex = null
let longPressTimer = null
const LONG_PRESS_DELAY = 500 // 优化：500ms 长按即可触发，3秒太长影响体验
let startX = 0
let startY = 0
const MOVE_THRESHOLD = 10

// ===== 左滑快捷操作 =====
const quickEdit = (index) => {
  editItem(index)
}

const quickDelete = (index) => {
  deleteItem(index)
}

// 显示操作指南
const showHelpDialog = () => {
  showDialog({
    title: '操作指南',
    message: `
      <div style="text-align: left; line-height: 1.8; font-size: 14px;">
        <p>👈 <strong>左滑</strong>列表项：显示修改与删除按钮</p>
        <p>✋ <strong>长按 0.5 秒后上下拖动</strong>：调整列表排序</p>
        <p>➕ 点击底部按钮：快速添加新学历或学籍信息</p>
      </div>
    `,
    confirmButtonText: '我知道了',
    confirmButtonColor: '#1989fa',
    closeOnPopstate: true,
    allowHtml: true,
  })
}

// ===== 事件处理器 =====
const handleLongPressStart = (e, index) => {
  // 如果正在左滑，不触发长按
  if (e.target.closest('.van-swipe-cell__right')) return

  const touch = e.touches[0]
  startX = touch.clientX
  startY = touch.clientY
  dragStartIndex = index

  longPressTimer = setTimeout(() => {
    if (!isDragging) {
      // 长按触发轻微震动反馈 (如果设备支持)
      if (navigator.vibrate) navigator.vibrate(50)
      isDragging = true
    }
    longPressTimer = null
  }, LONG_PRESS_DELAY)
}

const handleTouchMove = (e) => {
  if (!longPressTimer && !isDragging) return

  const touch = e.touches[0]
  const dx = Math.abs(touch.clientX - startX)
  const dy = Math.abs(touch.clientY - startY)

  if (isDragging) {
    e.preventDefault() // 阻止页面滚动
    return
  }

  // 仅当垂直移动为主且超过阈值时，才启动拖拽排序
  if (dy > dx && dy > MOVE_THRESHOLD) {
    if (longPressTimer) {
      clearTimeout(longPressTimer)
      longPressTimer = null
    }
    isDragging = true
    e.preventDefault()
  }
}

const handleTouchEnd = (e) => {
  if (longPressTimer) {
    clearTimeout(longPressTimer)
    longPressTimer = null
  }

  if (isDragging) {
    const clientY = e.changedTouches[0].clientY
    const items = document.querySelectorAll('.draggable-item')
    let dragEndIndex = dragStartIndex

    for (let i = 0; i < items.length; i++) {
      const rect = items[i].getBoundingClientRect()
      if (clientY < rect.top + rect.height / 2) {
        dragEndIndex = i
        break
      }
    }

    if (dragStartIndex !== dragEndIndex) {
      const newList = [...list.value]
      const movedItem = newList.splice(dragStartIndex, 1)[0]
      newList.splice(dragEndIndex, 0, movedItem)
      list.value = newList
      saveToStorage()
      showToast({ message: '排序已更新', icon: 'success' })
    }
    isDragging = false
  }
}

const handleTouchCancel = () => {
  if (longPressTimer) {
    clearTimeout(longPressTimer)
    longPressTimer = null
  }
  isDragging = false
}

// ===== 本地存储 =====
const loadFromStorage = () => {
  try {
    const xlList = JSON.parse(localStorage.getItem('xlList') || '[]')
    const xjList = JSON.parse(localStorage.getItem('xjList') || '[]')
    list.value = [...xlList, ...xjList]
  } catch (e) {
    console.error('读取本地数据失败', e)
    list.value = []
  }
}

const saveToStorage = () => {
  const xlList = list.value.filter((item) => item.type === 'xl')
  const xjList = list.value.filter((item) => item.type === 'xj')
  try {
    localStorage.setItem('xlList', JSON.stringify(xlList))
    localStorage.setItem('xjList', JSON.stringify(xjList))
  } catch (e) {
    console.error('保存失败', e)
  }
}

// ===== 表单逻辑 =====
const openForm = (type) => {
  editingIndex.value = null
  currentFormType.value = type
  Object.assign(currentForm, {
    schoolName: '',
    educationLevel: '',
    major: '',
    studyForm: '',
  })
  showForm.value = true
}

const editItem = (index) => {
  editingIndex.value = index
  const item = list.value[index]
  currentFormType.value = item.type
  Object.assign(currentForm, {
    schoolName: item.schoolName,
    educationLevel: item.educationLevel,
    major: item.major,
    studyForm: item.studyForm,
  })
  showForm.value = true
}

const onFormSubmit = () => {
  const { schoolName, educationLevel, major, studyForm } = currentForm
  if (!schoolName || !educationLevel || !major || !studyForm) {
    showToast({ message: '请填写完整信息', icon: 'warning' })
    return
  }

  if (editingIndex.value !== null) {
    list.value[editingIndex.value] = {
      ...list.value[editingIndex.value],
      schoolName,
      educationLevel,
      major,
      studyForm,
    }
    showToast({ message: '更新成功', icon: 'success' })
  } else {
    list.value.push({
      id: Date.now().toString(),
      type: currentFormType.value,
      schoolName,
      educationLevel,
      major,
      studyForm,
    })
    showToast({ message: '添加成功', icon: 'success' })
  }
  saveToStorage()
  showForm.value = false
}

const deleteItem = (index) => {
  showDialog({
    title: '确认删除',
    message: '删除后无法恢复，确定要删除该条教育信息吗？',
    confirmButtonColor: '#ee0a24',
  })
    .then(() => {
      list.value.splice(index, 1)
      showToast('已删除')
      saveToStorage()
      showForm.value = false
    })
    .catch(() => {})
}

// ===== 初始化 =====
onMounted(() => {
  loadFromStorage()
})
</script>

<style scoped>
.education-page {
  min-height: 100vh;
  background-color: #f7f8fa;
  padding-bottom: calc(80px + env(safe-area-inset-bottom));
}

/* 空状态 */
.empty-container {
  padding-top: 60px;
}

/* 列表区域 */
.draggable-list {
  padding: 12px 16px;
}

.draggable-item {
  margin-bottom: 12px;
  transition: all 0.2s ease;
}

/* 拖拽中的视觉反馈 */
.draggable-item.is-dragging {
  transform: scale(1.02);
  opacity: 0.9;
  z-index: 100;
}

.draggable-item.is-dragging .education-card {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.education-card {
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  position: relative;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border-left: 4px solid transparent;
  transition: box-shadow 0.2s ease;
}

.education-card.border-xl {
  border-left-color: #1989fa;
}

.education-card.border-xj {
  border-left-color: #07c160;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.school-name {
  font-size: 16px;
  font-weight: 600;
  color: #323233;
  flex: 1;
  margin-right: 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.info-row {
  display: flex;
  align-items: center;
  gap: 6px;
}

.info-text {
  font-size: 14px;
  color: #646566;
}

.drag-hint {
  position: absolute;
  right: 12px;
  bottom: 12px;
  opacity: 0.5;
}

/* 左滑按钮 */
.swipe-actions {
  display: flex;
  height: 100%;
}

.action-btn {
  width: 65px;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  font-size: 13px;
  border-radius: 0;
}

/* 底部操作栏 */
.add-buttons-container {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  padding: 12px 16px;
  padding-bottom: calc(12px + env(safe-area-inset-bottom));
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.05);
  z-index: 100;
}

.add-buttons {
  display: flex;
  gap: 12px;
  max-width: 600px;
  margin: 0 auto;
}

.add-btn {
  flex: 1;
  font-weight: 500;
  height: 44px;
  font-size: 15px;
}

.xl-btn {
  background: linear-gradient(135deg, #1989fa 0%, #0e6fd6 100%);
  border: none;
}

.xj-btn {
  background: linear-gradient(135deg, #07c160 0%, #05a04e 100%);
  border: none;
}

/* 弹窗样式 */
.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #ebedf0;
}

.popup-title {
  font-size: 17px;
  font-weight: 600;
  color: #323233;
}

.popup-form {
  padding: 16px;
}

.form-actions {
  display: flex;
  gap: 12px;
  margin-top: 24px;
  padding: 0 4px;
}

.action-btn-delete {
  width: 100px;
  height: 44px;
}

.action-btn-submit {
  flex: 1;
  height: 44px;
  font-size: 16px;
  font-weight: 500;
}

.action-btn-submit.full-width {
  width: 100%;
}
</style>
