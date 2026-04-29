<template>
  <div class="tech-select" :class="{ 'is-open': isOpen, 'is-disabled': disabled }">
    <div 
      class="tech-select-trigger"
      @click="toggleDropdown"
      @keydown="handleKeydown"
      tabindex="0"
    >
      <span class="tech-select-value">
        {{ displayValue }}
      </span>
      <span class="tech-select-arrow" :class="{ 'is-open': isOpen }">
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
          <path d="M2 4.5L6 8.5L10 4.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </span>
    </div>
    
    <transition name="dropdown">
      <div 
        v-if="isOpen" 
        class="tech-select-dropdown"
        ref="dropdownRef"
      >
        <div class="tech-select-options-wrapper scrollbar-thin">
          <div
            v-for="option in options"
            :key="option.value"
            class="tech-select-option"
            :class="{ 
              'is-selected': modelValue === option.value,
              'is-highlighted': highlightedIndex === options.indexOf(option)
            }"
            @click="selectOption(option)"
            @mouseenter="highlightOption(options.indexOf(option))"
          >
            <span class="tech-select-option-label">
              {{ option.label }}
            </span>
            <span v-if="option.icon" class="tech-select-option-icon">
              {{ option.icon }}
            </span>
            <span v-if="modelValue === option.value" class="tech-select-option-check">
              ✓
            </span>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  modelValue: {
    type: [String, Number],
    default: ''
  },
  options: {
    type: Array,
    default: () => []
  },
  placeholder: {
    type: String,
    default: '请选择'
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)
const highlightedIndex = ref(0)
const dropdownRef = ref(null)

const displayValue = computed(() => {
  const selected = props.options.find(o => o.value === props.modelValue)
  return selected ? selected.label : props.placeholder
})

function toggleDropdown() {
  if (props.disabled) return
  isOpen.value = !isOpen.value
  if (isOpen.value) {
    const selectedIndex = props.options.findIndex(o => o.value === props.modelValue)
    highlightedIndex.value = selectedIndex >= 0 ? selectedIndex : 0
  }
}

function selectOption(option) {
  emit('update:modelValue', option.value)
  isOpen.value = false
}

function highlightOption(index) {
  highlightedIndex.value = index
}

function handleKeydown(e) {
  if (!isOpen.value && (e.key === 'Enter' || e.key === ' ')) {
    e.preventDefault()
    toggleDropdown()
    return
  }

  if (!isOpen.value) return

  switch (e.key) {
    case 'ArrowDown':
      e.preventDefault()
      highlightedIndex.value = Math.min(highlightedIndex.value + 1, props.options.length - 1)
      break
    case 'ArrowUp':
      e.preventDefault()
      highlightedIndex.value = Math.max(highlightedIndex.value - 1, 0)
      break
    case 'Enter':
      e.preventDefault()
      if (props.options[highlightedIndex.value]) {
        selectOption(props.options[highlightedIndex.value])
      }
      break
    case 'Escape':
      e.preventDefault()
      isOpen.value = false
      break
  }
}

function handleClickOutside(e) {
  if (!e.target.closest('.tech-select')) {
    isOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.tech-select {
  position: relative;
  width: 100%;
}

.tech-select-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 12px 16px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 8px;
  color: var(--text-primary);
  font-size: 14px;
  cursor: pointer;
  transition: var(--transition);
  min-height: 44px;
}

.tech-select-trigger:hover {
  border-color: rgba(0, 212, 255, 0.5);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.15);
}

.tech-select.is-open .tech-select-trigger {
  border-color: var(--neon-blue);
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.25);
}

.tech-select.is-disabled .tech-select-trigger {
  opacity: 0.5;
  cursor: not-allowed;
}

.tech-select-value {
  flex: 1;
  text-align: left;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tech-select-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-secondary);
  transition: var(--transition);
  margin-left: 8px;
}

.tech-select-arrow.is-open {
  transform: rotate(180deg);
  color: var(--neon-blue);
}

.tech-select-dropdown {
  position: absolute;
  top: calc(100% + 8px);
  left: 0;
  right: 0;
  z-index: 1000;
  background: linear-gradient(135deg, rgba(18, 18, 26, 0.98), rgba(26, 26, 37, 0.98));
  border: 1px solid var(--glass-border);
  border-radius: 12px;
  box-shadow: 
    0 8px 32px rgba(0, 0, 0, 0.4),
    0 0 40px rgba(0, 212, 255, 0.1),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  overflow: hidden;
  animation: dropdownEnter 0.2s ease-out;
}

.tech-select-dropdown::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.5), rgba(180, 74, 255, 0.5), transparent);
}

.tech-select-options-wrapper {
  max-height: 300px;
  overflow-y: auto;
  padding: 8px;
}

.tech-select-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 14px;
  border-radius: 8px;
  color: var(--text-secondary);
  font-size: 14px;
  cursor: pointer;
  transition: var(--transition);
  margin-bottom: 2px;
  position: relative;
  overflow: hidden;
}

.tech-select-option::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.08), transparent);
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
}

.tech-select-option:last-child {
  margin-bottom: 0;
}

.tech-select-option:hover::before,
.tech-select-option.is-highlighted::before {
  opacity: 1;
}

.tech-select-option:hover,
.tech-select-option.is-highlighted {
  color: var(--neon-blue);
  background: rgba(0, 212, 255, 0.1);
  border-left: 3px solid var(--neon-blue);
  padding-left: 11px;
}

.tech-select-option.is-selected {
  color: var(--neon-purple);
  background: rgba(180, 74, 255, 0.1);
  border-left: 3px solid var(--neon-purple);
  padding-left: 11px;
}

.tech-select-option.is-selected:hover {
  background: rgba(180, 74, 255, 0.15);
}

.tech-select-option-label {
  flex: 1;
}

.tech-select-option-icon {
  margin-left: 8px;
  font-size: 16px;
  opacity: 0.8;
}

.tech-select-option-check {
  margin-left: 12px;
  color: var(--neon-purple);
  font-weight: bold;
  font-size: 14px;
  animation: checkPulse 0.3s ease-out;
}

@keyframes dropdownEnter {
  from {
    opacity: 0;
    transform: translateY(-8px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes checkPulse {
  from {
    transform: scale(0);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.2s ease;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
