<!doctype html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#10152f">
  <title>EduQuiz</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <style>
:root{--bg:#10152f;--card:#1b2345;--primary:#7657ff;--green:#00d4aa;--text:#fff;--muted:#a7b0ce;--line:#ffffff18}
*{box-sizing:border-box}body{margin:0;min-height:100vh;background:radial-gradient(circle at 50% -20%,#30246b 0,transparent 38%),var(--bg);font-family:Inter,system-ui,sans-serif;color:var(--text)}
button,input,select{font:inherit}.topbar{min-height:76px;padding:14px max(5%,calc((100% - 1120px)/2));display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);gap:16px}
.logo{font-size:27px;font-weight:900;color:white;text-decoration:none}.logo span{color:var(--green)}.top-actions{display:flex;gap:10px;align-items:center}
select,input{border:1px solid var(--line);background:#111936;color:white;border-radius:10px;padding:13px;outline:none;width:100%}select{width:auto}
.wrap{max-width:1120px;margin:auto;padding:55px 22px 80px}.hero{text-align:center;margin:10px auto 45px;max-width:780px}.eyebrow{display:inline-block;color:#c4baff;background:#7657ff26;border:1px solid #7657ff44;padding:8px 14px;border-radius:30px;font-size:11px;font-weight:800;letter-spacing:.5px}
h1{font-size:clamp(34px,6vw,60px);line-height:1.12;margin:20px 0}.hero h1 span{color:var(--green)}p{line-height:1.65}.hero p,.panel p,.muted{color:var(--muted)}
.role-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:22px;max-width:850px;margin:auto}.panel{background:linear-gradient(145deg,#20294f,#19213f);border:1px solid var(--line);border-radius:20px;padding:26px;box-shadow:0 18px 50px #00000018}.big-icon{font-size:38px;margin-bottom:12px}.panel h2{margin:8px 0 10px}.panel p{font-size:14px}
.btn{border:0;border-radius:10px;padding:13px 18px;font-weight:800;cursor:pointer;transition:.2s}.btn:hover{filter:brightness(1.1);transform:translateY(-1px)}.btn:disabled{opacity:.55;cursor:not-allowed;transform:none}.btn-primary{background:var(--primary);color:white}.btn-green{background:var(--green);color:#07152a}.btn-ghost{background:#ffffff12;color:white;border:1px solid var(--line)}.btn-small{padding:7px 12px}
.join-panel{max-width:850px;margin:22px auto 0;text-align:center;background:linear-gradient(120deg,#6248d8,#392c91)}.join-panel p{color:#e1dcff}.join-fields{display:grid;grid-template-columns:1.2fr 1fr auto;gap:10px;max-width:650px;margin:18px auto 0}
.section-heading{display:flex;justify-content:space-between;align-items:center;gap:15px;margin-bottom:22px}.section-heading h1{font-size:clamp(30px,5vw,44px);margin:10px 0}.compact{margin:0 0 15px}.narrow{max-width:480px;margin:20px auto}.panel label{display:block;margin:14px 0 7px;color:#d7dcf0;font-size:13px;font-weight:700}
.button-row{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}.button-row .btn{flex:1}.notice{font-size:13px;min-height:18px;color:#ffd18a!important}.hidden{display:none!important}
.dashboard-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}.dashboard-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:20px;margin-bottom:20px}
.question-card{padding:17px;background:#101831;border:1px solid var(--line);border-radius:14px;margin:14px 0}.question-card h3{font-size:15px}.question-card .option-input{margin:7px 0}.question-meta{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}.question-meta select{width:100%}
.quiz-item,.result-item{padding:14px;border-radius:12px;background:#101831;border:1px solid var(--line);margin:10px 0}.quiz-item strong{display:block;margin-bottom:7px}.quiz-item p,.result-item p{margin:5px 0}
.quiz-panel{max-width:760px;margin:20px auto}.quiz-top,.quiz-bottom{display:flex;justify-content:space-between;align-items:center;gap:12px}.timer{font-weight:900;color:var(--green);font-size:20px}.answer-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:25px 0}.answer-btn{min-height:65px;text-align:left;background:#7657ff;color:white;border:2px solid transparent;border-radius:12px;padding:15px;font-weight:700;cursor:pointer}.answer-btn.selected{border-color:var(--green);background:#255b63}.answer-btn:disabled{opacity:.8}.quiz-panel h2{font-size:clamp(22px,4vw,32px);margin:22px 0}
footer{text-align:center;color:var(--muted);padding:25px;border-top:1px solid var(--line);font-size:12px}
@media(max-width:760px){.dashboard-grid{grid-template-columns:1fr}.join-fields{grid-template-columns:1fr}.role-grid{grid-template-columns:1fr}.wrap{padding-top:35px}.dashboard-head{align-items:flex-start}.answer-grid{grid-template-columns:1fr}.topbar{padding:12px 5%}.top-actions{flex-wrap:wrap;justify-content:flex-end}}

</style>
</head>
<body>
<header class="topbar">
  <a class="logo" href="#">Edu<span>Quiz</span></a>
  <div class="top-actions">
    <select id="language" aria-label="Language">
      <option value="uz">🇺🇿 O‘zbekcha</option>
      <option value="kaa">Qaraqalpaqsha</option>
      <option value="ru">Русский</option>
      <option value="en">English</option>
    </select>
    <button class="btn btn-ghost" id="homeBtn">Bosh sahifa</button>
  </div>
</header>

<main class="wrap">
  <section id="homeView">
    <div class="hero">
      <span class="eyebrow" data-i18n="eyebrow">🚀 YANGI AVLOD TA'LIM PLATFORMASI</span>
      <h1 data-i18n="heroTitle">Bilimingni sinab ko‘r.<br><span>G‘alaba qozon!</span></h1>
      <p data-i18n="heroText">Testlarda qatnash, bilimingni oshir va do‘stlaring bilan bellash.</p>
    </div>

    <div class="role-grid">
      <article class="panel">
        <div class="big-icon">🎮</div>
        <h2 data-i18n="studentTitle">O‘quvchi</h2>
        <p data-i18n="studentText">O‘qituvching bergan PIN orqali testga qo‘shil.</p>
        <button class="btn btn-green" id="showJoinBtn" data-i18n="joinBtn">Testga qo‘shilish →</button>
      </article>
      <article class="panel">
        <div class="big-icon">👨‍🏫</div>
        <h2 data-i18n="teacherTitle">O‘qituvchi</h2>
        <p data-i18n="teacherText">Test yarat, savollar qo‘sh va natijalarni kuzat.</p>
        <button class="btn btn-primary" id="showTeacherBtn" data-i18n="teacherBtn">O‘qituvchi paneli →</button>
      </article>
    </div>

    <section class="panel join-panel" id="joinPanel">
      <h2 data-i18n="joinHeading">🎯 Testga qo‘shilish</h2>
      <p data-i18n="pinHelp">Ismingiz va 6 xonali PIN kodni kiriting.</p>
      <div class="join-fields">
        <input id="studentName" maxlength="40" placeholder="Ismingiz">
        <input id="studentPin" inputmode="numeric" maxlength="6" placeholder="123456">
        <button class="btn btn-green" id="joinQuizBtn" data-i18n="enter">Kirish →</button>
      </div>
      <p class="notice" id="joinMessage" role="status"></p>
    </section>
  </section>

  <section id="teacherView" class="hidden">
    <div class="section-heading">
      <div><span class="eyebrow">EDUQUIZ</span><h1 data-i18n="teacherCabinet">O‘qituvchi kabineti</h1></div>
      <button class="btn btn-ghost" id="teacherBackBtn" data-i18n="back">← Orqaga</button>
    </div>

    <div id="authPanel" class="panel narrow">
      <h2 data-i18n="authHeading">Hisobga kirish yoki ro‘yxatdan o‘tish</h2>
      <label>Email</label>
      <input id="teacherEmail" type="email" autocomplete="email" placeholder="name@example.com">
      <label data-i18n="password">Parol</label>
      <input id="teacherPassword" type="password" autocomplete="current-password" placeholder="Kamida 6 belgi">
      <div class="button-row">
        <button class="btn btn-primary" id="registerBtn" data-i18n="register">Hisob yaratish</button>
        <button class="btn btn-green" id="loginBtn" data-i18n="login">Kirish</button>
      </div>
      <p id="authMessage" class="notice" role="status"></p>
    </div>

    <div id="dashboard" class="hidden">
      <div class="panel dashboard-head">
        <div><h2 id="welcomeText">Xush kelibsiz!</h2><p data-i18n="dashboardText">Testlaringizni shu yerdan boshqaring.</p></div>
        <button class="btn btn-ghost" id="logoutBtn" data-i18n="logout">Chiqish</button>
      </div>
      <div class="dashboard-grid">
        <section class="panel">
          <h2 data-i18n="createQuiz">➕ Yangi test yaratish</h2>
          <label data-i18n="quizName">Test nomi</label>
          <input id="quizTitle" maxlength="100" placeholder="Masalan: Matematika">
          <div id="questionEditor"></div>
          <div class="button-row">
            <button class="btn btn-ghost" id="addQuestionBtn" data-i18n="addQuestion">+ Savol qo‘shish</button>
            <button class="btn btn-primary" id="saveQuizBtn" data-i18n="saveQuiz">Testni saqlash</button>
          </div>
          <p id="createMessage" class="notice" role="status"></p>
        </section>
        <section class="panel">
          <div class="section-heading compact">
            <h2 data-i18n="myQuizzes">📚 Mening testlarim</h2>
            <button class="btn btn-ghost btn-small" id="refreshQuizzesBtn">↻</button>
          </div>
          <div id="quizList"><p class="muted">Hozircha testlar yuklanmadi.</p></div>
        </section>
      </div>
      <section class="panel">
        <h2 data-i18n="results">🏆 O‘quvchilar natijalari</h2>
        <div id="resultsList"><p class="muted">Natijalarni ko‘rish uchun yangilang.</p></div>
        <button class="btn btn-ghost" id="refreshResultsBtn" data-i18n="refreshResults">Natijalarni yangilash</button>
      </section>
    </div>
  </section>

  <section id="studentView" class="hidden">
    <div class="panel quiz-panel">
      <div class="quiz-top"><span class="eyebrow" id="quizNameLabel">EDUQUIZ</span><span class="timer" id="timerLabel">⏱ 30</span></div>
      <p class="muted" id="questionProgress"></p>
      <h2 id="questionText"></h2>
      <div id="answerButtons" class="answer-grid"></div>
      <div class="quiz-bottom">
        <p id="studentQuizMessage" class="notice"></p>
        <button class="btn btn-primary" id="nextBtn" data-i18n="next">Keyingi savol →</button>
      </div>
    </div>
  </section>
</main>

<footer>© 2026 EduQuiz. Ta’limni qiziqarli qilamiz.</footer>
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";
import { getAuth } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";
import { getFirestore } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";
import { getFunctions } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-functions.js";
const firebaseConfig = {
  apiKey: "AIzaSyAya-tzVGwkegtPlpwYA7ZuTeKCVFdxNmE",
  authDomain: "quizmaster-f0ae1.firebaseapp.com",
  projectId: "quizmaster-f0ae1",
  storageBucket: "quizmaster-f0ae1.firebasestorage.app",
  messagingSenderId: "1069408211321",
  appId: "1:1069408211321:web:6dfa59323d73156493dfa8"
};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const functions = getFunctions(app, "us-central1");

import {
  createUserWithEmailAndPassword, signInWithEmailAndPassword,
  signOut, signInAnonymously, onAuthStateChanged
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";
import {
  collection, doc, getDoc, getDocs, query, where, orderBy,
  runTransaction, serverTimestamp, deleteDoc, addDoc
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";
import { httpsCallable } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-functions.js";

const $ = id => document.getElementById(id);
const text = {
  uz:{eyebrow:"🚀 YANGI AVLOD TA'LIM PLATFORMASI",heroTitle:"Bilimingni sinab ko‘r.",heroText:"Testlarda qatnash, bilimingni oshir va do‘stlaring bilan bellash.",studentTitle:"O‘quvchi",studentText:"O‘qituvching bergan PIN orqali testga qo‘shil.",joinBtn:"Testga qo‘shilish →",teacherTitle:"O‘qituvchi",teacherText:"Test yarat, savollar qo‘sh va natijalarni kuzat.",teacherBtn:"O‘qituvchi paneli →",joinHeading:"🎯 Testga qo‘shilish",pinHelp:"Ismingiz va 6 xonali PIN kodni kiriting.",enter:"Kirish →",teacherCabinet:"O‘qituvchi kabineti",back:"← Orqaga",authHeading:"Hisobga kirish yoki ro‘yxatdan o‘tish",password:"Parol",register:"Hisob yaratish",login:"Kirish",dashboardText:"Testlaringizni shu yerdan boshqaring.",logout:"Chiqish",createQuiz:"➕ Yangi test yaratish",quizName:"Test nomi",addQuestion:"+ Savol qo‘shish",saveQuiz:"Testni saqlash",myQuizzes:"📚 Mening testlarim",results:"🏆 O‘quvchilar natijalari",refreshResults:"Natijalarni yangilash",next:"Keyingi savol →"},
  kaa:{eyebrow:"🚀 JAŃA ÁWLÁD BILIM PLATFORMASI",heroTitle:"Bilimińdi sınap kór.",heroText:"Testlerge qatnas, bilimińdi arttır hám doslarıń menen jarıs.",studentTitle:"Oqıwshı",studentText:"Muǵallimiń bergen PIN arqalı testke qosıl.",joinBtn:"Testke qosılıw →",teacherTitle:"Muǵallim",teacherText:"Test jarat, sorawlar qos hám nátiyjelerdi baqıla.",teacherBtn:"Muǵallim paneli →",joinHeading:"🎯 Testke qosılıw",pinHelp:"Atıńdı hám 6 sanlı PIN kodtı kirgiz.",enter:"Kiriw →",teacherCabinet:"Muǵallim kabineti",back:"← Artqa",authHeading:"Esapqa kiriw yamasa dizimnen ótiw",password:"Parol",register:"Esap jaratıw",login:"Kiriw",dashboardText:"Testlerińizdi basqarıń.",logout:"Shıǵıw",createQuiz:"➕ Jańa test jaratıw",quizName:"Test atı",addQuestion:"+ Soraw qosıw",saveQuiz:"Testti saqlaw",myQuizzes:"📚 Testlerim",results:"🏆 Oqıwshılar nátiyjeleri",refreshResults:"Nátiyjelerdi jańalaw",next:"Keyingi soraw →"},
  ru:{eyebrow:"🚀 ОБРАЗОВАТЕЛЬНАЯ ПЛАТФОРМА",heroTitle:"Проверь свои знания.",heroText:"Участвуй в тестах, развивай знания и соревнуйся с друзьями.",studentTitle:"Ученик",studentText:"Войди в тест по PIN-коду учителя.",joinBtn:"Присоединиться →",teacherTitle:"Учитель",teacherText:"Создавай тесты, добавляй вопросы и смотри результаты.",teacherBtn:"Панель учителя →",joinHeading:"🎯 Присоединиться к тесту",pinHelp:"Введите имя и 6-значный PIN-код.",enter:"Войти →",teacherCabinet:"Кабинет учителя",back:"← Назад",authHeading:"Вход или регистрация",password:"Пароль",register:"Создать аккаунт",login:"Войти",dashboardText:"Управляйте своими тестами.",logout:"Выйти",createQuiz:"➕ Создать тест",quizName:"Название теста",addQuestion:"+ Добавить вопрос",saveQuiz:"Сохранить тест",myQuizzes:"📚 Мои тесты",results:"🏆 Результаты учеников",refreshResults:"Обновить результаты",next:"Следующий вопрос →"},
  en:{eyebrow:"🚀 NEXT GENERATION LEARNING PLATFORM",heroTitle:"Test your knowledge.",heroText:"Take quizzes, improve your knowledge and compete with friends.",studentTitle:"Student",studentText:"Join a quiz using your teacher's PIN.",joinBtn:"Join quiz →",teacherTitle:"Teacher",teacherText:"Create quizzes, add questions and track results.",teacherBtn:"Teacher panel →",joinHeading:"🎯 Join a quiz",pinHelp:"Enter your name and 6-digit PIN.",enter:"Enter →",teacherCabinet:"Teacher dashboard",back:"← Back",authHeading:"Sign in or create an account",password:"Password",register:"Create account",login:"Sign in",dashboardText:"Manage your quizzes here.",logout:"Sign out",createQuiz:"➕ Create a quiz",quizName:"Quiz title",addQuestion:"+ Add question",saveQuiz:"Save quiz",myQuizzes:"📚 My quizzes",results:"🏆 Student results",refreshResults:"Refresh results",next:"Next question →"}
};
let lang = "uz";
$("language").addEventListener("change", e => {
  lang = e.target.value;
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const value = text[lang]?.[el.dataset.i18n];
    if (value) el.textContent = value;
  });
});
function show(view) {
  ["homeView","teacherView","studentView"].forEach(id => $(id).classList.toggle("hidden", id !== view));
  window.scrollTo({top:0,behavior:"smooth"});
}
$("homeBtn").onclick = () => show("homeView");
$("showJoinBtn").onclick = () => $("joinPanel").scrollIntoView({behavior:"smooth"});
$("showTeacherBtn").onclick = () => show("teacherView");
$("teacherBackBtn").onclick = () => show("homeView");

let teacherUser = null;
onAuthStateChanged(auth, user => {
  teacherUser = user && !user.isAnonymous ? user : null;
  if (teacherUser && !$("teacherView").classList.contains("hidden")) showDashboard();
});
function authMessage(message, ok=false) {
  $("authMessage").textContent = message;
  $("authMessage").style.color = ok ? "#00d4aa" : "#ff9999";
}
$("registerBtn").onclick = async () => {
  const email = $("teacherEmail").value.trim();
  const password = $("teacherPassword").value;
  if (!email || password.length < 6) return authMessage("Email kiriting va parol kamida 6 belgidan iborat bo‘lsin.");
  try {
    await createUserWithEmailAndPassword(auth,email,password);
    teacherUser = auth.currentUser;
    authMessage("Hisob yaratildi!",true);
    await showDashboard();
  } catch(e) { authMessage(firebaseError(e)); }
};
$("loginBtn").onclick = async () => {
  const email = $("teacherEmail").value.trim();
  const password = $("teacherPassword").value;
  try {
    await signInWithEmailAndPassword(auth,email,password);
    teacherUser = auth.currentUser;
    authMessage("Kirish muvaffaqiyatli!",true);
    await showDashboard();
  } catch(e) { authMessage(firebaseError(e)); }
};
function firebaseError(e) {
  const map = {"auth/email-already-in-use":"Bu email allaqachon ro‘yxatdan o‘tgan.","auth/invalid-credential":"Email yoki parol noto‘g‘ri.","auth/weak-password":"Parol juda qisqa.","auth/invalid-email":"Email manzili noto‘g‘ri.","auth/network-request-failed":"Internet aloqasini tekshiring."};
  return map[e.code] || e.message || "Noma’lum xatolik.";
}
$("logoutBtn").onclick = async () => { await signOut(auth); $("dashboard").classList.add("hidden"); $("authPanel").classList.remove("hidden"); };
async function showDashboard() {
  if (!teacherUser && auth.currentUser && !auth.currentUser.isAnonymous) teacherUser=auth.currentUser;
  if (!teacherUser) return;
  $("authPanel").classList.add("hidden");
  $("dashboard").classList.remove("hidden");
  $("welcomeText").textContent = `Xush kelibsiz, ${teacherUser.email}!`;
  await loadQuizzes();
  await loadResults();
}

let questionCounter = 0;
function addQuestion() {
  questionCounter++;
  const card = document.createElement("div");
  card.className = "question-card";
  card.innerHTML = `
    <h3>Savol ${questionCounter}</h3>
    <label>Savol matni</label><input class="q-text" maxlength="500" placeholder="Savolni yozing">
    <label>Javob variantlari</label>
    <input class="q-option" maxlength="200" placeholder="A variant">
    <input class="q-option" maxlength="200" placeholder="B variant">
    <input class="q-option" maxlength="200" placeholder="C variant">
    <input class="q-option" maxlength="200" placeholder="D variant">
    <div class="question-meta">
      <div><label>To‘g‘ri javob</label><select class="q-correct"><option value="0">A</option><option value="1">B</option><option value="2">C</option><option value="3">D</option></select></div>
      <div><label>Vaqt</label><select class="q-time"><option value="10">10 soniya</option><option value="20">20 soniya</option><option value="30" selected>30 soniya</option><option value="45">45 soniya</option><option value="60">60 soniya</option><option value="90">90 soniya</option></select></div>
    </div>`;
  $("questionEditor").appendChild(card);
}
$("addQuestionBtn").onclick = addQuestion;
addQuestion();

function randomPin() { return String(Math.floor(100000 + Math.random()*900000)); }
$("saveQuizBtn").onclick = async () => {
  if (!teacherUser) return $("createMessage").textContent = "Avval o‘qituvchi sifatida kiring.";
  const title = $("quizTitle").value.trim();
  if (!title) return $("createMessage").textContent = "Test nomini kiriting.";
  const cards = [...document.querySelectorAll(".question-card")];
  if (!cards.length) return $("createMessage").textContent = "Kamida bitta savol qo‘shing.";
  const questions = [];
  for (const card of cards) {
    const question = card.querySelector(".q-text").value.trim();
    const options = [...card.querySelectorAll(".q-option")].map(x=>x.value.trim());
    if (!question || options.some(x=>!x)) return $("createMessage").textContent = "Har bir savol va 4 ta javob variantini to‘ldiring.";
    questions.push({question,options,time:Number(card.querySelector(".q-time").value),correct:Number(card.querySelector(".q-correct").value)});
  }
  const btn = $("saveQuizBtn"); btn.disabled=true; $("createMessage").textContent="Saqlanmoqda...";
  try {
    let pin, created=false;
    for(let i=0;i<12 && !created;i++){
      pin=randomPin();
      try {
        await runTransaction(db, async tx=>{
          const ref=doc(db,"quizzes",pin);
          const snap=await tx.get(ref);
          if(snap.exists()) throw new Error("PIN_EXISTS");
          tx.set(ref,{title,pin,ownerUid:teacherUser.uid,questionCount:questions.length,status:"active",createdAt:serverTimestamp()});
          questions.forEach((q,index)=>{
            const qid=String(index+1).padStart(3,"0");
            const publicQuestion={question:q.question,options:q.options,time:q.time,order:index};
            tx.set(doc(db,"quizzes",pin,"questions",qid),publicQuestion);
            tx.set(doc(db,"quizzes",pin,"answerKeys",qid),{correct:q.correct});
          });
        });
        created=true;
      } catch(e) { if(e.message!=="PIN_EXISTS") throw e; }
    }
    if(!created) throw new Error("PIN yaratilmadi. Qayta urinib ko‘ring.");
    $("createMessage").textContent=`Test saqlandi! PIN: ${pin}`;
    $("createMessage").style.color="#00d4aa";
    $("quizTitle").value=""; $("questionEditor").innerHTML=""; questionCounter=0; addQuestion();
    await loadQuizzes();
  } catch(e) { $("createMessage").textContent="Xatolik: "+e.message; }
  finally { btn.disabled=false; }
};
$("refreshQuizzesBtn").onclick=loadQuizzes;
async function loadQuizzes() {
  if(!teacherUser)return;
  $("quizList").textContent="Yuklanmoqda...";
  try{
    const q=query(collection(db,"quizzes"),where("ownerUid","==",teacherUser.uid));
    const snap=await getDocs(q); $("quizList").innerHTML="";
    if(snap.empty){$("quizList").textContent="Hozircha testlar yo‘q.";return;}
    snap.forEach(d=>{
      const quiz=d.data(), item=document.createElement("div"); item.className="quiz-item";
      const title=document.createElement("strong");title.textContent=quiz.title;
      const pin=document.createElement("p");pin.textContent=`PIN: ${quiz.pin} · Savollar: ${quiz.questionCount}`;
      const del=document.createElement("button");del.className="btn btn-ghost btn-small";del.textContent="Testni o‘chirish";
      del.onclick=async()=>{
        if(!confirm("Bu testni o‘chirishni xohlaysizmi?"))return;
        try{
          const [qs,as]=await Promise.all([getDocs(collection(db,"quizzes",d.id,"questions")),getDocs(collection(db,"quizzes",d.id,"answerKeys"))]);
          const {writeBatch}=await import("https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js");
          const batch=writeBatch(db);qs.forEach(x=>batch.delete(x.ref));as.forEach(x=>batch.delete(x.ref));batch.delete(d.ref);await batch.commit();await loadQuizzes();
        }catch(e){alert("O‘chirishda xatolik: "+e.message);}
      };
      item.append(title,pin,del);$("quizList").appendChild(item);
    });
  }catch(e){$("quizList").textContent="Xatolik: "+e.message;}
}
$("refreshResultsBtn").onclick=loadResults;
async function loadResults(){
  if(!teacherUser)return;
  $("resultsList").textContent="Yuklanmoqda...";
  try{
    const q=query(collection(db,"results"),where("ownerUid","==",teacherUser.uid));
    const snap=await getDocs(q);$("resultsList").innerHTML="";
    if(snap.empty){$("resultsList").textContent="Hozircha natijalar yo‘q.";return;}
    const rows=snap.docs.map(d=>d.data()).sort((a,b)=>b.percent-a.percent||b.score-a.score);
    rows.forEach((r,i)=>{const el=document.createElement("div");el.className="result-item";const name=document.createElement("strong");name.textContent=`${i+1}. ${r.studentName}`;const detail=document.createElement("p");detail.textContent=`${r.quizTitle} · ${r.score}/${r.total} · ${r.percent}%`;el.append(name,detail);$("resultsList").appendChild(el);});
  }catch(e){$("resultsList").textContent="Natijalarni olishda xatolik: "+e.message;}
}

let activeQuiz=null, questionDocs=[], qIndex=0, chosen=null, answers=[], timer=null, seconds=0, locked=false, studentName="";
$("joinQuizBtn").onclick=joinQuiz;
async function joinQuiz(){
  const pin=$("studentPin").value.trim();studentName=$("studentName").value.trim();
  if(!/^\d{6}$/.test(pin))return $("joinMessage").textContent="6 xonali PIN kod kiriting.";
  if(!studentName || studentName.length>40)return $("joinMessage").textContent="Ismingizni to‘g‘ri kiriting (1–40 belgi).";
  $("joinQuizBtn").disabled=true;$("joinMessage").textContent="Test yuklanmoqda...";
  try{
    if(auth.currentUser && !auth.currentUser.isAnonymous) await signOut(auth);
    if(!auth.currentUser) await signInAnonymously(auth);
    const quizSnap=await getDoc(doc(db,"quizzes",pin));
    if(!quizSnap.exists()||quizSnap.data().status!=="active")throw new Error("Bunday faol test topilmadi.");
    activeQuiz=quizSnap.data();
    const qSnap=await getDocs(collection(db,"quizzes",pin,"questions"));
    questionDocs=qSnap.docs.map(d=>({id:d.id,...d.data()})).sort((a,b)=>a.order-b.order);
    if(!questionDocs.length)throw new Error("Bu testda savollar yo‘q.");
    qIndex=0;answers=[];show("studentView");renderQuestion();
  }catch(e){$("joinMessage").textContent=e.message;}
  finally{$("joinQuizBtn").disabled=false;}
}
function renderQuestion(){
  clearInterval(timer);chosen=null;locked=false;
  const q=questionDocs[qIndex];$("quizNameLabel").textContent=activeQuiz.title;
  $("questionProgress").textContent=`Savol ${qIndex+1} / ${questionDocs.length}`;
  $("questionText").textContent=q.question;$("answerButtons").innerHTML="";
  q.options.forEach((option,i)=>{
    const b=document.createElement("button");b.className="answer-btn";b.textContent=`${String.fromCharCode(65+i)}. ${option}`;
    b.onclick=()=>{if(locked)return;chosen=i;document.querySelectorAll(".answer-btn").forEach(x=>x.classList.remove("selected"));b.classList.add("selected");};
    $("answerButtons").appendChild(b);
  });
  $("nextBtn").textContent=qIndex===questionDocs.length-1?"Testni yakunlash":"Keyingi savol →";
  seconds=q.time||30;updateTimer();timer=setInterval(()=>{seconds--;updateTimer();if(seconds<=0){clearInterval(timer);lockAndAdvance();}},1000);
}
function updateTimer(){$("timerLabel").textContent=`⏱ ${seconds} soniya`;}
function lockAndAdvance(){
  if(locked)return;locked=true;clearInterval(timer);answers.push({questionId:questionDocs[qIndex].id,selected:chosen});
  if(qIndex<questionDocs.length-1){qIndex++;renderQuestion();}else finishQuiz();
}
$("nextBtn").onclick=()=>{if(!locked)lockAndAdvance();};

async function finishQuiz(){
  $("questionText").textContent = "Test yakunlandi!";
  $("questionProgress").textContent = "Natija hisoblanmoqda...";
  $("answerButtons").innerHTML = "";
  $("nextBtn").disabled = true;

  try {
    const answerKeySnap = await getDocs(
      collection(db, "quizzes", activeQuiz.pin, "answerKeys")
    );

    const answerKeys = {};
    answerKeySnap.forEach(doc => {
     answerKeys[doc.id] = doc.data().correct;
    });

    let score = 0;

    answers.forEach(answer => {
      if (answerKeys[answer.questionId] === answer.selected) {
        score++;
      }
    });

    const total = answers.length;
    const percent = total > 0
      ? Math.round((score / total) * 100)
      : 0;

    const quizSnap = await getDoc(
      doc(db, "quizzes", activeQuiz.pin)
    );

    if (!quizSnap.exists()) {
      throw new Error("Test topilmadi");
    }

    const ownerUid = quizSnap.data().ownerUid;

    await addDoc(collection(db, "results"), {
      studentName: studentName,
      quizTitle: quizSnap.data().title,
      quizPin: activeQuiz.pin,
      ownerUid: ownerUid,
      score: score,
      total: total,
      percent: percent,
      createdAt: new Date().toISOString()
    });

    $("questionProgress").textContent =
      `Natijangiz: ${score}/${total} (${percent}%)`;

    $("answerButtons").innerHTML =
      `<div class="panel">
        <h2>${percent >= 80 ? "🏆 Ajoyib natija!" :
          percent >= 50 ? "👏 Yaxshi natija!" :
          "📚 Yana mashq qiling!"}</h2>
        <p>Natijangiz o‘qituvchiga yuborildi.</p>
      </div>`;

  } catch(e) {
    console.error("Natija xatosi:", e);
    $("questionProgress").textContent =
      "Natijani saqlashda xatolik: " + e.message;
    $("answerButtons").innerHTML =
      '<p class="notice">O‘qituvchiga natija yuborilmadi.</p>';
  }

  $("nextBtn").disabled = false;
  $("nextBtn").textContent = "Bosh sahifaga qaytish";
  $("nextBtn").onclick = () => location.reload();
}


</script>
</body>
</html>
