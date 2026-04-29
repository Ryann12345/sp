<template>
  <div class="version-compare">
    <div class="compare-header">
      <h3 class="compare-title">
        <span class="compare-icon">📊</span>
        多版本对比
      </h3>
      <div class="compare-actions">
        <button 
          v-if="scripts.length > 1"
          class="compare-btn"
          @click="toggleCompareMode"
        >
          {{ isCompareMode ? '退出对比' : '对比模式' }}
        </button>
        <button 
          v-if="selectedVersions.length > 0"
          class="compare-btn primary"
          @click="exportSelected"
        >
          导出选中
        </button>
      </div>
    </div>

    <!-- Empty State -->
    <div v-if="scripts.length === 0" class="compare-empty">
      <div class="empty-icon">📋</div>
      <p class="empty-text">暂无生成的脚本</p>
      <p class="empty-hint">输入主题并点击「生成脚本」开始创作</p>
    </div>

    <!-- Version Cards -->
    <div v-else class="version-cards-wrapper">
      <div class="version-cards-scroll scrollbar-thin">
        <div 
          v-for="(script, index) in scripts" 
          :key="index"
          class="version-card"
          :class="{ 
            'is-active': activeIndex === index,
            'is-selected': selectedVersions.includes(index)
          }"
        >
          <!-- Card Header -->
          <div class="version-card-header">
            <div class="version-badge">
              <span class="version-number">V{{ index + 1 }}</span>
              <span v-if="isFavorite(script)" class="favorite-mark">❤️</span>
            </div>
            <div class="version-actions">
              <button 
                v-if="isCompareMode"
                class="version-action-btn select"
                :class="{ selected: selectedVersions.includes(index) }"
                @click.stop="toggleSelection(index)"
              >
                {{ selectedVersions.includes(index) ? '✓' : '○' }}
              </button>
              <button 
                class="version-action-btn"
                @click.stop="toggleFavoriteScript(script)"
                :title="isFavorite(script) ? '取消收藏' : '收藏'"
              >
                {{ isFavorite(script) ? '❤️' : '🤍' }}
              </button>
              <button 
                class="version-action-btn"
                @click.stop="copyScript(script)"
                title="复制"
              >
                📋
              </button>
              <button 
                v-if="scripts.length > 1"
                class="version-action-btn delete"
                @click.stop="deleteVersion(index)"
                title="删除"
              >
                ✕
              </button>
            </div>
          </div>

          <!-- Card Content -->
          <div class="version-card-content" @click="selectVersion(index)">
            <!-- Title Preview -->
            <div class="version-title">
              <span class="title-label">标题</span>
              <div class="title-text">{{ script.title }}</div>
            </div>

            <!-- Quick Stats -->
            <div class="version-stats">
              <div class="stat-item">
                <span class="stat-icon">⏱️</span>
                <span class="stat-value">{{ script.input?.duration || '60s' }}</span>
              </div>
              <div class="stat-item">
                <span class="stat-icon">🎯</span>
                <span class="stat-value">{{ styleLabel(script.input?.style) }}</span>
              </div>
              <div class="stat-item">
                <span class="stat-icon">📱</span>
                <span class="stat-value">{{ platformLabel(script.input?.platform) }}</span>
              </div>
            </div>

            <!-- Hook Preview -->
            <div v-if="script.hook" class="version-hook">
              <span class="hook-label">💡 开场钩子</span>
              <div class="hook-text">{{ script.hook }}</div>
            </div>

            <!-- Score Preview -->
            <div class="version-score">
              <div class="score-item">
                <span class="score-label">标题吸引力</span>
                <div class="score-bar">
                  <div class="score-fill" :style="{ width: scoreTitle(script) + '%' }"></div>
                </div>
                <span class="score-value">{{ scoreTitle(script) }}%</span>
              </div>
              <div class="score-item">
                <span class="score-label">钩子强度</span>
                <div class="score-bar">
                  <div class="score-fill" :style="{ width: scoreHook(script) + '%', background: 'linear-gradient(90deg, #ff2d95, #b44aff)' }"></div>
                </div>
                <span class="score-value">{{ scoreHook(script) }}%</span>
              </div>
            </div>
          </div>

          <!-- Card Footer -->
          <div class="version-card-footer">
            <button 
              class="footer-btn view"
              @click="selectVersion(index)"
            >
              查看详情
            </button>
            <button 
              class="footer-btn regenerate"
              @click.stop="regenerateVersion(script)"
            >
              基于此重写
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Compare View -->
    <div v-if="isCompareMode && selectedVersions.length >= 2" class="compare-view">
      <div class="compare-view-header">
        <h4>正在对比 {{ selectedVersions.length }} 个版本</h4>
        <button class="close-compare-btn" @click="clearSelection">
          清除选择
        </button>
      </div>
      <div class="compare-table">
        <div class="compare-row header">
          <div class="compare-cell">对比项</div>
          <div 
            v-for="index in selectedVersions" 
            :key="index"
            class="compare-cell"
          >
            版本 {{ index + 1 }}
          </div>
        </div>
        <div class="compare-row">
          <div class="compare-cell label">标题</div>
          <div 
            v-for="index in selectedVersions" 
            :key="index"
            class="compare-cell"
          >
            {{ scripts[index]?.title }}
          </div>
        </div>
        <div class="compare-row">
          <div class="compare-cell label">开场钩子</div>
          <div 
            v-for="index in selectedVersions" 
            :key="index"
            class="compare-cell"
          >
            {{ scripts[index]?.hook }}
          </div>
        </div>
        <div class="compare-row">
          <div class="compare-cell label">分镜数量</div>
          <div 
            v-for="index in selectedVersions" 
            :key="index"
            class="compare-cell"
          >
            {{ scripts[index]?.storyboard?.length || 0 }} 个镜头
          </div>
        </div>
        <div class="compare-row">
          <div class="compare-cell label">口播字数</div>
          <div 
            v-for="index in selectedVersions" 
            :key="index"
            class="compare-cell"
          >
            约 {{ scripts[index]?.voiceover?.length || 0 }} 字
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  scripts: {
    type: Array,
    default: () => []
  },
  activeIndex: {
    type: Number,
    default: 0
  },
  favorites: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits([
  'selectVersion',
  'deleteVersion',
  'toggleFavorite',
  'regenerate',
  'export',
  'copy'
])

const isCompareMode = ref(false)
const selectedVersions = ref([])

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

function platformLabel(platform) {
  return platformNames[platform] || '未知'
}

function styleLabel(style) {
  return styleNames[style] || '专业'
}

function isFavorite(script) {
  return props.favorites.some(f => JSON.stringify(f) === JSON.stringify(script))
}

function toggleCompareMode() {
  isCompareMode.value = !isCompareMode.value
  if (!isCompareMode.value) {
    selectedVersions.value = []
  }
}

function toggleSelection(index) {
  const idx = selectedVersions.value.indexOf(index)
  if (idx > -1) {
    selectedVersions.value.splice(idx, 1)
  } else {
    selectedVersions.value.push(index)
  }
}

function clearSelection() {
  selectedVersions.value = []
}

function selectVersion(index) {
  emit('selectVersion', index)
}

function deleteVersion(index) {
  emit('deleteVersion', index)
}

function toggleFavoriteScript(script) {
  emit('toggleFavorite', script)
}

function regenerateVersion(script) {
  emit('regenerate', script)
}

function copyScript(script) {
  emit('copy', script)
}

function exportSelected() {
  const selectedScripts = selectedVersions.value.map(i => props.scripts[i])
  emit('export', selectedScripts)
}

// Scoring functions (simple heuristics)
function scoreTitle(script) {
  if (!script.title) return 50
  let score = 60
  if (script.title.includes('！') || script.title.includes('?')) score += 10
  if (script.title.match(/\d+/)?.length) score += 10
  if (script.title.length > 10 && script.title.length < 30) score += 10
  if (script.alternativeTitles?.length > 0) score += 10
  return Math.min(score, 100)
}

function scoreHook(script) {
  if (!script.hook) return 50
  let score = 60
  if (script.hook.includes('？') || script.hook.includes('！')) score += 15
  if (script.hook.match(/\d+/)?.length) score += 10
  if (script.hook.includes('你') || script.hook.includes('我')) score += 10
  if (script.hook.length > 20 && script.hook.length < 60) score += 5
  return Math.min(score, 100)
}
</script>

<style scoped>
.version-compare {
  height: 100%;
  display: flex;
  flex-direction: column;
  background: var(--glass-bg);
  border-radius: var(--border-radius);
  border: 1px solid var(--glass-border);
  overflow: hidden;
}

.compare-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px;
  border-bottom: 1px solid var(--glass-border);
  flex-shrink: 0;
}

.compare-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
}

.compare-icon {
  font-size: 20px;
}

.compare-actions {
  display: flex;
  gap: 10px;
}

.compare-btn {
  padding: 8px 16px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 500;
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.compare-btn:hover {
  border-color: var(--neon-blue);
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.1);
}

.compare-btn.primary {
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  border: none;
  color: white;
}

.compare-btn.primary:hover {
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.4);
}

/* Empty State */
.compare-empty {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  color: var(--text-muted);
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
  opacity: 0.5;
}

.empty-text {
  font-size: 14px;
  margin-bottom: 8px;
}

.empty-hint {
  font-size: 12px;
  color: var(--text-muted);
}

/* Version Cards */
.version-cards-wrapper {
  flex: 1;
  overflow: hidden;
  position: relative;
}

.version-cards-scroll {
  height: 100%;
  overflow-y: auto;
  padding: 20px;
}

.version-card {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  margin-bottom: 16px;
  transition: var(--transition);
  overflow: hidden;
  position: relative;
}

.version-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--neon-blue), var(--neon-purple), transparent);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.version-card:hover::before,
.version-card.is-active::before {
  opacity: 1;
}

.version-card:hover,
.version-card.is-active {
  background: var(--glass-hover);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.15);
  transform: translateY(-2px);
}

.version-card.is-active {
  border-color: var(--neon-blue);
}

.version-card.is-selected {
  border-color: var(--neon-purple);
  box-shadow: 0 0 20px rgba(180, 74, 255, 0.2);
}

/* Card Header */
.version-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 16px;
  border-bottom: 1px solid var(--glass-border);
}

.version-badge {
  display: flex;
  align-items: center;
  gap: 8px;
}

.version-number {
  padding: 4px 10px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
  color: var(--neon-blue);
  font-size: 12px;
  font-weight: 700;
  border-radius: 6px;
  border: 1px solid rgba(0, 212, 255, 0.3);
}

.favorite-mark {
  font-size: 14px;
}

.version-actions {
  display: flex;
  gap: 4px;
}

.version-action-btn {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  color: var(--text-secondary);
  font-size: 14px;
  border-radius: 6px;
  cursor: pointer;
  transition: var(--transition);
}

.version-action-btn:hover {
  background: rgba(0, 212, 255, 0.1);
  color: var(--neon-blue);
}

.version-action-btn.delete:hover {
  background: rgba(255, 71, 87, 0.1);
  color: var(--error);
}

.version-action-btn.select {
  width: auto;
  padding: 0 8px;
  font-size: 12px;
  font-weight: 600;
}

.version-action-btn.select.selected {
  background: linear-gradient(135deg, var(--neon-purple), var(--neon-pink));
  color: white;
}

/* Card Content */
.version-card-content {
  padding: 16px;
  cursor: pointer;
}

.version-title {
  margin-bottom: 12px;
}

.title-label {
  font-size: 11px;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  display: block;
  margin-bottom: 6px;
}

.title-text {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.version-stats {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.stat-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 10px;
  background: var(--glass-bg);
  border-radius: 6px;
  border: 1px solid var(--glass-border);
}

.stat-icon {
  font-size: 12px;
}

.stat-value {
  font-size: 12px;
  color: var(--text-secondary);
  font-weight: 500;
}

.version-hook {
  margin-bottom: 12px;
  padding: 10px;
  background: linear-gradient(135deg, rgba(255, 45, 149, 0.05), rgba(180, 74, 255, 0.05));
  border-radius: 8px;
  border-left: 3px solid var(--neon-pink);
}

.hook-label {
  font-size: 11px;
  color: var(--neon-pink);
  display: block;
  margin-bottom: 4px;
}

.hook-text {
  font-size: 13px;
  color: var(--text-secondary);
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

/* Score Preview */
.version-score {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.score-item {
  display: flex;
  align-items: center;
  gap: 10px;
}

.score-label {
  font-size: 12px;
  color: var(--text-muted);
  min-width: 70px;
}

.score-bar {
  flex: 1;
  height: 6px;
  background: var(--glass-border);
  border-radius: 3px;
  overflow: hidden;
}

.score-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--neon-blue), var(--neon-purple));
  border-radius: 3px;
  transition: width 0.5s ease;
}

.score-value {
  font-size: 12px;
  font-weight: 600;
  color: var(--neon-blue);
  min-width: 35px;
  text-align: right;
}

/* Card Footer */
.version-card-footer {
  display: flex;
  gap: 10px;
  padding: 12px 16px 16px;
}

.footer-btn {
  flex: 1;
  padding: 10px;
  border: none;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: var(--transition);
}

.footer-btn.view {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.15), rgba(180, 74, 255, 0.15));
  color: var(--neon-blue);
  border: 1px solid rgba(0, 212, 255, 0.3);
}

.footer-btn.view:hover {
  background: linear-gradient(135deg, var(--neon-blue), var(--neon-purple));
  color: white;
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.4);
}

.footer-btn.regenerate {
  background: var(--glass-bg);
  color: var(--text-secondary);
  border: 1px solid var(--glass-border);
}

.footer-btn.regenerate:hover {
  border-color: var(--neon-purple);
  color: var(--neon-purple);
  background: rgba(180, 74, 255, 0.1);
}

/* Compare View */
.compare-view {
  margin-top: 16px;
  padding: 16px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.05), rgba(180, 74, 255, 0.05));
  border-radius: 12px;
  border: 1px solid rgba(0, 212, 255, 0.2);
}

.compare-view-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.compare-view-header h4 {
  font-size: 14px;
  font-weight: 600;
  color: var(--neon-blue);
}

.close-compare-btn {
  padding: 6px 12px;
  background: transparent;
  border: 1px solid var(--glass-border);
  color: var(--text-secondary);
  font-size: 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: var(--transition);
}

.close-compare-btn:hover {
  border-color: var(--error);
  color: var(--error);
}

.compare-table {
  display: flex;
  flex-direction: column;
  gap: 1px;
  background: var(--glass-border);
  border-radius: 8px;
  overflow: hidden;
}

.compare-row {
  display: flex;
  background: var(--glass-bg);
}

.compare-row.header {
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.2), rgba(180, 74, 255, 0.2));
}

.compare-cell {
  flex: 1;
  padding: 10px 12px;
  font-size: 12px;
  color: var(--text-secondary);
  min-width: 0;
}

.compare-row.header .compare-cell {
  font-weight: 600;
  color: var(--text-primary);
}

.compare-cell.label {
  color: var(--text-muted);
  font-weight: 500;
  max-width: 100px;
}
</style>
