# Valentine
Valentine
<!DOCTYPE html>
<html>
<head>
  <title>Valentine?</title>
  <style>
    body {
      background: #ffd6e7;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: Arial;
    }
    .box {
      background: white;
      padding: 30px;
      border-radius: 15px;
      text-align: center;
    }
    button {
      padding: 12px 20px;
      border: none;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
    }
    #yes {
      background: #ff4d6d;
      color: white;
    }
    #no {
      background: #ddd;
      margin-left: 10px;
      position: absolute;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>Lavina, will you be my Valentine? ❤️</h2>
  <button id="yes" onclick="yesClicked()">Yes</button>
  <button id="no" onmouseover="moveNo()">No</button>
  <p style="font-size:12px;">"No" seems a bit shy 😈</p>
</div>

<script>
function moveNo() {
  const no = document.getElementById("no");
  no.style.left = Math.random()*300 + "px";
  no.style.top = Math.random()*300 + "px";
}

function yesClicked() {
  document.body.innerHTML = `
    <div style="text-align:center;">
      <h1>YAY!!! 🎉❤️</h1>
      <p>I love you, Lavina.</p>
    </div>
  `;
}
</script>

</body>
</html>
