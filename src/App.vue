<template>
  <div class="calculator">
    <div class="title-bar">
      <div class="title-left">
        <span class="icon">🔢</span>
        <span class="title">计算器</span>
      </div>
      <div class="title-right">
        <button class="window-btn" title="最小化">−</button>
        <button class="window-btn" title="最大化">□</button>
        <button class="window-btn close-btn" title="关闭">✕</button>
      </div>
    </div>
    
    <div class="menu-bar">
      <button class="menu-btn">
        <span class="menu-icon">☰</span>
        <span class="menu-text">标准</span>
      </button>
      <div class="menu-spacer"></div>
      <button class="menu-btn">
        <span class="menu-icon">↻</span>
      </button>
    </div>
    
    <div class="display">
      <span class="display-value">0</span>
    </div>
    
    <div class="memory-bar">
      <button class="memory-btn">MC</button>
      <button class="memory-btn">MR</button>
      <button class="memory-btn">M+</button>
      <button class="memory-btn">M-</button>
      <button class="memory-btn">MS</button>
      <button class="memory-btn">M<sub>∨</sub></button>
    </div>
    
    <div class="buttons">
      <div class="button-row">
        <button class="btn btn-function">%</button>
        <button class="btn btn-function">CE</button>
        <button class="btn btn-function">C</button>
        <button class="btn btn-function">⌫</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-function">1/x</button>
        <button class="btn btn-function">x²</button>
        <button class="btn btn-function">√x</button>
        <button class="btn btn-operator">÷</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number">7</button>
        <button class="btn btn-number">8</button>
        <button class="btn btn-number">9</button>
        <button class="btn btn-operator">×</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number">4</button>
        <button class="btn btn-number">5</button>
        <button class="btn btn-number">6</button>
        <button class="btn btn-operator">−</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number">1</button>
        <button class="btn btn-number">2</button>
        <button class="btn btn-number">3</button>
        <button class="btn btn-operator">+</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-function">+/-</button>
        <button class="btn btn-number">0</button>
        <button class="btn btn-function">.</button>
        <button class="btn btn-equals">=</button>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.calculator {
  background-color: #f3f3f3;
  border-radius: 8px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  user-select: none;
}

.title-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #e0e0e0;
  padding: 8px 12px;
  border-bottom: 1px solid #ccc;
}

.title-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.icon {
  font-size: 16px;
}

.title {
  font-size: 13px;
  font-weight: 500;
  color: #333;
}

.title-right {
  display: flex;
  gap: 1px;
}

.window-btn {
  width: 26px;
  height: 22px;
  border: none;
  background: transparent;
  font-size: 12px;
  color: #666;
  cursor: default;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.15s;
}

.window-btn:hover {
  background-color: rgba(0, 0, 0, 0.1);
}

.close-btn:hover {
  background-color: #e81123;
  color: white;
}

.menu-bar {
  display: flex;
  align-items: center;
  background-color: #f9f9f9;
  padding: 6px 8px;
  border-bottom: 1px solid #e0e0e0;
}

.menu-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 8px;
  border: none;
  background: transparent;
  font-size: 12px;
  color: #333;
  cursor: default;
  border-radius: 3px;
  transition: background-color 0.15s;
}

.menu-btn:hover {
  background-color: rgba(0, 0, 0, 0.08);
}

.menu-icon {
  font-size: 14px;
}

.menu-text {
  font-size: 12px;
}

.menu-spacer {
  flex: 1;
}

.display {
  background-color: #fff;
  padding: 20px 16px;
  text-align: right;
  min-height: 60px;
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
}

.display-value {
  font-size: 40px;
  font-weight: 300;
  color: #000;
  font-family: 'Segoe UI', sans-serif;
}

.memory-bar {
  display: flex;
  border-bottom: 1px solid #e0e0e0;
}

.memory-btn {
  flex: 1;
  padding: 8px 0;
  border: none;
  background: transparent;
  font-size: 11px;
  color: #666;
  cursor: default;
  border-right: 1px solid #e0e0e0;
  transition: background-color 0.15s;
}

.memory-btn:last-child {
  border-right: none;
}

.memory-btn:hover {
  background-color: rgba(0, 0, 0, 0.05);
}

.buttons {
  display: flex;
  flex-direction: column;
}

.button-row {
  display: flex;
}

.btn {
  flex: 1;
  padding: 16px 0;
  border: none;
  font-size: 16px;
  cursor: default;
  transition: background-color 0.15s;
  border-right: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
}

.btn:last-child {
  border-right: none;
}

.button-row:last-child .btn {
  border-bottom: none;
}

.btn-number {
  background-color: #fff;
  color: #000;
  font-weight: 500;
}

.btn-number:hover {
  background-color: #f0f0f0;
}

.btn-function {
  background-color: #f5f5f5;
  color: #333;
}

.btn-function:hover {
  background-color: #e8e8e8;
}

.btn-operator {
  background-color: #e8e8e8;
  color: #333;
  font-size: 20px;
}

.btn-operator:hover {
  background-color: #d8d8d8;
}

.btn-equals {
  background-color: #0066cc;
  color: #fff;
  font-size: 20px;
}

.btn-equals:hover {
  background-color: #0055b3;
}
</style>
