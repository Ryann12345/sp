<template>
  <div class="inspiration-library">
    <div class="inspiration-header">
      <h3 class="inspiration-title">
        <span class="inspiration-icon">💡</span>
        灵感素材库
      </h3>
      <div class="inspiration-tabs">
        <button 
          v-for="tab in tabs" 
          :key="tab.value"
          class="inspiration-tab"
          :class="{ active: activeTab === tab.value }"
          @click="activeTab = tab.value"
        >
          {{ tab.label }}
        </button>
      </div>
    </div>

    <div class="inspiration-content scrollbar-thin">
      <!-- Hot Tags -->
      <div v-if="activeTab === 'hot'" class="inspiration-section">
        <h4 class="section-subtitle">🔥 热门标签</h4>
        <div class="tag-cloud">
          <span 
            v-for="(tag, index) in hotTags" 
            :key="index"
            class="inspiration-tag"
            :style="{ 
              '--tag-color': tag.color,
              animationDelay: `${index * 0.05}s`
            }"
            @click="insertTag(tag.text)"
          >
            {{ tag.text }}
          </span>
        </div>
      </div>

      <!-- Title Templates -->
      <div v-if="activeTab === 'title'" class="inspiration-section">
        <h4 class="section-subtitle">📝 爆款标题模板</h4>
        <div class="template-list">
          <div 
            v-for="(template, index) in titleTemplates" 
            :key="index"
            class="template-card"
            @click="useTemplate(template)"
          >
            <div class="template-icon">{{ template.icon }}</div>
            <div class="template-content">
              <div class="template-title">{{ template.title }}</div>
              <div class="template-desc">{{ template.desc }}</div>
            </div>
            <div class="template-action">
              <span class="use-btn">使用</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Hook Templates -->
      <div v-if="activeTab === 'hook'" class="inspiration-section">
        <h4 class="section-subtitle">⚡ 开场钩子模板</h4>
        <div class="hook-list">
          <div 
            v-for="(hook, index) in hookTemplates" 
            :key="index"
            class="hook-card"
          >
            <div class="hook-type">
              <span class="type-badge" :style="{ background: hook.color }">
                {{ hook.type }}
              </span>
            </div>
            <div class="hook-text">{{ hook.example }}</div>
            <button class="copy-hook-btn" @click="copyHook(hook.example)">
              📋 复制
            </button>
          </div>
        </div>
      </div>

      <!-- Platform Tips -->
      <div v-if="activeTab === 'tips'" class="inspiration-section">
        <h4 class="section-subtitle">📊 平台运营技巧</h4>
        <div class="tips-grid">
          <div 
            v-for="(tip, index) in platformTips" 
            :key="index"
            class="tip-card"
          >
            <div class="tip-header">
              <span class="tip-platform">{{ tip.platform }}</span>
              <span class="tip-category">{{ tip.category }}</span>
            </div>
            <div class="tip-content">{{ tip.content }}</div>
            <div class="tip-stats">
              <span class="stat-item">📈 推荐指数: {{ tip.score }}%</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Quick Actions -->
    <div class="quick-actions">
      <div class="quick-action-header">
        <span class="quick-action-title">⚡ 快捷操作</span>
      </div>
      <div class="quick-action-grid">
        <button class="quick-btn" @click="$emit('randomTheme')">
          <span class="quick-icon">🎲</span>
          <span class="quick-label">随机主题</span>
        </button>
        <button class="quick-btn" @click="$emit('autoFill')">
          <span class="quick-icon">✨</span>
          <span class="quick-label">智能填充</span>
        </button>
        <button class="quick-btn" @click="$emit('viewHistory')">
          <span class="quick-icon">📚</span>
          <span class="quick-label">历史记录</span>
        </button>
        <button class="quick-btn" @click="$emit('openTemplates')">
          <span class="quick-icon">📋</span>
          <span class="quick-label">更多模板</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['randomTheme', 'autoFill', 'viewHistory', 'openTemplates', 'insertTag', 'useTemplate'])

const activeTab = ref('hot')

const tabs = [
  { value: 'hot', label: '热门' },
  { value: 'title', label: '标题' },
  { value: 'hook', label: '钩子' },
  { value: 'tips', label: '技巧' }
]

const hotTags = [
  { text: '#干货分享', color: '#00d4ff' },
  { text: '#知识科普', color: '#b44aff' },
  { text: '#职场技巧', color: '#ff2d95' },
  { text: '#效率提升', color: '#00ff88' },
  { text: '#编程入门', color: '#00d4ff' },
  { text: '#理财知识', color: '#b44aff' },
  { text: '#健康生活', color: '#ff2d95' },
  { text: '#情感共鸣', color: '#00ff88' },
  { text: '#美妆教程', color: '#00d4ff' },
  { text: '#穿搭技巧', color: '#b44aff' },
  { text: '#美食探店', color: '#ff2d95' },
  { text: '#旅行攻略', color: '#00ff88' }
]

const titleTemplates = [
  {
    icon: '🔢',
    title: '数字冲击式',
    desc: '用具体数字制造视觉冲击，如"3个方法""7天学会"',
    example: '{数字}个{方法/技巧/步骤}让你{目标}'
  },
  {
    icon: '❓',
    title: '问题悬念式',
    desc: '用反问句引发好奇，如"你还在...吗"',
    example: '你还在{错误做法}吗？正确的方法是这样的'
  },
  {
    icon: '💥',
    title: '反差对比式',
    desc: '制造认知反差，如"月薪3k vs 月薪3w"',
    example: '{状态A}和{状态B}的区别，看完你就懂了'
  },
  {
    icon: '⚡',
    title: '紧急提醒式',
    desc: '制造紧迫感，如"紧急通知""一定要看"',
    example: '{紧急/重要/千万别错过}！{内容}'
  },
  {
    icon: '🎯',
    title: '精准人群式',
    desc: '精准定位目标受众，如"给{人群}的建议"',
    example: '给{人群}的{数量}条建议，第{数字}条一定要看'
  }
]

const hookTemplates = [
  {
    type: '数字冲击',
    color: 'linear-gradient(135deg, #00d4ff, #b44aff)',
    example: '99%的人都不知道的秘密，看完颠覆你的认知！'
  },
  {
    type: '反向提问',
    color: 'linear-gradient(135deg, #ff2d95, #b44aff)',
    example: '你是不是还在这样做？别再浪费时间了！'
  },
  {
    type: '场景代入',
    color: 'linear-gradient(135deg, #00ff88, #00d4ff)',
    example: '假如给你100万，你会怎么花？'
  },
  {
    type: '结果预告',
    color: 'linear-gradient(135deg, #ffd93d, #ff2d95)',
    example: '坚持一个月，你会感谢现在的自己！'
  },
  {
    type: '权威背书',
    color: 'linear-gradient(135deg, #b44aff, #00d4ff)',
    example: '某某名人说过：这才是成功的关键！'
  }
]

const platformTips = [
  {
    platform: '抖音',
    category: '完播率',
    content: '前3秒必须有视觉冲击，使用特写镜头或悬念式开头，黄金BGM能提升30%完播率',
    score: 95
  },
  {
    platform: '小红书',
    category: '封面设计',
    content: '封面文字要大且对比强烈，使用emoji增加亲和力，统一色系提升账号辨识度',
    score: 92
  },
  {
    platform: 'B站',
    category: '标题策略',
    content: '标题可以长一些，加入关键词方便搜索，用梗或流行语拉近与用户距离',
    score: 88
  },
  {
    platform: '快手',
    category: '内容风格',
    content: '强调真实感和接地气，多用第一人称视角，互动式口播能提升粉丝粘性',
    score: 85
  }
]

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

function insertTag(text) {
  emit('insertTag', text)
}

function useTemplate(template) {
  emit('useTemplate', template)
}

function copyHook(text) {
  navigator.clipboard.writeText(text).then(() => {
    console.log('已复制')
  })
}
</script>

<style scoped>
.inspiration-library {
  height: 100%;
  display: flex;
  flex-direction: column;
  background: var(--glass-bg);
  border-radius: var(--border-radius);
  border: 1px solid var(--glass-border);
  overflow: hidden;
}

.inspiration-header {
  padding: 20px 20px 0;
  flex-shrink: 0;
}

.inspiration-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--text-primary);
}

.inspiration-icon {
  font-size: 20px;
  animation: pulse 2s infinite;
}

.inspiration-tabs {
  display: flex;
  gap: 4px;
  background: var(--glass-bg);
  padding: 4px;
  border-radius: 10px;
  border: 1px solid var(--glass-border);
}

.inspiration-tab {
  flex: 1;
  padding: 8px 12px;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 500;
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.inspiration-tab:hover {
  color: var(--text-primary);
  background: var(--glass-hover);
}

.inspiration-tab.active {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
  box-shadow: 0 0 10px rgba(0, 212, 255, 0.2);
}

.inspiration-content {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.section-subtitle {
  font-size: 13px;
  color: var(--text-secondary);
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 6px;
}

/* Tag Cloud */
.tag-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.inspiration-tag {
  display: inline-flex;
  align-items: center;
  padding: 8px 14px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--glass-border);
  border-radius: 20px;
  font-size: 13px;
  color: var(--text-primary);
  cursor: pointer;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
  animation: tagFloat 3s ease-in-out infinite;
}

.inspiration-tag::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, var(--tag-color), transparent);
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
}

.inspiration-tag:hover::before {
  opacity: 0.15;
}

.inspiration-tag:hover {
  transform: translateY(-2px);
  border-color: var(--tag-color);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3), 0 0 15px var(--tag-color);
}

@keyframes tagFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-3px); }
}

/* Template Cards */
.template-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.template-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  cursor: pointer;
  transition: var(--transition);
}

.template-card:hover {
  background: var(--glass-hover);
  border-color: var(--neon-blue);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.15);
  transform: translateX(4px);
}

.template-icon {
  font-size: 28px;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(180, 74, 255, 0.1));
  border-radius: 10px;
  border: 1px solid rgba(0, 212, 255, 0.2);
}

.template-content {
  flex: 1;
  min-width: 0;
}

.template-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.template-desc {
  font-size: 12px;
  color: var(--text-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.template-action {
  flex-shrink: 0;
}

.use-btn {
  padding: 6px 14px;
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  color: white;
  font-size: 12px;
  font-weight: 500;
  border-radius: 6px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.template-card:hover .use-btn {
  opacity: 1;
}

/* Hook Cards */
.hook-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.hook-card {
  padding: 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  transition: var(--transition);
}

.hook-card:hover {
  border-color: var(--neon-pink);
  box-shadow: 0 4px 20px rgba(255, 45, 149, 0.1);
}

.hook-type {
  margin-bottom: 10px;
}

.type-badge {
  display: inline-block;
  padding: 4px 10px;
  color: white;
  font-size: 11px;
  font-weight: 600;
  border-radius: 4px;
}

.hook-text {
  font-size: 13px;
  color: var(--text-primary);
  line-height: 1.6;
  margin-bottom: 10px;
  font-style: italic;
}

.copy-hook-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: transparent;
  border: 1px solid var(--glass-border);
  color: var(--text-secondary);
  font-size: 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: var(--transition);
}

.copy-hook-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.1);
}

/* Tips Grid */
.tips-grid {
  display: grid;
  gap: 12px;
}

.tip-card {
  padding: 14px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.tip-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 3px;
  height: 100%;
  background: linear-gradient(180deg, var(--neon-blue), var(--neon-purple));
}

.tip-card:hover {
  background: var(--glass-hover);
  border-color: var(--neon-blue);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.15);
}

.tip-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.tip-platform {
  padding: 3px 8px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
  font-size: 11px;
  font-weight: 600;
  border-radius: 4px;
}

.tip-category {
  font-size: 11px;
  color: var(--text-muted);
  background: var(--glass-bg);
  padding: 3px 8px;
  border-radius: 4px;
}

.tip-content {
  font-size: 13px;
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: 10px;
}

.tip-stats {
  display: flex;
  align-items: center;
  gap: 12px;
}

.stat-item {
  font-size: 12px;
  color: var(--neon-green);
  font-weight: 500;
}

/* Quick Actions */
.quick-actions {
  padding: 16px 20px 20px;
  border-top: 1px solid var(--glass-border);
  flex-shrink: 0;
  background: linear-gradient(180deg, transparent, rgba(0, 212, 255, 0.03));
}

.quick-action-header {
  margin-bottom: 12px;
}

.quick-action-title {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-primary);
}

.quick-action-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.quick-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 14px 10px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 10px;
  cursor: pointer;
  transition: var(--transition);
}

.quick-btn:hover {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(180, 74, 255, 0.1));
  border-color: var(--neon-blue);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.15);
  transform: translateY(-2px);
}

.quick-icon {
  font-size: 24px;
}

.quick-label {
  font-size: 12px;
  color: var(--text-secondary);
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}
</style>
