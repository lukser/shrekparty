<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Awantura o kasę – prowadzący</title>
<style>
:root{--bg:#101827;--panel:#1b2940;--gold:#f4c45e;--text:#f7f8fb;--muted:#b9c4d5;--green:#55c98b;--red:#ff7777}
*{box-sizing:border-box} body{margin:0;min-height:100vh;background:radial-gradient(circle at top,#263957,#101827 62%);color:var(--text);font-family:Arial,Helvetica,sans-serif;padding:24px}
main{max-width:980px;margin:0 auto}.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
h1{font-size:clamp(28px,5vw,46px);margin:8px 0;color:var(--gold)}.sub{color:var(--muted);margin:0 0 22px}
.panel{background:rgba(27,41,64,.96);border:1px solid #3c506e;border-radius:20px;padding:clamp(18px,4vw,32px);box-shadow:0 18px 55px #0005;margin:18px 0}
.kicker{text-transform:uppercase;letter-spacing:2px;color:var(--gold);font-size:13px;font-weight:bold}
.category{font-size:clamp(28px,5vw,44px);font-weight:800;margin:10px 0 4px;min-height:1.2em}
.question{font-size:clamp(23px,3.8vw,36px);line-height:1.3;font-weight:700;margin:18px 0;min-height:2.6em}
.row{display:flex;gap:12px;flex-wrap:wrap;margin-top:18px}
button{border:0;border-radius:12px;padding:14px 20px;font-size:16px;font-weight:700;cursor:pointer;background:var(--gold);color:#182235;transition:.15s}
button:hover{filter:brightness(1.08);transform:translateY(-1px)}button:disabled{opacity:.35;cursor:not-allowed;transform:none}
button.secondary{background:#344967;color:white;border:1px solid #60748e}button.green{background:var(--green)}button.red{background:#a94343;color:white}
.answers{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:20px}
.answer{background:#2b3c56;border:1px solid #506681;border-radius:12px;padding:16px;font-size:19px;line-height:1.3}
.answer strong{color:var(--gold);margin-right:8px}
.answer.correct{border:2px solid var(--green);background:#1d493d}
.hidden{display:none!important}.status{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;color:var(--muted);font-size:14px}
.note{color:var(--muted);font-size:14px;line-height:1.5}.pill{display:inline-block;background:#344967;padding:7px 11px;border-radius:99px;color:#fff}
footer{text-align:center;color:#8f9db2;font-size:12px;margin:24px 0}
@media(max-width:620px){body{padding:14px}.answers{grid-template-columns:1fr}.row button{flex:1 1 100%}}
@media print{body{background:white;color:black}.panel{box-shadow:none;background:white;color:black}}
</style>
</head>
<body>
<main>
 <div class="top">
  <div><h1>AWANTURA O KASĘ</h1><p class="sub">Panel prowadzącego · losowanie kategorii i pytań</p></div>
  <span class="pill" id="progress">Wykorzystano: 0 / 44</span>
 </div>
 <section class="panel">
  <div class="kicker">Etap 1 · losowanie kategorii</div>
  <div class="category" id="category">Gotowi do gry?</div>
  <p class="note" id="categoryNote">Wylosuj kategorię, przeprowadź licytację, a następnie wylosuj pytanie.</p>
  <div class="row"><button id="drawCategory">🎡 Losuj kategorię</button><button class="secondary" id="drawQuestion" disabled>Losuj pytanie</button></div>
 </section>
 <section class="panel">
  <div class="kicker">Etap 2 · pytanie dla zwycięskiej drużyny</div>
  <div class="question" id="question">Tutaj pojawi się pytanie – bez wariantów odpowiedzi.</div>
  <div class="row">
   <button id="showHint" disabled>💡 Pokaż podpowiedź</button>
   <button class="green" id="showAnswer" disabled>Sprawdź poprawną odpowiedź</button>
   <button class="secondary" id="nextRound" disabled>Następna runda</button>
  </div>
  <div id="answers" class="answers hidden"></div>
  <p id="correctAnswer" class="hidden" style="font-size:20px;color:var(--green);font-weight:bold;margin-top:20px"></p>
 </section>
 <section class="panel">
  <div class="status"><span>📚 Pytania w puli: <b id="remaining">44</b></span><span>🎯 Kategorie: <b>8</b></span></div>
  <p class="note">Pytania nie powtarzają się w trakcie jednej gry. Kategorie mogą losować się ponownie. Po wykorzystaniu wszystkich pytań możesz rozpocząć nową grę przyciskiem poniżej.</p>
  <div class="row"><button class="red" id="reset">↻ Rozpocznij nową grę (resetuj pytania)</button></div>
 </section>
 <footer>Wskazówka: otwórz plik w przeglądarce i włącz tryb pełnoekranowy (F11).</footer>
</main>
<script>
const data = [
{category:"Film i serial",questions:[
["Jak nazywa się hotel, w którym rozgrywa się akcja filmu „Lśnienie” Stanleya Kubricka?",["Bates Motel","Overlook Hotel","Grand Budapest Hotel","Hotel California"],1],
["W serialu „Breaking Bad” jaki pseudonim przyjmuje Walter White?",["El Diablo","Heisenberg","Salamanca","Gustavo"],1],
["Kto wyreżyserował film „Pulp Fiction”?",["Martin Scorsese","David Fincher","Quentin Tarantino","Guy Ritchie"],2],
["Jak nazywa się fikcyjne miasto, w którym rozgrywa się akcja serialu „Stranger Things”?",["Riverdale","Hawkins","Hill Valley","Sunnydale"],1],
["Jak nazywa się statek kosmiczny Hana Solo w „Gwiezdnych wojnach”?",["X-Wing","Star Destroyer","Millennium Falcon","Slave I"],2],
["Jak nazywa się kontynent, na którym rozgrywa się większość akcji „Gry o tron”?",["Essos","Westeros","Sothoryos","Ulthos"],1]
]},
{category:"Muzyka",questions:[
["Który zespół nagrał piosenkę „Bohemian Rhapsody”?",["The Rolling Stones","Queen","Pink Floyd","Led Zeppelin"],1],
["Która artystka wydała album „Back to Black”?",["Adele","Amy Winehouse","Duffy","Lana Del Rey"],1],
["Jak nazywa się prawdziwe nazwisko Stinga?",["Gordon Sumner","David Jones","Paul Hewson","Robert Plant"],0],
["Jaki kraj był pierwszym zwycięzcą Konkursu Piosenki Eurowizji w 1956 roku?",["Francja","Szwajcaria","Włochy","Niemcy"],1],
["Ile strun ma standardowa gitara?",["4","5","6","8"],2]
]},
{category:"Lata 90. i 2000.",questions:[
["Jak nazywał się pierwszy telefon komórkowy z ekranem dotykowym i kolorowym wyświetlaczem, który został wprowadzony przez IBM w 1994 roku?",["Nokia 3310","IBM Simon","Motorola StarTAC","Ericsson T28"],1],
["Który zespół stworzył hit „Wannabe” z 1996 roku?",["All Saints","Destiny's Child","Spice Girls","Atomic Kitten"],2],
["Jak nazywała się pierwsza konsola Sony PlayStation?",["PlayStation One","PSX","PlayStation 2","PlayStation Portable"],1],
["Która firma stworzyła komunikator Gadu-Gadu?",["Microsoft","GG Network","Onet","Interia"],1],
["W którym roku uruchomiono serwis YouTube?",["2003","2004","2005","2007"],2],
["W którym roku firma Apple zaprezentowała iPoda z hasłem „1000 songs in your pocket”?",["1999","2001","2003","2005"],1]
]},
{category:"Geografia",questions:[
["Które państwo ma najwięcej stref czasowych, uwzględniając terytoria zamorskie?",["Rosja","USA","Francja","Chiny"],2],
["Które państwo jest całkowicie otoczone przez Republikę Południowej Afryki?",["Eswatini","Lesotho","Botswana","Namibia"],1],
["Jak nazywa się najgłębsze jezioro na świecie?",["Jezioro Wiktorii","Jezioro Tanganika","Bajkał","Morze Kaspijskie"],2],
["Które państwo jest najmniejsze na świecie pod względem powierzchni?",["Monako (2,08 km²)","San Marino (61 km²)","Liechtenstein (160,5 km²)","Watykan (0,49 km²)"],3],
["Który kraj na świecie posiada największą liczbę naturalnych jezior?",["Kanada","Rosja","Stany Zjednoczone","Brazylia"],0]
]},
{category:"Kuchnie świata",questions:[
["Z jakiego mleka tradycyjnie produkuje się ser Roquefort?",["Krowiego","Koziego","Owczego","Bawolego"],2],
["Co jest głównym składnikiem tradycyjnego włoskiego pesto alla genovese?",["Suszone pomidory","Bazylia","Rukola","Oregano"],1],
["Jak nazywa się japońska potrawa z fermentowanych ziaren soi, znana z charakterystycznego ciągnącego się śluzu?",["Miso","Natto","Tofu","Tempeh"],1],
["Jaka jest najczęściej kupowana pizza w Szwecji?",["Margarita","Pizza z kebabem","Pizza diavola","Vesuvio"],1],
["Z czego tradycyjnie wytwarza się japońskie tofu?",["Ze sfermentowanego ryżu","Z korzenia manioku","Ze ściętego mleka sojowego","Z miąższu orzechów kokosowych"],2]
]},
{category:"Wiedza ogólna",questions:[
["Który pierwiastek chemiczny ma symbol W?",["Wanad","Wolfram","Wapń","Wodór"],1],
["Ile serc ma ośmiornica?",["Jedno","Dwa","Trzy","Cztery"],2],
["Która planeta Układu Słonecznego ma najkrótszą dobę?",["Mars","Jowisz","Merkury","Saturn"],1],
["W którym roku uchwalono Konstytucję 3 maja?",["1772","1791","1795","1815"],1],
["Kto był pierwszym prezydentem Stanów Zjednoczonych?",["Abraham Lincoln","Thomas Jefferson","George Washington","John Adams"],2],
["Która planeta w naszym Układzie Słonecznym ma najwyższą temperaturę powierzchni?",["Merkury","Wenus","Mars","Jowisz"],1]
]},
{category:"Sport i rekordy",questions:[
["Ile pól ma standardowa szachownica?",["48","56","64","72"],2],
["W jakiej dyscyplinie sportowej używa się terminu „albatros”?",["Golf","Krykiet","Baseball","Tenis"],0],
["Ile punktów trzeba zdobyć, aby wygrać standardowego seta w siatkówce (przy wymaganej przewadze dwóch punktów)?",["15","21","25","30"],2],
["W jakim sporcie zawodnicy rywalizują o Puchar Stanleya?",["Koszykówka","Hokej na lodzie","Rugby","Baseball"],1],
["W jakim sporcie używa się terminu „slam dunk”?",["Siatkówka","Koszykówka","Piłka ręczna","Tenis"],1],
["Ile dokładnie wynosi dystans maratonu?",["40 km","41,195 km","42,195 km","45 km"],2]
]},
{category:"Shrek",questions:[
["W drugiej części filmu, jak nazywała się tawerna, do której Król Harold udał się w przebraniu, żeby znaleźć zabójcę Shreka?",["The Green Dragon","The Poison Apple","The Broken Crown","The Dark Forest"],1],
["Jak nazywał się magiczny eliksir, dzięki któremu Król Harold i Królowa Lillian mogli żyć długo i szczęśliwie?",["True Love Forever","Happily Ever After","Royal Destiny","Once Upon a Time"],1],
["Jaki utwór wykonuje Wróżka Chrzestna podczas balu w drugiej części filmu?",["I Will Survive – Gloria Gaynor","Holding Out for a Hero – Bonnie Tyler","I Need a Hero – Bonnie Tyler","Total Eclipse of the Heart – Bonnie Tyler"],1],
["Do jakiej szkoły uczęszczał Artur, zanim Shrek odnalazł go w trzeciej części filmu?",["Sherwood Academy","Dragon's College","Worcestershire Academy","Far Far Away High School"],2],
["Co dokładnie Shrek oddał Rumpelsztykowi w zamian za możliwość bycia prawdziwym budzącym grozę ogrem przez jeden dzień?",["Dzień, w którym poznał Fionę","Dzień swoich pierwszych urodzin","Dzień swoich narodzin","Dzień, w którym opuścił swoje bagno"],2]
]}
];
const total=data.reduce((n,c)=>n+c.questions.length,0);
let used=new Set(), currentCategory=null, currentQuestion=null, hintShown=false, answerShown=false;
const $=id=>document.getElementById(id);
function updateProgress(){ $('progress').textContent=`Wykorzystano: ${used.size} / ${total}`; $('remaining').textContent=total-used.size; }
function drawCategory(){
 const available=data.filter(c=>c.questions.some((q,i)=>!used.has(c.category+"|"+i)));
 if(!available.length){alert("Wszystkie pytania zostały już wykorzystane. Rozpocznij nową grę.");return;}
 currentCategory=available[Math.floor(Math.random()*available.length)];
 $('category').textContent=currentCategory.category;
 $('categoryNote').textContent="Kategoria wylosowana! Przeprowadź licytację, a potem wylosuj pytanie.";
 $('drawQuestion').disabled=false;
 $('question').textContent="Po licytacji kliknij „Losuj pytanie”.";
 $('showHint').disabled=true;$('showAnswer').disabled=true;$('nextRound').disabled=true;
 $('answers').classList.add('hidden');$('correctAnswer').classList.add('hidden');
 currentQuestion=null;
}
function drawQuestion(){
 if(!currentCategory)return;
 const available=currentCategory.questions.map((q,i)=>({q,i})).filter(x=>!used.has(currentCategory.category+"|"+x.i));
 if(!available.length){alert("W tej kategorii nie ma już niewykorzystanych pytań. Wylosuj inną kategorię.");$('drawQuestion').disabled=true;return;}
 const picked=available[Math.floor(Math.random()*available.length)];
 currentQuestion={...picked,category:currentCategory.category};
 used.add(currentCategory.category+"|"+picked.i);hintShown=false;answerShown=false;
 $('question').textContent=picked.q[0];
 $('answers').innerHTML='';$('answers').classList.add('hidden');$('correctAnswer').classList.add('hidden');
 $('showHint').disabled=false;$('showAnswer').disabled=false;$('nextRound').disabled=false;
 $('drawQuestion').disabled=true;
 updateProgress();
}
function showHint(){
 if(!currentQuestion)return;
 const answers=currentQuestion.q[1];
 $('answers').innerHTML=answers.map((a,i)=>`<div class="answer" id="opt${i}"><strong>${"ABCD"[i]}.</strong>${a.replaceAll("&","&amp;").replaceAll("<","&lt;").replaceAll(">","&gt;")}</div>`).join('');
 $('answers').classList.remove('hidden');hintShown=true;
}
function showAnswer(){
 if(!currentQuestion)return;
 if(!hintShown)showHint();
 const idx=currentQuestion.q[2];
 document.querySelectorAll('.answer').forEach((el,i)=>{if(i===idx)el.classList.add('correct')});
 $('correctAnswer').textContent="Prawidłowa odpowiedź: "+ "ABCD"[idx]+". "+currentQuestion.q[1][idx];
 $('correctAnswer').classList.remove('hidden');answerShown=true;
}
function nextRound(){
 currentCategory=null;currentQuestion=null;
 $('category').textContent="Gotowi do kolejnej rundy?";
 $('categoryNote').textContent="Najpierw wylosuj kategorię, przeprowadź licytację, a następnie wylosuj pytanie.";
 $('question').textContent="Tutaj pojawi się pytanie – bez wariantów odpowiedzi.";
 $('drawQuestion').disabled=true;$('showHint').disabled=true;$('showAnswer').disabled=true;$('nextRound').disabled=true;
 $('answers').classList.add('hidden');$('correctAnswer').classList.add('hidden');
}
function reset(){if(!confirm("Czy na pewno rozpocząć nową grę i przywrócić wszystkie pytania?"))return;used.clear();nextRound();updateProgress();}
$('drawCategory').addEventListener('click',drawCategory);
$('drawQuestion').addEventListener('click',drawQuestion);
$('showHint').addEventListener('click',showHint);
$('showAnswer').addEventListener('click',showAnswer);
$('nextRound').addEventListener('click',nextRound);
$('reset').addEventListener('click',reset);
updateProgress();
</script>
</body></html>
