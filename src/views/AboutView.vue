<template>
  <div class="about-guide-page">
    <!-- 顶部导航 -->
    <van-nav-bar title="关于与使用" left-arrow @click-left="goBack" fixed />

    <div class="content">
      <!-- 应用信息 -->
      <div class="card app-card">
        <div class="app-header">
          <div class="app-icon">🎓</div>
          <div>
            <h1 class="app-name">学生信息助手</h1>
            <p class="app-version">v1.3.1</p>
          </div>
        </div>
      </div>

      <!-- 项目简介 -->
      <div class="card intro-card">
        <h2 class="section-title">📖 项目简介</h2>
        <p class="intro-text">
          「学生信息助手」是一款轻量级的个人学业信息管理工具，专为在校学生或毕业生设计。支持记录学籍、学历、学位等关键信息，并可在多设备间通过手动同步（如截图或笔记）进行备份。
        </p>
      </div>

      <!-- 可折叠内容 -->
      <van-collapse v-model="activeName" accordion>
        <!-- 使用说明 -->
        <van-collapse-item name="usage" title="🚀 使用说明">
          <div class="steps">
            <div class="step" v-for="(step, i) in steps" :key="i">
              <span class="step-num">{{ i + 1 }}</span>
              <span class="step-text">{{ step }}</span>
            </div>
          </div>
        </van-collapse-item>

        <!-- 注意事项 -->
        <van-collapse-item name="notes" title="⚠️ 注意事项">
          <ul class="note-list">
            <li>数据通过 <code>localStorage</code> 保存，刷新页面不会丢失。</li>
            <li>请勿在公共或共享设备上使用，避免他人查看您的信息。</li>
            <li>
              不同部署站点（Netlify / Vercel / Cloudflare
              Pages）数据<strong>不互通</strong>，建议固定使用一个域名。
            </li>
            <li>如需清除所有数据，请在浏览器中手动清除该站点的本地存储。</li>
            <li>
              <strong>访问限制说明</strong>：
              <ul class="sub-list">
                <li><strong>Netlify</strong>：有流量配额限制，高峰期可能无法访问；</li>
                <li>
                  <strong>Vercel</strong
                  >：因网络策略限制，<strong>无法正常加载新闻</strong>，且国内访问可能不稳定；
                </li>
                <li><strong>Cloudflare Pages</strong>：国内访问更稳定，推荐优先使用。</li>
              </ul>
            </li>
          </ul>
        </van-collapse-item>

        <!-- 常见问题 -->
        <van-collapse-item name="faq" title="❓ 常见问题">
          <van-cell v-for="(faq, i) in faqs" :key="i" :title="faq.q" :value="faq.a" />
        </van-collapse-item>

        <!-- 当前站点 -->
        <van-collapse-item name="sites" title="🌐 当前可用站点">
          <div class="domain-grid">
            <a
              v-for="site in sites"
              :key="site.url"
              :href="site.url.trim()"
              target="_blank"
              class="domain-card"
            >
              {{ site.name }}
              <van-icon name="arrow" size="14" class="domain-arrow" />
            </a>
          </div>
        </van-collapse-item>

        <!-- 更新日志 -->
        <van-collapse-item name="changelog" title="📈 最近更新">
          <div class="log-entry" v-for="log in recentLogs" :key="log.version">
            <div class="log-header">
              <span class="log-version">v{{ log.version }}</span>
              <span class="log-date">{{ formatDate(log.date) }}</span>
            </div>
            <ul class="log-list">
              <li v-for="(item, idx) in log.changes" :key="idx">
                <van-tag :type="getTagType(item.type)" size="mini" round>
                  {{ getTagText(item.type) }}
                </van-tag>
                {{ item.desc }}
              </li>
            </ul>
          </div>
        </van-collapse-item>
      </van-collapse>

      <!-- 联系开发者 -->
      <div class="card contact-card">
        <p class="contact-title">联系开发者</p>
        <p class="developer-name">煜</p>
        <div class="contact-info">
          <div class="contact-item" @click="copyQQ">
            <van-icon name="qq" color="#12b7f5" size="18" />
            <span>2521150881</span>
            <span class="copy-hint">（点击复制）</span>
          </div>
          <div class="contact-item" @click="sendEmail">
            <van-icon name="envelop-o" color="#ea4335" size="18" />
            <span>tg2521150881@gmail.com</span>
          </div>
        </div>
      </div>

      <!-- 赞助作者 -->
      <div class="card sponsor-card">
        <h2 class="section-title">☕ 赞助作者</h2>
        <p class="sponsor-text">如果这个工具对您有帮助，欢迎请作者喝杯咖啡，支持持续更新！</p>
        <div class="sponsor-images">
          <div
            class="sponsor-item"
            v-for="(img, index) in sponsorImages"
            :key="index"
            @click="previewImage(index)"
          >
            <!-- 如果图片放在 public 目录下，使用 /1.png；如果放在 src/assets 下，请使用 @/assets/1.png -->
            <img :src="img" alt="赞助二维码" class="sponsor-img" />
            <span class="sponsor-label">{{ index === 0 ? '微信' : '支付宝' }}</span>
          </div>
        </div>
      </div>

      <div class="footer">© {{ new Date().getFullYear() }} 学生信息助手</div>
    </div>

    <!-- 自定义轻量级图片预览遮罩层 -->
    <div v-if="showPreview" class="image-preview-overlay" @click="showPreview = false">
      <van-icon name="cross" class="preview-close" />
      <!-- @click.stop 阻止点击图片时触发遮罩层的关闭事件 -->
      <img :src="currentImage" class="preview-image" @click.stop />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { showToast } from 'vant'

const router = useRouter()
const activeName = ref('usage')

// 图片预览相关状态
const showPreview = ref(false)
const currentImage = ref('')

const goBack = () => {
  if (window.history.length > 1) {
    router.go(-1)
  } else {
    router.push('/')
  }
}

// 站点列表
const sites = [
  { name: 'Netlify 部署', url: 'https://xuexin.netlify.app/' },
  { name: 'Vercel 部署', url: 'https://xuexin-dusky.vercel.app/' },
  { name: 'Cloudflare Pages', url: 'https://xuexin.pages.dev/#/' },
]

// 使用步骤
const steps = [
  '在「我的」页面点击头像，编辑个人信息或上传头像',
  '在「我的」→“退出登录”区域，编辑教育相关信息',
  '填写完成后点击“保存”，数据将自动存入浏览器',
  '下次访问同一域名时，信息会自动加载',
]

// 常见问题
const faqs = [
  {
    q: '数据会上传到服务器吗？',
    a: '不会。所有数据仅保存在您当前浏览器的 localStorage 中，完全本地化。',
  },
  { q: '换域名后数据还在吗？', a: '不在。不同域名被视为不同站点，浏览器数据隔离，无法共享。' },
  { q: '如何清除所有信息？', a: '在浏览器设置中清除该站点的 Cookie 与本地存储即可。' },
  { q: '支持手机使用吗？', a: '支持！页面已适配移动端，可在手机浏览器中正常使用。' },
]

// 更新日志
const recentLogs = [
  {
    version: '1.3.1',
    date: '2026-09-15',
    changes: [
      { type: 'feature', desc: '修改bug' },
      { type: 'improvement', desc: '优化表单编辑' },
    ],
  },
  {
    version: '1.3.0',
    date: '2025-10-25',
    changes: [
      { type: 'feature', desc: '补充学籍、学历、学位等剩余页面' },
      { type: 'perf', desc: '优化页面加载性能，提升响应速度' },
      { type: 'improvement', desc: '完善表单修改时的排序逻辑与冲突处理' },
    ],
  },
  {
    version: '1.2.0',
    date: '2025-10-24',
    changes: [
      { type: 'feature', desc: '新增信息修改功能入口' },
      { type: 'improvement', desc: '优化表单编辑体验与数据同步机制' },
    ],
  },
]

// 赞助图片列表 (请根据实际路径调整)
const sponsorImages = ['/1.png', '/2.png']

// 工具函数
const formatDate = (dateStr) => {
  const d = new Date(dateStr)
  return `${d.getMonth() + 1}月${d.getDate()}日`
}

const getTagText = (type) => {
  const map = { feature: '新增', improvement: '优化', fix: '修复', perf: '性能' }
  return map[type] || '更新'
}

const getTagType = (type) => {
  const map = { feature: 'success', improvement: 'primary', fix: 'danger', perf: 'warning' }
  return map[type] || 'default'
}

// 交互函数
const copyQQ = () => {
  const qq = '2521150881'
  navigator.clipboard
    .writeText(qq)
    .then(() => {
      showToast('QQ号已复制到剪贴板')
    })
    .catch(() => {
      // 降级兼容处理
      const textarea = document.createElement('textarea')
      textarea.value = qq
      document.body.appendChild(textarea)
      textarea.select()
      document.execCommand('copy')
      document.body.removeChild(textarea)
      showToast('QQ号已复制到剪贴板')
    })
}

const sendEmail = () => {
  window.location.href = `mailto:tg2521150881@gmail.com?subject=学生信息助手反馈`
}

// 自定义图片预览逻辑（替代 Vant ImagePreview，避免按需引入报错）
const previewImage = (index) => {
  currentImage.value = sponsorImages[index]
  showPreview.value = true
}
</script>

<style scoped>
.about-guide-page {
  padding-top: 46px;
  min-height: 100vh;
  background: linear-gradient(135deg, #f0f9ff 0%, #f8fafc 100%);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
}

.content {
  padding: 16px;
}

.card {
  background: white;
  border-radius: 18px;
  padding: 22px;
  margin-bottom: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}

.card:hover {
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.06);
  transform: translateY(-2px);
}

.app-card {
  text-align: center;
  padding: 24px;
}

.app-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.app-icon {
  font-size: 40px;
  color: #3b82f6;
}

.app-name {
  font-size: 22px;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.app-version {
  font-size: 14px;
  color: #64748b;
}

.section-title {
  font-size: 17px;
  font-weight: 600;
  color: #0f172a;
  margin: 0 0 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.intro-text {
  font-size: 15px;
  color: #334155;
  line-height: 1.6;
  margin: 0;
}

/* 步骤 */
.steps {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.step {
  display: flex;
  align-items: flex-start;
  gap: 14px;
}

.step-num {
  flex: 0 0 26px;
  height: 26px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #dbeafe;
  color: #1d4ed8;
  border-radius: 50%;
  font-weight: bold;
  font-size: 14px;
  flex-shrink: 0;
}

.step-text {
  flex: 1;
  font-size: 15px;
  color: #334155;
  line-height: 1.5;
}

/* 注意事项 */
.note-list {
  padding-left: 22px;
  margin: 0;
  font-size: 15px;
  color: #334155;
  line-height: 1.7;
}

.note-list li {
  margin-bottom: 10px;
}

.sub-list {
  margin-top: 10px;
  padding-left: 20px;
  font-size: 14px;
  color: #64748b;
}

.sub-list li {
  margin-bottom: 8px;
}

code {
  background: #f1f5f9;
  padding: 2px 6px;
  border-radius: 5px;
  font-size: 13px;
  font-family: monospace;
}

/* 站点卡片 */
.domain-grid {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.domain-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 18px;
  background: #f8fafc;
  border-radius: 14px;
  text-decoration: none;
  color: #0f172a;
  font-size: 15px;
  transition:
    background 0.2s,
    transform 0.2s;
}

.domain-card:hover {
  background: #eef2ff;
  transform: translateX(4px);
}

.domain-arrow {
  color: #94a3b8;
  transition: transform 0.2s;
}

.domain-card:hover .domain-arrow {
  transform: translateX(4px);
}

/* 更新日志 */
.log-entry {
  margin-bottom: 22px;
}

.log-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 15px;
  color: #0f172a;
}

.log-version {
  font-weight: 600;
}

.log-date {
  color: #94a3b8;
}

.log-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.log-list li {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 8px 0;
  font-size: 15px;
  color: #334155;
  line-height: 1.5;
}

.log-list li .van-tag {
  margin-top: 2px;
  flex-shrink: 0;
}

/* 联系开发者 */
.contact-card {
  margin-top: 16px;
  text-align: center;
  user-select: none;
}

.contact-title {
  font-size: 14px;
  color: #94a3b8;
  margin: 0 0 4px;
}

.developer-name {
  font-size: 20px;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 16px;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.contact-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 15px;
  color: #334155;
  cursor: pointer;
  padding: 12px;
  border-radius: 12px;
  background: #f8fafc;
  transition:
    background 0.2s,
    transform 0.1s;
}

.contact-item:active {
  background: #e2e8f0;
  transform: scale(0.98);
}

.copy-hint {
  font-size: 12px;
  color: #94a3b8;
  margin-left: 4px;
}

/* 赞助作者 */
.sponsor-card {
  text-align: center;
}

.sponsor-text {
  font-size: 14px;
  color: #64748b;
  margin-bottom: 20px;
  line-height: 1.5;
}

.sponsor-images {
  display: flex;
  justify-content: center;
  gap: 24px;
  flex-wrap: wrap;
}

.sponsor-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  cursor: zoom-in;
}

.sponsor-img {
  width: 160px;
  height: 160px;
  object-fit: cover;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  background-color: #f8fafc;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}

.sponsor-img:hover {
  transform: scale(1.05);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.sponsor-label {
  font-size: 14px;
  font-weight: 600;
  color: #475569;
}

/* 自定义图片预览遮罩层样式 */
.image-preview-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.92);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: fadeIn 0.2s ease;
  backdrop-filter: blur(4px);
}

.preview-close {
  position: absolute;
  top: 20px;
  right: 20px;
  color: white;
  font-size: 28px;
  cursor: pointer;
  z-index: 10000;
  padding: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  transition: background 0.2s;
}

.preview-close:hover {
  background: rgba(255, 255, 255, 0.2);
}

.preview-image {
  max-width: 90vw;
  max-height: 85vh;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
  animation: zoomIn 0.2s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes zoomIn {
  from {
    transform: scale(0.9);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

/* 页脚 */
.footer {
  text-align: center;
  font-size: 13px;
  color: #94a3b8;
  margin-top: 28px;
  padding-top: 20px;
  border-top: 1px solid #e2e8f0;
}
</style>
