<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  overflow: hidden;
}

.container {
  background: white;
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  width: 90%;
  max-width: 400px;
}

h1 {
  color: #333;
}

.valentine {
  color: #7CFC00;
}

img {
  width: 150px;
  margin: 15px 0;
}

.buttons {
  margin-top: 20px;
}

button {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.2s;
}

#yes {
  background: hotpink;
  color: white;
}

#no {
  background: #ccc;
  margin-left: 10px;
}

#msg {
  margin-top: 15px;
  font-size: 18px;
  color: #e91e63;
}

.heart {
  position: fixed;
  pointer-events: none;
  user-select: none;
  z-index: 9999;
}
</style>
</head>
<body>

<!-- Romantic Background Music -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>

<div class="container">
  <h1>Be My <span class="valentine">Valentine</span></h1>

  <img src="https://media.tenor.com/0AVbKGY_MxMAAAAi/teddy-bear-love.gif" alt="Teddy Bear GIF">

  <p>Will you be my Valentine, <b>Jenika</b>?</p>

  <div class="buttons">
    <button id="yes">Yes</button>
    <button id="no">No</button>
  </div>

  <p id="msg"></p>
</div>

<script>
const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const msg = document.getElementById("msg");

let size = 16;
let index = 0;
const messages = [
  "Are you sure?", 
  "Please 🥺", 
  "Think again...", 
  "Don't break my heart 💔", 
  "Last chance 😭"
];

noBtn.addEventListener("click", () => {
  noBtn.innerText = messages[index % messages.length];
  index++;
  size += 8;
  yesBtn.style.fontSize = size + "px";
  spawnHeart();
});

yesBtn.addEventListener("click", () => {
  msg.innerHTML = "Yay! I love you ❤️";
  for (let i = 0; i < 30; i++) spawnHeart();
});

function spawnHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerText = "❤️";
  heart.style.left = Math.random() * 100 + "%";
  heart.style.top = "100%";
  heart.style.fontSize = (20 + Math.random() * 20) + "px";
  document.body.appendChild(heart);

  heart.animate([
    { transform: "translateY(0)" },
    { transform: "translateY(-100vh)" }
  ], { duration: 2000 + Math.random() * 1000 });

  setTimeout(() => heart.remove(), 3000);
}
</script>

</body>
</html>
