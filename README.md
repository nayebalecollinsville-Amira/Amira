
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AMIRA MUSIC</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#100d19;color:white;font-family:Arial}
header{background:linear-gradient(120deg,#351052,#a020f0);padding:25px;text-align:center}
header h1{font-size:32px;margin:5px}
nav{display:flex;gap:8px;overflow:auto;padding:12px;background:#21152d}
button{border:0;border-radius:9px;padding:11px;background:#a855f7;color:white;cursor:pointer}
main{padding:15px;max-width:1100px;margin:auto}
input{width:100%;padding:15px;border-radius:10px;border:0;margin:15px 0}
.genres{display:flex;gap:9px;flex-wrap:wrap}
.genres button{border-radius:20px}
.songs{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.song{background:#241a32;padding:10px;border-radius:13px}
.song img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:9px}
.song h3{font-size:15px;margin-bottom:5px}
.song p{font-size:13px;color:#ccc}
.song button{width:100%;margin-top:5px}
.player{background:#28183b;padding:15px;margin-top:25px;border-radius:12px}
iframe{width:100%;border:0;border-radius:10px}
section{margin:25px 0}
footer{text-align:center;padding:25px;color:#aaa}
@media(min-width:650px){.songs{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>

<header>
<h1>🎧 AMIRA MUSIC</h1>
<p>Every song. Every artist. Every sound.</p>
</header>

<nav>
<button onclick="filter('All')">Home</button>
<button onclick="filter('Ugandan')">Ugandan</button>
<button onclick="filter('Nigerian')">Nigerian</button>
<button onclick="filter('International')">International</button>
<button onclick="filter('Gospel')">Gospel</button>
</nav>

<main>
<section>
<h2>🔍 Discover Music</h2>
<input id="search" placeholder="Search songs, artists or genres..." oninput="render()">
</section>

<section>
<h2>🎼 Music Genres</h2>
<div class="genres" id="genres"></div>
</section>

<section>
<h2 id="heading">🔥 Popular Music</h2>
<div class="songs" id="songs"></div>
</section>

<section>
<h2>❤️ My Favourites</h2>
<div class="songs" id="favourites"></div>
</section>

<section class="player">
<h2>🎵 Music Player</h2>
<p id="now">Select a song to play</p>
<div id="video"></div>
</section>
</main>

<footer>
<h2>AMIRA MUSIC</h2>
<p>Your music world starts here.</p>
<p>© 2026 AMIRA MUSIC</p>
</footer>

<script>
const genres=[
"All","Afrobeats","Gospel","Hip-Hop","Amapiano",
"R&B","Dancehall","Reggae","Pop","Country",
"Love Songs","Ugandan","Nigerian","International"
];

const songs=[
["Calm Down","Rema","Afrobeats","WcIcVapfqXw"],
["Last Last","Burna Boy","Afrobeats","4x-c9VqdFNE"],
["Essence","Wizkid","Afrobeats","m5a2k9d2Y2w"],
["Jerusalema","Master KG","Amapiano","fCZVL_8D048"],
["Way Maker","Sinach","Gospel","n4XWfwLHeLM"],
["Blinding Lights","The Weeknd","Pop","4NRXx6U8ABQ"],
["God's Plan","Drake","Hip-Hop","xpVfcZ0ZcFM"],
["Perfect","Ed Sheeran","Love Songs","2Vv-BfVoq4g"],
["Ye","Burna Boy","Nigerian","1t9v4Y6qK8A"],
["Unavailable","Davido","Nigerian","W2jV6uW4n0A"],
["Rush","Ayra Starr","Nigerian","cr3a4u2u8pI"],
["People","Libianca","Afrobeats","r8x8x4u9f5A"],
["Calm Down Remix","Rema and Selena Gomez","International","WcIcVapfqXw"],
["No Woman No Cry","Bob Marley","Reggae","IT8XvzIfi4U"],
["Dancehall Mix","Various Artists","Dancehall",""],
["Country Roads","John Denver","Country","1vrEljMfXYo"],
["Great Are You Lord","All Sons & Daughters","Gospel",""],
["Hello","Adele","R&B","YQHsXMglC9A"],
["Flowers","Miley Cyrus","Pop","G7KNmW9a75Y"],
["Water","Tyla","Amapiano","XoiOOiuH8iI"],
["Love Nwantiti","CKay","Nigerian","D2r6qL6v7Qw"],
["Sitya Loss","Eddy Kenzo","Ugandan",""],
["Twende Tupaate","Eddy Kenzo","Ugandan",""],
["Enjoyment","Azawi","Ugandan",""],
["Slow Dancing","Ava Max","International",""]
];

let selected="All";
let favourites=JSON.parse(localStorage.getItem("amiraFavs")||"[]");

function filter(g){
selected=g;
document.getElementById("heading").textContent=
g==="All"?"🔥 Popular Music":g+" Music";
makeGenres();
render();
}

function makeGenres(){
document.getElementById("genres").innerHTML=
genres.map(g=>`<button onclick="filter('${g}')">${g}</button>`).join("");
}

function card(s){
let [title,artist,genre,id]=s;
let favourite=favourites.includes(title);
return `<div class="song">
<img src="${id?'https://img.youtube.com/vi/'+id+'/hqdefault.jpg':'https://placehold.co/400x400/38234e/ffffff?text=AMIRA+MUSIC'}" alt="">
<h3>${title}</h3>
<p>${artist}</p><p>${genre}</p>
<button onclick="play('${id}','${title.replace(/'/g,"")}','${artist.replace(/'/g,"")}')">▶ Play</button>
<button onclick="fav('${title}')">${favourite?'❤️ Saved':'♡ Favourite'}</button>
</div>`;
}

function render(){
let q=document.getElementById("search").value.toLowerCase();
let filtered=songs.filter(s=>
(selected==="All"||s[2]===selected)&&
s.join(" ").toLowerCase().includes(q));
document.getElementById("songs").innerHTML=
filtered.map(card).join("")||"<p>No songs found.</p>";
document.getElementById("favourites").innerHTML=
songs.filter(s=>favourites.includes(s[0])).map(card).join("")||
"<p>Your favourite songs will appear here.</p>";
}

function fav(title){
favourites=favourites.includes(title)?
favourites.filter(x=>x!==title):[...favourites,title];
localStorage.setItem("amiraFavs",JSON.stringify(favourites));
render();
}

function play(id,title,artist){
document.getElementById("now").textContent=title+" — "+artist;
document.getElementById("video").innerHTML=id?
`<iframe height="230" src="https://www.youtube-nocookie.com/embed/${id}?autoplay=1" allow="autoplay;encrypted-media;picture-in-picture" allowfullscreen></iframe>`:
"<p>Music link not yet available. Add a verified YouTube video ID.</p>";
}

makeGenres();
render();
</script>
</body>
</html>
