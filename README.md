<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Super Luxury VIP Pro Max Gallery</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<style>
/* ==================== Global ==================== */
body{
  margin:0; padding:0; font-family:'Poppins',sans-serif;
  background:#111; overflow-x:hidden; display:flex; flex-direction:column; align-items:center;
}

/* ==================== Cursor ==================== */
.cursor{
  position:fixed; top:0; left:0; width:20px; height:20px; border-radius:50%;
  pointer-events:none; background:radial-gradient(circle,#ff4ef5,#4efff9); mix-blend-mode:screen; z-index:9999; transition:0.1s;
}
.cursor-halo{
  position:fixed; top:0; left:0; width:80px; height:80px; border-radius:50%;
  pointer-events:none; border:2px solid #4efff9; opacity:0.5; transform:translate(-50%,-50%) rotate(0deg);
  z-index:9998; transition:0.1s;
}

/* ==================== Main Image ==================== */
#image{
  width:90%; max-width:1200px; height:650px; margin:50px 0;
  border-radius:25px; background:#000 center/cover no-repeat;
  box-shadow:0 30px 60px rgba(0,0,0,0.7),0 0 50px #ff4ef5,0 0 100px #4efff9;
  position:relative; display:flex; align-items:flex-end; justify-content:center; perspective:2500px;
  transition:transform 0.5s ease, box-shadow 0.5s ease, opacity 0.5s; overflow:visible;
}
#image::before{
  content:""; position:absolute; inset:0; border-radius:25px;
  background:radial-gradient(circle at center,#ff4ef5,#4efff9,transparent 80%); opacity:0.15;
}
#image .overlay{
  position:absolute; width:100%; text-align:center; bottom:0; padding:50px;
  font-size:2.6rem; font-weight:600; color:#fff; opacity:0; transform:translateY(30px);
  text-shadow:0 0 25px #ff4ef5,0 0 50px #4efff9; transition:opacity 0.5s, transform 0.5s;
}
#image.showText .overlay{opacity:1; transform:translateY(0);}
#image .overlay span{display:inline-block; overflow:hidden; white-space:nowrap; border-right:3px solid #fff;}

/* ==================== Gallery ==================== */
.gallery{
  display:flex; flex-wrap:nowrap; gap:25px; overflow-x:auto; padding-bottom:15px; cursor:grab;
}
.gallery::-webkit-scrollbar{height:10px;}
.gallery::-webkit-scrollbar-thumb{background:rgba(255,255,255,0.3);border-radius:10px;}
.gallery::-webkit-scrollbar-track{background:transparent;}
.preview{
  flex:0 0 auto; width:200px; height:130px; border-radius:20px; overflow:hidden;
  cursor:pointer; position:relative; box-shadow:0 12px 35px rgba(0,0,0,0.3);
  transition:transform 0.5s ease, box-shadow 0.5s ease;
}
.preview img{
  width:100%; height:100%; object-fit:cover; display:block; border-radius:20px;
  transition:transform 0.5s ease, filter 0.5s ease;
}
.preview:hover img{
  transform:scale(1.45) rotate(2deg);
  filter:brightness(1.5) contrast(1.4);
}
.preview:hover{
  transform:scale(1.08);
  box-shadow:0 25px 60px rgba(0,0,0,0.7),0 0 35px #ff4ef5,0 0 70px #4efff9;
}

/* ==================== Background ==================== */
#bg{position:fixed; inset:0; background:linear-gradient(120deg,#0f0c29,#302b63,#24243e); z-index:-1; animation:bgWave 30s linear infinite;}
@keyframes bgWave{0%{background-position:0 0;}100%{background-position:1000px 1000px;}}

/* ==================== Typewriter Keyframe ==================== */
@keyframes typewriter{from{width:0;} to{width:100%;}}
</style>
</head>
<body>
<div id="bg"></div>
<div class="cursor"></div>
<div class="cursor-halo"></div>
<div id="image">
  <div class="overlay"><span>Di chuột qua một hình ảnh bên dưới để hiển thị ở đây.</span></div>
</div>
<div class="gallery">
  <div class="preview"><img src="https://scontent.fhan5-2.fna.fbcdn.net/v/t39.30808-6/482271672_625390766943030_7069655370576073917_n.jpg?_nc_cat=104&ccb=1-7&_nc_sid=833d8c&_nc_eui2=AeG9-XClY4PIkvObRSSAlEqsL3dSGlpRe_4vd1IaWlF7_l-HcPHvg7NHJ26Uv8GpR315C83EXy7jDQ8y_6WZNrEy&_nc_ohc=cGHmy_HFAzsQ7kNvwGsquj8&_nc_oc=AdlgJxyB3llSSOqEgYhwNztQXgV6JmJpXcOduDVqJmWerp5y_flsSKchR36zUvWEbhs&_nc_zt=23&_nc_ht=scontent.fhan5-2.fna&_nc_gid=2fY4YIKWAZqrMahDJzsQ-g&oh=00_Afdm7stWoFk9aVGnp3OaXTekX2kakpaUYQb9ouiMyaeolw&oe=68FD81AA" alt="violet"></div>
  <div class="preview"><img src="https://scontent.fhan5-2.fna.fbcdn.net/v/t39.30808-6/480828203_614368684711905_4144561823527348267_n.jpg?_nc_cat=104&ccb=1-7&_nc_sid=127cfc&_nc_eui2=AeFMkPcdk9TgKiSmNDnR7g21WI4DSEMZvcFYjgNIQxm9wRiY9W_Lt12AZi0_m6BGC3Vz50vdd-IFsO2bLlW9oHAp&_nc_ohc=qyyR88zyc54Q7kNvwFUfkWj&_nc_oc=Adm6m7cnpgKdz_8RUwYT-ez9MOSefpK2viALvq8OVeKnnpjmzyM1Gwk1JFm_UHmMVs0&_nc_zt=23&_nc_ht=scontent.fhan5-2.fna&_nc_gid=elV5t4MmxWvMZMVp2WVm3Q&oh=00_Afect7w7AiZ9WHHfDxFyD7LL7VL2exP9Cy_QFS8_-QNegQ&oe=68FD57AB" alt="white"></div>
  <div class="preview"><img src="https://scontent.fhan5-11.fna.fbcdn.net/v/t39.30808-6/544900312_122250591164021994_254388139228322701_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=127cfc&_nc_eui2=AeG9rV_QVeK7-d9m4qap3HBIwB8i9i9ez-_AHyL2L17P7yLfB8pZeAx79W1M9CJ8Mshl5zjFZXEdMK8tMhPVbkY2&_nc_ohc=2z0HiG3gcIUQ7kNvwFthgtU&_nc_oc=AdmgNg72q2CI9k2wqYi2j8iCAYecAJwkQ7aB2tSpFi7BYDo1CtDLzBWoDzxlOHtuL7I&_nc_zt=23&_nc_ht=scontent.fhan5-11.fna&_nc_gid=j_Kn0Eh-z1BAB7__OBpajA&oh=00_AfcfbPpkFJLDzkOKv0Ja70NTlsFpPDvPtSu8a3rJs-hgRw&oe=68FD7982" alt="black"></div>
  <div class="preview"><img src="https://matongbodehoa.vn/wp-content/uploads/2025/08/gai-xinh-cosplay-anime-bo-mat-225x300.jpg" alt="rem"></div>
  <div class="preview"><img src="https://cdn-media.sforum.vn/storage/app/media/Trang/cosplay-anime-nu-50.jpg" alt="amen"></div>
</div>

<script>
const mainImage=document.getElementById("image");
const overlay=mainImage.querySelector(".overlay");
const previews=document.querySelectorAll(".preview img");
const cursor=document.querySelector('.cursor');
const halo=document.querySelector('.cursor-halo');
const defaultText="Di chuột qua một hình ảnh bên dưới để hiển thị ở đây.";
let fadeTimeout;

// Cursor movement
document.addEventListener('mousemove', e=>{
  cursor.style.left=e.clientX+'px';
  cursor.style.top=e.clientY+'px';
  halo.style.left=e.clientX+'px';
  halo.style.top=e.clientY+'px';
});

// Typewriter text
function typeWriterEffect(text){
  overlay.innerHTML='<span></span>';
  const span=overlay.querySelector('span');
  span.textContent=text;
  span.style.animation='none';
  span.offsetHeight;
  span.style.animation='typewriter 0.8s steps(25) forwards';
}

// Hover preview
previews.forEach(preview=>{
  preview.addEventListener("mouseover",()=>{
    clearTimeout(fadeTimeout);
    mainImage.style.opacity=0;
    setTimeout(()=>{
      mainImage.style.backgroundImage=`url('${preview.src}')`;
      mainImage.classList.add("showText");
      typeWriterEffect(preview.alt);
      mainImage.style.opacity=1;
    },200);
  });
  preview.addEventListener("mouseout",()=>{
    fadeTimeout=setTimeout(()=>{
      mainImage.style.opacity=0;
      mainImage.classList.remove("showText");
      setTimeout(()=>{ mainImage.style.backgroundImage=""; typeWriterEffect(defaultText); mainImage.style.opacity=1; },200);
    },100);
  });
});

// Gallery drag
const gallery=document.querySelector('.gallery'); let isDown=false,startX,scrollLeft;
gallery.addEventListener('mousedown',e=>{isDown=true; startX=e.pageX-gallery.offsetLeft; scrollLeft=gallery.scrollLeft;});
gallery.addEventListener('mouseup',()=>isDown=false); gallery.addEventListener('mouseleave',()=>isDown=false);
gallery.addEventListener('mousemove',e=>{if(!isDown) return; e.preventDefault(); const x=e.pageX-gallery.offsetLeft; gallery.scrollLeft=scrollLeft-(x-startX)*2;});

// Main image parallax
mainImage.addEventListener('mousemove',e=>{
  const rect=mainImage.getBoundingClientRect();
  const x=e.clientX-rect.left-rect.width/2;
  const y=e.clientY-rect.top-rect.height/2;
  mainImage.style.transform=`rotateY(${x/20}deg) rotateX(${-y/20}deg) scale(1.05)`;
});
mainImage.addEventListener('mouseleave',()=>{mainImage.style.transform='rotateY(0deg) rotateX(0deg) scale(1)';});
</script>
</body>
</html>
