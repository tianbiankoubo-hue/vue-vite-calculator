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
      <span class="preview-value">{{ preview }}</span>
      <span class="result-value">{{ result }}</span>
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
        <button class="btn btn-function" @click="handlePercent()">%</button>
        <button class="btn btn-function" @click="handleCE()">CE</button>
        <button class="btn btn-function" @click="handleC()">C</button>
        <button class="btn btn-function" @click="handleBackspace()">⌫</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-function" @click="handleReciprocal()">1/x</button>
        <button class="btn btn-function" @click="handleSquare()">x²</button>
        <button class="btn btn-function" @click="handleSquareRoot()">√x</button>
        <button class="btn btn-operator" @click="handleOperator('/')">÷</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number" @click="handleNumber('7')">7</button>
        <button class="btn btn-number" @click="handleNumber('8')">8</button>
        <button class="btn btn-number" @click="handleNumber('9')">9</button>
        <button class="btn btn-operator" @click="handleOperator('*')">×</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number" @click="handleNumber('4')">4</button>
        <button class="btn btn-number" @click="handleNumber('5')">5</button>
        <button class="btn btn-number" @click="handleNumber('6')">6</button>
        <button class="btn btn-operator" @click="handleOperator('-')">−</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-number" @click="handleNumber('1')">1</button>
        <button class="btn btn-number" @click="handleNumber('2')">2</button>
        <button class="btn btn-number" @click="handleNumber('3')">3</button>
        <button class="btn btn-operator" @click="handleOperator('+')">+</button>
      </div>
      
      <div class="button-row">
        <button class="btn btn-function" @click="handleNegate()">+/-</button>
        <button class="btn btn-number" @click="handleNumber('0')">0</button>
        <button class="btn btn-function" @click="handleDot()">.</button>
        <button class="btn btn-equals" @click="handleEquals()">=</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const preview = ref('')
const result = ref('0')
const firstOperand = ref(null)
const operator = ref(null)
const isError = ref(false)
const waitingForSecondOperand = ref(false)
const resultLocked = ref(false)
const backspacePressed = ref(false)

const normalizeNumber = (numStr) => {
  if (!numStr) return '0'
  
  const num = parseFloat(numStr)
  
  if (isNaN(num)) return numStr
  
  if (Number.isInteger(num)) {
    return num.toString()
  }
  
  const trimmed = num.toString().replace(/\.?0+$/, '')
  
  if (trimmed === '' || trimmed === '.') {
    return '0'
  }
  
  return trimmed
}

const syncDisplay = (newResult) => {
  const normalized = normalizeNumber(newResult)
  result.value = normalized
  
  if (preview.value) {
    if (preview.value.endsWith('+') || preview.value.endsWith('−') || preview.value.endsWith('×') || preview.value.endsWith('÷')) {
      preview.value = preview.value.slice(0, -1) + normalized + preview.value.slice(-1)
    } else if (preview.value.endsWith('=')) {
      const parts = preview.value.split(/[+\-×÷=]/)
      if (parts.length > 0) {
        const lastPart = parts[parts.length - 1]
        if (lastPart) {
          preview.value = preview.value.slice(0, -lastPart.length - 1) + normalized + '='
        }
      }
    } else {
      preview.value = normalized
    }
  }
}

const handleNumber = (num) => {
  if (isError.value) {
    return
  }
  
  resultLocked.value = false
  backspacePressed.value = false
  
  if (waitingForSecondOperand.value) {
    result.value = num
    waitingForSecondOperand.value = false
  } else {
    if (result.value === '0') {
      result.value = num
    } else {
      result.value += num
    }
  }
}

const handleDot = () => {
  if (isError.value) {
    return
  }
  
  resultLocked.value = false
  backspacePressed.value = false
  
  if (waitingForSecondOperand.value) {
    result.value = '0.'
    waitingForSecondOperand.value = false
  } else if (!result.value.includes('.')) {
    result.value += '.'
  }
}

const handleOperator = (op) => {
  if (isError.value) {
    return
  }
  
  if (firstOperand.value === null) {
    const normalized = normalizeNumber(result.value)
    firstOperand.value = parseFloat(normalized)
    operator.value = op
    preview.value = normalized + getOperatorDisplay(op)
    result.value = normalized
    waitingForSecondOperand.value = true
  } else if (waitingForSecondOperand.value) {
    const normalized = normalizeNumber(result.value)
    firstOperand.value = parseFloat(normalized)
    operator.value = op
    preview.value = normalized + getOperatorDisplay(op)
    result.value = normalized
  } else {
    const normalized = normalizeNumber(result.value)
    const secondOperand = parseFloat(normalized)
    const tempResult = calculate(firstOperand.value, operator.value, secondOperand)
    
    if (tempResult === 'error') {
      return
    }
    
    const resultNormalized = normalizeNumber(tempResult.toString())
    firstOperand.value = parseFloat(resultNormalized)
    operator.value = op
    result.value = resultNormalized
    preview.value = resultNormalized + getOperatorDisplay(op)
    waitingForSecondOperand.value = true
  }
}

const getOperatorDisplay = (op) => {
  const operators = {
    '+': '+',
    '-': '−',
    '*': '×',
    '/': '÷'
  }
  return operators[op] || op
}

const calculate = (a, op, b) => {
  switch (op) {
    case '+':
      return a + b
    case '-':
      return a - b
    case '*':
      return a * b
    case '/':
      if (b === 0) {
        return 'error'
      }
      return a / b
    default:
      return b
  }
}

const handleEquals = () => {
  if (isError.value || firstOperand.value === null || waitingForSecondOperand.value) {
    return
  }
  
  const normalizedFirst = normalizeNumber(firstOperand.value.toString())
  const normalizedSecond = normalizeNumber(result.value)
  const secondOperand = parseFloat(normalizedSecond)
  
  if (operator.value === '/' && secondOperand === 0) {
    result.value = '除数不能为 0'
    isError.value = true
    return
  }
  
  const finalResult = calculate(parseFloat(normalizedFirst), operator.value, secondOperand)
  
  if (typeof finalResult === 'number') {
    if (isFinite(finalResult)) {
      const resultNormalized = normalizeNumber(finalResult.toString())
      preview.value = normalizedFirst + getOperatorDisplay(operator.value) + normalizedSecond + '='
      result.value = resultNormalized
      firstOperand.value = parseFloat(resultNormalized)
      operator.value = null
      waitingForSecondOperand.value = true
      resultLocked.value = true
      backspacePressed.value = false
    } else {
      result.value = '数值溢出'
      isError.value = true
    }
  }
}

const formatNumber = (num) => {
  if (Number.isInteger(num)) {
    return num.toString()
  }
  return num.toString()
}

const handleC = () => {
  preview.value = ''
  result.value = '0'
  firstOperand.value = null
  operator.value = null
  isError.value = false
  waitingForSecondOperand.value = false
  resultLocked.value = false
  backspacePressed.value = false
}

const handleCE = () => {
  if (!isError.value) {
    result.value = '0'
    waitingForSecondOperand.value = false
  }
}

const handleBackspace = () => {
  if (isError.value) {
    handleC()
    return
  }
  
  if (resultLocked.value) {
    if (!backspacePressed.value) {
      preview.value = ''
      backspacePressed.value = true
    }
    return
  }
  
  if (result.value.length > 1) {
    result.value = result.value.slice(0, -1)
  } else {
    result.value = '0'
  }
}

const handleReciprocal = () => {
  if (isError.value) {
    return
  }
  
  const normalized = normalizeNumber(result.value)
  const num = parseFloat(normalized)
  
  if (num === 0) {
    result.value = '除数不能为 0'
    isError.value = true
    return
  }
  
  const reciprocal = 1 / num
  
  if (isFinite(reciprocal)) {
    const resultNormalized = normalizeNumber(reciprocal.toString())
    preview.value = '1/(' + normalized + ')'
    result.value = resultNormalized
    firstOperand.value = null
    operator.value = null
    waitingForSecondOperand.value = true
    resultLocked.value = true
    backspacePressed.value = false
  } else {
    result.value = '数值溢出'
    isError.value = true
  }
}

const handleSquare = () => {
  if (isError.value) {
    return
  }
  
  const normalized = normalizeNumber(result.value)
  const num = parseFloat(normalized)
  const square = num * num
  
  if (isFinite(square)) {
    const resultNormalized = normalizeNumber(square.toString())
    preview.value = 'sqr (' + normalized + ')'
    result.value = resultNormalized
    firstOperand.value = null
    operator.value = null
    waitingForSecondOperand.value = true
    resultLocked.value = true
    backspacePressed.value = false
  } else {
    result.value = '数值溢出'
    isError.value = true
  }
}

const handleSquareRoot = () => {
  if (isError.value) {
    return
  }
  
  const normalized = normalizeNumber(result.value)
  const num = parseFloat(normalized)
  
  if (num < 0) {
    result.value = '除数不能为 0'
    isError.value = true
    return
  }
  
  const sqrt = Math.sqrt(num)
  
  if (isFinite(sqrt)) {
    const resultNormalized = normalizeNumber(sqrt.toString())
    preview.value = '√(' + normalized + ')'
    result.value = resultNormalized
    firstOperand.value = null
    operator.value = null
    waitingForSecondOperand.value = true
    resultLocked.value = true
    backspacePressed.value = false
  } else {
    result.value = '数值溢出'
    isError.value = true
  }
}

const handleNegate = () => {
  if (isError.value) {
    return
  }
  
  let tempValue = result.value
  if (tempValue.startsWith('-')) {
    tempValue = tempValue.slice(1)
  } else {
    tempValue = '-' + tempValue
  }
  
  const normalized = normalizeNumber(tempValue)
  result.value = normalized
}

const handlePercent = () => {
  if (isError.value) {
    return
  }
  
  const normalized = normalizeNumber(result.value)
  const num = parseFloat(normalized)
  const percent = num / 100
  
  if (isFinite(percent)) {
    const resultNormalized = normalizeNumber(percent.toString())
    preview.value = normalized + '%'
    result.value = resultNormalized
    firstOperand.value = null
    operator.value = null
    waitingForSecondOperand.value = true
    resultLocked.value = true
    backspacePressed.value = false
  } else {
    result.value = '数值溢出'
    isError.value = true
  }
}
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
  padding: 12px 16px;
  text-align: right;
  min-height: 80px;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  justify-content: flex-end;
}

.preview-value {
  font-size: 16px;
  color: #666;
  font-family: 'Segoe UI', sans-serif;
  min-height: 24px;
}

.result-value {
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
