<template>
  <div class="app-container">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="logo">
        <div class="logo-icon">🎬</div>
        <span class="gradient-text">脚本工作台</span>
      </div>

      <!-- AI Configuration -->
      <div class="glass-card panel" style="margin-bottom: 20px;">
        <div class="panel-header">
          <span class="panel-title">AI 配置</span>
        </div>
        
        <div class="form-group">
          <label>Base URL</label>
          <input 
            type="text" 
            v-model="config.baseUrl" 
            placeholder="https://api.openai.com/v1"
          />
        </div>
        
        <div class="form-group">
          <label>API Key</label>
          <input 
            type="password" 
            v-model="config.apiKey" 
            placeholder="sk-xxxxxxxxxx"
          />
        </div>
        
        <div class="form-group">
          <label>模型名称</label>
          <input 
            type="text" 
            v-model="config.model" 
            placeholder="gpt-3.5-turbo"
          />
        </div>

        <div class="divider"></div>
        
        <div class="flex-between">
          <span v-if="config.apiKey" class="badge badge-success">已配置</span>
          <span v-else class="badge badge-warning">未配置</span>
          <button class="button-icon" @click="saveConfig" title="保存配置">
            💾
          </button>
        </div>
      </div>

      <!-- Favorites -->
      <div class="glass-card panel" style="flex: 1; overflow: hidden; display: flex; flex-direction: column;">
        <div class="panel-header">
          <span class="panel-title">收藏夹</span>
          <span class="badge badge-primary">{{ favorites.length }}</span>
        </div>
        
        <div 
          v-if="favorites.length === 0" 
          class="empty-state" 
          style="flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center;"
        >
          <div class="empty-state-icon">❤️</div>
          <p>暂无收藏</p>
          <p style="font-size: 12px; margin-top: 8px;">生成脚本后可收藏</p>
        </div>
        
        <div 
          v-else 
          style="flex: 1; overflow-y: auto;" 
          class="scrollbar-thin"
        >
          <div 
            v-for="(item, index) in favorites" 
            :key="index"
            class="version-tab"
            style="width: 100%; margin: 0 0 8px 0;"
            @click="loadFavorite(item)"
          >
            <span style="flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
              {{ item.input?.theme || '未知主题' }}
            </span>
            <button 
              class="icon-button" 
              @click.stop="removeFavorite(index)"
              title="移除收藏"
            >
              ✕
            </button>
          </div>
        </div>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="main-content">
      <div class="content-header">
        <h1 class="gradient-text">AI 短视频脚本工作台</h1>
        <p>输入主题和参数，让 AI 为您生成专业的短视频脚本</p>
      </div>

      <div class="grid-layout">
        <!-- Input Panel -->
        <div class="glass-card panel">
          <div class="panel-header">
            <span class="panel-title">脚本参数</span>
            <button 
              class="button-outline"
              @click="clearInputs"
              :disabled="isGenerating"
            >
              清空
            </button>
          </div>

          <div class="form-group">
            <label>主题 <span style="color: var(--neon-pink);">*</span></label>
            <input 
              type="text" 
              v-model="inputParams.theme" 
              placeholder="例如：如何在30天内学会Python编程"
              :disabled="isGenerating"
            />
          </div>

          <div class="form-group">
            <label>平台</label>
            <select v-model="inputParams.platform" :disabled="isGenerating">
              <option value="douyin">抖音</option>
              <option value="kuaishou">快手</option>
              <option value="xiaohongshu">小红书</option>
              <option value="bilibili">B站</option>
              <option value="youtube">YouTube</option>
            </select>
          </div>

          <div class="form-group">
            <label>目标受众</label>
            <input 
              type="text" 
              v-model="inputParams.audience" 
              placeholder="例如：编程初学者、职场新人、美妆爱好者"
              :disabled="isGenerating"
            />
          </div>

          <div class="form-group">
            <label>视频风格</label>
            <select v-model="inputParams.style" :disabled="isGenerating">
              <option value="professional">专业教程</option>
              <option value="entertaining">轻松搞笑</option>
              <option value="emotional">情感共鸣</option>
              <option value="informative">科普知识</option>
              <option value="storytelling">故事叙述</option>
            </select>
          </div>

          <div class="form-group">
            <label>视频时长</label>
            <select v-model="inputParams.duration" :disabled="isGenerating">
              <option value="15s">15秒</option>
              <option value="30s">30秒</option>
              <option value="60s">60秒</option>
              <option value="90s">90秒</option>
              <option value="120s">120秒</option>
            </select>
          </div>

          <div class="divider"></div>

          <div class="flex-row" style="justify-content: space-between;">
            <button 
              class="neon-button"
              @click="generateScript"
              :disabled="isGenerating || !inputParams.theme"
              style="flex: 1; display: flex; align-items: center; justify-content: center; gap: 8px;"
            >
              <span v-if="isGenerating" class="spinner"></span>
              <span v-else>✨ 生成脚本</span>
            </button>
          </div>
          
          <p v-if="!config.apiKey" style="margin-top: 12px; font-size: 12px; color: var(--warning);">
            ⚠️ 未配置API Key，将使用本地示例数据
          </p>
        </div>

        <!-- Output Panel -->
        <div class="glass-card panel" style="display: flex; flex-direction: column; height: fit-content;">
          <div class="panel-header">
            <span class="panel-title">生成结果</span>
            <div class="panel-actions">
              <button 
                v-if="currentScript"
                class="button-icon"
                :class="{ active: isCurrentFavorite }"
                @click="toggleFavorite"
                title="收藏"
              >
                <span :class="{ 'favorite-icon': true, active: isCurrentFavorite }">
                  {{ isCurrentFavorite ? '❤️' : '🤍' }}
                </span>
              </button>
              <button 
                v-if="currentScript"
                class="button-icon"
                @click="copyScript"
                title="复制全部"
              >
                📋
              </button>
              <button 
                v-if="currentScript"
                class="button-icon"
                @click="exportScript"
                title="导出"
              >
                📥
              </button>
            </div>
          </div>

          <!-- Version Tabs -->
          <div v-if="generatedScripts.length > 0" style="margin-bottom: 16px; display: flex; flex-wrap: wrap;">
            <div 
              v-for="(script, index) in generatedScripts" 
              :key="index"
              class="version-tab"
              :class="{ active: activeVersion === index }"
              @click="selectVersion(index)"
            >
              版本 {{ index + 1 }}
              <button 
                v-if="generatedScripts.length > 1"
                class="icon-button"
                style="padding: 2px;"
                @click.stop="removeVersion(index)"
              >
                ✕
              </button>
            </div>
            <button 
              class="button-outline"
              style="padding: 4px 12px; font-size: 12px;"
              @click="regenerateScript"
              :disabled="isGenerating"
            >
              🔄 重试
            </button>
          </div>

          <!-- Content Area -->
          <div 
            v-if="!currentScript" 
            class="empty-state"
          >
            <div class="empty-state-icon">🎬</div>
            <h3>开始生成脚本</h3>
            <p style="margin-top: 8px; font-size: 14px;">输入主题和参数后点击「生成脚本」</p>
            <p style="margin-top: 12px; font-size: 12px; color: var(--text-muted);">
              示例：主题填入「如何高效学习编程」
            </p>
          </div>

          <div v-else class="fade-in scrollbar-thin" style="flex: 1; overflow-y: auto; max-height: 70vh;">
            <!-- Title Section -->
            <div class="section-label">🏷️ 标题</div>
            <div class="content-card">
              <div class="content-card-title">
                <span>推荐标题</span>
                <button class="icon-button" @click="copyToClipboard(currentScript.title)" title="复制">
                  📋
                </button>
              </div>
              <div class="content-card-text">{{ currentScript.title }}</div>
              
              <div v-if="currentScript.alternativeTitles && currentScript.alternativeTitles.length > 0" style="margin-top: 12px;">
                <div style="font-size: 12px; color: var(--text-muted); margin-bottom: 8px;">备选标题：</div>
                <div v-for="(title, idx) in currentScript.alternativeTitles" :key="idx" style="display: flex; align-items: center; gap: 8px; padding: 6px 0;">
                  <span style="color: var(--neon-purple);">•</span>
                  <span style="flex: 1;">{{ title }}</span>
                  <button class="icon-button" @click="copyToClipboard(title)" title="复制" style="padding: 2px;">
                    📋
                  </button>
                </div>
              </div>
            </div>

            <!-- Hook Section -->
            <div class="section-label">⚡ 爆点开头</div>
            <div class="content-card" style="border-left-color: var(--neon-pink);">
              <div class="content-card-title">
                <span>黄金3秒开场</span>
                <button class="icon-button" @click="copyToClipboard(currentScript.hook)" title="复制">
                  📋
                </button>
              </div>
              <div class="content-card-text">{{ currentScript.hook }}</div>
            </div>

            <!-- Storyboard Section -->
            <div class="section-label">🎬 分镜脚本</div>
            <div class="content-card" style="border-left-color: var(--neon-green);">
              <div 
                v-for="(shot, idx) in currentScript.storyboard" 
                :key="idx" 
                :style="{
                  marginBottom: '16px',
                  paddingBottom: '16px',
                  borderBottom: idx === currentScript.storyboard.length - 1 ? 'none' : '1px solid var(--glass-border)'
                }"
              >
                <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px;">
                  <span style="font-weight: 600; color: var(--neon-green);">镜头 {{ idx + 1 }}</span>
                  <span class="badge badge-primary">{{ shot.duration }}</span>
                </div>
                <div style="margin-bottom: 8px;">
                  <span style="font-size: 12px; color: var(--text-muted);">画面：</span>
                  <p style="margin-top: 4px; color: var(--text-secondary);">{{ shot.visual }}</p>
                </div>
                <div v-if="shot.audio">
                  <span style="font-size: 12px; color: var(--text-muted);">音效/音乐：</span>
                  <p style="margin-top: 4px; color: var(--text-secondary); font-style: italic;">{{ shot.audio }}</p>
                </div>
              </div>
              <button 
                class="icon-button" 
                style="margin-top: 12px;"
                @click="copyStoryboard" 
                title="复制分镜"
              >
                📋 复制全部分镜
              </button>
            </div>

            <!-- Voiceover Section -->
            <div class="section-label">🎙️ 口播文案</div>
            <div class="content-card" style="border-left-color: var(--neon-blue);">
              <div class="content-card-title">
                <span>完整口播</span>
                <div class="flex-row gap-8">
                  <span class="badge badge-primary">约 {{ currentScript.voiceover?.length || 0 }} 字</span>
                  <button class="icon-button" @click="copyToClipboard(currentScript.voiceover)" title="复制">
                    📋
                  </button>
                </div>
              </div>
              <div class="content-card-text">{{ currentScript.voiceover }}</div>
            </div>

            <!-- Cover Section -->
            <div class="section-label">🖼️ 封面文案</div>
            <div class="content-card" style="border-left-color: var(--neon-purple);">
              <div class="content-card-title">
                <span>封面主标题</span>
                <button class="icon-button" @click="copyToClipboard(currentScript.coverTitle)" title="复制">
                  📋
                </button>
              </div>
              <div class="content-card-text">{{ currentScript.coverTitle }}</div>
              
              <div v-if="currentScript.coverSubtitle" style="margin-top: 12px;">
                <div style="font-size: 12px; color: var(--text-muted); margin-bottom: 4px;">副标题：</div>
                <div style="color: var(--text-secondary);">{{ currentScript.coverSubtitle }}</div>
              </div>
              
              <div v-if="currentScript.coverTips && currentScript.coverTips.length > 0" style="margin-top: 12px;">
                <div style="font-size: 12px; color: var(--text-muted); margin-bottom: 8px;">封面设计建议：</div>
                <div v-for="(tip, idx) in currentScript.coverTips" :key="idx" style="display: flex; align-items: flex-start; gap: 8px; padding: 4px 0;">
                  <span style="color: var(--neon-purple);">•</span>
                  <span style="color: var(--text-secondary);">{{ tip }}</span>
                </div>
              </div>
            </div>

            <!-- Hashtags Section -->
            <div v-if="currentScript.hashtags && currentScript.hashtags.length > 0">
              <div class="section-label">#️⃣ 话题标签</div>
              <div class="content-card" style="border-left-color: var(--neon-green);">
                <div class="content-card-title">
                  <span>推荐标签</span>
                  <button class="icon-button" @click="copyHashtags" title="复制全部标签">
                    📋
                  </button>
                </div>
                <div style="display: flex; flex-wrap: wrap; gap: 8px;">
                  <span 
                    v-for="(tag, idx) in currentScript.hashtags" 
                    :key="idx"
                    style="background: rgba(0, 255, 136, 0.1); color: var(--neon-green); padding: 4px 12px; border-radius: 16px; font-size: 13px; border: 1px solid rgba(0, 255, 136, 0.3); cursor: pointer;"
                    @click="copyToClipboard(tag)"
                    title="点击复制"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Comparison View (when multiple versions) -->
      <div v-if="generatedScripts.length >= 2" class="glass-card panel mt-24">
        <div class="panel-header">
          <span class="panel-title">📊 多版本对比</span>
        </div>
        <div class="comparison-grid">
          <div 
            v-for="(script, index) in generatedScripts" 
            :key="index"
            class="content-card"
            :class="{ active: activeVersion === index }"
            style="cursor: pointer;"
            @click="selectVersion(index)"
          >
            <div class="content-card-title">
              <span>版本 {{ index + 1 }}</span>
              <span v-if="isFavorite(script)" class="favorite-icon active">❤️</span>
            </div>
            <div style="font-size: 12px; color: var(--text-muted); margin-bottom: 8px;">
              主题: {{ script.input?.theme || '未知' }}
            </div>
            <div style="font-size: 14px; color: var(--text-secondary); overflow: hidden; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical;">
              {{ script.title }}
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- Toast Notifications -->
    <transition name="toast">
      <div 
        v-if="toast.show" 
        :class="['toast', toast.type]"
      >
        <span>{{ toast.message }}</span>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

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

// Platform names
const platformNames = {
  douyin: '抖音',
  kuaishou: '快手',
  xiaohongshu: '小红书',
  bilibili: 'B站',
  youtube: 'YouTube'
}

const styleNames = {
  professional: '专业教程',
  entertaining: '轻松搞笑',
  emotional: '情感共鸣',
  informative: '科普知识',
  storytelling: '故事叙述'
}

// Sample fallback data
function generateSampleScript(input) {
  const theme = input.theme || '如何高效学习编程'
  const platform = platformNames[input.platform] || '抖音'
  const style = styleNames[input.style] || '专业教程'
  const duration = input.duration || '60s'
  
  return {
    title: `${theme}｜${duration}秒学会核心技巧【${style}】`,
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

    // Check if API is configured
    if (config.value.apiKey && config.value.baseUrl) {
      try {
        script = await callAIAPI()
      } catch (error) {
        console.error('API call failed:', error)
        showToast('AI调用失败，使用本地示例', 'warning')
        script = generateSampleScript(inputParams.value)
      }
    } else {
      // Use sample data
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
    
    // Try to parse JSON
    let result
    try {
      result = JSON.parse(content)
    } catch (e) {
      // If JSON parse fails, try to extract JSON from text
      const jsonMatch = content.match(/\{[\s\S]*\}/)
      if (jsonMatch) {
        result = JSON.parse(jsonMatch[0])
      } else {
        throw new Error('无法解析AI返回的数据')
      }
    }

    // Add input info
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

function isFavorite(script) {
  return favorites.value.some(f => JSON.stringify(f) === JSON.stringify(script))
}

function loadFavorite(item) {
  // Check if this script is already in generatedScripts
  const existingIndex = generatedScripts.value.findIndex(s => 
    JSON.stringify(s) === JSON.stringify(item)
  )

  if (existingIndex > -1) {
    activeVersion.value = existingIndex
  } else {
    generatedScripts.value.push({ ...item })
    activeVersion.value = generatedScripts.value.length - 1
  }
  
  // Restore input params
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

// On mount
onMounted(() => {
  // Load saved config
  config.value = {
    baseUrl: localStorage.getItem('ai_baseUrl') || 'https://api.openai.com/v1',
    apiKey: localStorage.getItem('ai_apiKey') || '',
    model: localStorage.getItem('ai_model') || 'gpt-3.5-turbo'
  }

  // Load favorites
  favorites.value = JSON.parse(localStorage.getItem('script_favorites') || '[]')
})
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
}

@media (max-width: 1200px) {
  .app-container {
    flex-direction: column;
  }
}

.toast-enter-active,
.toast-leave-active {
  transition: all 0.3s ease;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(100%);
}
</style>
