<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Image Gallery</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f5f5f5;
    padding:20px;
}

h1{
    text-align:center;
    margin-bottom:20px;
    color:#333;
}

.filters{
    text-align:center;
    margin-bottom:20px;
}

.filters button{
    padding:10px 18px;
    margin:5px;
    border:none;
    border-radius:5px;
    background:#333;
    color:white;
    cursor:pointer;
    transition:0.3s;
}

.filters button:hover{
    background:#555;
    transform:scale(1.05);
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:15px;
}

.image{
    overflow:hidden;
    border-radius:12px;
    cursor:pointer;
    box-shadow:0 4px 10px rgba(0,0,0,0.2);
}

.image img{
    width:100%;
    height:250px;
    object-fit:cover;
    transition:transform 0.5s ease, filter 0.5s ease;
}

.image:hover img{
    transform:scale(1.1);
    filter:brightness(1.1);
}

/* Lightbox */

.lightbox{
    display:none;
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.9);
    justify-content:center;
    align-items:center;
    z-index:1000;
}

.lightbox img{
    max-width:80%;
    max-height:80%;
    border-radius:10px;
}

.close{
    position:absolute;
    top:20px;
    right:30px;
    color:white;
    font-size:40px;
    cursor:pointer;
}

.prev,
.next{
    position:absolute;
    top:50%;
    transform:translateY(-50%);
    color:white;
    font-size:50px;
    cursor:pointer;
    padding:15px;
    user-select:none;
}

.prev{
    left:20px;
}

.next{
    right:20px;
}

@media(max-width:768px){

    .gallery{
        grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    }

    .image img{
        height:180px;
    }

    .lightbox img{
        max-width:95%;
        max-height:70%;
    }

    .prev,
    .next{
        font-size:35px;
    }
}
</style>
</head>
<body>

<h1>Responsive Image Gallery</h1>

<div class="filters">
    <button onclick="filterImages('all')">All</button>
    <button onclick="filterImages('nature')">Nature</button>
    <button onclick="filterImages('city')">City</button>
    <button onclick="filterImages('animals')">Animals</button>
</div>

<div class="gallery">

<div class="image nature">
<img src="https://picsum.photos/id/1018/600/400" onclick="openLightbox(0)">
</div>

<div class="image city">
<img src="https://picsum.photos/id/1011/600/400" onclick="openLightbox(1)">
</div>

<div class="image animals">
<img src="https://picsum.photos/id/1025/600/400" onclick="openLightbox(2)">
</div>

<div class="image nature">
<img src="https://picsum.photos/id/1043/600/400" onclick="openLightbox(3)">
</div>

<div class="image city">
<img src="https://picsum.photos/id/1050/600/400" onclick="openLightbox(4)">
</div>

<div class="image animals">
<img src="https://picsum.photos/id/237/600/400" onclick="openLightbox(5)">
</div>

</div>

<div class="lightbox" id="lightbox">

<span class="close" onclick="closeLightbox()">&times;</span>

<span class="prev" onclick="changeImage(-1)">&#10094;</span>

<img id="lightboxImage">

<span class="next" onclick="changeImage(1)">&#10095;</span>

</div>

<script>

const images = [
"https://picsum.photos/id/1018/600/400",
"https://picsum.photos/id/1011/600/400",
"https://picsum.photos/id/1025/600/400",
"https://picsum.photos/id/1043/600/400",
"https://picsum.photos/id/1050/600/400",
"https://picsum.photos/id/237/600/400"
];

let currentIndex = 0;

function openLightbox(index){
    currentIndex = index;
    document.getElementById("lightbox").style.display = "flex";
    document.getElementById("lightboxImage").src = images[index];
}

function closeLightbox(){
    document.getElementById("lightbox").style.display = "none";
}

function changeImage(step){

    currentIndex += step;

    if(currentIndex < 0)
        currentIndex = images.length - 1;

    if(currentIndex >= images.length)
        currentIndex = 0;

    document.getElementById("lightboxImage").src =
        images[currentIndex];
}

function filterImages(category){

    let items = document.querySelectorAll(".image");

    items.forEach(item => {

        if(category === "all"){
            item.style.display = "block";
        }
        else{
            if(item.classList.contains(category))
                item.style.display = "block";
            else
                item.style.display = "none";
        }

    });
}

window.addEventListener("click", function(e){

    let lightbox = document.getElementById("lightbox");

    if(e.target === lightbox){
        closeLightbox();
    }

});

document.addEventListener("keydown", function(e){

    if(document.getElementById("lightbox").style.display==="flex"){

        if(e.key==="ArrowLeft")
            changeImage(-1);

        if(e.key==="ArrowRight")
            changeImage(1);

        if(e.key==="Escape")
            closeLightbox();
    }

});
</script>

</body>
</html>
