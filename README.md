<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Archive</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #111;
    color: white;
}

header {
    background: #1e1e1e;
    padding: 20px;
    text-align: center;
    border-bottom: 2px solid #444;
}

h1 {
    margin: 0;
}

.upload-section {
    padding: 20px;
    text-align: center;
}

input[type="file"] {
    margin-top: 10px;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: #222;
    border-radius: 10px;
    padding: 10px;
    overflow: hidden;
    transition: 0.2s;
}

.card:hover {
    transform: scale(1.03);
}

.card img,
.card video {
    width: 100%;
    border-radius: 10px;
}

.card p {
    word-wrap: break-word;
}
</style>
</head>

<body>

<header>
    <h1>📁 My Personal Archive</h1>
    <p>Upload and save anything you like.</p>
</header>

<section class="upload-section">
    <input type="file" id="fileInput" multiple>
</section>

<section class="gallery" id="gallery"></section>

<script>
const fileInput = document.getElementById("fileInput");
const gallery = document.getElementById("gallery");

fileInput.addEventListener("change", (event) => {
    const files = event.target.files;

    for (let file of files) {
        const card = document.createElement("div");
        card.className = "card";

        const fileURL = URL.createObjectURL(file);

        if (file.type.startsWith("image/")) {
            const img = document.createElement("img");
            img.src = fileURL;
            card.appendChild(img);
        }

        else if (file.type.startsWith("video/")) {
            const video = document.createElement("video");
            video.src = fileURL;
            video.controls = true;
            card.appendChild(video);
        }

        else {
            const text = document.createElement("p");
            text.textContent = "📄 " + file.name;
            card.appendChild(text);
        }

        const name = document.createElement("p");
        name.textContent = file.name;
        card.appendChild(name);

        gallery.appendChild(card);
    }
});
</script>

</body>
</html>
