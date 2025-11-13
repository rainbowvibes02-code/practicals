<!DOCTYPE html>
<html>
<head><title>Canvas Example</title></head>
<body>
<h2>Canvas Drawing</h2>
<canvas id="myCanvas" width="400" height="200" style="border:1px solid black;"></canvas>

<script>
var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");
ctx.fillStyle = "lightblue";
ctx.fillRect(50, 50, 100, 75);
ctx.fillStyle = "red";
ctx.font = "20px Arial";
ctx.fillText("Hello Canvas", 60, 150);
</script>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Geolocation Example</title>
</head>
<body>
<h2>Find My Location</h2>
<button onclick="getLocation()">Get Location</button>
<p id="output"></p>

<script>
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition);
  } else {
    document.getElementById("output").innerHTML = "Geolocation not supported.";
  }
}

function showPosition(position) {
  document.getElementById("output").innerHTML =
    "Latitude: " + position.coords.latitude +
    "<br>Longitude: " + position.coords.longitude;
}
</script>
</body>
</html>





<!DOCTYPE html>
<html>
<head><title>Video Example</title></head>
<body>
<h2>HTML5 Video Example</h2>
<video width="500" controls>
  <source src="video.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
</body>
</html>






<!DOCTYPE html>
<html>
<head>
<style>
ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
  background-color: #333;
  overflow: hidden;
}
li {
  float: left;
}
li a {
  display: block;
  color: white;
  text-align: center;
  padding: 14px 20px;
  text-decoration: none;
}
li a:hover {
  background-color: #111;
}
</style>
</head>
<body>
<ul>
  <li><a href="#home">Home</a></li>
  <li><a href="#about">About</a></li>
  <li><a href="#contact">Contact</a></li>
</ul>
</body>
</html>







<!DOCTYPE html>
<html>
<head><title>Iframe Example</title></head>
<body>
<h2>Using iframe to Embed a Page</h2>
<iframe src="https://www.poornima.edu.in" width="600" height="400"></iframe>
</body>
</html>
