# Portal-olvidado
Juego fácil para entretenerte 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>El Portal Olvidado — Aventura 2D</title>
  <style>
    :root {
      --bg: #131522;
      --panel: #1d2136;
      --accent: #ffdd00;
      --accent-text: #131522;
      --text: #f1f3f9;
      --muted: #9aa3c2;
      --border: #2e3454;
    }
    * { box-sizing: border-box; user-select: none; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      padding: 12px;
    }
    header {
      width: 100%;
      max-width: 520px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--panel);
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 10px;
    }
    header h1 {
      font-size: 1rem;
      margin: 0;
    }
    .bmc-btn {
      background: var(--accent);
      color: var(--accent-text);
      text-decoration: none;
      font-weight: 700;
      font-size: 0.85rem;
      padding: 8px 12px;
      border-radius: 8px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: transform 0.15s ease;
    }
    .bmc-btn:hover { transform: scale(1.03); }
    #hud {
      width: 100%;
      max-width: 520px;
      display: flex;
      justify-content: space-between;
      background: var(--panel);
      padding: 8px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 0.9rem;
      margin-bottom: 10px;
    }
    #game-wrap {
      position: relative;
      width: 100%;
      max-width: 520px;
      aspect-ratio: 1 / 1;
      background: #1a261d;
      border: 2px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }
    canvas {
      width: 100%;
      height: 100%;
      display: block;
    }
    #dialog {
      width: 100%;
      max-width: 520px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 14px;
      margin-top: 10px;
      min-height: 58px;
      font-size: 0.92rem;
      line-height: 1.4;
    }
    #controls {
      margin-top: 12px;
      display: grid;
      grid-template-columns: repeat(3, 56px);
      grid-template-rows: repeat(2, 52px);
      gap: 6px;
      justify-content: center;
    }
    .ctrl-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 1.2rem;
      cursor: pointer;
    }
    .ctrl-btn:active { background: #2e3454; }
    #win-modal {
      display: none;
      position: absolute;
      inset: 0;
      background: rgba(13, 15, 26, 0.92);
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
    }
    #win-modal h2 { margin: 0 0 8px; color: var(--accent); }
    #win-modal p { color: var(--muted); margin: 0 0 18px; font-size: 0.95rem; }
    .modal-actions { display: flex; flex-direction: column; gap: 10px; width: 100%; max-width: 260px; }
    .restart-btn {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
      padding: 9px 14px;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <header>
    <h1>⚔️ El Portal Olvidado</h1>
    <a class="bmc-btn" href="https://buymeacoffee.com/wc4760501i" target="_blank" rel="noopener noreferrer">
      ☕ Apoyar
    </a>
  </header>

  <div id="hud">
    <div>Gemas: <strong id="gems">0 / 3</strong></div>
    <div>Inventario: <strong id="inv">Vacío</strong></div>
  </div>

  <div id="game-wrap">
    <canvas id="canvas" width="480" height="480"></canvas>
    <div id="win-modal">
      <h2>✨ ¡Capítulo 1 Completado!</h2>
      <p id="win-stats">Abriste el Portal Antiguo.</p>
      <div class="modal-actions">
        <a class="bmc-btn" style="justify-content:center;" href="https://buymeacoffee.com/wc4760501i" target="_blank" rel="noopener noreferrer">
          ☕ Apoyar el Capítulo 2
        </a>
        <button class="restart-btn" onclick="resetGame()">Jugar de nuevo</button>
      </div>
    </div>
  </div>

  <div id="dialog">Usa las flechas (o WASD) para explorar el bosque y habla con el Sabio 🧙‍♂️.</div>

  <div id="controls">
    <div></div>
    <button class="ctrl-btn" onclick="move(0, -1)">⬆️</button>
    <div></div>
    <button class="ctrl-btn" onclick="move(-1, 0)">⬅️</button>
    <button class="ctrl-btn" onclick="move(0, 1)">⬇️</button>
    <button class="ctrl-btn" onclick="move(1, 0)">➡️</button>
  </div>

  <script>
    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");
    const TILE = 48; // 10x10 celdas

    // # = árbol/muro, . = pasto, S = Sabio, P = Pergamino, C = Cofre, G = Gema, E = Portal
    const BASE_MAP = [
      "##########",
      "#P..#...G#",
      "#...#....#",
      "#..S..##.#",
      "####..#..#",
      "#G....#..#",
      "#..####..#",
      "#........#",
      "#E..#...C#",
      "##########"
    ];

    let map = [];
    let player = { x: 1, y: 3 };
    let gems = 0;
    let hasScroll = false;
    let hasKey = false;

    function resetGame() {
      map = BASE_MAP.map(row => row.split(""));
      player = { x: 1, y: 3 };
      gems = 0;
      hasScroll = false;
      hasKey = false;
      document.getElementById("win-modal").style.display = "none";
      setDialog("Usa las flechas (o WASD) para explorar y habla con el Sabio 🧙‍♂️.");
      updateHUD();
      draw();
    }

    function setDialog(text) {
      document.getElementById("dialog").textContent = text;
    }

    function updateHUD() {
      document.getElementById("gems").textContent = `${gems} / 3`;
      const items = [];
      if (hasScroll) items.push("📜 Pergamino");
      if (hasKey) items.push("🗝️ Llave");
      document.getElementById("inv").textContent = items.length ? items.join(", ") : "Vacío";
    }

    function move(dx, dy) {
      const nx = player.x + dx;
      const ny = player.y + dy;
      const cell = map[ny]?.[nx];
      if (!cell || cell === "#") return;

      if (cell === "S") {
        if (!hasScroll) {
          setDialog("🧙‍♂️ Sabio: «Busca el Pergamino al norte para descifrar cómo abrir el cofre del sureste».");
        } else if (!hasKey) {
          setDialog("🧙‍♂️ Sabio: «¡Ya tienes el Pergamino! Ve al cofre 🧰 del sureste para obtener la llave».");
        } else {
          setDialog("🧙‍♂️ Sabio: «Con esa llave podrás cruzar el Portal ⛩️ al suroeste».");
        }
        return;
      }

      if (cell === "C") {
        if (!hasScroll) {
          setDialog("🧰 El cofre tiene un sello antiguo. Necesitas leer el Pergamino primero.");
        } else if (!hasKey) {
          hasKey = true;
          map[ny][nx] = ".";
          setDialog("🗝️ ¡Descifraste el sello y obtuviste la Llave del Guardián!");
          updateHUD();
        }
        draw();
        return;
      }

      if (cell === "E") {
        if (!hasKey) {
          setDialog("⛩️ El Portal Antiguo está cerrado. Necesitas la Llave del Guardián.");
        } else {
          document.getElementById("win-stats").textContent =
            `Cruzaste el Portal Antiguo con ${gems} de 3 gemas recolectadas.`;
          document.getElementById("win-modal").style.display = "flex";
        }
        return;
      }

      if (cell === "G") {
        gems++;
        map[ny][nx] = ".";
        setDialog("💎 ¡Encontraste una gema brillante!");
        updateHUD();
      } else if (cell === "P") {
        hasScroll = true;
        map[ny][nx] = ".";
        setDialog("📜 ¡Encontraste el Pergamino Antiguo! Ahora puedes abrir el cofre.");
        updateHUD();
      }

      player.x = nx;
      player.y = ny;
      draw();
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.font = "30px serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      const icons = {
        "#": "🌲",
        "S": "🧙‍♂️",
        "P": "📜",
        "C": "🧰",
        "G": "💎",
        "E": "⛩️"
      };

      for (let y = 0; y < 10; y++) {
        for (let x = 0; x < 10; x++) {
          ctx.fillStyle = (x + y) % 2 === 0 ? "#203024" : "#1c2b20";
          ctx.fillRect(x * TILE, y * TILE, TILE, TILE);

          const tile = map[y][x];
          if (icons[tile]) {
            ctx.fillText(icons[tile], x * TILE + TILE / 2, y * TILE + TILE / 2 + 2);
          }
        }
      }

      ctx.fillText("🧝", player.x * TILE + TILE / 2, player.y * TILE + TILE / 2 + 2);
    }

    window.addEventListener("keydown", (e) => {
      const k = e.key.toLowerCase();
      if (k === "arrowup" || k === "w") move(0, -1);
      if (k === "arrowdown" || k === "s") move(0, 1);
      if (k === "arrowleft" || k === "a") move(-1, 0);
      if (k === "arrowright" || k === "d") move(1, 0);
    });

    resetGame();
  </script>
</body>
</html>
