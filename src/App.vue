<template>
  <div class="app-container">
    <!-- Left Sidebar - AI Configuration & Favorites -->
    <aside class="left-sidebar">
      <div class="sidebar-logo">
        <div class="logo-icon">🎬</div>
        <div class="logo-text">
          <span class="logo-title gradient-text">脚本工作台</span>
          <span class="logo-subtitle">AI Video Script</span>
        </div>
      </div>

      <!-- AI Configuration -->
      <div class="sidebar-section" style="flex-shrink: 0;">
        <div class="section-header">
          <span class="section-icon">⚙️</span>
          <span class="section-title">AI 配置</span>
        </div>
        
        <div class="config-group">
          <label class="config-label">Base URL</label>
          <input 
            type="text" 
            v-model="config.baseUrl" 
            placeholder="https://api.openai.com/v1"
            class="config-input"
          />
        </div>
        
        <div class="config-group">
          <label class="config-label">API Key</label>
          <input 
            type="password" 
            v-model="config.apiKey" 
            placeholder="sk-xxxxxxxxxx"
            class="config-input"
          />
        </div>
        
        <div class="config-group">
          <label class="config-label">模型名称</label>
          <input 
            type="text" 
            v-model="config.model" 
            placeholder="gpt-3.5-turbo"
            class="config-input"
          />
        </div>

        <button class="save-config-btn" @click="saveConfig">
          <span>💾 保存配置</span>
          <span v-if="config.apiKey" class="config-status success">已配置</span>
          <span v-else class="config-status warning">未配置</span>
        </button>
      </div>

      <!-- Favorites -->
      <div class="sidebar-section" style="flex: 1; overflow: hidden; display: flex; flex-direction: column;">
        <div class="section-header">
          <span class="section-icon">❤️</span>
          <span class="section-title">收藏夹</span>
          <span class="section-count">{{ favorites.length }}</span>
        </div>
        
        <div 
          v-if="favorites.length === 0" 
          class="empty-collection"
        >
          <div class="empty-icon">📁</div>
          <p class="empty-text">暂无收藏</p>
          <p class="empty-hint">生成脚本后可收藏</p>
        </div>
        
        <div 
          v-else 
          class="favorites-list scrollbar-thin"
        >
          <div 
            v-for="(item, index) in favorites" 
            :key="index"
            class="favorite-item"
            @click="loadFavorite(item)"
          >
            <div class="favorite-preview">
              <div class="favorite-icon">❤️</div>
              <div class="favorite-info">
                <div class="favorite-theme">{{ item.input?.theme || item.title?.substring(0, 20) || '未知主题' }}</div>
                <div class="favorite-meta">
                  <span class="meta-tag">{{ platformNames[item.input?.platform] || '抖音' }}</span>
                  <span class="meta-tag">{{ styleNames[item.input?.style] || '专业' }}</span>
                </div>
              </div>
            </div>
            <button 
              class="remove-favorite-btn"
              @click.stop="removeFavorite(index)"
              title="移除收藏"
            >
              ✕
            </button>
          </div>
        </div>
      </div>
    </aside>

    <!-- Main Content Area -->
    <main class="main-content">
      <!-- Top Header -->
      <header class="main-header">
        <div class="header-left">
          <h1 class="header-title gradient-text">AI 短视频脚本工作台</h1>
          <p class="header-subtitle">输入主题和参数，让 AI 为您生成专业的短视频脚本</p>
        </div>
        <div class="header-right">
          <div class="header-stats">
            <div class="stat-badge">
              <span class="stat-icon">📄</span>
              <span class="stat-text">{{ generatedScripts.length }} 版本</span>
            </div>
            <div class="stat-badge">
              <span class="stat-icon">❤️</span>
              <span class="stat-text">{{ favorites.length }} 收藏</span>
            </div>
          </div>
        </div>
      </header>

      <!-- Main Grid Layout -->
      <div class="main-grid">
        <!-- Left Column - Input & Output -->
        <div class="center-column">
          <!-- Input Panel -->
          <div class="panel input-panel">
            <div class="panel-header">
              <div class="panel-title-group">
                <span class="panel-icon">✏️</span>
                <span class="panel-title">脚本参数</span>
              </div>
              <button 
                class="panel-action-btn outline"
                @click="clearInputs"
                :disabled="isGenerating"
              >
                清空
              </button>
            </div>

            <div class="input-form">
              <!-- Theme Input -->
              <div class="form-row full">
                <label class="form-label">
                  <span class="label-required">*</span>
                  <span>视频主题</span>
                </label>
                <div class="input-wrapper">
                  <textarea 
                    v-model="inputParams.theme" 
                    placeholder="例如：如何在30天内学会Python编程、新手如何开始理财、职场新人如何快速成长..."
                    :disabled="isGenerating"
                    rows="2"
                    class="theme-input"
                  ></textarea>
                </div>
              </div>

              <!-- Platform & Audience -->
              <div class="form-row two-col">
                <div class="form-group">
                  <label class="form-label">发布平台</label>
                  <TechSelect 
                    v-model="inputParams.platform"
                    :options="platformOptions"
                    placeholder="选择平台"
                    :disabled="isGenerating"
                  />
                </div>
                <div class="form-group">
                  <label class="form-label">目标受众</label>
                  <input 
                    type="text" 
                    v-model="inputParams.audience" 
                    placeholder="例如：编程初学者、职场新人"
                    :disabled="isGenerating"
                    class="text-input"
                  />
                </div>
              </div>

              <!-- Style & Duration -->
              <div class="form-row two-col">
                <div class="form-group">
                  <label class="form-label">视频风格</label>
                  <TechSelect 
                    v-model="inputParams.style"
                    :options="styleOptions"
                    placeholder="选择风格"
                    :disabled="isGenerating"
                  />
                </div>
                <div class="form-group">
                  <label class="form-label">视频时长</label>
                  <TechSelect 
                    v-model="inputParams.duration"
                    :options="durationOptions"
                    placeholder="选择时长"
                    :disabled="isGenerating"
                  />
                </div>
              </div>

              <!-- Generate Button -->
              <div class="generate-section">
                <button 
                  class="generate-btn"
                  @click="generateScript"
                  :disabled="isGenerating || !inputParams.theme"
                >
                  <span v-if="isGenerating" class="loading-state">
                    <span class="spinner"></span>
                    <span>AI 正在创作中...</span>
                  </span>
                  <span v-else class="normal-state">
                    <span class="btn-icon">✨</span>
                    <span>生成脚本</span>
                  </span>
                </button>
                
                <div v-if="!config.apiKey" class="api-warning">
                  <span class="warning-icon">⚠️</span>
                  <span>未配置API Key，将使用本地示例数据</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Output Panel -->
          <div class="panel output-panel" v-if="currentScript">
            <div class="panel-header sticky-header">
              <div class="panel-title-group">
                <span class="panel-icon">📄</span>
                <span class="panel-title">生成结果</span>
                <!-- Version Tabs -->
                <div v-if="generatedScripts.length > 1" class="version-tabs-mini">
                  <button 
                    v-for="(script, index) in generatedScripts" 
                    :key="index"
                    class="version-tab-mini"
                    :class="{ active: activeVersion === index }"
                    @click="selectVersion(index)"
                  >
                    V{{ index + 1 }}
                  </button>
                </div>
              </div>
              <div class="panel-actions">
                <button 
                  class="panel-action-btn"
                  :class="{ active: isCurrentFavorite }"
                  @click="toggleFavorite"
                  title="收藏"
                >
                  {{ isCurrentFavorite ? '❤️' : '🤍' }}
                </button>
                <button 
                  class="panel-action-btn"
                  @click="copyScript"
                  title="复制全部"
                >
                  📋
                </button>
                <button 
                  class="panel-action-btn"
                  @click="exportScript"
                  title="导出"
                >
                  📥
                </button>
                <button 
                  class="panel-action-btn secondary"
                  @click="regenerateScript"
                  :disabled="isGenerating"
                  title="重试"
                >
                  🔄
                </button>
              </div>
            </div>

            <div class="output-content scrollbar-thin">
              <!-- Title Section -->
              <div class="output-section">
                <div class="section-label">
                  <span class="label-icon">🏷️</span>
                  <span>标题</span>
                </div>
                <div class="content-card highlight">
                  <div class="card-header">
                    <span class="card-tag primary">主标题</span>
                    <button class="card-action-btn" @click="copyToClipboard(currentScript.title)">
                      📋
                    </button>
                  </div>
                  <div class="card-content large">{{ currentScript.title }}</div>
                  
                  <div v-if="currentScript.alternativeTitles?.length" class="alternatives">
                    <div class="alternatives-header">
                      <span>备选标题</span>
                    </div>
                    <div class="alternative-list">
                      <div 
                        v-for="(title, idx) in currentScript.alternativeTitles" 
                        :key="idx"
                        class="alternative-item"
                      >
                        <span class="bullet">•</span>
                        <span class="text">{{ title }}</span>
                        <button class="copy-mini" @click="copyToClipboard(title)">📋</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Hook Section -->
              <div class="output-section">
                <div class="section-label">
                  <span class="label-icon">⚡</span>
                  <span>爆点开头</span>
                  <span class="label-badge">黄金3秒</span>
                </div>
                <div class="content-card accent">
                  <div class="card-header">
                    <span class="card-tag accent">开场钩子</span>
                    <button class="card-action-btn" @click="copyToClipboard(currentScript.hook)">
                      📋
                    </button>
                  </div>
                  <div class="card-content quote">{{ currentScript.hook }}</div>
                </div>
              </div>

              <!-- Storyboard Section -->
              <div class="output-section">
                <div class="section-label">
                  <span class="label-icon">🎬</span>
                  <span>分镜脚本</span>
                  <span class="label-count">{{ currentScript.storyboard?.length || 0 }} 个镜头</span>
                </div>
                <div class="storyboard-list">
                  <div 
                    v-for="(shot, idx) in currentScript.storyboard" 
                    :key="idx"
                    class="storyboard-item"
                  >
                    <div class="shot-header">
                      <div class="shot-number">
                        <span class="num-circle">{{ idx + 1 }}</span>
                      </div>
                      <div class="shot-info">
                        <span class="shot-duration">{{ shot.duration }}</span>
                      </div>
                    </div>
                    <div class="shot-content">
                      <div class="shot-row">
                        <span class="shot-label">画面</span>
                        <span class="shot-text">{{ shot.visual }}</span>
                      </div>
                      <div v-if="shot.audio" class="shot-row audio">
                        <span class="shot-label">音效</span>
                        <span class="shot-text">{{ shot.audio }}</span>
                      </div>
                    </div>
                  </div>
                </div>
                <button class="section-action-btn" @click="copyStoryboard">
                  📋 复制全部分镜
                </button>
              </div>

              <!-- Voiceover Section -->
              <div class="output-section">
                <div class="section-label">
                  <span class="label-icon">🎙️</span>
                  <span>口播文案</span>
                  <span class="label-count">约 {{ currentScript.voiceover?.length || 0 }} 字</span>
                </div>
                <div class="content-card voiceover">
                  <div class="card-header">
                    <span class="card-tag blue">完整口播</span>
                    <button class="card-action-btn" @click="copyToClipboard(currentScript.voiceover)">
                      📋
                    </button>
                  </div>
                  <div class="card-content voiceover-text">{{ currentScript.voiceover }}</div>
                </div>
              </div>

              <!-- Cover Section -->
              <div class="output-section">
                <div class="section-label">
                  <span class="label-icon">🖼️</span>
                  <span>封面文案</span>
                </div>
                <div class="content-card">
                  <div class="cover-preview">
                    <div class="cover-main">
                      <span class="cover-title">{{ currentScript.coverTitle }}</span>
                      <span v-if="currentScript.coverSubtitle" class="cover-subtitle">{{ currentScript.coverSubtitle }}</span>
                    </div>
                    <button class="card-action-btn cover-copy" @click="copyToClipboard(currentScript.coverTitle + (currentScript.coverSubtitle ? '\n' + currentScript.coverSubtitle : ''))">
                      📋
                    </button>
                  </div>
                  
                  <div v-if="currentScript.coverTips?.length" class="cover-tips">
                    <div class="tips-header">设计建议</div>
                    <div class="tips-list">
                      <div v-for="(tip, idx) in currentScript.coverTips" :key="idx" class="tip-item">
                        <span class="tip-bullet">💡</span>
                        <span class="tip-text">{{ tip }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Hashtags Section -->
              <div v-if="currentScript.hashtags?.length" class="output-section">
                <div class="section-label">
                  <span class="label-icon">#️⃣</span>
                  <span>话题标签</span>
                </div>
                <div class="content-card">
                  <div class="hashtags-header">
                    <span>推荐标签</span>
                    <button class="card-action-btn" @click="copyHashtags">
                      📋 复制全部
                    </button>
                  </div>
                  <div class="hashtags-list">
                    <span 
                      v-for="(tag, idx) in currentScript.hashtags" 
                      :key="idx"
                      class="hashtag-tag"
                      @click="copyToClipboard(tag)"
                    >
                      {{ tag }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Empty Output State -->
          <div v-else class="panel empty-output">
            <div class="empty-state-content">
              <div class="empty-state-icon">🎬</div>
              <h3>开始生成脚本</h3>
              <p>输入主题和参数后点击「生成脚本」</p>
              <div class="quick-examples">
                <p>试试这些主题：</p>
                <div class="example-tags">
                  <span 
                    v-for="(example, idx) in quickExamples" 
                    :key="idx"
                    class="example-tag"
                    @click="inputParams.theme = example"
                  >
                    {{ example }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Column - Inspiration & Version Compare -->
        <div class="right-column">
          <!-- Quick Actions Panel -->
          <QuickActions 
            v-if="false"
            :hasScript="!!currentScript"
            :currentScript="currentScript"
            :isFavorite="isCurrentFavorite"
            :scripts="generatedScripts"
            :loading="isGenerating"
            :disabled="isGenerating"
            @generate="generateScript"
            @regenerate="regenerateScript"
            @toggleFavorite="toggleFavorite"
            @copyAll="copyScript"
            @export="exportScript"
            @copyTitle="copyToClipboard(currentScript?.title)"
            @copyHook="copyToClipboard(currentScript?.hook)"
            @copyStoryboard="copyStoryboard"
            @copyVoiceover="copyToClipboard(currentScript?.voiceover)"
            @copyCover="copyToClipboard(currentScript?.coverTitle + (currentScript?.coverSubtitle ? '\n' + currentScript.coverSubtitle : ''))"
            @copyHashtags="copyHashtags"
          />
          
          <!-- Inspiration Library -->
          <div class="panel inspiration-panel">
            <InspirationLibrary 
              @randomTheme="handleRandomTheme"
              @autoFill="handleAutoFill"
            />
          </div>

          <!-- Version Compare Panel -->
          <div class="panel version-panel" v-if="generatedScripts.length > 0">
            <VersionCompare 
              :scripts="generatedScripts"
              :activeIndex="activeVersion"
              :favorites="favorites"
              @selectVersion="selectVersion"
              @deleteVersion="removeVersion"
              @toggleFavorite="toggleFavoriteScript"
              @regenerate="handleRegenerateFromScript"
            />
          </div>
        </div>
      </div>
    </main>

    <!-- Toast Notifications -->
    <transition name="toast">
      <div 
        v-if="toast.show" 
        :class="['toast-notification', toast.type]"
      >
        <span class="toast-icon">
          {{ toast.type === 'success' ? '✓' : toast.type === 'error' ? '✕' : '⚠' }}
        </span>
        <span class="toast-message">{{ toast.message }}</span>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import TechSelect from './components/TechSelect.vue'
import InspirationLibrary from './components/InspirationLibrary.vue'
import VersionCompare from './components/VersionCompare.vue'
import QuickActions from './components/QuickActions.vue'

// Configuration
const config = ref({
  baseUrl: localStorage.getItem('ai_baseUrl') || 'https://api.openai.com/v1',
  apiKey: localStorage.getItem('ai_apiKey') || '',
  model: localStorage.getItem('ai_model') || 'gpt-3.5-turbo'
})

// Input parameters
const inputParams = ref({
  theme: '',
  platform: 'douyin',
  audience: '',
  style: 'professional',
  duration: '60s'
})

// Generated scripts
const generatedScripts = ref([])
const activeVersion = ref(0)
const isGenerating = ref(false)

// Favorites
const favorites = ref(JSON.parse(localStorage.getItem('script_favorites') || '[]'))

// Toast
const toast = ref({
  show: false,
  message: '',
  type: 'success'
})

// Select Options
const platformOptions = [
  { value: 'douyin', label: '抖音', icon: '🎵' },
  { value: 'kuaishou', label: '快手', icon: '🎬' },
  { value: 'xiaohongshu', label: '小红书', icon: '📖' },
  { value: 'bilibili', label: 'B站', icon: '📺' },
  { value: 'youtube', label: 'YouTube', icon: '▶️' }
]

const styleOptions = [
  { value: 'professional', label: '专业教程', icon: '📚' },
  { value: 'entertaining', label: '轻松搞笑', icon: '😂' },
  { value: 'emotional', label: '情感共鸣', icon: '❤️' },
  { value: 'informative', label: '科普知识', icon: '🔬' },
  { value: 'storytelling', label: '故事叙述', icon: '📖' }
]

const durationOptions = [
  { value: '15s', label: '15秒', icon: '⚡' },
  { value: '30s', label: '30秒', icon: '⏱️' },
  { value: '60s', label: '60秒', icon: '⏰' },
  { value: '90s', label: '90秒', icon: '🎯' },
  { value: '120s', label: '120秒', icon: '📹' }
]

// Platform & Style Names
const platformNames = {
  douyin: '抖音',
  kuaishou: '快手',
  xiaohongshu: '小红书',
  bilibili: 'B站',
  youtube: 'YouTube'
}

const styleNames = {
  professional: '专业',
  entertaining: '搞笑',
  emotional: '情感',
  informative: '科普',
  storytelling: '故事'
}

// Quick Examples
const quickExamples = [
  '如何在30天内学会Python编程',
  '月薪5k如何实现财务自由',
  '职场新人必备的10个沟通技巧',
  '新手如何从零开始学习摄影'
]

// Computed
const currentScript = computed(() => {
  if (generatedScripts.value.length > 0 && activeVersion.value < generatedScripts.value.length) {
    return generatedScripts.value[activeVersion.value]
  }
  return null
})

const isCurrentFavorite = computed(() => {
  if (!currentScript.value) return false
  return favorites.value.some(f => 
    JSON.stringify(f) === JSON.stringify(currentScript.value)
  )
})

// Sample fallback data
function generateSampleScript(input) {
  const theme = input.theme || '如何高效学习编程'
  const platform = platformNames[input.platform] || '抖音'
  const style = styleNames[input.style] || '专业'
  const duration = input.duration || '60s'
  
  return {
    title: `${theme}｜${duration}学会核心技巧【${style}】`,
    alternativeTitles: [
      `99%的人不知道的${theme.split('如何')[1] || '秘密'}`,
      `新手必看：${theme}的3个关键步骤`,
      `别再浪费时间了，${theme}其实很简单`
    ],
    hook: `你知道吗？90%的人在${theme.split('如何')[1] || '这件事'}上都走了弯路！今天这条视频，我将用${duration}告诉你一个颠覆认知的方法，看完立刻就能用。`,
    storyboard: [
      {
        duration: '0-3秒',
        visual: `特写镜头：震惊的表情+醒目的文字"90%的人都错了！"`,
        audio: '急促的鼓点音效'
      },
      {
        duration: '3-10秒',
        visual: `主持人面对镜头，自信地讲解${theme}的重要性`,
        audio: '轻快的背景音乐'
      },
      {
        duration: '10-25秒',
        visual: '分屏展示：错误做法 VS 正确做法的对比动画',
        audio: '提示音+旁白'
      },
      {
        duration: '25-45秒',
        visual: '步骤演示动画：用图形化方式展示3个核心技巧',
        audio: '节奏稍快的背景音乐'
      },
      {
        duration: '45-55秒',
        visual: '实际案例展示：成功案例的画面+数据图表',
        audio: '激昂的音乐'
      },
      {
        duration: '55-60秒',
        visual: '主持人微笑总结+文字"关注我，学习更多干货"+点赞关注动画',
        audio: '温馨的收尾音乐'
      }
    ],
    voiceover: `大家好，今天我们来聊聊${theme}。

很多人在这个问题上都陷入了误区，浪费了大量时间却收效甚微。今天我要分享的方法，是我经过多年实践总结出来的核心技巧。

首先，第一个关键点：改变你的思维方式。大多数人都是从细节开始，但真正的高手都是先建立框架。

其次，第二个技巧：刻意练习。不是重复练习，而是有针对性地突破薄弱环节。

最后，也是最重要的一点：及时反馈。没有反馈的练习就是盲人摸象。

记住这三点，你会发现${theme}其实没有想象中那么难。

如果这条视频对你有帮助，别忘了点赞关注，我们下期见！`,
    coverTitle: `${theme.split('如何')[1] || theme}的3个核心技巧`,
    coverSubtitle: `看完立刻就能用｜${duration}干货`,
    coverTips: [
      '使用高饱和度对比色，突出主题文字',
      '添加人物表情或手势，增加点击率',
      '使用数字和感叹号，营造紧迫感'
    ],
    hashtags: [
      `#${theme.split('如何')[1]?.trim() || '干货分享'}`,
      `#${platform}`,
      '#知识分享',
      '#学习方法',
      '#效率提升'
    ],
    input: { ...input }
  }
}

// Methods
function saveConfig() {
  localStorage.setItem('ai_baseUrl', config.value.baseUrl)
  localStorage.setItem('ai_apiKey', config.value.apiKey)
  localStorage.setItem('ai_model', config.value.model)
  showToast('配置已保存', 'success')
}

function showToast(message, type = 'success') {
  toast.value = { show: true, message, type }
  setTimeout(() => {
    toast.value.show = false
  }, 3000)
}

async function generateScript() {
  if (!inputParams.value.theme) {
    showToast('请输入主题', 'warning')
    return
  }

  isGenerating.value = true

  try {
    let script

    if (config.value.apiKey && config.value.baseUrl) {
      try {
        script = await callAIAPI()
      } catch (error) {
        console.error('API call failed:', error)
        showToast('AI调用失败，使用本地示例', 'warning')
        script = generateSampleScript(inputParams.value)
      }
    } else {
      script = generateSampleScript(inputParams.value)
      showToast('未配置API，使用示例数据', 'warning')
    }

    generatedScripts.value.push(script)
    activeVersion.value = generatedScripts.value.length - 1

    showToast('脚本生成成功！', 'success')
  } catch (error) {
    showToast('生成失败，请重试', 'error')
    console.error(error)
  } finally {
    isGenerating.value = false
  }
}

async function callAIAPI() {
  const platform = platformNames[inputParams.value.platform]
  const style = styleNames[inputParams.value.style]
  
  const prompt = `你是一个专业的短视频脚本策划师。请根据以下信息生成一个完整的短视频脚本：

【基本信息】
- 主题：${inputParams.value.theme}
- 平台：${platform}
- 目标受众：${inputParams.value.audience || '通用受众'}
- 视频风格：${style}
- 视频时长：${inputParams.value.duration}

请以JSON格式返回，包含以下字段：
{
  "title": "主标题（吸引人的）",
  "alternativeTitles": ["备选标题1", "备选标题2", "备选标题3"],
  "hook": "爆点开头（黄金3秒，要能抓住用户注意力）",
  "storyboard": [
    {
      "duration": "时间区间如0-3秒",
      "visual": "画面描述",
      "audio": "音效或背景音乐描述"
    }
  ],
  "voiceover": "完整的口播文案",
  "coverTitle": "封面主标题",
  "coverSubtitle": "封面副标题",
  "coverTips": ["封面设计建议1", "建议2", "建议3"],
  "hashtags": ["#话题标签1", "#标签2", "#标签3"]
}

请确保：
1. 分镜数量与时长匹配（${inputParams.value.duration}）
2. 风格符合${style}的特点
3. 标题要有吸引力，适合${platform}平台
4. 口播要口语化，适合朗读

只返回JSON，不要其他文字。`

  try {
    const response = await fetch(`${config.value.baseUrl}/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${config.value.apiKey}`
      },
      body: JSON.stringify({
        model: config.value.model,
        messages: [
          {
            role: 'system',
            content: '你是一个专业的短视频脚本策划师，擅长创作抖音、快手、小红书等平台的爆款视频脚本。'
          },
          {
            role: 'user',
            content: prompt
          }
        ],
        temperature: 0.8,
        max_tokens: 4000
      })
    })

    if (!response.ok) {
      throw new Error(`API responded with status ${response.status}`)
    }

    const data = await response.json()
    const content = data.choices[0].message.content
    
    let result
    try {
      result = JSON.parse(content)
    } catch (e) {
      const jsonMatch = content.match(/\{[\s\S]*\}/)
      if (jsonMatch) {
        result = JSON.parse(jsonMatch[0])
      } else {
        throw new Error('无法解析AI返回的数据')
      }
    }

    result.input = { ...inputParams.value }
    return result

  } catch (error) {
    console.error('API call error:', error)
    throw error
  }
}

function regenerateScript() {
  generateScript()
}

function selectVersion(index) {
  activeVersion.value = index
}

function removeVersion(index) {
  if (generatedScripts.value.length <= 1) {
    showToast('至少保留一个版本', 'warning')
    return
  }
  
  generatedScripts.value.splice(index, 1)
  if (activeVersion.value >= generatedScripts.value.length) {
    activeVersion.value = generatedScripts.value.length - 1
  }
  showToast('版本已删除', 'success')
}

function toggleFavorite() {
  if (!currentScript.value) return

  const index = favorites.value.findIndex(f => 
    JSON.stringify(f) === JSON.stringify(currentScript.value)
  )

  if (index > -1) {
    favorites.value.splice(index, 1)
    showToast('已取消收藏', 'success')
  } else {
    favorites.value.push({ ...currentScript.value })
    showToast('已添加到收藏夹', 'success')
  }

  localStorage.setItem('script_favorites', JSON.stringify(favorites.value))
}

function toggleFavoriteScript(script) {
  const index = favorites.value.findIndex(f => 
    JSON.stringify(f) === JSON.stringify(script)
  )

  if (index > -1) {
    favorites.value.splice(index, 1)
    showToast('已取消收藏', 'success')
  } else {
    favorites.value.push({ ...script })
    showToast('已添加到收藏夹', 'success')
  }

  localStorage.setItem('script_favorites', JSON.stringify(favorites.value))
}

function loadFavorite(item) {
  const existingIndex = generatedScripts.value.findIndex(s => 
    JSON.stringify(s) === JSON.stringify(item)
  )

  if (existingIndex > -1) {
    activeVersion.value = existingIndex
  } else {
    generatedScripts.value.push({ ...item })
    activeVersion.value = generatedScripts.value.length - 1
  }
  
  if (item.input) {
    inputParams.value = { ...item.input }
  }

  showToast('已加载收藏的脚本', 'success')
}

function removeFavorite(index) {
  favorites.value.splice(index, 1)
  localStorage.setItem('script_favorites', JSON.stringify(favorites.value))
  showToast('已从收藏夹移除', 'success')
}

function copyToClipboard(text) {
  if (!text) return
  navigator.clipboard.writeText(text).then(() => {
    showToast('已复制到剪贴板', 'success')
  }).catch(() => {
    showToast('复制失败', 'error')
  })
}

function copyScript() {
  if (!currentScript.value) return

  const fullText = `【标题】${currentScript.value.title}

【备选标题】
${currentScript.value.alternativeTitles?.join('\n') || ''}

【爆点开头】
${currentScript.value.hook}

【分镜脚本】
${currentScript.value.storyboard.map((shot, idx) => 
  `镜头${idx + 1} [${shot.duration}]
画面：${shot.visual}
音效：${shot.audio || '无'}`
).join('\n\n')}

【口播文案】
${currentScript.value.voiceover}

【封面文案】
标题：${currentScript.value.coverTitle}
副标题：${currentScript.value.coverSubtitle || '无'}

【封面建议】
${currentScript.value.coverTips?.join('\n') || ''}

【话题标签】
${currentScript.value.hashtags?.join(' ') || ''}`

  copyToClipboard(fullText)
}

function copyStoryboard() {
  if (!currentScript.value) return
  
  const storyboardText = currentScript.value.storyboard.map((shot, idx) => 
    `镜头${idx + 1} [${shot.duration}]
画面：${shot.visual}
音效：${shot.audio || '无'}`
  ).join('\n\n')
  
  copyToClipboard(storyboardText)
}

function copyHashtags() {
  if (!currentScript.value?.hashtags) return
  copyToClipboard(currentScript.value.hashtags.join(' '))
}

function exportScript() {
  if (!currentScript.value) return

  const exportData = {
    title: currentScript.value.title,
    generatedAt: new Date().toISOString(),
    input: currentScript.value.input,
    script: currentScript.value
  }

  const blob = new Blob([JSON.stringify(exportData, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `脚本_${currentScript.value.title.substring(0, 20)}.json`
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
  URL.revokeObjectURL(url)

  showToast('脚本已导出', 'success')
}

function clearInputs() {
  inputParams.value = {
    theme: '',
    platform: 'douyin',
    audience: '',
    style: 'professional',
    duration: '60s'
  }
  showToast('已清空输入', 'success')
}

function handleRandomTheme() {
  const randomThemes = [
    '如何在30天内学会Python编程',
    '月薪5k如何理财实现财务自由',
    '上班族如何高效利用碎片化时间',
    '新手如何从零开始学习摄影',
    '如何培养良好的作息习惯',
    '职场新人必备的10个沟通技巧',
    '如何健康饮食告别亚健康',
    '普通人如何打造个人品牌'
  ]
  inputParams.value.theme = randomThemes[Math.floor(Math.random() * randomThemes.length)]
  showToast('已随机填充主题', 'success')
}

function handleAutoFill() {
  inputParams.value = {
    theme: '如何在30天内学会Python编程',
    platform: 'douyin',
    audience: '编程初学者',
    style: 'professional',
    duration: '60s'
  }
  showToast('已智能填充参数', 'success')
}

function handleRegenerateFromScript(script) {
  if (script.input) {
    inputParams.value = { ...script.input }
  }
  generateScript()
}

onMounted(() => {
  config.value = {
    baseUrl: localStorage.getItem('ai_baseUrl') || 'https://api.openai.com/v1',
    apiKey: localStorage.getItem('ai_apiKey') || '',
    model: localStorage.getItem('ai_model') || 'gpt-3.5-turbo'
  }

  favorites.value = JSON.parse(localStorage.getItem('script_favorites') || '[]')
})
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  background: var(--bg-primary);
}

/* Left Sidebar */
.left-sidebar {
  width: 300px;
  background: var(--bg-secondary);
  border-right: 1px solid var(--glass-border);
  padding: 24px 20px;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  position: relative;
}

.left-sidebar::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 1px;
  height: 100%;
  background: linear-gradient(180deg, transparent, var(--neon-blue), var(--neon-purple), transparent);
  opacity: 0.3;
}

.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 28px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--glass-border);
}

.logo-icon {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.3);
}

.logo-text {
  display: flex;
  flex-direction: column;
}

.logo-title {
  font-size: 18px;
  font-weight: 700;
}

.logo-subtitle {
  font-size: 11px;
  color: var(--text-muted);
  letter-spacing: 0.5px;
}

.sidebar-section {
  margin-bottom: 20px;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}

.section-icon {
  font-size: 16px;
}

.section-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
}

.section-count {
  margin-left: auto;
  padding: 2px 8px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  border-radius: 10px;
  font-size: 11px;
  font-weight: 600;
  color: var(--neon-blue);
}

.config-group {
  margin-bottom: 14px;
}

.config-label {
  display: block;
  font-size: 12px;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 6px;
}

.config-input {
  width: 100%;
  padding: 10px 12px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  color: var(--text-primary);
  font-size: 13px;
  transition: var(--transition);
}

.config-input:focus {
  outline: none;
  border-color: var(--neon-blue);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.2);
}

.save-config-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  color: var(--text-secondary);
  font-size: 13px;
  cursor: pointer;
  transition: var(--transition);
}

.save-config-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.05);
}

.config-status {
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-weight: 600;
}

.config-status.success {
  background: rgba(0, 255, 136, 0.15);
  color: var(--success);
}

.config-status.warning {
  background: rgba(255, 217, 61, 0.15);
  color: var(--warning);
}

/* Favorites */
.empty-collection {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 30px 20px;
  text-align: center;
  background: var(--glass-bg);
  border-radius: 12px;
  border: 1px dashed var(--glass-border);
}

.empty-icon {
  font-size: 36px;
  margin-bottom: 12px;
  opacity: 0.5;
}

.empty-text {
  font-size: 13px;
  color: var(--text-secondary);
  margin-bottom: 4px;
}

.empty-hint {
  font-size: 11px;
  color: var(--text-muted);
}

.favorites-list {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.favorite-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 10px;
  cursor: pointer;
  transition: var(--transition);
}

.favorite-item:hover {
  border-color: var(--neon-purple);
  background: rgba(180, 74, 255, 0.05);
  box-shadow: 0 4px 15px rgba(180, 74, 255, 0.1);
}

.favorite-preview {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.favorite-icon {
  font-size: 14px;
  flex-shrink: 0;
}

.favorite-info {
  min-width: 0;
}

.favorite-theme {
  font-size: 12px;
  font-weight: 500;
  color: var(--text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.favorite-meta {
  display: flex;
  gap: 6px;
  margin-top: 4px;
}

.meta-tag {
  padding: 1px 6px;
  background: var(--glass-bg);
  border-radius: 4px;
  font-size: 10px;
  color: var(--text-muted);
}

.remove-favorite-btn {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  color: var(--text-muted);
  font-size: 12px;
  cursor: pointer;
  border-radius: 4px;
  transition: var(--transition);
  flex-shrink: 0;
}

.remove-favorite-btn:hover {
  background: rgba(255, 71, 87, 0.1);
  color: var(--error);
}

/* Main Content */
.main-content {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.main-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px 28px;
  border-bottom: 1px solid var(--glass-border);
  background: linear-gradient(180deg, var(--bg-secondary), transparent);
  flex-shrink: 0;
}

.header-title {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 4px;
}

.header-subtitle {
  font-size: 14px;
  color: var(--text-secondary);
}

.header-stats {
  display: flex;
  gap: 12px;
}

.stat-badge {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 10px;
}

.stat-icon {
  font-size: 14px;
}

.stat-text {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
}

/* Main Grid */
.main-grid {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 20px;
  padding: 24px 28px;
  overflow: hidden;
}

.center-column {
  display: flex;
  flex-direction: column;
  gap: 20px;
  overflow: hidden;
}

.right-column {
  display: flex;
  flex-direction: column;
  gap: 20px;
  overflow: hidden;
}

/* Panels */
.panel {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 16px;
  overflow: hidden;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  position: relative;
}

.panel::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.5), rgba(180, 74, 255, 0.5), transparent);
  opacity: 0.5;
}

.panel:hover {
  border-color: rgba(0, 212, 255, 0.3);
  box-shadow: 0 8px 32px rgba(0, 212, 255, 0.1);
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  border-bottom: 1px solid var(--glass-border);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.02), transparent);
}

.panel-header.sticky-header {
  position: sticky;
  top: 0;
  z-index: 10;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.panel-title-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.panel-icon {
  font-size: 18px;
}

.panel-title {
  font-size: 15px;
  font-weight: 600;
  color: var(--text-primary);
}

.panel-actions {
  display: flex;
  gap: 6px;
}

.panel-action-btn {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  color: var(--text-secondary);
  font-size: 16px;
  cursor: pointer;
  transition: var(--transition);
}

.panel-action-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.1);
}

.panel-action-btn.active {
  color: var(--neon-pink);
  border-color: var(--neon-pink);
  background: rgba(255, 45, 149, 0.1);
}

.panel-action-btn.secondary:hover {
  border-color: var(--neon-purple);
  color: var(--neon-purple);
  background: rgba(180, 74, 255, 0.1);
}

.panel-action-btn.outline {
  width: auto;
  padding: 0 14px;
  font-size: 13px;
  font-weight: 500;
}

/* Version Tabs Mini */
.version-tabs-mini {
  display: flex;
  gap: 4px;
  margin-left: 12px;
  padding: 2px;
  background: var(--glass-bg);
  border-radius: 6px;
}

.version-tab-mini {
  padding: 4px 8px;
  background: transparent;
  border: none;
  border-radius: 4px;
  color: var(--text-muted);
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
}

.version-tab-mini:hover {
  color: var(--text-secondary);
  background: var(--glass-hover);
}

.version-tab-mini.active {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
}

/* Input Panel */
.input-panel {
  flex-shrink: 0;
}

.input-form {
  padding: 20px;
}

.form-row {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
}

.form-row.full {
  flex-direction: column;
}

.form-row.two-col {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 8px;
}

.label-required {
  color: var(--neon-pink);
}

.input-wrapper {
  position: relative;
}

.theme-input {
  width: 100%;
  padding: 12px 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 10px;
  color: var(--text-primary);
  font-size: 14px;
  line-height: 1.6;
  resize: none;
  font-family: inherit;
  transition: var(--transition);
}

.theme-input:focus {
  outline: none;
  border-color: var(--neon-blue);
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.15);
}

.text-input {
  width: 100%;
  padding: 10px 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  color: var(--text-primary);
  font-size: 13px;
  transition: var(--transition);
}

.text-input:focus {
  outline: none;
  border-color: var(--neon-blue);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.15);
}

/* Generate Section */
.generate-section {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid var(--glass-border);
}

.generate-btn {
  width: 100%;
  padding: 16px 24px;
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  border: none;
  border-radius: 12px;
  color: white;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.generate-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s ease;
}

.generate-btn:hover::before {
  left: 100%;
}

.generate-btn:hover:not(:disabled) {
  box-shadow: 0 8px 32px rgba(0, 212, 255, 0.4);
  transform: translateY(-2px);
}

.generate-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.loading-state,
.normal-state {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.btn-icon {
  font-size: 18px;
}

.api-warning {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 12px;
  padding: 10px 14px;
  background: rgba(255, 217, 61, 0.08);
  border: 1px solid rgba(255, 217, 61, 0.2);
  border-radius: 8px;
  color: var(--warning);
  font-size: 12px;
}

.warning-icon {
  font-size: 14px;
}

/* Output Panel */
.output-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.output-content {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.output-section {
  margin-bottom: 24px;
}

.section-label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  padding: 6px 12px;
  background: linear-gradient(90deg, rgba(0, 212, 255, 0.1), transparent);
  border-left: 3px solid var(--neon-blue);
  border-radius: 0 6px 6px 0;
}

.label-icon {
  font-size: 14px;
}

.label-badge {
  margin-left: auto;
  padding: 2px 8px;
  background: rgba(255, 45, 149, 0.15);
  color: var(--neon-pink);
  font-size: 11px;
  font-weight: 600;
  border-radius: 4px;
}

.label-count {
  margin-left: auto;
  font-size: 12px;
  color: var(--text-muted);
}

/* Content Cards */
.content-card {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  padding: 16px;
  border-left: 3px solid var(--neon-blue);
  transition: var(--transition);
}

.content-card:hover {
  border-color: rgba(0, 212, 255, 0.3);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.1);
}

.content-card.highlight {
  border-left-color: var(--neon-purple);
  background: linear-gradient(135deg, rgba(180, 74, 255, 0.05), transparent);
}

.content-card.accent {
  border-left-color: var(--neon-pink);
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.05), transparent);
}

.content-card.voiceover {
  border-left-color: var(--neon-blue);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.card-tag {
  padding: 3px 10px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
  font-size: 11px;
  font-weight: 600;
  border-radius: 4px;
}

.card-tag.primary {
  background: linear-gradient(135deg, rgba(180, 74, 255, 0.2), rgba(255, 45, 149, 0.2));
  color: var(--neon-purple);
}

.card-tag.accent {
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-pink);
}

.card-tag.blue {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(0, 255, 136, 0.2));
  color: var(--neon-blue);
}

.card-action-btn {
  padding: 4px 10px;
  background: transparent;
  border: 1px solid var(--glass-border);
  border-radius: 6px;
  color: var(--text-secondary);
  font-size: 12px;
  cursor: pointer;
  transition: var(--transition);
}

.card-action-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.1);
}

.card-content {
  font-size: 14px;
  color: var(--text-primary);
  line-height: 1.7;
}

.card-content.large {
  font-size: 15px;
  font-weight: 600;
}

.card-content.quote {
  font-style: italic;
  padding-left: 12px;
  border-left: 2px solid var(--neon-pink);
}

.card-content.voiceover-text {
  white-space: pre-wrap;
  color: var(--text-secondary);
}

/* Alternatives */
.alternatives {
  margin-top: 14px;
  padding-top: 14px;
  border-top: 1px solid var(--glass-border);
}

.alternatives-header {
  font-size: 12px;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.alternative-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.alternative-item {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 6px 8px;
  border-radius: 6px;
  transition: var(--transition);
}

.alternative-item:hover {
  background: var(--glass-hover);
}

.bullet {
  color: var(--neon-purple);
  font-weight: bold;
}

.text {
  flex: 1;
  font-size: 13px;
  color: var(--text-secondary);
}

.copy-mini {
  padding: 2px 6px;
  background: transparent;
  border: none;
  color: var(--text-muted);
  font-size: 11px;
  cursor: pointer;
  border-radius: 4px;
  opacity: 0;
  transition: var(--transition);
}

.alternative-item:hover .copy-mini {
  opacity: 1;
}

.copy-mini:hover {
  background: rgba(0, 212, 255, 0.1);
  color: var(--neon-blue);
}

/* Storyboard */
.storyboard-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.storyboard-item {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 10px;
  overflow: hidden;
  transition: var(--transition);
}

.storyboard-item:hover {
  border-color: rgba(0, 255, 136, 0.3);
  box-shadow: 0 4px 15px rgba(0, 255, 136, 0.1);
}

.shot-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  background: linear-gradient(135deg, rgba(0, 255, 136, 0.1), transparent);
  border-bottom: 1px solid var(--glass-border);
}

.shot-number {
  display: flex;
  align-items: center;
  gap: 8px;
}

.num-circle {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--neon-green), var(--neon-blue));
  border-radius: 50%;
  color: white;
  font-size: 12px;
  font-weight: 700;
}

.shot-duration {
  padding: 2px 8px;
  background: rgba(0, 212, 255, 0.15);
  color: var(--neon-blue);
  font-size: 11px;
  font-weight: 600;
  border-radius: 4px;
}

.shot-content {
  padding: 12px 14px;
}

.shot-row {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 8px;
}

.shot-row:last-child {
  margin-bottom: 0;
}

.shot-label {
  font-size: 11px;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  min-width: 40px;
}

.shot-text {
  flex: 1;
  font-size: 13px;
  color: var(--text-secondary);
  line-height: 1.6;
}

.shot-row.audio .shot-label {
  color: var(--neon-purple);
}

.section-action-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-top: 12px;
  padding: 10px 16px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(180, 74, 255, 0.1));
  border: 1px solid rgba(0, 212, 255, 0.3);
  border-radius: 8px;
  color: var(--neon-blue);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: var(--transition);
}

.section-action-btn:hover {
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  color: white;
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.3);
  transform: translateY(-1px);
}

/* Cover Preview */
.cover-preview {
  display: flex;
  align-items: stretch;
  gap: 12px;
  background: linear-gradient(135deg, rgba(18, 18, 26, 0.9), rgba(26, 26, 37, 0.9));
  border-radius: 10px;
  overflow: hidden;
  position: relative;
}

.cover-preview::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.05), rgba(180, 74, 255, 0.05));
  pointer-events: none;
}

.cover-main {
  flex: 1;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  z-index: 1;
}

.cover-title {
  font-size: 18px;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.4;
  margin-bottom: 8px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
}

.cover-subtitle {
  font-size: 13px;
  color: var(--text-secondary);
  opacity: 0.8;
}

.cover-copy {
  position: relative;
  z-index: 1;
  margin: auto 16px;
}

/* Cover Tips */
.cover-tips {
  margin-top: 14px;
  padding-top: 14px;
  border-top: 1px solid var(--glass-border);
}

.tips-header {
  font-size: 12px;
  color: var(--text-muted);
  margin-bottom: 10px;
  font-weight: 500;
}

.tips-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.tip-item {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 8px 10px;
  background: var(--glass-bg);
  border-radius: 6px;
  transition: var(--transition);
}

.tip-item:hover {
  background: var(--glass-hover);
}

.tip-bullet {
  font-size: 14px;
  flex-shrink: 0;
}

.tip-text {
  font-size: 12px;
  color: var(--text-secondary);
  line-height: 1.5;
}

/* Hashtags */
.hashtags-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.hashtags-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.hashtag-tag {
  display: inline-flex;
  align-items: center;
  padding: 6px 12px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(180, 74, 255, 0.1));
  border: 1px solid rgba(0, 212, 255, 0.2);
  border-radius: 20px;
  font-size: 13px;
  color: var(--neon-blue);
  font-weight: 500;
  cursor: pointer;
  transition: var(--transition);
}

.hashtag-tag:hover {
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  color: white;
  box-shadow: 0 4px 15px rgba(0, 212, 255, 0.3);
  transform: translateY(-1px);
}

/* Empty Output */
.empty-output {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
  background: var(--glass-bg);
  border-radius: var(--border-radius);
  border: 1px solid var(--glass-border);
  position: relative;
  overflow: hidden;
}

.empty-output::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(ellipse at center, rgba(0, 212, 255, 0.05), transparent 50%);
  pointer-events: none;
  animation: rotate 20s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.empty-state-content {
  text-align: center;
  position: relative;
  z-index: 1;
}

.empty-state-icon {
  font-size: 64px;
  margin-bottom: 24px;
  opacity: 0.6;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.empty-state-content h3 {
  font-size: 18px;
  color: var(--text-primary);
  margin-bottom: 8px;
  font-weight: 600;
}

.empty-state-content p {
  font-size: 14px;
  color: var(--text-secondary);
  margin-bottom: 24px;
}

/* Quick Examples */
.quick-examples {
  width: 100%;
  max-width: 500px;
}

.quick-examples p {
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 12px;
  font-weight: 500;
}

.example-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
}

.example-tag {
  display: inline-flex;
  align-items: center;
  padding: 8px 16px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 20px;
  font-size: 13px;
  color: var(--text-secondary);
  cursor: pointer;
  transition: var(--transition);
}

.example-tag:hover {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.15), rgba(180, 74, 255, 0.15));
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  box-shadow: 0 4px 15px rgba(0, 212, 255, 0.2);
  transform: translateY(-2px);
}

/* Inspiration & Version Panels */
.inspiration-panel {
  flex-shrink: 0;
  height: 420px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: var(--border-radius);
  overflow: hidden;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  position: relative;
}

.inspiration-panel::before,
.version-panel::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.5), rgba(180, 74, 255, 0.5), transparent);
  opacity: 0.5;
  z-index: 1;
}

.version-panel {
  flex: 1;
  min-height: 300px;
  max-height: 500px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: var(--border-radius);
  overflow: hidden;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  position: relative;
}

/* Toast Notification */
.toast-notification {
  position: fixed;
  top: 24px;
  right: 24px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 20px;
  background: linear-gradient(135deg, rgba(18, 18, 26, 0.95), rgba(26, 26, 37, 0.95));
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  box-shadow: 
    0 8px 32px rgba(0, 0, 0, 0.4),
    0 0 40px rgba(0, 212, 255, 0.1);
  z-index: 9999;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  animation: toastIn 0.3s ease-out;
}

@keyframes toastIn {
  from {
    opacity: 0;
    transform: translateX(20px) translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateX(0) translateY(0);
  }
}

.toast-icon {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  font-size: 14px;
  font-weight: 700;
}

.toast-notification.success .toast-icon {
  background: linear-gradient(135deg, rgba(0, 255, 136, 0.2), rgba(0, 255, 136, 0.1));
  color: var(--success);
  border: 1px solid rgba(0, 255, 136, 0.3);
}

.toast-notification.error .toast-icon {
  background: linear-gradient(135deg, rgba(255, 71, 87, 0.2), rgba(255, 71, 87, 0.1));
  color: var(--error);
  border: 1px solid rgba(255, 71, 87, 0.3);
}

.toast-notification.warning .toast-icon {
  background: linear-gradient(135deg, rgba(255, 217, 61, 0.2), rgba(255, 217, 61, 0.1));
  color: var(--warning);
  border: 1px solid rgba(255, 217, 61, 0.3);
}

.toast-message {
  font-size: 14px;
  color: var(--text-primary);
  font-weight: 500;
}

/* Toast Transition */
.toast-enter-active,
.toast-leave-active {
  transition: all 0.3s ease;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(20px);
}

/* Spinner Animation */
.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.1);
  border-top-color: var(--neon-blue);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Fade In Animation */
.fade-in {
  animation: fadeIn 0.4s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive Adjustments */
@media (max-width: 1400px) {
  .main-grid {
    grid-template-columns: 1fr 320px;
  }
}

@media (max-width: 1200px) {
  .app-container {
    flex-direction: column;
  }
  
  .left-sidebar {
    width: 100%;
    height: auto;
    flex-direction: row;
    gap: 20px;
    padding: 16px 20px;
  }
  
  .sidebar-logo {
    margin-bottom: 0;
    padding-bottom: 0;
    border-bottom: none;
    flex-shrink: 0;
  }
  
  .sidebar-section {
    margin-bottom: 0;
    flex: 1;
  }
  
  .main-grid {
    grid-template-columns: 1fr;
  }
  
  .right-column {
    display: none;
  }
}

@media (max-width: 768px) {
  .form-row.two-col {
    grid-template-columns: 1fr;
  }
  
  .main-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  
  .header-stats {
    width: 100%;
    justify-content: space-between;
  }
}
</style>