<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Phia, Will You Be My Valentine?</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      max-width: 400px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }

    h1 {
      color: #ff4d6d;
    }

    p {
      font-size: 16px;
      color: #333;
    }

    button {
      margin: 15px;
      padding: 12px 25px;
      font-size: 16px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
    }

    .yes {
      background-color: #ff4d6d;
      color: white;
    }

    .no {
      background-color: #ccc;
      color: #555;
    }

    .hidden {
      display: none;
      margin-top: 20px;
      font-size: 18px;
      color: #ff4d6d;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>ð Phia ð</h1>
    <p>
      Hi love, itâs me â Zangie.<br><br>
      I was going to ask you this in personâ¦  
      but I thought this would be more *us* ð
    </p>

    <p><strong>Will you be my Valentine?</strong></p>

    <button class="yes" onclick="sayYes()">YES ð</button>
    <button class="no" onclick="sayNo()">NO ð</button>

    <div id="yesMessage" class="hidden">
      YAY ð­â¤ï¸  
      Congratulations, youâre officially my Valentine.  
      This comes with unlimited hugs, dumb jokes,  
      and me choosing you every single day.  
      <br><br>â Zangie ð
    </div>

    <div id="noMessage" class="hidden">
      Nice try ð  
      That button doesnât work anyway.
    </div>
  </div>

  <script>
    function sayYes() {
      document.getElementById("yesMessage").style.display = "block";
      document.getElementById("noMessage").style.display = "none";
    }

    function sayNo() {
      document.getElementById("noMessage").style.display = "block";
      document.getElementById("yesMessage").style.display = "none";
    }
  </script>

</body>
</html>

