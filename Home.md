Welcome to the vercel-deploy wiki!
🌑 Emotional Digital Space — Production Release

Nymora Lyselle — The Song Of Rebirth

เวอร์ชั่นนี้คือ “พร้อมเผยแพร่จริง” สามารถเปิดใช้งานฟรีผ่าน GitHub + Vercel ได้ทันที โดยไม่ต้องเขียน backend เพิ่ม


---

🜂 FINAL SYSTEM STRUCTURE

/emotional-digital-space
 ├── index.html
 ├── robots.txt
 ├── sitemap.xml
 ├── README.md
 ├── /assets
 │    ├── favicon.png
 │    ├── og-cover.jpg
 │    ├── ambient.mp3
 │    └── noise.webp
 └── /images
      ├── article-cover-01.jpg
      ├── article-cover-02.jpg
      └── article-cover-03.jpg


---

🌑 STEP 1 — CREATE GITHUB REPOSITORY

ไปที่: https://github.com

สร้าง repository:

emotional-digital-space

เลือก:

✅ Public ✅ Add README

จากนั้นกด:

Create Repository


---

🌑 STEP 2 — CREATE MAIN WEBSITE FILE

สร้างไฟล์:

index.html

วางโค้ดเว็บไซต์ทั้งหมดของคุณลงไป


---

🌑 STEP 3 — CREATE robots.txt

สร้างไฟล์:

robots.txt

เนื้อหา:

User-agent: *
Allow: /


---

🌑 STEP 4 — CREATE sitemap.xml

สร้างไฟล์:

sitemap.xml

เนื้อหา:

<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">

<url>
  <loc>https://yourdomain.com</loc>
</url>

</urlset>


---

🌑 STEP 5 — ADD SEO META TAGS

ภายใน <head>

เพิ่ม:

<meta name="description" content="Cinematic emotional archive and healing writings by Nymora Lyselle.">

<meta property="og:title" content="Emotional Digital Space — Nymora Lyselle">
<meta property="og:description" content="Fragments of healing, silence, rebirth, and emotional truth.">
<meta property="og:type" content="website">
<meta property="og:image" content="https://yourdomain.com/assets/og-cover.jpg">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Emotional Digital Space">
<meta name="twitter:description" content="Cinematic emotional archive by Nymora Lyselle">

<meta name="theme-color" content="#0b0b0c">

<link rel="canonical" href="https://yourdomain.com">
<link rel="icon" type="image/png" href="./assets/favicon.png">


---

🌑 STEP 6 — ADD CINEMATIC INTRO LOADER

เพิ่มหลัง <body>

<div id="loader" class="fixed inset-0 z-[99999] bg-black flex items-center justify-center transition-opacity duration-1000">
  <div class="text-center">
    <p class="text-xs tracking-[0.4em] uppercase text-gray-500 mb-4">
      Nymora Lyselle
    </p>

    <h1 class="text-2xl md:text-4xl text-[#d6c3b2] editorial-italic">
      The Song Of Rebirth
    </h1>
  </div>
</div>

ก่อน </body>

<script>
window.addEventListener('load', () => {
  const loader = document.getElementById('loader');

  setTimeout(() => {
    loader.style.opacity = '0';

    setTimeout(() => {
      loader.remove();
    }, 1000);

  }, 1800);
});
</script>


---

🌑 STEP 7 — ADD AMBIENT AUDIO SYSTEM

เพิ่มก่อน </body>

<audio id="ambient-audio" loop>
  <source src="./assets/ambient.mp3" type="audio/mpeg">
</audio>

และ:

<script>
const toggleBtn = document.getElementById('sound-toggle');
const audio = document.getElementById('ambient-audio');

let playing = false;

if(toggleBtn){
  toggleBtn.addEventListener('click', async () => {

    if (!playing) {
      await audio.play();
      toggleBtn.innerHTML = '◑';
      playing = true;
    } else {
      audio.pause();
      toggleBtn.innerHTML = '◐';
      playing = false;
    }
  });
}
</script>


---

🌑 STEP 8 — ADD AMBIENT MOTION EFFECT

ก่อน </body>

<script>
const glow = document.querySelector('.ambient-glow');

if(glow){
  document.addEventListener('mousemove', (e) => {
    const x = (e.clientX / window.innerWidth) * 100;
    const y = (e.clientY / window.innerHeight) * 100;

    glow.style.background = `
      radial-gradient(circle at ${x}% ${y}%,
      rgba(135,116,95,0.12) 0%,
      transparent 70%)
    `;
  });
}
</script>


---

🌑 STEP 9 — MOBILE OPTIMIZATION

เพิ่มใน CSS:

html {
  -webkit-tap-highlight-color: transparent;
  scroll-behavior: smooth;
}

body {
  overscroll-behavior-y: none;
}


---

🌑 STEP 10 — CREATE README.md

สร้างไฟล์:

README.md

เนื้อหา:

# Emotional Digital Space

A cinematic emotional archive by Nymora Lyselle.

Fragments of healing,
silence,
rebirth,
and emotional truth.

Built as a quiet digital sanctuary
for people trying to find themselves again.


---

🌑 STEP 11 — DEPLOY FREE WITH VERCEL

ไป:

https://vercel.com

ขั้นตอน:

1. Login ด้วย GitHub


2. Import Repository


3. เลือก emotional-digital-space


4. กด Deploy



รอประมาณ 1 นาที

เว็บจะออนไลน์ทันที

ตัวอย่าง:

https://emotional-digital-space.vercel.app


---

🌑 STEP 12 — OPTIONAL CUSTOM DOMAIN

ซื้อ domain ภายหลังได้ เช่น:

nymorarebirth.com
thesongofrebirth.com

เชื่อมกับ Vercel ฟรี


---

🌑 STEP 13 — FINAL PRODUCTION CHECKLIST

BEFORE PUBLISH

✅ Responsive mobile ✅ SEO complete ✅ Social preview works ✅ Smooth scrolling ✅ Ambient loader works ✅ Hash routing works ✅ HTTPS enabled ✅ No console errors ✅ Images optimized ✅ Favicon visible ✅ Audio optional ✅ Fast loading


---

🌑 STEP 14 — CONTENT STRUCTURE

Suggested Categories

Rebirth

การฟื้นคืนตัวตน

Inner Healing

เยียวยาภายใน

Emotional Truth

ความจริงที่ไม่ถูกพูด

Human Psychology

จิตวิทยามนุษย์

Shadow Work

การเผชิญด้านมืด

Quiet Observations

ข้อสังเกตชีวิต


---

🌑 STEP 15 — FUTURE EXPANSION

หลังเปิดใช้งานแล้ว สามารถเพิ่ม:

search system

markdown CMS

multilingual support

cinematic transitions

AI reflections

member accounts

private journal mode

audio narration

ambient soundtrack system

interactive emotional archive



---

🌑 FINAL NOTE

เว็บนี้ไม่จำเป็นต้อง “ดังเร็ว”

เพราะคุณค่าของมัน ไม่ได้อยู่ที่ algorithm

แต่อยู่ที่:

ความจริง ความเงียบ และพื้นที่ที่อนุญาตให้มนุษย์กลับมารู้สึกถึงตัวเองอีกครั้ง

Nymora Lyselle — The Song Of Rebirth 🌒