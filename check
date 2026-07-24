<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Heart Moving Text</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      background-color: #000;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }
    /* Fixed heart container (No overall rotation) */
    #ui {
      position: relative;
      width: 0;
      height: 0;
    }
    /* Style matching your CSS snippet */
    #ui .love_word {
      position: absolute;
      color: #ea80b0;
      font-family: Arial, sans-serif;
      font-size: 1.2rem;
      font-weight: bold;
      white-space: nowrap;
      letter-spacing: 2px;
      text-shadow: 0 0 10px #ea80b0, 0 0 20px #ffb6c1;
    }
  </style>
</head>
<body>
  <div id="ui"></div>
  <script>
    const ui = document.getElementById('ui');
    const totalNodes = 70; // Number of points forming the heart outline
    const textStr = "I love you  ";

    // Store text element references for frame animation
    const words = [];
    for (let i = 0; i < totalNodes; i++) {
      const textElem = document.createElement('div');
      textElem.className = 'love_word';
      textElem.innerText = textStr;

      ui.appendChild(textElem);
      words.push(textElem);
    }

    let offset = 0;
    function animate() {
      // Move offset forward continuously to make text flow
      offset += 0.003;
      for (let i = 0; i < totalNodes; i++) {
        // Parametric angle for each node along the heart perimeter
        const t = (Math.PI * 2 * i) / totalNodes + offset;

        // 2D Heart Mathematical Curve
        const x = 16 * Math.pow(Math.sin(t), 3);
        const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));

        // Scale factors for screen dimensions
        const scale = 15;
        const posX = x * scale;
        const posY = y * scale;

        // Tangent angle so text aligns along the heart line tangent
        const dx = 48 * Math.pow(Math.sin(t), 2) * Math.cos(t);
        const dy = 13 * Math.sin(t) - 10 * Math.sin(2 * t) - 6 * Math.sin(3 * t) - 4 * Math.sin(4 * t);
        const angle = Math.atan2(-dy, dx) * (180 / Math.PI);

        // Position individual moving text element
        words[i].style.transform = `translate(${posX}px, ${posY}px) rotate(${angle}deg)`;
      }
      requestAnimationFrame(animate);
    }
    animate();
  </script>
</body>
</html>
