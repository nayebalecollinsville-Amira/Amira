
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMIRA MUSIC</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #090909;
  color: white;
}

header {
  background: linear-gradient(120deg,#b00020,#160000);
  padding: 30px 15px;
  text-align: center;
}

header h1 {
  font-size: 40px;
  letter-spacing: 5px;
  color: white;
}

header p {
  margin-top: 10px;
  color: #ffd4d4;
}

nav {
  background: #191919;
  padding: 15px;
  text-align: center;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
  font-weight: bold;
}

.hero {
  padding: 55px 20px;
  text-align: center;
  background: linear-gradient(135deg,#260000,#111);
}

.hero h2 {
  color: #ff334f;
  font-size: 30px;
  margin-bottom: 15px;
}

.hero p {
  color: #ccc;
  margin-bottom: 20px;
}

.btn {
  background: #e60026;
  color: white;
  border: none;
  padding: 12px 22px;
  border-radius: 25px;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
}

section {
  padding: 35px 18px;
}

section h2 {
  color: #ff334f;
  margin-bottom: 20px;
}

.music-card {
  background: #1c1c1c;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 15px;
}

.music-card p {
  color: #bbb;
  margin: 10px 0;
}

audio {
  width: 100%;
  margin-top: 10px;
}

input {
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border-radius: 8px;
  border: none;
}

footer {
  background: #181818;
  padding: 25px;
  text-align: center;
  color: #aaa;
}
</style>
</head>

<body>

<header>
<h1>AMIRA</h1>
<p>Your Home of Music and Entertainment</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#music">Music</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>

<div class="hero" id="home">
<h2>WELCOME TO AMIRA MUSIC</h2>
<p>Discover music, enjoy sounds and explore new artists.</p>
<a href="#music" class="btn">Explore Music</a>
</div>

<section id="music">
<h2>🎵 Latest Music</h2>

<div class="music-card">
<h3>Song One</h3>
<p>Artist: AMIRA</p>
<audio controls>
<source src="song1.mp3" type="audio/mpeg">
</audio>
</div>

<div class="music-card">
<h3>Song Two</h3>
<p>Artist: AMIRA</p>
<audio controls>
<source src="song2.mp3" type="audio/mpeg">
</audio>
</div>

<div class="music-card">
<h3>Song Three</h3>
<p>Artist: AMIRA</p>
<audio controls>
<source src="song3.mp3" type="audio/mpeg">
</audio>
</div>
</section>

<section id="about">
<h2>About AMIRA</h2>
<p>
AMIRA is a music platform created for music lovers.
Discover songs, explore artists and enjoy great entertainment.
</p>
</section>

<section id="contact">
<h2>Contact Us</h2>
<p>Have questions or want to share your music?</p>
<input type="text" placeholder="Your name">
<input type="email" placeholder="Your email">
<input type="text" placeholder="Your message">
<button class="btn" onclick="sendMessage()">Send Message</button>
</section>

<footer>
<p>© 2026 AMIRA MUSIC. All Rights Reserved.</p>
<p>Made for Music Lovers ❤️</p>
</footer>

<script>
function sendMessage() {
  alert("Thank you for contacting AMIRA MUSIC!");
}
</script>

</body>
</html>


