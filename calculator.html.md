<!DOCTYPE html>  
<html lang="ar">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1" />  
<title>حاسبة</title>  
<style>  
  :root {  
    --color-black: #000;  
    --color-white: #fff;  
    --color-orange: #ff6600;  
  }  
  
  body {  
    margin: 0; padding: 0;  
    font-family: Arial, sans-serif;  
    direction: rtl;  
    background-color: var(--color-black);  
    color: var(--color-white);  
    transition: background-color 0.3s, color 0.3s;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    height: 100vh;  
  }  
  
  body.light {  
    background-color: var(--color-white);  
    color: var(--color-black);  
  }  
  
  #settingsBtn {  
    position: fixed;  
    top: 10px;  
    left: 10px;  
    background-color: var(--color-orange);  
    border: none;  
    padding: 6px 10px;  
    font-size: 18px;  
    cursor: pointer;  
    border-radius: 6px;  
    color: var(--color-black);  
    z-index: 1000;  
    width: 32px;  
    height: 32px;  
    line-height: 18px;  
    text-align: center;  
  }  
  
  #settingsPanel {  
    position: fixed;  
    top: 50px;  
    left: 10px;  
    background-color: var(--color-black);  
    border: 2px solid var(--color-orange);  
    border-radius: 8px;  
    padding: 15px 20px;  
    display: none;  
    z-index: 999;  
  }  
  
  #settingsPanel.light {  
    background-color: var(--color-white);  
    border-color: var(--color-orange);  
  }  
  
  #settingsPanel.active {  
    display: block;  
  }  
  
  #calculator {  
    width: 280px;  
    background-color: var(--color-black);  
    border: 2px solid var(--color-orange);  
    border-radius: 12px;  
    padding: 15px;  
    box-sizing: border-box;  
  }  
  
  body.light #calculator {  
    background-color: var(--color-white);  
    border-color: var(--color-orange);  
    color: var(--color-black);  
  }  
  
  #display {  
    width: 100%;  
    height: 45px;  
    font-size: 22px;  
    text-align: right;  
    padding: 8px 10px;  
    box-sizing: border-box;  
    border: 2px solid var(--color-orange);  
    border-radius: 6px;  
    background-color: inherit;  
    color: inherit;  
  }  
  
  .btn-grid {  
    display: grid;  
    grid-template-columns: repeat(5, 1fr);  
    gap: 8px;  
    margin-top: 15px;  
  }  
  
  button {  
    padding: 12px 0;  
    font-size: 18px;  
    border: none;  
    border-radius: 6px;  
    cursor: pointer;  
    background-color: var(--color-orange);  
    color: var(--color-black);  
    transition: filter 0.2s;  
  }  
  
  button.operator {  
    background-color: #cc5200;  
  }  
  
  button:hover {  
    filter: brightness(0.85);  
  }  
</style>  
</head>  
<body>  
<button id="settingsBtn" title="الإعدادات">⚙️</button>  
  
<div id="settingsPanel">  
  <label>  
    <input type="radio" name="theme" value="dark" checked /> داكن  
  </label><br />  
  <label>  
    <input type="radio" name="theme" value="light" /> فاتح  
  </label>  
</div>  
  
<div id="calculator">  
  <input type="text" id="display" disabled />  
  
  <div class="btn-grid">  
    <button id="deleteBtn">حذف</button>  
    <button class="operator" data-value="*">ضرب</button>  
    <button class="operator" data-value="+">جمع</button>  
    <button class="operator" data-value="-">طرح</button>  
    <button id="dotBtn">.</button>  
  
    <button data-value="1">١</button>  
    <button data-value="2">٢</button>  
    <button data-value="3">٣</button>  
    <button data-value="4">٤</button>  
    <button data-value="5">٥</button>  
  
    <button data-value="6">٦</button>  
    <button data-value="7">٧</button>  
    <button data-value="8">٨</button>  
    <button data-value="9">٩</button>  
    <button data-value="0">٠</button>  
  
    <button id="equalsBtn" style="grid-column: span 5; background-color:#e65100;">=</button>  
  </div>  
</div>  
  
<script>  
  const display = document.getElementById('display');  
  const settingsBtn = document.getElementById('settingsBtn');  
  const settingsPanel = document.getElementById('settingsPanel');  
  const themeRadios = document.querySelectorAll('input[name="theme"]');  
  
  settingsBtn.addEventListener('click', () => {  
    settingsPanel.classList.toggle('active');  
  });  
  
  themeRadios.forEach(radio => {  
    radio.addEventListener('change', e => {  
      if(e.target.value === 'dark') {  
        document.body.classList.remove('light');  
        settingsPanel.classList.remove('light');  
      } else {  
        document.body.classList.add('light');  
        settingsPanel.classList.add('light');  
      }  
    });  
  });  
  
  function appendToDisplay(value) {  
    display.value += value;  
  }  
  
  function deleteLast() {  
    display.value = display.value.slice(0, -1);  
  }  
  
  function calculateResult() {  
    try {  
      if (!display.value) return;  
      const expr = display.value.replace(/[٠-٩]/g, d => '0123456789'[ '٠١٢٣٤٥٦٧٨٩'.indexOf(d) ]);  
      const result = eval(expr);  
      display.value = result.toString();  
    } catch {  
      display.value = 'خطأ';  
    }  
  }  
  
  document.getElementById('deleteBtn').addEventListener('click', deleteLast);  
  document.getElementById('equalsBtn').addEventListener('click', calculateResult);  
  document.getElementById('dotBtn').addEventListener('click', () => appendToDisplay('.'));  
  
  document.querySelectorAll('#calculator button[data-value]').forEach(btn => {  
    btn.addEventListener('click', () => {  
      appendToDisplay(btn.getAttribute('data-value'));  
    });  
  });  
</script>  
</body>  
</html>  
