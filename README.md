<!DOCTYPE html>  
<html lang="ru">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Приглашение на свадьбу</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500&family=Playfair+Display&family=Great+Vibes&display=swap" rel="stylesheet">  
  
<style>  
:root{  
  --gold:#c6aa8d;  
  --brown:#5b4a3c;  
  --light-gold: #e8d8c5;  
  --cream: #f9f5f0;  
}  
  
/* ОБЩЕЕ */  
body{  
  margin:0;  
  font-family:'Cormorant Garamond',serif;  
  color:var(--brown);  
  background:var(--cream);  
  overflow-x:hidden;  
}  
  
/* ===== РОСКОШНЫЙ ДВИЖУЩИЙСЯ ФОН КАК НА КАРТИНКЕ ===== */  
.luxury-fabric-bg {  
  position: fixed;  
  inset: 0;  
  z-index: -2;  
  overflow: hidden;  
  background:   
    linear-gradient(135deg,   
      #f8f1e5 0%,   
      #f5ebdc 25%,   
      #efe4d3 50%,   
      #f5ebdc 75%,   
      #f8f1e5 100%);  
  opacity: 0.9;  
}  
  
/* Слои ткани с анимацией */  
.fabric-layer {  
  position: absolute;  
  width: 300%;  
  height: 300%;  
  top: -100%;  
  left: -100%;  
  background-size: 400px 400px, 600px 600px;  
  animation-duration: 80s, 120s, 90s;  
  animation-timing-function: linear, ease-in-out, ease-in-out;  
  animation-iteration-count: infinite;  
  opacity: 0.7;  
  mix-blend-mode: multiply;  
}  
  
.fabric-layer-1 {  
  background-image:   
    repeating-linear-gradient(45deg,   
      transparent 0px,   
      transparent 20px,   
      rgba(255, 245, 230, 0.4) 20px,   
      rgba(255, 245, 230, 0.4) 40px),  
    repeating-linear-gradient(-45deg,   
      transparent 0px,   
      transparent 30px,   
      rgba(255, 250, 240, 0.3) 30px,   
      rgba(255, 250, 240, 0.3) 60px);  
  animation-name: fabricMove1, fabricShift1, fabricRotate1;  
}  
  
.fabric-layer-2 {  
  background-image:   
    radial-gradient(circle at 20% 20%,   
      rgba(255, 255, 255, 0.5) 0%,   
      transparent 40%),  
    radial-gradient(circle at 80% 80%,   
      rgba(255, 240, 220, 0.4) 0%,   
      transparent 50%),  
    linear-gradient(90deg,   
      transparent 0%,   
      rgba(255, 250, 240, 0.2) 50%,   
      transparent 100%);  
  animation-name: fabricMove2, fabricShift2, fabricRotate2;  
  animation-delay: -10s, -20s, -15s;  
}  
  
.fabric-layer-3 {  
  background-image:   
    repeating-linear-gradient(0deg,   
      transparent 0px,   
      transparent 15px,   
      rgba(255, 248, 235, 0.25) 15px,   
      rgba(255, 248, 235, 0.25) 30px),  
    repeating-linear-gradient(90deg,   
      transparent 0px,   
      transparent 25px,   
      rgba(255, 242, 225, 0.2) 25px,   
      rgba(255, 242, 225, 0.2) 50px);  
  animation-name: fabricMove3, fabricShift3, fabricRotate3;  
  animation-delay: -20s, -30s, -25s;  
}  
  
.fabric-layer-4 {  
  background-image:   
    conic-gradient(  
      from 0deg at 50% 50%,  
      rgba(255, 255, 255, 0.1) 0deg,  
      rgba(255, 250, 240, 0.2) 90deg,  
      rgba(255, 245, 230, 0.15) 180deg,  
      rgba(255, 240, 220, 0.1) 270deg,  
      rgba(255, 255, 255, 0.1) 360deg  
    );  
  background-size: 200px 200px;  
  animation-name: fabricMove4, fabricShift4, fabricRotate4;  
  animation-delay: -30s, -40s, -35s;  
  opacity: 0.5;  
}  
  
/* Складки ткани */  
.fabric-folds {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  background-image:   
    linear-gradient(45deg,   
      transparent 0%,   
      rgba(255, 255, 255, 0.3) 10%,   
      transparent 20%),  
    linear-gradient(-45deg,   
      transparent 0%,   
      rgba(255, 255, 255, 0.2) 15%,   
      transparent 30%),  
    linear-gradient(0deg,   
      transparent 0%,   
      rgba(255, 255, 255, 0.25) 12%,   
      transparent 24%);  
  background-size: 300px 300px, 400px 400px, 500px 500px;  
  animation: fabricFolds 25s ease-in-out infinite alternate;  
  opacity: 0.6;  
  mix-blend-mode: overlay;  
}  
  
/* Переливчатый блеск */  
.fabric-shimmer {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  background-image:   
    linear-gradient(  
      90deg,  
      transparent 0%,  
      rgba(255, 255, 255, 0.1) 25%,  
      rgba(255, 255, 255, 0.3) 50%,  
      rgba(255, 255, 255, 0.1) 75%,  
      transparent 100%  
    );  
  background-size: 200% 100%;  
  animation: fabricShimmer 8s ease-in-out infinite alternate;  
  opacity: 0.4;  
  mix-blend-mode: screen;  
}  
  
/* Искрящиеся частицы */  
.fabric-sparkles {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  background-image:   
    radial-gradient(circle at 10% 20%, rgba(255, 255, 255, 0.9) 1px, transparent 2px),  
    radial-gradient(circle at 30% 40%, rgba(255, 255, 255, 0.8) 1px, transparent 2px),  
    radial-gradient(circle at 50% 60%, rgba(255, 255, 255, 0.7) 1px, transparent 2px),  
    radial-gradient(circle at 70% 30%, rgba(255, 255, 255, 0.6) 1px, transparent 2px),  
    radial-gradient(circle at 90% 80%, rgba(255, 255, 255, 0.5) 1px, transparent 2px);  
  background-size: 200px 200px;  
  animation: sparkleTwinkle 4s ease-in-out infinite alternate;  
  opacity: 0.3;  
  pointer-events: none;  
}  
  
/* Анимации для фона */  
@keyframes fabricMove1 {  
  0% { transform: translate(0, 0) rotate(0deg); }  
  25% { transform: translate(50px, -30px) rotate(5deg); }  
  50% { transform: translate(-40px, 20px) rotate(-5deg); }  
  75% { transform: translate(30px, 40px) rotate(3deg); }  
  100% { transform: translate(0, 0) rotate(0deg); }  
}  
  
@keyframes fabricMove2 {  
  0% { transform: translate(0, 0) rotate(0deg); }  
  25% { transform: translate(-60px, 20px) rotate(-7deg); }  
  50% { transform: translate(40px, -40px) rotate(7deg); }  
  75% { transform: translate(-20px, 60px) rotate(-3deg); }  
  100% { transform: translate(0, 0) rotate(0deg); }  
}  
  
@keyframes fabricMove3 {  
  0% { transform: translate(0, 0) scale(1); }  
  33% { transform: translate(70px, -20px) scale(1.05); }  
  66% { transform: translate(-50px, 50px) scale(0.95); }  
  100% { transform: translate(0, 0) scale(1); }  
}  
  
@keyframes fabricMove4 {  
  0% { transform: translate(0, 0) rotate(0deg) scale(1); }  
  50% { transform: translate(-30px, 30px) rotate(180deg) scale(1.1); }  
  100% { transform: translate(30px, -30px) rotate(360deg) scale(1); }  
}  
  
@keyframes fabricShift1 {  
  0%, 100% { background-position: 0 0, 0 0; }  
  50% { background-position: 100px 100px, 200px 200px; }  
}  
  
@keyframes fabricShift2 {  
  0%, 100% { background-position: 0 0; }  
  50% { background-position: 150px 150px; }  
}  
  
@keyframes fabricShift3 {  
  0%, 100% { background-position: 0 0; }  
  50% { background-position: 200px 200px; }  
}  
  
@keyframes fabricShift4 {  
  0% { background-position: 0 0; }  
  100% { background-position: 200px 200px; }  
}  
  
@keyframes fabricRotate1 {  
  0%, 100% { transform: rotate(0deg); }  
  50% { transform: rotate(10deg); }  
}  
  
@keyframes fabricRotate2 {  
  0%, 100% { transform: rotate(0deg); }  
  50% { transform: rotate(-15deg); }  
}  
  
@keyframes fabricRotate3 {  
  0%, 100% { transform: rotate(0deg); }  
  50% { transform: rotate(5deg); }  
}  
  
@keyframes fabricRotate4 {  
  from { transform: rotate(0deg); }  
  to { transform: rotate(360deg); }  
}  
  
@keyframes fabricFolds {  
  0% {   
    background-position: 0 0, 0 0, 0 0;  
    opacity: 0.4;  
  }  
  25% {   
    background-position: 100px 50px, 150px 100px, 200px 150px;  
    opacity: 0.6;  
  }  
  50% {   
    background-position: 200px 100px, 300px 200px, 400px 300px;  
    opacity: 0.8;  
  }  
  75% {   
    background-position: 150px 200px, 250px 300px, 350px 400px;  
    opacity: 0.6;  
  }  
  100% {   
    background-position: 0 0, 0 0, 0 0;  
    opacity: 0.4;  
  }  
}  
  
@keyframes fabricShimmer {  
  0% {   
    background-position: -200% 0;  
    opacity: 0.2;  
  }  
  50% {   
    background-position: 0% 0;  
    opacity: 0.5;  
  }  
  100% {   
    background-position: 200% 0;  
    opacity: 0.2;  
  }  
}  
  
@keyframes sparkleTwinkle {  
  0%, 100% {   
    opacity: 0.1;  
    transform: translate(0, 0);  
  }  
  25% {   
    opacity: 0.4;  
    transform: translate(10px, -10px);  
  }  
  50% {   
    opacity: 0.2;  
    transform: translate(-10px, 10px);  
  }  
  75% {   
    opacity: 0.5;  
    transform: translate(5px, 5px);  
  }  
}  
  
/* Адаптивность для фона */  
@media (max-width: 768px) {  
  .fabric-layer {  
    animation-duration: 120s, 180s, 135s;  
  }  
    
  .fabric-shimmer {  
    animation-duration: 12s;  
  }  
}  
  
/* ===== КРАСИВЫЙ СТРУЯЩИЙСЯ ШЁЛКОВЫЙ ФОН (дополнительный) ===== */  
.silk-bg {  
  position: fixed;  
  inset: 0;  
  z-index: -1;  
  overflow: hidden;  
  opacity: 0.6;  
}  
  
/* Основной фон с градиентами */  
.silk-bg::before {  
  content: '';  
  position: absolute;  
  inset: 0;  
  background:   
    linear-gradient(135deg,   
      rgba(249, 245, 240, 0.8) 0%,   
      rgba(244, 237, 228, 0.8) 25%,   
      rgba(240, 232, 221, 0.8) 50%,   
      rgba(244, 237, 228, 0.8) 75%,   
      rgba(249, 245, 240, 0.8) 100%),  
    repeating-linear-gradient(  
      45deg,  
      transparent,  
      transparent 10px,  
      rgba(255, 255, 255, 0.1) 10px,  
      rgba(255, 255, 255, 0.1) 20px  
    ),  
    repeating-linear-gradient(  
      -45deg,  
      transparent,  
      transparent 15px,  
      rgba(255, 240, 230, 0.05) 15px,  
      rgba(255, 240, 230, 0.05) 30px  
    );  
  background-size:   
    400% 400%,  
    40px 40px,  
    60px 60px;  
  animation: silkFlow 25s ease-in-out infinite;  
}  
  
/* Движущиеся шёлковые полосы */  
.silk-stripes {  
  position: absolute;  
  width: 200%;  
  height: 200%;  
  top: -50%;  
  left: -50%;  
  background:   
    linear-gradient(90deg,   
      transparent 0%,   
      rgba(255, 250, 240, 0.1) 25%,   
      transparent 50%,   
      rgba(255, 250, 240, 0.1) 75%,   
      transparent 100%),  
    linear-gradient(0deg,   
      transparent 0%,   
      rgba(255, 245, 235, 0.08) 25%,   
      transparent 50%,   
      rgba(255, 245, 235, 0.08) 75%,   
      transparent 100%);  
  background-size: 200px 200px, 150px 150px;  
  animation: stripesMove 40s linear infinite;  
  opacity: 0.6;  
}  
  
/* Плавающие шёлковые элементы */  
.silk-floating {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  z-index: 1;  
  pointer-events: none;  
}  
  
.silk-floating-element {  
  position: absolute;  
  background: linear-gradient(135deg,   
    rgba(255, 245, 235, 0.2),   
    rgba(255, 240, 225, 0.1));  
  border-radius: 50%;  
  filter: blur(40px);  
  animation: floatSilk 25s ease-in-out infinite;  
}  
  
/* Большие шёлковые волны */  
.silk-wave {  
  position: absolute;  
  width: 200%;  
  height: 200%;  
  background:   
    radial-gradient(circle at 30% 20%,   
      rgba(255, 255, 255, 0.3) 0%,   
      transparent 50%),  
    radial-gradient(circle at 70% 80%,   
      rgba(255, 245, 235, 0.25) 0%,   
      transparent 50%),  
    radial-gradient(circle at 50% 50%,   
      rgba(255, 250, 240, 0.2) 0%,   
      transparent 60%);  
  animation: waveFloat 30s ease-in-out infinite alternate;  
  opacity: 0.7;  
}  
  
/* Световые блики */  
.silk-shine {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  background:   
    radial-gradient(circle at 20% 30%,   
      rgba(255, 255, 255, 0.4) 0%,   
      transparent 40%),  
    radial-gradient(circle at 80% 70%,   
      rgba(255, 255, 255, 0.3) 0%,   
      transparent 40%),  
    radial-gradient(circle at 40% 60%,   
      rgba(255, 255, 255, 0.2) 0%,   
      transparent 50%);  
  animation: shineMove 20s ease-in-out infinite alternate;  
  opacity: 0.4;  
}  
  
/* Эффект мерцания шёлка */  
.silk-sparkle {  
  position: absolute;  
  width: 100%;  
  height: 100%;  
  background-image:   
    radial-gradient(circle at 10% 20%, rgba(255, 255, 255, 0.8) 2px, transparent 3px),  
    radial-gradient(circle at 30% 40%, rgba(255, 255, 255, 0.6) 1px, transparent 2px),  
    radial-gradient(circle at 50% 70%, rgba(255, 255, 255, 0.7) 2px, transparent 3px),  
    radial-gradient(circle at 70% 30%, rgba(255, 255, 255, 0.5) 1px, transparent 2px),  
    radial-gradient(circle at 90% 60%, rgba(255, 255, 255, 0.6) 2px, transparent 3px);  
  background-size: 300px 300px;  
  animation: sparkleTwinkleSilk 5s ease-in-out infinite alternate;  
  opacity: 0.2;  
  pointer-events: none;  
}  
  
/* Анимации шелка */  
@keyframes silkFlow {  
  0%, 100% {  
    background-position:   
      0% 0%,  
      0 0,  
      0 0;  
  }  
  25% {  
    background-position:   
      100% 50%,  
      20px 20px,  
      30px 30px;  
  }  
  50% {  
    background-position:   
      50% 100%,  
      40px 40px,  
      60px 60px;  
  }  
  75% {  
    background-position:   
      0% 50%,  
      60px 60px,  
      90px 90px;  
  }  
}  
  
@keyframes stripesMove {  
  0% {  
    transform: rotate(0deg) translateX(0);  
  }  
  100% {  
    transform: rotate(360deg) translateX(100px);  
  }  
}  
  
@keyframes floatSilk {  
  0%, 100% {  
    transform: translate(0, 0) scale(1) rotate(0deg);  
    opacity: 0.3;  
  }  
  25% {  
    transform: translate(100px, -50px) scale(1.1) rotate(90deg);  
    opacity: 0.4;  
  }  
  50% {  
    transform: translate(-50px, 80px) scale(0.9) rotate(180deg);  
    opacity: 0.35;  
  }  
  75% {  
    transform: translate(80px, 30px) scale(1.05) rotate(270deg);  
    opacity: 0.4;  
  }  
}  
  
@keyframes waveFloat {  
  0% {  
    transform: translateX(0) translateY(0) scale(1);  
  }  
  50% {  
    transform: translateX(-50px) translateY(-30px) scale(1.1);  
  }  
  100% {  
    transform: translateX(50px) translateY(30px) scale(0.9);  
  }  
}  
  
@keyframes shineMove {  
  0% {  
    opacity: 0.3;  
    transform: translateX(0) translateY(0);  
  }  
  50% {  
    opacity: 0.5;  
    transform: translateX(100px) translateY(50px);  
  }  
  100% {  
    opacity: 0.3;  
    transform: translateX(-100px) translateY(-50px);  
  }  
}  
  
@keyframes sparkleTwinkleSilk {  
  0%, 100% {  
    opacity: 0.1;  
  }  
  50% {  
    opacity: 0.3;  
  }  
}  
  
/* ШЁЛК ДЛЯ ПЕРВОЙ СТРАНИЦЫ - УСИЛЕННЫЙ */  
.hero-silk-overlay {  
  position: absolute;  
  inset: 0;  
  background:   
    linear-gradient(45deg, transparent 40%, rgba(255, 250, 240, 0.4) 50%, transparent 60%),  
    linear-gradient(-45deg, transparent 40%, rgba(255, 250, 240, 0.4) 50%, transparent 60%),  
    repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(255, 250, 240, 0.15) 3px, rgba(255, 250, 240, 0.15) 4px),  
    radial-gradient(circle at 70% 30%, rgba(255, 255, 255, 0.6), transparent 50%),  
    radial-gradient(circle at 30% 70%, rgba(255, 245, 235, 0.5), transparent 50%);  
  background-size:   
    250px 250px,  
    250px 250px,  
    8px 8px,  
    100% 100%,  
    100% 100%;  
  animation: heroSilkMove 15s linear infinite, heroSilkShimmer 6s ease-in-out infinite alternate;  
  opacity: 0.9;  
  z-index: 1;  
  mix-blend-mode: soft-light;  
}  
  
@keyframes heroSilkMove {  
  0% {  
    background-position:   
      0px 0px,  
      0px 0px,  
      0px 0px,  
      0% 0%,  
      0% 0%;  
  }  
  100% {  
    background-position:   
      250px 250px,  
      -250px -250px,  
      8px 8px,  
      100% 100%,  
      100% 100%;  
  }  
}  
  
@keyframes heroSilkShimmer {  
  0% { opacity: 0.7; }  
  50% { opacity: 0.9; }  
  100% { opacity: 0.7; }  
}  
  
/* АНИМАЦИИ */  
.fade{  
  opacity:0;  
  transform:translateY(40px);  
  transition:1s ease;  
}  
.fade.show{  
  opacity:1;  
  transform:none;  
}  
  
/* СЕКЦИИ */  
section{  
  padding:90px 20px;  
  text-align:center;  
  position:relative;  
  z-index: 1;  
}  
h2{  
  font-family:'Playfair Display',serif;  
  letter-spacing:2px;  
  margin-bottom:50px;  
}  
  
/* ===== HERO ===== */  
.hero-section {  
  min-height: 100vh;  
  display: flex;  
  flex-direction: column;  
  justify-content: center;  
  align-items: center;  
  padding-top: 60px;  
  position: relative;  
  overflow: hidden;  
}  
  
.hero-content {  
  position: relative;  
  z-index: 3;  
  background: rgba(255, 255, 255, 0.88);  
  padding: 40px;  
  border-radius: 20px;  
  backdrop-filter: blur(15px);  
  box-shadow:   
    0 25px 70px rgba(0, 0, 0, 0.12),  
    0 0 0 1px rgba(255, 255, 255, 0.8) inset,  
    0 0 30px rgba(255, 240, 220, 0.4);  
  border: 1px solid rgba(198, 170, 141, 0.25);  
  max-width: 800px;  
  width: 90%;  
}  
  
.monogram-wrap{  
  position:relative;  
  width: 280px;  
  height: 280px;  
  margin: 0 auto 40px;  
}  
  
.monogram-container {  
  position: relative;  
  width: 100%;  
  height: 100%;  
}  
  
.monogram{  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  transform: translate(-50%, -50%);  
  font-family:'Great Vibes',cursive;  
  font-size: 90px;  
  width: 240px;  
  height: 240px;  
  border-radius: 50%;  
  border: 2px solid var(--gold);  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  box-shadow:   
    0 0 80px rgba(255,220,180,.9),  
    inset 0 0 60px rgba(255,240,220,.6),  
    0 0 0 15px rgba(255, 255, 255, 0.4);  
  background: radial-gradient(circle at 30% 30%,   
    rgba(255,255,255,0.98),   
    rgba(255,245,235,0.95));  
  z-index: 2;  
  flex-direction: column;  
  font-weight: bold;  
  letter-spacing: 5px;  
  animation: monogramGlow 3s ease-in-out infinite alternate;  
}  
  
@keyframes monogramGlow {  
  0% {  
    box-shadow:   
      0 0 80px rgba(255,220,180,.9),  
      inset 0 0 60px rgba(255,240,220,.6),  
      0 0 0 15px rgba(255, 255, 255, 0.4);  
  }  
  100% {  
    box-shadow:   
      0 0 100px rgba(255,220,180,1),  
      inset 0 0 80px rgba(255,240,220,.8),  
      0 0 0 20px rgba(255, 255, 255, 0.6);  
  }  
}  
  
.date-circle{  
  margin-top: 15px;  
  font-size: 18px;  
  letter-spacing: 3px;  
  font-family: 'Cormorant Garamond', serif;  
  font-weight: 500;  
  color: var(--brown);  
  text-shadow: 0 1px 2px rgba(0,0,0,0.1);  
}  
  
/* Декоративные элементы круга */  
.circle-decoration {  
  position: absolute;  
  width: 280px;  
  height: 280px;  
  border-radius: 50%;  
  z-index: 1;  
  animation: rotate 40s linear infinite;  
}  
  
.circle-decoration::before,  
.circle-decoration::after {  
  content: '';  
  position: absolute;  
  width: 20px;  
  height: 20px;  
  background: var(--gold);  
  border-radius: 50%;  
  box-shadow: 0 0 15px rgba(184, 158, 125, 0.7);  
}  
  
.circle-decoration::before {  
  top: 0;  
  left: 50%;  
  transform: translateX(-50%);  
  animation: dotPulse 2s ease-in-out infinite;  
}  
  
.circle-decoration::after {  
  bottom: 0;  
  left: 50%;  
  transform: translateX(-50%);  
  animation: dotPulse 2s ease-in-out infinite reverse;  
}  
  
.circle-decoration .dot {  
  position: absolute;  
  width: 12px;  
  height: 12px;  
  background: var(--gold);  
  border-radius: 50%;  
  box-shadow: 0 0 10px rgba(184, 158, 125, 0.6);  
}  
  
.circle-decoration .dot:nth-child(1) {   
  top: 50%;   
  left: 0;   
  transform: translateY(-50%);  
  animation: dotPulse 2s ease-in-out infinite 0.5s;  
}  
.circle-decoration .dot:nth-child(2) {   
  top: 50%;   
  right: 0;   
  transform: translateY(-50%);  
  animation: dotPulse 2s ease-in-out infinite 1s;  
}  
.circle-decoration .dot:nth-child(3) {   
  top: 25%;   
  left: 25%;   
  transform: translate(-50%, -50%);  
  width: 8px;  
  height: 8px;  
  animation: dotPulse 2s ease-in-out infinite 1.5s;  
}  
.circle-decoration .dot:nth-child(4) {   
  top: 25%;   
  right: 25%;   
  transform: translate(50%, -50%);  
  width: 8px;  
  height: 8px;  
  animation: dotPulse 2s ease-in-out infinite 2s;  
}  
.circle-decoration .dot:nth-child(5) {   
  bottom: 25%;   
  left: 25%;   
  transform: translate(-50%, 50%);  
  width: 8px;  
  height: 8px;  
  animation: dotPulse 2s ease-in-out infinite 2.5s;  
}  
.circle-decoration .dot:nth-child(6) {   
  bottom: 25%;   
  right: 25%;   
  transform: translate(50%, 50%);  
  width: 8px;  
  height: 8px;  
  animation: dotPulse 2s ease-in-out infinite 3s;  
}  
  
@keyframes dotPulse {  
  0%, 100% { transform: scale(1); opacity: 0.8; }  
  50% { transform: scale(1.4); opacity: 1; }  
}  
  
@keyframes rotate {  
  from { transform: rotate(0deg); }  
  to { transform: rotate(360deg); }  
}  
  
/* ВЕТОЧКИ */  
.floral-decoration {  
  position: absolute;  
  width: 320px;  
  height: 320px;  
  z-index: 1;  
}  
  
.floral-decoration svg {  
  width: 100%;  
  height: 100%;  
  opacity: 0.9;  
}  
  
/* Вступительный текст */  
.intro-text {  
  max-width: 600px;  
  margin: 30px auto 50px;  
  font-size: 20px;  
  line-height: 1.6;  
  color: var(--brown);  
  padding: 0 20px;  
  font-family: 'Cormorant Garamond', serif;  
  font-weight: 500;  
  text-shadow: 0 1px 1px rgba(255, 255, 255, 0.9);  
}  
  
.intro-text .greeting {  
  font-size: 24px;  
  font-weight: 600;  
  margin-bottom: 30px;  
  letter-spacing: 1px;  
  color: var(--brown);  
  text-transform: uppercase;  
  position: relative;  
  padding-bottom: 20px;  
}  
  
.intro-text .greeting::after {  
  content: '';  
  position: absolute;  
  bottom: 0;  
  left: 50%;  
  transform: translateX(-50%);  
  width: 120px;  
  height: 1px;  
  background: linear-gradient(90deg, transparent, var(--gold), transparent);  
}  
  
.intro-text .main-text {  
  font-size: 18px;  
  line-height: 1.8;  
  margin-bottom: 20px;  
  padding: 0 10px;  
}  
  
.signature {  
  font-family: 'Great Vibes', cursive;  
  font-size: 36px;  
  color: var(--brown);  
  margin-top: 40px;  
  letter-spacing: 2px;  
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);  
  animation: signatureFloat 4s ease-in-out infinite;  
}  
  
@keyframes signatureFloat {  
  0%, 100% { transform: translateY(0); }  
  50% { transform: translateY(-5px); }  
}  
  
/* ТАЙМЕР */  
.timer-section {  
  background: linear-gradient(to bottom,   
    rgba(255,255,255,0.85),   
    rgba(249,245,240,0.92));  
  padding: 60px 20px;  
  margin-top: 0;  
  position: relative;  
  z-index: 2;  
  border-top: 1px solid rgba(198, 170, 141, 0.3);  
  border-bottom: 1px solid rgba(198, 170, 141, 0.3);  
  backdrop-filter: blur(10px);  
}  
  
.timer-title {  
  font-family: 'Playfair Display', serif;  
  font-size: 24px;  
  margin-bottom: 40px;  
  color: var(--brown);  
  letter-spacing: 2px;  
}  
  
.timer{  
  display:flex;  
  justify-content:center;  
  gap: 25px;  
  margin: 0 auto;  
  max-width: 800px;  
}  
  
.timer div{  
  width: 100px;  
  height: 100px;  
  border: 2px solid var(--gold);  
  border-radius: 50%;  
  display:flex;  
  flex-direction:column;  
  justify-content:center;  
  background: rgba(255, 255, 255, 0.95);  
  box-shadow:   
    0 10px 30px rgba(198, 170, 141, 0.25),  
    0 0 0 1px rgba(255, 255, 255, 0.8) inset;  
  transition: all 0.3s ease;  
  position: relative;  
  overflow: hidden;  
  animation: timerPulse 2s ease-in-out infinite;  
}  
  
.timer div:nth-child(2) { animation-delay: 0.5s; }  
.timer div:nth-child(3) { animation-delay: 1s; }  
.timer div:nth-child(4) { animation-delay: 1.5s; }  
  
@keyframes timerPulse {  
  0%, 100% { transform: scale(1); }  
  50% { transform: scale(1.05); }  
}  
  
.timer div::before {  
  content: '';  
  position: absolute;  
  top: 0;  
  left: 0;  
  right: 0;  
  height: 50%;  
  background: linear-gradient(to bottom,   
    rgba(255,255,255,0.9),   
    transparent);  
  z-index: 1;  
}  
  
.timer div:hover {  
  transform: translateY(-5px) scale(1.1);  
  box-shadow:   
    0 15px 40px rgba(198, 170, 141, 0.35),  
    0 0 0 1px rgba(255, 255, 255, 0.9) inset;  
  border-color: var(--brown);  
  animation-play-state: paused;  
}  
  
.timer span {  
  font-size: 32px;  
  font-weight: bold;  
  color: var(--brown);  
  position: relative;  
  z-index: 2;  
  margin-bottom: 5px;  
  font-family: 'Playfair Display', serif;  
}  
  
.timer small {  
  font-size: 14px;  
  color: var(--brown);  
  opacity: 0.8;  
  position: relative;  
  z-index: 2;  
  letter-spacing: 1px;  
}  
  
/* ===== ДРЕСС-КОД ===== */  
.dress-code-section{  
  margin-top:40px;  
}  
.dress-code-label{  
  text-align:center;  
  margin-bottom:10px;  
  font-weight:500;  
  letter-spacing:1px;  
  font-size: 18px;  
}  
.dress-code-text{  
  font-size:16px;  
  margin-bottom:25px;  
  color:var(--brown);  
  max-width: 500px;  
  margin-left: auto;  
  margin-right: auto;  
  line-height: 1.5;  
}  
.dress-code{  
  display:flex;  
  flex-wrap:wrap;  
  justify-content:center;  
  gap:15px;  
  max-width: 500px;  
  margin: 0 auto;  
}  
.dress-code div{  
  width:60px;  
  height:60px;  
  border-radius:15px;  
  box-shadow:0 5px 15px rgba(0,0,0,0.1);  
  animation:float 4s ease-in-out infinite alternate;  
  position: relative;  
  overflow: hidden;  
  transition: all 0.3s ease;  
  cursor: pointer;  
}  
  
.dress-code div::after {  
  content: attr(title);  
  position: absolute;  
  bottom: -25px;  
  left: 50%;  
  transform: translateX(-50%);  
  font-size: 12px;  
  color: var(--brown);  
  opacity: 0;  
  transition: all 0.3s ease;  
  white-space: nowrap;  
}  
  
.dress-code div:hover::after {  
  opacity: 1;  
  bottom: -20px;  
}  
  
.dress-code div:hover {  
  transform: scale(1.1);  
  box-shadow: 0 8px 20px rgba(0,0,0,0.15);  
}  
  
.dress-code .beige{background:#f5f0e6;}  
.dress-code .cream{background:#fff5e6;}  
.dress-code .powder{background:#f2e1da;}  
.dress-code .white{background:#fff; border: 1px solid #eee;}  
.dress-code .brown{background:#5b4a3c;}  
  
@keyframes float{  
  0%{transform:translateY(0px);}  
  50%{transform:translateY(-10px);}  
  100%{transform:translateY(0px);}  
}  
  
/* ===== ПРОГРАММА ===== */  
.timeline{  
  max-width:520px;  
  margin:auto;  
  position:relative;  
  height:600px;  
}  
.wave-svg{  
  position:absolute;  
  left:50%;  
  transform:translateX(-50%);  
  top:0;  
  width:200px;  
  height:600px;  
  z-index:1;  
}  
.slider{  
  position:absolute;  
  font-size:30px;  
  color:var(--brown);  
  z-index:100;  
  text-shadow:0 0 6px rgba(150,75,0,0.5);  
  animation:glow 1.5s ease-in-out infinite alternate;  
}  
@keyframes glow{  
  0%{text-shadow:0 0 2px rgba(150,75,0,0.3);}  
  50%{text-shadow:0 0 8px rgba(198,170,141,0.8);}  
  100%{text-shadow:0 0 2px rgba(150,75,0,0.3);}  
}  
  
/* ПУНКТЫ */  
.event{  
  margin-bottom:70px;  
  opacity:0;  
  transform:translateY(30px);  
  transition:.8s ease;  
  position: relative;  
  z-index: 2;  
}  
.event.show{  
  opacity:1;  
  transform:none;  
}  
.event a{  
  color:var(--brown);  
  text-decoration:none;  
  border-bottom: 1px dotted var(--gold);  
  transition: all 0.3s ease;  
}  
.event a:hover{  
  text-decoration:none;  
  border-bottom: 1px solid var(--brown);  
}  
  
/* ===== RSVP ФОРМА ===== */  
.rsvp-section{  
  max-width:500px;  
  margin:auto;  
  margin-top:40px;  
  padding:30px;  
  background:rgba(255,255,255,0.95);  
  border-radius:15px;  
  box-shadow:0 10px 30px rgba(198,170,141,0.3);  
  text-align:left;   
  opacity:0;  
  transform:translateY(40px);  
  transition:1s ease;  
  border: 1px solid rgba(198,170,141,0.2);  
  position: relative;  
  z-index: 2;  
}  
.rsvp-section.show{  
  opacity:1;   
  transform:none;  
}  
.rsvp-section h2 {  
  text-align: center;  
  margin-bottom: 30px;  
}  
.rsvp-section label{  
  display:block;  
  margin-bottom:8px;  
  font-weight:500;  
  color: var(--brown);  
}  
.rsvp-section input, .rsvp-section textarea, .rsvp-section select{  
  width:100%;  
  padding:12px 15px;  
  margin-bottom:20px;  
  border:1px solid #ddd;  
  border-radius:8px;  
  font-size:16px;  
  font-family: 'Cormorant Garamond', serif;  
  background: rgba(255,255,255,0.9);  
  transition: all 0.3s ease;  
}  
.rsvp-section input:focus, .rsvp-section textarea:focus, .rsvp-section select:focus{  
  outline: none;  
  border-color: var(--gold);  
  box-shadow: 0 0 0 2px rgba(198,170,141,0.2);  
}  
.rsvp-section button{  
  background:var(--gold);  
  color:#fff;  
  border:none;  
  padding:12px 25px;  
  border-radius:8px;  
  cursor:pointer;  
  font-size:18px;  
  font-family: 'Cormorant Garamond', serif;  
  font-weight: 500;  
  box-shadow:0 5px 15px rgba(198,170,141,0.4);  
  transition:.6s;  
  width: 100%;  
  letter-spacing: 1px;  
}  
.rsvp-section button:hover{  
  box-shadow:0 8px 25px rgba(198,170,141,0.6);  
  transform:translateY(-2px);  
  background: #d4b89c;  
}  
  
.telegram-notice {  
  text-align: center;  
  margin-top: 20px;  
  font-size: 14px;  
  color: var(--brown);  
  opacity: 0.7;  
  font-style: italic;  
}  
  
/* КОНЕЦ */  
.final{  
  font-size:20px;  
  max-width:500px;  
  margin:auto;  
  margin-top:40px;  
  line-height: 1.6;  
  color: var(--brown);  
  opacity: 0.9;  
  position: relative;  
  z-index: 2;  
}  
  
.final-heart {  
  display: inline-block;  
  animation: heartbeat 1.5s ease-in-out infinite;  
}  
  
@keyframes heartbeat {  
  0%, 100% { transform: scale(1); }  
  50% { transform: scale(1.1); }  
}  
  
/* Карта */  
.map-section {  
  padding: 40px 20px;  
  position: relative;  
  z-index: 2;  
}  
  
.location-info {  
  margin-top: 20px;  
  font-size: 18px;  
  color: var(--brown);  
  line-height: 1.5;  
}  
  
/* Позиционирование плавающих элементов шелка */  
.silk-floating-element:nth-child(1) {  
  width: 400px;  
  height: 400px;  
  top: -200px;  
  right: -200px;  
  animation-delay: 0s;  
  background: linear-gradient(135deg,   
    rgba(255, 240, 225, 0.25),   
    rgba(255, 235, 215, 0.15));  
}  
  
.silk-floating-element:nth-child(2) {  
  width: 300px;  
  height: 300px;  
  bottom: -150px;  
  left: -150px;  
  animation-delay: -10s;  
  background: linear-gradient(45deg,   
    rgba(255, 245, 235, 0.2),   
    rgba(255, 235, 220, 0.1));  
}  
  
.silk-floating-element:nth-child(3) {  
  width: 250px;  
  height: 250px;  
  top: 20%;  
  left: 5%;  
  animation-delay: -15s;  
  background: linear-gradient(225deg,   
    rgba(255, 250, 240, 0.15),   
    rgba(255, 240, 225, 0.08));  
}  
  
.silk-floating-element:nth-child(4) {  
  width: 350px;  
  height: 350px;  
  bottom: 10%;  
  right: -50px;  
  animation-delay: -20s;  
  background: linear-gradient(315deg,   
    rgba(255, 245, 230, 0.18),   
    rgba(255, 235, 215, 0.1));  
}  
  
/* МОБИЛКА */  
@media(max-width:768px){  
  section{padding:80px 20px}  
  .hero-section {  
    min-height: 90vh;  
    padding-top: 40px;  
  }  
  .hero-content {  
    padding: 30px 20px;  
    width: 95%;  
  }  
  .monogram-wrap {  
    width: 240px;  
    height: 240px;  
  }  
  .monogram {  
    width: 200px;  
    height: 200px;  
    font-size: 70px;  
  }  
  .timer{  
    gap: 15px;  
  }  
  .timer div{  
    width:80px;  
    height:80px;  
  }  
  .timer span {  
    font-size: 26px;  
  }  
  .timer small {  
    font-size: 12px;  
  }  
  .dress-code{  
    gap: 12px;  
  }  
  .dress-code div{  
    width:50px;  
    height:50px;  
  }  
  .slider{font-size:24px}  
  .intro-text {  
    font-size: 18px;  
    margin: 20px auto 40px;  
  }  
  .signature {  
    font-size: 30px;  
  }  
    
  .fabric-layer {  
    animation-duration: 120s, 180s, 135s;  
  }  
    
  .fabric-shimmer {  
    animation-duration: 12s;  
  }  
}  
  
@media(max-width:480px){  
  .timer{  
    flex-wrap: wrap;  
    gap: 12px;  
  }  
  .timer div{  
    width: 70px;  
    height: 70px;  
  }  
  .dress-code div{  
    width: 40px;  
    height: 40px;  
  }  
  .rsvp-section{  
    margin: 20px;  
    padding: 20px;  
  }  
  .monogram {  
    font-size: 60px;  
  }  
  .intro-text .greeting {  
    font-size: 20px;  
  }  
}  
</style>  
</head>  
  
<body>  
  
<!-- РОСКОШНЫЙ ДВИЖУЩИЙСЯ ФОН -->  
<div class="luxury-fabric-bg">  
  <div class="fabric-layer fabric-layer-1"></div>  
  <div class="fabric-layer fabric-layer-2"></div>  
  <div class="fabric-layer fabric-layer-3"></div>  
  <div class="fabric-layer fabric-layer-4"></div>  
  <div class="fabric-shimmer"></div>  
  <div class="fabric-folds"></div>  
  <div class="fabric-sparkles"></div>  
</div>  
  
<!-- ДОПОЛНИТЕЛЬНЫЙ СТРУЯЩИЙСЯ ШЁЛКОВЫЙ ФОН -->  
<div class="silk-bg">  
  <div class="silk-stripes"></div>  
  <div class="silk-floating">  
    <div class="silk-floating-element"></div>  
    <div class="silk-floating-element"></div>  
    <div class="silk-floating-element"></div>  
    <div class="silk-floating-element"></div>  
  </div>  
  <div class="silk-wave"></div>  
  <div class="silk-shine"></div>  
  <div class="silk-sparkle"></div>  
</div>  
  
<!-- HERO -->  
<section class="hero-section fade">  
  <!-- Усиленный шёлк только для первой страницы -->  
  <div class="hero-silk-overlay"></div>  
    
  <div class="hero-content">  
    <div class="monogram-wrap">  
      <div class="circle-decoration">  
        <div class="dot"></div>  
        <div class="dot"></div>  
        <div class="dot"></div>  
        <div class="dot"></div>  
        <div class="dot"></div>  
        <div class="dot"></div>  
      </div>  
        
      <div class="floral-decoration">  
        <svg viewBox="0 0 320 320">  
          <path d="M40 160 C60 80 180 80 200 160" stroke="#c6aa8d" fill="none" stroke-width="1.5" stroke-opacity="0.7"/>  
          <path d="M40 160 C60 240 180 240 200 160" stroke="#c6aa8d" fill="none" stroke-width="1.5" stroke-opacity="0.7"/>  
          <path d="M160 40 C80 60 80 180 160 200" stroke="#c6aa8d" fill="none" stroke-width="1.5" stroke-opacity="0.7"/>  
          <path d="M160 40 C240 60 240 180 160 200" stroke="#c6aa8d" fill="none" stroke-width="1.5" stroke-opacity="0.7"/>  
        </svg>  
      </div>  
        
      <div class="monogram-container">  
        <div class="monogram">В & А  
          <div class="date-circle">16.05.2026</div>  
        </div>  
      </div>  
    </div>  
  
    <div class="intro-text">  
      <div class="greeting">ДОРОГИЕ НАШИ<br>РОДНЫЕ И ДРУЗЬЯ!</div>  
        
      <div class="main-text">  
        16 мая 2026 года состоится долгожданное событие — наша свадьба!<br><br>  
        В этот особенный день мы хотим оказаться в окружении самых любимых и дорогих для нас людей и отметить день рождения нашей семьи.<br><br>  
        С огромным удовольствием приглашаем вас разделить с нами этот праздник!  
      </div>  
        
      <div class="signature">Владимир и Анастасия</div>  
    </div>  
  </div>  
</section>  
  
<!-- ТАЙМЕР -->  
<section class="timer-section fade">  
  <div class="timer-title">До нашей свадьбы осталось</div>  
  <div class="timer">  
    <div><span id="days"></span><small>дней</small></div>  
    <div><span id="hours"></span><small>часов</small></div>  
    <div><span id="minutes"></span><small>минут</small></div>  
    <div><span id="seconds"></span><small>секунд</small></div>  
  </div>  
</section>  
  
<!-- ДРЕСС-КОД -->  
<section class="fade">  
  <h2>Дресс-код</h2>  
  <div class="dress-code-section">  
    <div class="dress-code-text">Мы будем очень рады, если вы поддержите цветовую палитру нашей свадьбы в своих нарядах</div>  
    <div class="dress-code">  
      <div class="beige" title="Бежевый"></div>  
      <div class="cream" title="Кремовый"></div>  
      <div class="powder" title="Пудровый"></div>  
      <div class="white" title="Белый"></div>  
      <div class="brown" title="Коричневый"></div>  
    </div>  
  </div>  
</section>  
  
<!-- ПРОГРАММА -->  
<section class="fade">  
<h2>Программа дня</h2>  
<div class="timeline">  
  <!-- Волна -->  
  <svg class="wave-svg" viewBox="0 0 120 1000" preserveAspectRatio="none">  
    <path id="wavePath" d="M60 0 C20 120 100 240 60 360 C20 480 100 600 60 720 C20 840 100 960 60 1080" stroke="#c6aa8d" fill="none" stroke-width="1"/>  
  </svg>  
  <!-- Ползунок сердечко -->  
  <div class="slider" id="slider">♡</div>  
  
  <div class="event">12:30<br><b>Регистрация брака</b><br>  
    <a href="https://yandex.ru/maps/?text=Екатерининский%20зал,%20Офицерская%2047" target="_blank">  
    Екатерининский зал, ул. Офицерская 47</a>  
  </div>  
  
  <div class="event">13:30<br><b>Прогулка</b><br>Парк «Краснодар»</div>  
  <div class="event">17:30<br><b>Сбор гостей</b><br>Банкетный зал «Олимп»</div>  
  <div class="event">18:00<br><b>Банкет</b></div>  
  <div class="event">00:00<br><b>Завершение вечера</b></div>  
</div>  
  
<!-- Яндекс карта -->  
<section class="fade map-section">  
<h2>Место проведения банкета</h2>  
<iframe src="https://yandex.ru/map-widget/v1/?um=constructor%3A7f31fa5f28d17b7c091f1e44f4ffcc1de4a0f98b1a181c6f52a65c40d8c6f4e5&amp;source=constructor" width="100%" height="400" frameborder="0"></iframe>  
<div class="location-info">  
  <strong>Банкетный зал «Олимп»</strong><br>  
  станица Смоленская, Краснодарский край  
</div>  
</section>  
  
<!-- ФОРМА RSVP -->  
<section class="rsvp-section fade">  
<h2>Анкета гостя</h2>  
<form id="weddingForm">  
  <label>Ваше имя и фамилия *</label>  
  <input type="text" name="name" required>  
    
  <label>Буду присутствовать *</label>  
  <select name="attendance" required>  
    <option value="">Выберите вариант</option>  
    <option value="yes">Да, с радостью приду!</option>  
    <option value="no">К сожалению, не смогу</option>  
    <option value="maybe">Пока не уверен(а)</option>  
  </select>  
    
  <label>Ваши пожелания или вопросы</label>  
  <textarea name="wishes" rows="4" placeholder="Ваши пожелания для Анастасии и Владимира..."></textarea>  
    
  <button type="submit">Отправить анкету</button>  
</form>  
<div class="telegram-notice">  
  Ответ придёт в Telegram организатору  
</div>  
</section>  
  
<!-- ФИНАЛ -->  
<section class="fade">  
<h2>Мы будем рады видеть вас!</h2>  
<p class="final">  
<span class="final-heart">🤍</span>  
</p>  
</section>  

  
<script>  
// ТАЙМЕР   
const wedding = new Date("2026-05-16T12:00:00");  
setInterval(() => {  
  let d = wedding - new Date();  
  days.textContent = Math.floor(d / 86400000);  
  hours.textContent = Math.floor(d / 3600000) % 24;  
  minutes.textContent = Math.floor(d / 60000) % 60;  
  seconds.textContent = Math.floor(d / 1000) % 60;  
}, 1000);  
  
// ПОЯВЛЕНИЕ СЕКЦИЙ  
const obs = new IntersectionObserver(e => {  
  e.forEach(i => i.isIntersecting && i.target.classList.add("show"))  
});  
document.querySelectorAll(".fade").forEach(el => obs.observe(el));  
  
// ПРОГРАММА события  
const events = document.querySelectorAll(".event");  
const obsEvents = new IntersectionObserver(e => {  
  e.forEach((i) => {  
    if(i.isIntersecting){  
      i.target.classList.add("show");  
    }  
  });  
}, {threshold: .6});  
events.forEach(el => obsEvents.observe(el));  
  
// Ползунок по линии волны  
const slider = document.getElementById("slider");  
const wavePath = document.getElementById("wavePath");  
const pathLength = wavePath.getTotalLength();  
  
function animateSlider() {  
  const t = (Date.now() % 4000) / 4000;  
  const point = wavePath.getPointAtLength(t * pathLength);  
  
  const svgRect = wavePath.getBoundingClientRect();  
  const containerRect = wavePath.parentElement.getBoundingClientRect();  
  const scaleX = containerRect.width / svgRect.width;  
  const scaleY = containerRect.height / svgRect.height;  
  
  slider.style.left = containerRect.left + point.x * scaleX - slider.offsetWidth / 2 + "px";  
  slider.style.top = containerRect.top + point.y * scaleY - slider.offsetHeight / 2 + "px";  
  requestAnimationFrame(animateSlider);  
}  
requestAnimationFrame(animateSlider);  
  
// Обработка формы  
document.getElementById('weddingForm').addEventListener('submit', function(e) {  
  e.preventDefault();  
    
  // Сбор данных формы  
  const formData = new FormData(this);  
  const data = Object.fromEntries(formData);  
    
  // Формирование сообщения для Telegram  
  const message = `🎉 Новый ответ на свадьбу Анастасии и Владимира!\n\n` +  
                  `👤 Имя: ${data.name}\n` +  
                  `✅ Присутствие: ${data.attendance === 'yes' ? 'Придёт' : data.attendance === 'no' ? 'Не придёт' : 'Не уверен'}\n` +  
                  `💭 Пожелания: ${data.wishes || 'Нет'}\n\n` +  
                  `📅 Дата отправки: ${new Date().toLocaleString('ru-RU')}`;  
    
  // Кодируем сообщение для URL  
  const encodedMessage = encodeURIComponent(message);  
    
  // Ваш Telegram username (замените на свой)  
  const telegramUsername = "your_username"; // ЗАМЕНИТЕ НА СВОЙ TELEGRAM USERNAME  
    
  // Открываем Telegram с сообщением  
  window.open(`https://t.me/${telegramUsername}?text=${encodedMessage}`, '_blank');  
    
  // Показываем подтверждение  
  alert('Спасибо! Открывается Telegram для отправки ответа. Пожалуйста, отправьте сообщение.');  
    
  // Сброс формы  
  this.reset();  
});  
  
// Параллакс эффект для фона  
document.addEventListener('scroll', function() {  
  const scrolled = window.pageYOffset;  
  const fabricLayers = document.querySelectorAll('.fabric-layer');  
  const fabricFolds = document.querySelector('.fabric-folds');  
  const fabricShimmer = document.querySelector('.fabric-shimmer');  
    
  // Разная скорость движения слоев  
  fabricLayers.forEach((layer, index) => {  
    const speed = 0.1 + (index * 0.05);  
    const yPos = -(scrolled * speed);  
    layer.style.transform = `translateY(${yPos}px) ${layer.style.transform}`;  
  });  
    
  // Складки двигаются чуть быстрее  
  if (fabricFolds) {  
    const foldsYPos = -(scrolled * 0.15);  
    fabricFolds.style.transform = `translateY(${foldsYPos}px)`;  
  }  
    
  // Блеск двигается медленнее  
  if (fabricShimmer) {  
    const shimmerYPos = -(scrolled * 0.05);  
    fabricShimmer.style.transform = `translateY(${shimmerYPos}px)`;  
  }  
});  
  
// Дополнительная анимация для частиц при наведении  
document.addEventListener('mousemove', function(e) {  
  const fabricSparkles = document.querySelector('.fabric-sparkles');  
  if (fabricSparkles) {  
    const x = e.clientX / window.innerWidth;  
    const y = e.clientY / window.innerHeight;  
      
    fabricSparkles.style.transform = `translate(${x * 20}px, ${y * 20}px)`;  
  }  
});  
</script>  
  
</body>  
</html> 
