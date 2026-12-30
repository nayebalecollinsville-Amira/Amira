function searchYouTube(){
  const query=document.getElementById("search").value.trim();

  if(!query){
    alert("Please enter a song or artist name.");
    return;
  }

  const url="https://www.youtube.com/results?search_query="
    +encodeURIComponent(query+" official music");

  window.open(url,"_blank");
}function render(){
  let q=document.getElementById("search").value.toLowerCase().trim();

  let filtered=songs.filter(s=>
    (q || selected==="All" || s[2]===selected) &&
    s.join(" ").toLowerCase().includes(q)
  );

  document.getElementById("songs").innerHTML=
    filtered.map(card).join("") ||
    "<p>No songs found. Try searching YouTube.</p>";

  document.getElementById("favourites").innerHTML=
    songs.filter(s=>favourites.includes(s[0])).map(card).join("") ||
    "<p>Your favourite songs will appear here.</p>";
}
