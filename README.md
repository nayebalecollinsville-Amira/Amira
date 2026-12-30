# Amira
Feel at home
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMIRA | Music World</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #090909;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #111;
  padding: 18px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #e50925;
}

.logo {
  font-size: 27px;
  font-weight: bold;
  color: #ff2445;
  letter-spacing: 2px;
}

nav {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 13px;
}

nav a:hover {
  color: #ff2445;
}

.hero {
  padding: 65px 20px;
  text-align: center;
  background: linear-gradient(135deg,#210009,#111,#351000);
}

.hero h1 {
  font-size: 42px;
  color: #ff2445;
  margin-bottom: 15px;
}

.hero p {
  color: #ddd;
  margin-bottom: 25px;
}

.btn {
  display: inline-block;
  background: #e50925;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 25px;
  text-decoration: none;
  cursor: pointer;
}

section {
  padding: 30px 18px;
}

.section-title {
  font-size: 23px;
  margin-bottom: 20px;
  border-left: 4px solid #ff2445;
  padding-left: 10px;
}

.search {
  width: 100%;
  padding: 13px;
  background: #191919;
  border: 1px solid #444;
  color: white;
  border-radius: 8px;
  margin-bottom: 20px;
}

.music-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(145px,1fr));
  gap: 15px;
}

.music-card {
  background: #181818;
  padding: 12px;
  border-radius: 12px;
  transition: .3s;
}

.music-card:hover {
  transform: translateY(-4px);
  background: #252525;
}

.cover {
  width: 100%;
  aspect-ratio: 1;
  border-radius: 9px;
  object-fit: cover;
  background: linear-gradient(135deg,#780019,#e50925,#d59a22);
}

.music-card h3 {
  font-size: 15px;
  margin: 10px 0 5px;
}

.music-card p {
  color: #aaa;
  font-size: 12px;
  margin-bottom: 10px;
}

.play {
  background: #e50925;
  border: none;
  padding: 9px 15px;
  color: white;
  border-radius: 20px;
  cursor: pointer;
}

.music-card a {
  color: #ff5269;
  font-size: 12px;
}

.artist-box {
  background: linear-gradient(120deg,#30000b,#191919);
  padding: 25px;
  border-radius: 12px;
  margin-top: 15px;
}

.artist-box h3 {
  color: #ff5269;
  margin-bottom: 10px;
}

.news {
  background: #181818;
  padding: 18px;
  margin-bottom: 12px;
  border-radius: 9px;
}

.news h3 {
  color: #ff5269;
  margin-bottom: 8px;
}

.news p {
  color: #bbb;
  font-size: 14px;
}

.contact {
  text-align: center;
  background: #171717;
  padding: 30px 15px;
}

.contact a {
  color: #ff5269;
}

footer {
  text-align: center;
  padding: 20px;
  color: #888;
  font-size: 13px;
  border-top: 1px solid #333;
}

.player {
  position: sticky;
  bottom: 0;
  background: #222;
  padding: 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  border-top: 2px solid #e50925;
}

.player audio {
  width: 65%;
}

@media(max-width:500px) {
  header {
    flex-direction: column;
    gap: 13px;
  }

  .hero h1 {
    font-size: 34px;
  }

  nav {
    justify-content: center;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">AMIRA 🎵</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#music">Music</a>
    <a href="#artists">Artists</a>
    <a href="#news">News</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>WELCOME TO AMIRA</h1>
  <p>Your world of music, entertainment and new vibes.</p>
  <a href="#music" class="btn">Explore Music</a>
</div>

<section id="music">
  <h2 class="section-title">🔥 Latest Music</h2>

  <input
    type="search"
    id="search"
    class="search"
    placeholder="Search songs or artists..."
  >

  <div class="music-grid" id="musicGrid">

    <div class="music-card">
      <img class="cover"
      src="https://images.unsplash.com/photo-1516280440614-37939bbacd81?w=400"
      alt="Music artwork">
      <h3>Sample Song One</h3>
      <p>Featured Artist</p>
      <button class="play"
      onclick="playSong('Sample Song One', '')">Play</button>
    </div>

    <div class="music-card">
      <img class="cover"
      src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?w=400"
      alt="Concert artwork">
      <h3>Sample Song Two</h3>
      <p>New Artist</p>
      <button class="play"
      onclick="playSong('Sample Song Two', '')">Play</button>
    </div>

    <div class="music-card">
      <img class="cover"
      src="https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=400"
      alt="Studio artwork">
      <h3>Sample Song Three</h3>
      <p>Music Star</p>
      <button class="play"
      onclick="playSong('Sample Song Three', '')">Play</button>
    </div>

  </div>
  <p style="color:#aaa;font-size:12px;margin-top:15px">
    These are demonstration cards. Add real releases and authorised listening links.
  </p>
</section>

<section id="artists">
  <h2 class="section-title">⭐ Featured Artists</h2>

  <div class="artist-box">
    <h3>Ugandan Music</h3>
    <p>Discover talented Ugandan musicians and their latest releases.</p>
  </div>

  <div class="artist-box">
    <h3>International Music</h3>
    <p>Explore music from artists around the world.</p>
  </div>

  <div class="artist-box">
    <h3>Upcoming Artists</h3>
    <p>Discover fresh talent and rising musicians.</p>
  </div>
</section>

<section id="news">
  <h2 class="section-title">📰 Music Updates</h2>

  <div class="news">
    <h3>Latest Music Releases</h3>
    <p>Follow new music releases and updates from your favourite artists.</p>
  </div>

  <div class="news">
    <h3>Music Entertainment</h3>
    <p>Stay informed about music events and entertainment.</p>
  </div>

  <div class="news">
    <h3>Artist Spotlight</h3>
    <p>Meet upcoming artists and discover their stories.</p>
  </div>
</section>

<section>
  <h2 class="section-title">🤝 Promote Your Music</h2>
  <div class="artist-box">
    <h3>Are you an artist?</h3>
    <p>
      AMIRA welcomes music promotion enquiries from artists
      and music creators.
    </p>
    <p style="margin-top:12px">
      Contact us using the details below.
    </p>
  </div>
</section>

<section id="contact" class="contact">
  <h2 class="section-title">Contact AMIRA</h2>
  <p>For music promotion and partnerships:</p>
  <p style="margin:15px">
    <a href="mailto:your-email@example.com">
      Email AMIRA
    </a>
  </p>
</section>

<div class="player">
  <strong id="nowPlaying">AMIRA PLAYER</strong>
  <audio id="audioPlayer" controls></audio>
</div>

<footer>
  <p>© 2026 AMIRA MUSIC.</p>
  <p>Discover • Listen • Connect</p>
</footer>

<script>
const search = document.getElementById("search");
const cards = document.querySelectorAll(".music-card");

search.addEventListener("input", function() {
  const query = this.value.toLowerCase();

  cards.forEach(card => {
    card.style.display =
      card.innerText.toLowerCase().includes(query)
      ? "" : "none";
  });
});

function playSong(title, audioUrl) {
  const player = document.getElementById("audioPlayer");
  document.getElementById("nowPlaying").textContent = title;

  if (!audioUrl) {
    alert("Add an authorised audio file or listening link to play this song.");
    return;
  }

  player.src = audioUrl;
  player.play().catch(() => {
    alert("The audio could not be played. Check the audio file.");
  });
}
</script>

</body>
</html>amira-music/
├── index.html
└── songs/
    ├── song1.mp3
    ├── song2.mp3
    ├── song3.mp3
    └── song4.mp3

