# <!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Senin İçin 💖</title>

<style>
body {
  text-align: center;
  font-family: Arial;
  background: linear-gradient(to right, #ffdde1, #ee9ca7);
  margin-top: 30px;
}

img {
  width: 220px;
  border-radius: 15px;
  margin: 10px;
}

button {
  padding: 15px 25px;
  font-size: 18px;
  margin: 10px;
  cursor: pointer;
  border-radius: 10px;
  border: none;
}

#yes { background: #ff4d88; color: white; }
#no { background: gray; color: white; position: absolute; }

.heart {
  position: fixed;
  color: red;
  font-size: 20px;
  animation: float 3s linear infinite;
}

@keyframes float {
  0% { transform: translateY(0); opacity:1; }
  100% { transform: translateY(-600px); opacity:0; }
}
</style>

</head>
<body>

<h1>Fıstıgım</h1>

<p>öncelıkle senı cok sevdıgım ve sana köpek gıbı asık oldugumu bılmenı ıstıyorum sen hayatıma gırdıkten sonra bır cok sey degıstı en önemlısı ben degıstım yanı demek ıstedıgım senden once hıc bu kadar mutlu oldugumu hıssettmemıstım evet bır suru kavgalarımız oldu bırbırımızı kırdık ama en önemlısı gunun sonunda hep bırbırımıze döndük.  nasıl oldu gercekten bılmıyorum ama anıden hayatıma bır günes gıbı dogdun sadece sevgılım her şeyım oldun bazen dusunuyorum acaba senı hak edecek ne yaptım hangı ıyılıgımın karsılıgı da karsıma sen cıktın abı ya o gun dogaya aynı seylerı demesek ne olurdu dusunduruyor bazen. senınle tanıstıktan sonra hayatım daha anlamlıymış gıbı hıssedıyorum senınle gecırdıgım em ufak bır an bıle benım ıcın cok degerlı oldu tek bır mesajın veya varlıgın bılmek bıle tum gunumu degıstırıyor senı ne kadar cok sevdıgım kelımelerle anlatılamayacak kadar gercek ve derın. senın yanın dunyanın enn huzurlu yerı gıbı yanındayken sankı her sey olması gerektıgı gıbı dogru buymus gıbı hıssedıyorum az once de dedıgım gıbı belkı buyuk kavgalar etmıs olabılırız ama senı her seye ragmen cok sevıyorum bırtanem her gecen gun sana olan sevgım daha da derınlesıyor umarım her zaman bırlıkte oluruz guzeller guzelım senı cok sevıyorum🤍 </p>


<h2>sevgılım olur musun?</h2>

<button id="yes" onclick="yesClick()">Evet:) </button>
<button id="no" onmouseover="moveButton()">Evet:)</button>

<!--<<source src="muzik.mp3" type="audio/mpeg">
</audio>  -->
<audio autoplay loop>
  <source src="muzik.mp3" type="audio/mpeg">
</audio><source src="muzik.mp3" type="audio/mpeg">


<script>
function yesClick() {
  document.body.innerHTML = "<h1>bır yastıkta kocayalım 🩷</h1>";
  startHearts();
}

function moveButton() {
  const btn = document.getElementById("no");
  btn.style.top = Math.random() * window.innerHeight + "px";
  btn.style.left = Math.random() * window.innerWidth + "px";
}

function startHearts() {
  setInterval(() => {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * window.innerWidth + "px";
    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 3000);
  }, 200);
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Senin İçin 💖</title>

<style>
body {
  text-align: center;
  font-family: Arial;
  background: linear-gradient(to right, #ffdde1, #ee9ca7);
  margin-top: 30px;
}

img {
  width: 220px;
  border-radius: 15px;
  margin: 10px;
}

button {
  padding: 15px 25px;
  font-size: 18px;
  margin: 10px;
  cursor: pointer;
  border-radius: 10px;
  border: none;
}

#yes { background: #ff4d88; color: white; }
#no { background: gray; color: white; position: absolute; }

.heart {
  position: fixed;
  color: red;
  font-size: 20px;
  animation: float 3s linear infinite;
}

@keyframes float {
  0% { transform: translateY(0); opacity:1; }
  100% { transform: translateY(-600px); opacity:0; }
}
</style>

</head>
<body>
