# Ex04 Simple Calculator - React Project
## Date:30-11-2026
## Name :Myvizhi S 
## Reg No :212224040209

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
App.jsx
```
import { useState, useEffect } from 'react'
import './App.css'

function App() {
  const [display, setDisplay] = useState('0')
  const [previous, setPrevious] = useState(null)
  const [operator, setOperator] = useState(null)
  const [waiting, setWaiting] = useState(false)

  const formatNumber = (number) => {
    if (!Number.isFinite(number)) return 'Error'
    return String(Number(number.toFixed(10)))
  }

  const inputDigit = (digit) => {
    if (display === 'Error') {
      setDisplay(digit)
      setWaiting(false)
      return
    }

    if (waiting) {
      setDisplay(digit)
      setWaiting(false)
    } else {
      setDisplay(display === '0' ? digit : display + digit)
    }
  }

  const inputDecimal = () => {
    if (display === 'Error' || waiting) {
      setDisplay('0.')
      setWaiting(false)
      return
    }

    if (!display.includes('.')) {
      setDisplay(display + '.')
    }
  }

  const clearAll = () => {
    setDisplay('0')
    setPrevious(null)
    setOperator(null)
    setWaiting(false)
  }

  const deleteLast = () => {
    if (display === 'Error' || waiting) {
      setDisplay('0')
      setWaiting(false)
      return
    }

    setDisplay(display.length > 1 ? display.slice(0, -1) : '0')
  }

  const calculate = (first, second, op) => {
    switch (op) {
      case '+': return first + second
      case '-': return first - second
      case '×': return first * second
      case '÷': return second === 0 ? 'Error' : first / second
      default: return second
    }
  }

  const chooseOperator = (nextOperator) => {
    if (display === 'Error') return

    const inputValue = Number(display)

    if (operator && !waiting) {
      const result = calculate(previous, inputValue, operator)

      if (result === 'Error') {
        setDisplay('Error')
        setPrevious(null)
        setOperator(null)
        setWaiting(true)
        return
      }

      const formatted = formatNumber(result)
      setDisplay(formatted)
      setPrevious(result)
    } else {
      setPrevious(inputValue)
    }

    setOperator(nextOperator)
    setWaiting(true)
  }

  const performCalculation = () => {
    if (operator === null || previous === null || display === 'Error') return

    const result = calculate(previous, Number(display), operator)
    setDisplay(formatNumber(result))
    setPrevious(null)
    setOperator(null)
    setWaiting(true)
  }

  const percentage = () => {
    if (display === 'Error') return
    setDisplay(formatNumber(Number(display) / 100))
    setWaiting(false)
  }

  useEffect(() => {
    const handleKeyDown = (event) => {
      const key = event.key

      if (/^[0-9]$/.test(key)) inputDigit(key)
      else if (key === '.') inputDecimal()
      else if (key === '+') chooseOperator('+')
      else if (key === '-') chooseOperator('-')
      else if (key === '*') chooseOperator('×')
      else if (key === '/') {
        event.preventDefault()
        chooseOperator('÷')
      }
      else if (key === 'Enter' || key === '=') performCalculation()
      else if (key === 'Backspace') deleteLast()
      else if (key === 'Escape') clearAll()
      else if (key === '%') percentage()
    }

    window.addEventListener('keydown', handleKeyDown)
    return () => window.removeEventListener('keydown', handleKeyDown)
  })

  const buttons = [
    { label: 'AC', type: 'utility', action: clearAll },
    { label: 'DEL', type: 'utility', action: deleteLast },
    { label: '%', type: 'utility', action: percentage },
    { label: '÷', type: 'operator', action: () => chooseOperator('÷') },

    { label: '7', action: () => inputDigit('7') },
    { label: '8', action: () => inputDigit('8') },
    { label: '9', action: () => inputDigit('9') },
    { label: '×', type: 'operator', action: () => chooseOperator('×') },

    { label: '4', action: () => inputDigit('4') },
    { label: '5', action: () => inputDigit('5') },
    { label: '6', action: () => inputDigit('6') },
    { label: '-', type: 'operator', action: () => chooseOperator('-') },

    { label: '1', action: () => inputDigit('1') },
    { label: '2', action: () => inputDigit('2') },
    { label: '3', action: () => inputDigit('3') },
    { label: '+', type: 'operator', action: () => chooseOperator('+') },

    { label: '00', action: () => inputDigit('0') && inputDigit('0') },
    { label: '0', action: () => inputDigit('0') },
    { label: '.', action: inputDecimal },
    { label: '=', type: 'equals', action: performCalculation }
  ]

  return (
    <main className="app-container">
      <div className="calculator">

        <header className="calc-header">
          <div className="brand">
            <div className="brand-icon">✦</div>
            <div>
              <h1>CALCIFY</h1>
              <p>SMART CALCULATOR</p>
            </div>
          </div>
          <span className="status-dot"></span>
        </header>

        <section className="display-section">
          <p className="display-label">CURRENT VALUE</p>
          <div className="display">
            <span className="display-number">{display}</span>
          </div>
          <div className="display-bottom">
            <span>STANDARD MODE</span>
            <span>● READY</span>
          </div>
        </section>

        <section className="button-grid">
          {buttons.map((button, index) => (
            <button
              key={index}
              className={`calc-button ${button.type || ''} ${
                button.type === 'operator' && operator === button.label
                  ? 'active'
                  : ''
              }`}
              onClick={button.action}
              aria-label={button.label}
            >
              {button.label}
            </button>
          ))}
        </section>

        <footer className="calc-footer">
          <p>DESIGNED & DEVELOPED BY</p>
          <h3>MYVIZHI S</h3>
          <span>Register No: 212224040209</span>
          <div className="footer-line"></div>
          <small>© 2026 CALCIFY · ALL RIGHTS RESERVED</small>
        </footer>

      </div>
    </main>
  )
}

export default App
```
App.css
```
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'DM Sans', sans-serif;
  background: #f3f6fb;
  color: #182337;
}

.app-container {
  min-height: 100vh;
  position: relative;
  overflow: hidden;
  padding: 55px 25px 30px;
  background:
    linear-gradient(135deg, #f5f8fc 0%, #eaf1fa 100%);
}

.ambient {
  position: absolute;
  border-radius: 50%;
  filter: blur(2px);
  pointer-events: none;
}

.ambient-one {
  width: 420px;
  height: 420px;
  background: #d4e7ff;
  top: -180px;
  right: -100px;
}

.ambient-two {
  width: 300px;
  height: 300px;
  background: #d8f4f0;
  bottom: -130px;
  left: -100px;
}

.workspace {
  position: relative;
  z-index: 1;
  max-width: 1050px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 410px;
  gap: 35px;
  align-items: center;
}

.intro-panel {
  padding: 30px 20px;
  min-height: 650px;
  display: flex;
  flex-direction: column;
}

.logo-mark {
  width: 52px;
  height: 52px;
  display: grid;
  place-items: center;
  border-radius: 17px;
  background: #1d4ed8;
  color: white;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 28px;
  font-weight: 700;
  box-shadow: 0 10px 25px #1d4ed833;
}

.eyebrow {
  margin-top: 65px;
  color: #64809b;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
}

.intro-panel h1 {
  margin-top: 18px;
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(45px, 6vw, 76px);
  line-height: 1.05;
  letter-spacing: -3px;
  color: #182337;
}

.intro-panel h1 span {
  color: #2563eb;
}

.intro-description {
  max-width: 390px;
  margin-top: 25px;
  color: #718096;
  font-size: 15px;
  line-height: 1.8;
}

.feature-list {
  margin-top: 45px;
  display: grid;
  gap: 18px;
}

.feature-list div {
  display: flex;
  align-items: center;
  gap: 15px;
  color: #43556b;
  font-size: 13px;
  font-weight: 600;
}

.feature-number {
  color: #2563eb;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 11px;
}

.intro-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
  padding-top: 35px;
  color: #8ca0b4;
  font-size: 10px;
  letter-spacing: 1.5px;
}

.intro-bottom span:last-child {
  color: #2563eb;
  font-size: 20px;
}

.calculator {
  padding: 28px;
  border-radius: 30px;
  background: rgba(255, 255, 255, 0.82);
  border: 1px solid white;
  box-shadow: 0 30px 90px #56718b26;
  backdrop-filter: blur(20px);
}

.calc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
}

.calc-label {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 2px;
}

.calc-subtitle {
  margin-top: 5px;
  color: #94a3b8;
  font-size: 9px;
  letter-spacing: 1.5px;
}

.live-indicator {
  display: flex;
  align-items: center;
  gap: 7px;
  color: #64748b;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1px;
}

.live-indicator span {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #22c55e;
}

.display-section {
  padding: 22px;
  border-radius: 22px;
  background: #f1f5fa;
  margin-bottom: 20px;
}

.display-label {
  color: #91a1b5;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.expression {
  margin-top: 20px;
  color: #8b9bb0;
  font-size: 13px;
  text-align: right;
  min-height: 18px;
}

.display {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  min-height: 65px;
  overflow: hidden;
}

.display span {
  color: #17243a;
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(35px, 8vw, 49px);
  font-weight: 600;
  white-space: nowrap;
  overflow-x: auto;
  scrollbar-width: none;
}

.button-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.calc-button {
  height: 58px;
  border: none;
  border-radius: 17px;
  background: #f1f5fa;
  color: #334155;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 20px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.18s ease;
}

.calc-button:hover {
  background: #e1eaf5;
  transform: translateY(-2px);
}

.calc-button:active {
  transform: scale(0.94);
}

.calc-button.utility {
  background: #e4edfb;
  color: #2563eb;
  font-size: 13px;
}

.calc-button.operator {
  background: #e4edfb;
  color: #2563eb;
  font-size: 23px;
}

.calc-button.operator.active,
.calc-button.operator:hover {
  background: #2563eb;
  color: white;
}

.calc-button.equals {
  background: #2563eb;
  color: white;
  box-shadow: 0 8px 20px #2563eb33;
}

.calc-button.equals:hover {
  background: #1d4ed8;
}

.history-section {
  margin-top: 23px;
  padding-top: 18px;
  border-top: 1px solid #e8edf4;
}

.history-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.history-heading h2 {
  font-size: 13px;
  font-weight: 700;
}

.history-heading button {
  border: none;
  background: transparent;
  color: #2563eb;
  font-size: 11px;
  cursor: pointer;
}

.empty-history {
  color: #9aa9ba;
  font-size: 12px;
}

.history-item {
  padding: 7px 0;
  color: #64748b;
  font-size: 12px;
  text-align: right;
  overflow-wrap: anywhere;
}

.page-footer {
  position: relative;
  z-index: 1;
  max-width: 1050px;
  margin: 40px auto 0;
  padding: 22px 20px;
  border-top: 1px solid #dbe4ef;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.page-footer div {
  display: grid;
  gap: 6px;
}

.footer-label {
  color: #8a9bb0;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.page-footer strong {
  color: #26364d;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 14px;
}

.footer-copyright {
  color: #8a9bb0;
  font-size: 10px;
  letter-spacing: 1px;
}

@media (max-width: 850px) {
  .workspace {
    grid-template-columns: 1fr;
    max-width: 500px;
  }

  .intro-panel {
    min-height: auto;
    padding: 15px 5px;
  }

  .eyebrow {
    margin-top: 35px;
  }

  .intro-panel h1 {
    font-size: 54px;
  }

  .feature-list {
    margin-top: 25px;
  }

  .intro-bottom {
    display: none;
  }
}

@media (max-width: 520px) {
  .app-container {
    padding: 25px 12px;
  }

  .calculator {
    padding: 20px;
    border-radius: 24px;
  }

  .page-footer {
    flex-wrap: wrap;
    padding: 20px 5px;
  }

  .calc-button {
    height: 55px;
    border-radius: 14px;
  }

  .button-grid {
    gap: 8px;
  }
}
```

## OUTPUT

![alt text](image.png)
## RESULT
The program for developing a simple calculator in React.js is executed successfully.