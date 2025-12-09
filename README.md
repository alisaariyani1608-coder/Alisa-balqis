<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sosial Media Sederhana</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="navbar">
        <h2>SosMed Kita</h2>
        <nav>
            <a href="#">Beranda</a>
            <a href="#">Profil</a>
            <a href="#">Pesan</a>
        </nav>
    </header>

    <main class="container">
        <section class="post-area">
            <h3>Buat Postingan</h3>
            <textarea id="postText" placeholder="Tulis sesuatu..."></textarea>
            <button id="btnPost">Posting</button>
        </section>

        <section id="postList" class="post-list">
        </section>
    </main>

<script src="script.js"></script>
</body>
</html>

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #eeeeee;
}

.navbar {
    background: #2980b9;
    color: white;
    padding: 15px;
    display: flex;
    justify-content: space-between;
}

.navbar a {
    color: white;
    margin-left: 15px;
    text-decoration: none;
}

.container {
    width: 90%;
    max-width: 600px;
    margin: auto;
    padding-top: 20px;
}

.post-area {
    background: white;
    padding: 15px;
    border-radius: 8px;
}

.post-area textarea {
    width: 100%;
    height: 80px;
    margin-bottom: 10px;
}

.post-list .post {
    background: white;
    padding: 15px;
    border-radius: 8px;
    margin-top: 15px;
}

.like {
    margin-top: 10px;
    color: #2980b9;
    cursor: pointer;
    font-size: 14px;
}

let btn = document.getElementById("btnPost");
let list = document.getElementById("postList");

btn.addEventListener("click", function () {
    let text = document.getElementById("postText").value;

    if (text.trim() === "") return;

    let div = document.createElement("div");
    div.className = "post";
    div.innerHTML = `
        <p>${text}</p>
        <span class="like" onclick="likePost(this)">❤ Suka</span>
    `;

    list.prepend(div);
    document.getElementById("postText").value = "";
});

function likePost(el) {
    el.innerHTML = "❤ Disukai";
    el.style.color = "red";
}
