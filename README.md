<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>حروف مع أحمد</title>

  <style>
    * {
      box-sizing: border-box;
    }

    :root {
      --green: #08a100;
      --green-dark: #058500;
      --orange: #f4a300;
      --orange-dark: #dc8f00;
      --bg: #ececec;
      --panel-top: #f2f2f2;
      --panel-bottom: #e7e7e7;
      --ink: #111111;
      --purple: #9722a8;

      --hex-w: 118px;
      --hex-h: 104px;
      --hex-border: 4px;
      --row-step: 78px;
      --half-col: calc(var(--hex-w) / 2);
      --board-width: calc(var(--half-col) * 11);
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Tahoma", "Arial", sans-serif;
      background:
        radial-gradient(circle at top, rgba(255,255,255,0.45), transparent 28%),
        linear-gradient(180deg, #efefef 0%, #e7e7e7 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 24px;
      color: #222;
    }

    .page {
      width: fit-content;
      max-width: 100%;
    }

    .header {
      display: flex;
      justify-content: flex-start;
      margin-bottom: 18px;
    }

    .logo {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      padding: 12px 18px;
      border-radius: 20px;
      background: rgba(255,255,255,0.94);
      border: 1px solid rgba(0,0,0,0.05);
      box-shadow:
        0 10px 22px rgba(0,0,0,0.08),
        inset 0 1px 0 rgba(255,255,255,0.9);
    }

    .logo-mark {
      width: 22px;
      height: 22px;
      border-radius: 7px;
      overflow: hidden;
      flex-shrink: 0;
      position: relative;
      background:
        linear-gradient(to bottom, var(--green) 0 50%, var(--orange) 50% 100%);
      box-shadow: inset 0 0 0 1px rgba(0,0,0,0.08);
    }

    .logo-mark::before,
    .logo-mark::after {
      content: "";
      position: absolute;
      top: 0;
      bottom: 0;
      width: 4px;
      background: var(--orange);
    }

    .logo-mark::before { right: 0; }
    .logo-mark::after { left: 0; }

    .logo-text {
      font-size: 30px;
      font-weight: 800;
      line-height: 1;
      color: #262626;
    }

    .frame {
      position: relative;
      display: inline-block;
      overflow: hidden;
      border-radius: 42px;
      padding: 28px 30px;
      background:
        linear-gradient(var(--green), var(--green)) top / 100% 30px no-repeat,
        linear-gradient(var(--green), var(--green)) bottom / 100% 30px no-repeat,
        linear-gradient(var(--orange), var(--orange)) left / 28px 100% no-repeat,
        linear-gradient(var(--orange), var(--orange)) right / 28px 100% no-repeat,
        linear-gradient(180deg, var(--panel-top) 0%, var(--panel-bottom) 100%);
      box-shadow:
        0 20px 38px rgba(0,0,0,0.14),
        inset 0 1px 0 rgba(255,255,255,0.4);
    }

    .frame::before {
      content: "";
      position: absolute;
      inset: 10px;
      border-radius: 30px;
      border: 1px solid rgba(0,0,0,0.05);
      pointer-events: none;
    }

    .frame::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background:
        radial-gradient(circle at 10% 10%, rgba(255,255,255,0.2), transparent 18%),
        radial-gradient(circle at 90% 90%, rgba(255,255,255,0.12), transparent 18%);
      pointer-events: none;
    }

    .inner {
      position: relative;
      padding: 24px 26px 30px;
      border-radius: 28px;
      background: transparent;
    }

    .board-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
      width: 100%;
      position: relative;
    }

    .board-wrap::before {
      content: "";
      position: absolute;
      width: min(92%, 760px);
      height: 78%;
      border-radius: 28px;
      background: radial-gradient(circle, rgba(255,255,255,0.22), transparent 72%);
      filter: blur(12px);
      pointer-events: none;
    }

    .board {
      width: var(--board-width);
      margin-inline: auto;
      display: grid;
      grid-template-columns: repeat(11, var(--half-col));
      grid-auto-rows: var(--row-step);
      justify-content: center;
      align-content: center;
      position: relative;
      padding: 6px 0 14px;
    }

    .hex {
      --fill: #fcfcfc;
      --text: var(--purple);

      appearance: none;
      -webkit-appearance: none;
      border: 0;
      outline: none;
      background: transparent;
      padding: 0;
      margin: 0;
      font: inherit;
      color: inherit;
      width: var(--hex-w);
      height: var(--hex-h);
      position: relative;
      display: block;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      isolation: isolate;
      transition: transform 0.12s ease, filter 0.15s ease;
    }

    .hex-outline,
    .hex-fill {
      position: absolute;
      inset: 0;
      clip-path: polygon(
        50% 0%,
        100% 25%,
        100% 75%,
        50% 100%,
        0% 75%,
        0% 25%
      );
      pointer-events: none;
    }

    .hex-outline {
      background: var(--ink);
      filter: drop-shadow(0 7px 10px rgba(0,0,0,0.08));
    }

    .hex-fill {
      inset: var(--hex-border);
      background-color: var(--fill);
      box-shadow:
        inset 0 0 0 1px rgba(255,255,255,0.55),
        inset 0 10px 18px rgba(255,255,255,0.08);
      transition: background-color 0.18s ease;
    }

    .letter {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 2;
      font-size: 28px;
      font-weight: 800;
      line-height: 1;
      color: var(--text);
      text-shadow: 0 1px 0 rgba(255,255,255,0.22);
      pointer-events: none;
      transition: color 0.18s ease;
    }

    .hex.white {
      --fill: #fcfcfc;
      --text: var(--purple);
    }

    .hex.yellow {
      --fill: #ebc137;
      --text: #1b1b1b;
    }

    .hex.green {
      --fill: #47ad67;
      --text: #ffffff;
    }

    .hex.orange {
      --fill: #f5a300;
      --text: #ffffff;
    }

    @media (hover: hover) and (pointer: fine) {
      .hex:hover {
        transform: translateY(-2px);
        filter: brightness(1.01);
      }
    }

    .hex:active {
      transform: scale(0.985);
    }

    .hex:focus-visible .hex-outline {
      filter:
        drop-shadow(0 7px 10px rgba(0,0,0,0.08))
        drop-shadow(0 0 0.5px rgba(0,0,0,0.12));
    }

    .hex:focus-visible .hex-fill {
      box-shadow:
        inset 0 0 0 2px rgba(255,255,255,0.7),
        inset 0 10px 18px rgba(255,255,255,0.08);
    }

    @media (max-width: 1100px) {
      :root {
        --hex-w: 98px;
        --hex-h: 86px;
        --hex-border: 3.5px;
        --row-step: 65px;
      }

      .logo-text {
        font-size: 25px;
      }

      .frame {
        padding: 22px 22px;
      }

      .inner {
        padding: 20px 18px 24px;
      }

      .letter {
        font-size: 23px;
      }
    }

    @media (max-width: 760px) {
      :root {
        --hex-w: 74px;
        --hex-h: 65px;
        --hex-border: 3px;
        --row-step: 49px;
      }

      body {
        padding: 14px;
      }

      .logo {
        padding: 10px 14px;
        border-radius: 16px;
      }

      .logo-text {
        font-size: 20px;
      }

      .frame {
        border-radius: 28px;
        padding: 14px;
        background:
          linear-gradient(var(--green), var(--green)) top / 100% 18px no-repeat,
          linear-gradient(var(--green), var(--green)) bottom / 100% 18px no-repeat,
          linear-gradient(var(--orange), var(--orange)) left / 18px 100% no-repeat,
          linear-gradient(var(--orange), var(--orange)) right / 18px 100% no-repeat,
          linear-gradient(180deg, var(--panel-top) 0%, var(--panel-bottom) 100%);
      }

      .frame::before {
        inset: 8px;
        border-radius: 18px;
      }

      .inner {
        padding: 12px 10px 16px;
      }

      .letter {
        font-size: 18px;
      }
    }
  </style>
</head>
<body>

  <div class="page">
    <div class="header">
      <div class="logo">
        <div class="logo-mark"></div>
        <div class="logo-text">حروف مع أحمد</div>
      </div>
    </div>

    <div class="frame">
      <div class="inner">
        <div class="board-wrap">
          <div class="board" id="board"></div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const letters = [
      "م","ا","ق","س","هـ",
      "ك","ط","ع","و","ل",
      "ف","ن","ص","د","ي",
      "ر","ب","ت","ث","ج",
      "ح","خ","ذ","ز","ش"
    ];

    const colors = ["white", "yellow", "green", "orange"];

    function shuffle(array) {
      const arr = [...array];
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    const shuffled = shuffle(letters);
    const rows = [
      shuffled.slice(0, 5),
      shuffled.slice(5, 10),
      shuffled.slice(10, 15),
      shuffled.slice(15, 20),
      shuffled.slice(20, 25)
    ];

    const board = document.getElementById("board");

    rows.forEach((rowLetters, rowIndex) => {
      rowLetters.forEach((letter, colIndex) => {
        const hex = document.createElement("button");
        hex.type = "button";
        hex.className = "hex white";

        const startCol = (rowIndex % 2 === 0)
          ? 1 + (colIndex * 2)
          : 2 + (colIndex * 2);

        hex.style.gridColumn = `${startCol} / span 2`;
        hex.style.gridRow = String(rowIndex + 1);

        hex.innerHTML = `
          <span class="hex-outline" aria-hidden="true"></span>
          <span class="hex-fill" aria-hidden="true"></span>
          <span class="letter">${letter}</span>
        `;

        let colorIndex = 0;

        hex.addEventListener("click", () => {
          hex.classList.remove(colors[colorIndex]);
          colorIndex = (colorIndex + 1) % colors.length;
          hex.classList.add(colors[colorIndex]);
        });

        board.appendChild(hex);
      });
    });
  </script>

</body>
</html>
