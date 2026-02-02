# Valentine
<!DOCTYPE html>
<html lang="el">
<head>
<meta charset="UTF-8">
<title>Βαλεντίνος 💘</title>
<style>
  body {
    background: #fff0f5;
    font-family: Arial, sans-serif;
    text-align: center;
    margin-top: 100px;
  }
  h1 { color: #ff4d6d; }
  button {
    font-size: 22px;
    padding: 14px 30px;
    margin: 15px;
    cursor: pointer;
  }
  #no {
    position: absolute;
  }
</style>
</head>
<body>

<h1>Θέλεις να γίνεις ο Βαλεντίνος μου; 💕</h1>

<button onclick="yes()">ΝΑΙ 💘</button>
<button id="no" onmouseover="runAway()">Όχι 🙄</button>

<script>
function runAway() {
  const no = document.getElementById("no");
  no.style.left = Math.random() * (window.innerWidth - 100) + "px";
  no.style.top = Math.random() * (window.innerHeight - 50) + "px";
}

function yes() {
  document.body.innerHTML =
    "<h1>ΗΞΕΡΑ ΟΤΙ ΘΑ ΠΕΙΣ ΝΑΙ 😍</h1><p>Ραντεβού 14/2 💋</p>";
}
</script>

</body>
</html>
