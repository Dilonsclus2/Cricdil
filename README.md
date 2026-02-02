<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <title>🏏 Cricket Tournament Live Score</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: #fff;
    }.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
}

h1, h2 {
  text-align: center;
}

.card {
  background: rgba(0,0,0,0.6);
  border-radius: 16px;
  padding: 20px;
  margin: 15px 0;
  box-shadow: 0 5px 15px rgba(0,0,0,0.4);
}

.teams {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

input, button, textarea {
  width: 100%;
  padding: 10px;
  margin: 6px 0;
  border-radius: 8px;
  border: none;
  font-size: 16px;
}

input, textarea {
  background: #222;
  color: #fff;
}

button {
  background: #00c853;
  color: #000;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #00e676;
}

.score {
  display: flex;
  justify-content: space-around;
  text-align: center;
  flex-wrap: wrap;
}

.score div {
  margin: 10px;
}

.big {
  font-size: 32px;
  font-weight: bold;
}

.controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
  margin-top: 10px;
}

footer {
  text-align: center;
  margin-top: 20px;
  opacity: 0.7;
  font-size: 14px;
}

  </style>
</head>
<body><div class="container">  <h1>🏏 Cricket Tournament Live Scoreboard</h1>  <!-- Team Setup -->  <div class="card">
    <h2>Match Setup</h2><label>Team 1 Name</label>
<input id="team1" placeholder="Enter Team 1 Name">

<label>Team 2 Name</label>
<input id="team2" placeholder="Enter Team 2 Name">

<label>Overs (Max)</label>
<input id="maxOvers" type="number" value="20">

<label>Target (Optional)</label>
<input id="target" type="number" placeholder="Enter Target Runs">

<button onclick="startMatch()">Start Match</button>

  </div>  <!-- Players -->  <div class="card teams"><div>
  <h3>Team 1 Players</h3>
  <textarea id="players1" rows="8" placeholder="Enter players (one per line)"></textarea>
</div>

<div>
  <h3>Team 2 Players</h3>
  <textarea id="players2" rows="8" placeholder="Enter players (one per line)"></textarea>
</div>

  </div>  <!-- Scoreboard -->  <div class="card">
    <h2 id="matchTitle">Live Score</h2><div class="score">
  <div>
    <div>Runs</div>
    <div class="big" id="runs">0</div>
  </div>

  <div>
    <div>Wickets</div>
    <div class="big" id="wickets">0</div>
  </div>

  <div>
    <div>Overs</div>
    <div class="big" id="overs">0.0</div>
  </div>

  <div>
    <div>Target</div>
    <div class="big" id="showTarget">-</div>
  </div>
</div>

<!-- Controls -->
<div class="controls">
  <button onclick="addRun(1)">+1 Run</button>
  <button onclick="addRun(2)">+2 Runs</button>
  <button onclick="addRun(3)">+3 Runs</button>
  <button onclick="addRun(4)">+4 Runs</button>
  <button onclick="addRun(6)">+6 Runs</button>
  <button onclick="addBall()">Ball</button>
  <button onclick="addWicket()">Wicket</button>
  <button onclick="resetMatch()">Reset</button>
</div>

  </div>  <footer>
    Powered by Live Cricket Score System
  </footer></div><script>
  let runs = 0;
  let wickets = 0;
  let balls = 0;
  let maxOvers = 20;
  let target = null;

  function startMatch() {
    const t1 = document.getElementById("team1").value || "Team 1";
    const t2 = document.getElementById("team2").value || "Team 2";

    maxOvers = parseInt(document.getElementById("maxOvers").value) || 20;

    const t = document.getElementById("target").value;
    target = t ? parseInt(t) : null;

    document.getElementById("matchTitle").innerText = `${t1} vs ${t2}`;

    document.getElementById("showTarget").innerText = target ? target : "-";

    resetScore();
  }

  function resetScore() {
    runs = 0;
    wickets = 0;
    balls = 0;
    updateUI();
  }

  function addRun(r) {
    runs += r;
    addBall();
  }

  function addBall() {
    balls++;

    const maxBalls = maxOvers * 6;

    if (balls >= maxBalls) {
      alert("Innings Over!");
      balls = maxBalls;
    }

    updateUI();
    checkTarget();
  }

  function addWicket() {
    wickets++;
    addBall();

    if (wickets >= 10) {
      alert("All Out!");
    }
  }

  function updateUI() {
    document.getElementById("runs").innerText = runs;
    document.getElementById("wickets").innerText = wickets;

    const overs = Math.floor(balls / 6);
    const rem = balls % 6;

    document.getElementById("overs").innerText = overs + "." + rem;
  }

  function checkTarget() {
    if (target && runs >= target) {
      alert("Target Achieved! 🎉");
    }
  }

  function resetMatch() {
    if (confirm("Reset match?")) {
      resetScore();
    }
  }
</script></body>
</html>
