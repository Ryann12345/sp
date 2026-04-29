<template>
  <div class="quick-actions-panel">
    <div class="actions-header">
      <h3 class="actions-title">
        <span class="actions-icon">⚡</span>
        快捷操作
      </h3>
    </div>

    <div class="actions-grid">
      <!-- Main Actions -->
      <div class="action-group">
        <h4 class="group-title">核心操作</h4>
        <div class="group-buttons">
          <button 
            class="action-btn primary large"
            @click="$emit('generate')"
            :disabled="disabled"
          >
            <span class="action-icon">✨</span>
            <span class="action-label">生成脚本</span>
            <span v-if="loading" class="action-spinner">
              <span class="spinner"></span>
            </span>
          </button>
          
          <button 
            class="action-btn secondary"
            @click="$emit('regenerate')"
            :disabled="!hasScript || disabled"
          >
            <span class="action-icon">🔄</span>
            <span class="action-label">重新生成</span>
          </button>
        </div>
      </div>

      <!-- Script Actions -->
      <div class="action-group" v-if="hasScript">
        <h4 class="group-title">当前脚本</h4>
        <div class="group-buttons two-col">
          <button 
            class="action-btn mini"
            @click="$emit('toggleFavorite')"
            :class="{ active: isFavorite }"
          >
            <span class="action-icon">{{ isFavorite ? '❤️' : '🤍' }}</span>
            <span class="action-label">{{ isFavorite ? '已收藏' : '收藏' }}</span>
          </button>
          
          <button 
            class="action-btn mini"
            @click="$emit('copyAll')"
          >
            <span class="action-icon">📋</span>
            <span class="action-label">复制全部</span>
          </button>
          
          <button 
            class="action-btn mini"
            @click="$emit('export')"
          >
            <span class="action-icon">📥</span>
            <span class="action-label">导出JSON</span>
          </button>
          
          <button 
            class="action-btn mini"
            @click="$emit('share')"
          >
            <span class="action-icon">🔗</span>
            <span class="action-label">分享链接</span>
          </button>
        </div>
      </div>

      <!-- Quick Copy -->
      <div class="action-group" v-if="hasScript">
        <h4 class="group-title">快速复制</h4>
        <div class="group-buttons">
          <button 
            class="action-btn icon-only"
            @click="$emit('copyTitle')"
            title="复制标题"
          >
            <span class="action-icon">🏷️</span>
          </button>
          <button 
            class="action-btn icon-only"
            @click="$emit('copyHook')"
            title="复制开场钩子"
          >
            <span class="action-icon">⚡</span>
          </button>
          <button 
            class="action-btn icon-only"
            @click="$emit('copyStoryboard')"
            title="复制分镜脚本"
          >
            <span class="action-icon">🎬</span>
          </button>
          <button 
            class="action-btn icon-only"
            @click="$emit('copyVoiceover')"
            title="复制口播文案"
          >
            <span class="action-icon">🎙️</span>
          </button>
          <button 
            class="action-btn icon-only"
            @click="$emit('copyCover')"
            title="复制封面文案"
          >
            <span class="action-icon">🖼️</span>
          </button>
          <button 
            class="action-btn icon-only"
            @click="$emit('copyHashtags')"
            title="复制话题标签"
          >
            <span class="action-icon">#️⃣</span>
          </button>
        </div>
      </div>

      <!-- Stats -->
      <div class="action-group" v-if="hasScript && currentScript">
        <h4 class="group-title">脚本数据</h4>
        <div class="stats-cards">
          <div class="stat-card">
            <span class="stat-card-value">{{ currentScript.storyboard?.length || 0 }}</span>
            <span class="stat-card-label">镜头数</span>
          </div>
          <div class="stat-card">
            <span class="stat-card-value">{{ currentScript.voiceover?.length || 0 }}</span>
            <span class="stat-card-label">字数</span>
          </div>
          <div class="stat-card">
            <span class="stat-card-value">{{ currentScript.input?.duration || '60s' }}</span>
            <span class="stat-card-label">时长</span>
          </div>
        </div>
      </div>

      <!-- Template Library -->
      <div class="action-group">
        <h4 class="group-title">模板库</h4>
        <div class="template-list">
          <div 
            v-for="(template, index) in quickTemplates" 
            :key="index"
            class="template-item"
            @click="$emit('useTemplate', template)"
          >
            <span class="template-icon">{{ template.icon }}</span>
            <span class="template-name">{{ template.name }}</span>
          </div>
        </div>
      </div>

      <!-- History -->
      <div class="action-group">
        <h4 class="group-title">最近生成</h4>
        <div class="history-list" v-if="scripts.length > 0">
          <div 
            v-for="(script, index) in recentScripts" 
            :key="index"
            class="history-item"
            @click="$emit('loadScript', script, index)"
          >
            <span class="history-number">V{{ index + 1 }}</span>
            <span class="history-title">{{ script.input?.theme || script.title?.substring(0, 15) || '未知主题' }}</span>
          </div>
        </div>
        <div class="history-empty" v-else>
          <span>暂无历史记录</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  hasScript: {
    type: Boolean,
    default: false
  },
  currentScript: {
    type: Object,
    default: null
  },
  isFavorite: {
    type: Boolean,
    default: false
  },
  scripts: {
    type: Array,
    default: () => []
  },
  loading: {
    type: Boolean,
    default: false
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits([
  'generate',
  'regenerate',
  'toggleFavorite',
  'copyAll',
  'export',
  'share',
  'copyTitle',
  'copyHook',
  'copyStoryboard',
  'copyVoiceover',
  'copyCover',
  'copyHashtags',
  'useTemplate',
  'loadScript'
])

const quickTemplates = [
  { icon: '📚', name: '知识科普', category: 'informative' },
  { icon: '🎯', name: '职场干货', category: 'professional' },
  { icon: '❤️', name: '情感共鸣', category: 'emotional' },
  { icon: '😂', name: '轻松搞笑', category: 'entertaining' }
]

const recentScripts = computed(() => {
  return props.scripts.slice(-5).reverse()
})
</script>

<style scoped>
.quick-actions-panel {
  background: var(--glass-bg);
  border-radius: var(--border-radius);
  border: 1px solid var(--glass-border);
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.actions-header {
  padding: 20px 20px 0;
  flex-shrink: 0;
}

.actions-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 16px;
}

.actions-icon {
  font-size: 20px;
  animation: pulse 2s infinite;
}

.actions-grid {
  flex: 1;
  overflow-y: auto;
  padding: 0 20px 20px;
}

.action-group {
  margin-bottom: 20px;
}

.group-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.group-title::before {
  content: '';
  width: 3px;
  height: 12px;
  background: linear-gradient(180deg, var(--neon-blue), var(--neon-purple));
  border-radius: 2px;
}

.group-buttons {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.group-buttons.two-col {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}

/* Action Buttons */
.action-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  border-radius: 10px;
  border: 1px solid var(--glass-border);
  background: var(--glass-bg);
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}

.action-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s ease;
}

.action-btn:hover::before {
  left: 100%;
}

.action-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.08);
  box-shadow: 0 4px 15px rgba(0, 212, 255, 0.15);
  transform: translateY(-1px);
}

.action-btn:active {
  transform: translateY(0);
}

.action-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

/* Primary Button */
.action-btn.primary {
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  border: none;
  color: white;
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.3);
}

.action-btn.primary:hover {
  box-shadow: 0 6px 30px rgba(0, 212, 255, 0.4);
  transform: translateY(-2px);
}

/* Secondary Button */
.action-btn.secondary {
  background: transparent;
  border-style: dashed;
}

.action-btn.secondary:hover {
  border-style: solid;
}

/* Large Button */
.action-btn.large {
  padding: 16px 20px;
  font-size: 14px;
  font-weight: 600;
}

/* Mini Button */
.action-btn.mini {
  padding: 10px 12px;
  font-size: 12px;
}

.action-btn.mini.active {
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.2), rgba(180, 74, 255, 0.2));
  border-color: var(--neon-pink);
  color: var(--neon-pink);
}

/* Icon Only Button */
.action-btn.icon-only {
  width: 44px;
  height: 44px;
  padding: 0;
}

.action-btn.icon-only .action-icon {
  font-size: 18px;
}

.group-buttons:has(.icon-only) {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.action-icon {
  font-size: 16px;
  line-height: 1;
}

.action-label {
  line-height: 1;
}

/* Spinner */
.action-spinner {
  display: flex;
  align-items: center;
}

/* Stats Cards */
.stats-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.stat-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 12px 8px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.08), rgba(180, 74, 255, 0.08));
  border-radius: 10px;
  border: 1px solid rgba(0, 212, 255, 0.15);
  text-align: center;
}

.stat-card-value {
  font-size: 20px;
  font-weight: 700;
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 2px;
}

.stat-card-label {
  font-size: 11px;
  color: var(--text-muted);
}

/* Template List */
.template-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.template-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.template-item:hover {
  border-color: var(--neon-purple);
  background: rgba(180, 74, 255, 0.08);
  box-shadow: 0 4px 15px rgba(180, 74, 255, 0.15);
  transform: translateX(4px);
}

.template-icon {
  font-size: 18px;
}

.template-name {
  font-size: 13px;
  color: var(--text-secondary);
}

/* History List */
.history-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.history-item:hover {
  border-color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.08);
}

.history-number {
  padding: 2px 8px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
  font-size: 11px;
  font-weight: 700;
  border-radius: 4px;
  flex-shrink: 0;
}

.history-title {
  font-size: 12px;
  color: var(--text-secondary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.history-empty {
  padding: 16px;
  text-align: center;
  font-size: 12px;
  color: var(--text-muted);
  background: var(--glass-bg);
  border-radius: 8px;
  border: 1px dashed var(--glass-border);
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}
</style>
