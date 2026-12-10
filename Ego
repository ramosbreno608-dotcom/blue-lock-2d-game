script.js.
const player = {
  name: "Egoísta",
  overall: 50,
  ego: 0,
  flow: "Bloqueado"
};

function startGame() {
  document.getElementById("menu").hidden = true;
  document.getElementById("story").hidden = false;
}

function choose(choice) {
  const result = document.getElementById("result");

  if (choice === "egoísta") {
    player.ego += 10;
    result.textContent = "Você decidiu marcar seu próprio gol! Ego +10.";
  } else {
    player.ego += 5;
    result.textContent = "Você decidiu trabalhar em equipe! Ego +5.";
  }

  result.textContent += " Ego atual: " + player.ego;
}
