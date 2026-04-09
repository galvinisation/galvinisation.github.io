# galvinisation.github.io
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>🌺 Ruby's Egyptian Arabic Journey</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.5/babel.min.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#1A0F0A;color:#F5EDE3;font-family:'DM Sans',sans-serif;overflow-x:hidden}
button{font-family:'DM Sans',sans-serif;cursor:pointer;}
input{font-family:'DM Sans',sans-serif;}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-thumb{background:#4A2518;border-radius:4px}
@keyframes pop{0%{transform:scale(0.82);opacity:0}60%{transform:scale(1.06)}100%{transform:scale(1);opacity:1}}
@keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
@keyframes fadeUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@keyframes shimmer{0%{background-position:-200% center}100%{background-position:200% center}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:0.45}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
.pop{animation:pop 0.38s ease forwards}
.shake{animation:shake 0.35s ease}
.fadeUp{animation:fadeUp 0.42s ease forwards}
.float{animation:float 3s ease-in-out infinite}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useEffect,useRef,useCallback}=React;

// ── PALETTE ────────────────────────────────────────────────────────────────────
const C={
  bg:"#1A0F0A",
  surface:"#241408",
  card:"#2E1A0E",
  border:"rgba(212,160,90,0.18)",
  text:"#F5EDE3",
  muted:"rgba(245,237,227,0.48)",
  gold:"#D4A05A",
  rose:"#C4607A",
  sand:"#E8C88A",
  teal:"#4ABFAA",
  lavender:"#B088D4",
  green:"#6DB88A",
};

// ── AUDIO ──────────────────────────────────────────────────────────────────────
function speak(text,rate=0.8){
  if(!window.speechSynthesis)return;
  window.speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(text);
  u.lang="ar-EG";u.rate=rate;u.pitch=1;
  const voices=window.speechSynthesis.getVoices();
  const ar=voices.find(v=>v.lang.startsWith("ar"))||voices[0];
  if(ar)u.voice=ar;
  window.speechSynthesis.speak(u);
}
function AudioBtn({text,size=20,color=C.gold}){
  const [playing,setPlaying]=useState(false);
  const play=(e)=>{e.stopPropagation();setPlaying(true);speak(text);setTimeout(()=>setPlaying(false),1600);};
  return <button onClick={play} style={{background:playing?`${color}28`:"transparent",border:`1.5px solid ${playing?color:color+"55"}`,borderRadius:"50%",width:size+18,height:size+18,cursor:"pointer",display:"inline-flex",alignItems:"center",justifyContent:"center",transition:"all 0.2s",flexShrink:0,transform:playing?"scale(1.15)":"scale(1)"}}>
    <span style={{fontSize:size-2}}>{playing?"🔊":"🔈"}</span>
  </button>;
}

// ── PERSIST ────────────────────────────────────────────────────────────────────
function load(k,d){try{const s=localStorage.getItem(k);return s?JSON.parse(s):d;}catch{return d;}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch{}}

// ── SM-2 ───────────────────────────────────────────────────────────────────────
function updateSR(sr,key,correct){
  const p=sr[key]||{interval:1,rep:0,ef:2.5,next:Date.now()};
  let{interval:iv,rep,ef}=p;
  if(correct){rep++;iv=rep===1?1:rep===2?6:Math.round(iv*ef);ef=Math.max(1.3,ef+0.1);}
  else{rep=0;iv=1;ef=Math.max(1.3,ef-0.2);}
  return{...sr,[key]:{interval:iv,rep,ef,next:Date.now()+iv*86400000}};
}

// ── CURRICULUM ─────────────────────────────────────────────────────────────────
// Egyptian Arabic (عامية مصرية) — romanised + Arabic script + phonetic
// Note: Egyptian dialect, not Modern Standard Arabic
const CURRICULUM=[

// ══════════════════════════════════════════════════════════════════════════════
// WEEK 1 — FOUNDATIONS
// ══════════════════════════════════════════════════════════════════════════════
{id:"greet",week:1,level:"A1",icon:"👋",color:C.gold,title:"Greetings & Being Polite",
 ruby:"Ruby, these are the words you'll use every single day in Egypt! Egyptians love politeness — a warm greeting opens every door. 🌺",
 vocab:[
  {ar:"أهلاً",ro:"Ahlan",en:"Hello / Welcome",ph:"AH-lan",tip:"Most common greeting"},
  {ar:"السلام عليكم",ro:"Assalamu Alaikum",en:"Peace be upon you",ph:"as-SA-la-mu a-LAY-kum",tip:"Universal Muslim greeting — always safe to use"},
  {ar:"وعليكم السلام",ro:"Wa Alaikum Assalam",en:"And upon you peace",ph:"wa-a-LAY-kum as-sa-LAM",tip:"Reply to above"},
  {ar:"صباح الخير",ro:"Sabah el-kheir",en:"Good morning",ph:"SA-bah el-KHEIR",tip:""},
  {ar:"صباح النور",ro:"Sabah el-nour",en:"Good morning (reply)",ph:"SA-bah en-NOOR",tip:"Reply = 'morning of light'"},
  {ar:"مساء الخير",ro:"Masa el-kheir",en:"Good evening",ph:"MA-sa el-KHEIR",tip:""},
  {ar:"إزيك؟",ro:"Izzayik?",en:"How are you? (to a girl)",ph:"iz-ZAY-ik",tip:"ik = feminine ending — perfect for Ruby to know!"},
  {ar:"كويسة",ro:"Kwayyisa",en:"I'm fine (girl speaking)",ph:"kwai-YI-sa",tip:"ة ending = feminine"},
  {ar:"شكراً",ro:"Shukran",en:"Thank you",ph:"SHUK-ran",tip:""},
  {ar:"عفواً",ro:"Afwan",en:"You're welcome / Sorry",ph:"AF-wan",tip:""},
  {ar:"من فضلك",ro:"Min fadlik",en:"Please (to a girl)",ph:"min FAD-lik",tip:"lik = feminine"},
  {ar:"معلش",ro:"Ma'alesh",en:"Never mind / Sorry",ph:"ma-A-lesh",tip:"One of the most useful Egyptian words!"},
 ],
 grammar:{title:"Egyptian Arabic vs. Modern Standard Arabic",
  points:["You're learning Egyptian dialect (عامية) — spoken by 100M+ people and understood across the Arab world via TV and music.","Egyptian Arabic drops some letters: 'ث' becomes 'س' or 'ت', 'ق' becomes a glottal stop (').","Feminine words add -a or -ة at the end: kwayyis (good, masc) → kwayyisa (good, fem).","Ruby, as a girl, you'll use feminine verb/adjective endings — we'll mark these throughout! 💜","No verb 'to be' in present tense: Ana Ruby = I am Ruby (literally: I Ruby)."],
  table:[
   {form:"أنا",sound:"Ana",example:"Ana Ruby — I am Ruby"},
   {form:"إنتي",sound:"Inti",example:"Inti meen? — Who are you? (to a girl)"},
   {form:"هو / هي",sound:"Huwwa / Hiyya",example:"Hiyya kwayyisa — She is fine"},
   {form:"إحنا",sound:"Ihna",example:"Ihna hena — We are here"},
   {form:"-ة / -a ending",sound:"Feminine marker",example:"kwayyis → kwayyisa (good → good [girl])"},
  ]},
 dialogue:[
  {spk:"A",ar:"أهلاً يا روبي!",ro:"Ahlan ya Ruby!",en:"Hello Ruby!"},
  {spk:"B",ar:"أهلاً! إزيك؟",ro:"Ahlan! Izzayak?",en:"Hello! How are you?"},
  {spk:"A",ar:"كويس، شكراً. إنتي إزيك؟",ro:"Kwayyis, shukran. Inti izzayik?",en:"Fine, thanks. How are you (girl)?"},
  {spk:"B",ar:"كويسة جداً!",ro:"Kwayyisa giddan!",en:"Very well!"},
  {spk:"A",ar:"يسعدك!",ro:"Yis'idik!",en:"May you be happy! (nice reply)"},
 ]},

{id:"intro",week:1,level:"A1",icon:"🪪",color:C.rose,title:"Introducing Yourself",
 ruby:"Time to introduce yourself, Ruby! Egyptians will love that you're learning their dialect — they'll be so impressed. 🌸",
 vocab:[
  {ar:"اسمي",ro:"Ismi",en:"My name is",ph:"IS-mi",tip:""},
  {ar:"أنا من",ro:"Ana min",en:"I am from",ph:"A-na min",tip:""},
  {ar:"أستراليا",ro:"Ustralia",en:"Australia",ph:"us-TRA-li-ya",tip:""},
  {ar:"عندي",ro:"Andi",en:"I have / I am (age)",ph:"AN-di",tip:"Used for age: Andi 25 sana = I'm 25"},
  {ar:"سنة",ro:"Sana",en:"Year / age",ph:"SA-na",tip:""},
  {ar:"بتحبي إيه؟",ro:"Btihibbi eh?",en:"What do you like? (to a girl)",ph:"bti-HIB-bi EH",tip:"bi = feminine"},
  {ar:"بحب",ro:"Bahib",en:"I like / love",ph:"ba-HIB",tip:""},
  {ar:"متزوجة؟",ro:"Mitgawwiza?",en:"Are you married? (to a girl)",ph:"mit-GAW-wi-za",tip:"Common question in Egypt!"},
  {ar:"لأ",ro:"La'",en:"No",ph:"la'",tip:"Glottal stop at end"},
  {ar:"أيوه",ro:"Aywa",en:"Yes",ph:"AY-wa",tip:"Egyptian 'yes' — not 'na'am'"},
  {ar:"طالبة",ro:"Taliba",en:"Student (girl)",ph:"TA-li-ba",tip:"-a = feminine"},
  {ar:"شغلي",ro:"Shughli",en:"My job/work",ph:"SHUGH-li",tip:""},
 ],
 grammar:{title:"Verb Conjugation: Present Tense (b- prefix)",
  points:["Egyptian present tense uses the prefix b- (بـ) for ongoing/habitual actions.","For 'I': Ana b + verb stem → Ana bashrab = I drink.","For 'you (girl)': Inti bit + verb stem + i → Inti btihibbi = You (girl) like.","For 'she': Hiyya bit + verb stem → Hiyya bitishrab = She drinks.","Ruby, you'll use bti- + verb + i when talking about yourself to others!"],
  table:[
   {form:"أنا + بـ",sound:"Ana + b-",example:"Ana bashrab — I drink"},
   {form:"إنتي + بتـ...ي",sound:"Inti + bti-...-i",example:"Inti btihibbi — You (girl) like"},
   {form:"هي + بتـ",sound:"Hiyya + biti-",example:"Hiyya bitishrab — She drinks"},
   {form:"إحنا + بنـ",sound:"Ihna + bin-",example:"Ihna binishtaghal — We work"},
   {form:"هما + بيـ",sound:"Humma + bi-",example:"Humma bishrabu — They drink"},
  ]},
 dialogue:[
  {spk:"A",ar:"اسمك إيه؟",ro:"Ismak eh?",en:"What's your name?"},
  {spk:"B",ar:"اسمي روبي. إنتي من فين؟",ro:"Ismi Ruby. Inti min fein?",en:"My name is Ruby. Where are you from?"},
  {spk:"A",ar:"أنا من أستراليا.",ro:"Ana min Ustralia.",en:"I'm from Australia."},
  {spk:"B",ar:"وعندك قد إيه؟",ro:"Wi andik add eh?",en:"And how old are you?"},
  {spk:"A",ar:"بحب مصر أوي!",ro:"Bahib Masr awi!",en:"I love Egypt so much!"},
 ]},

{id:"numbers",week:1,level:"A1",icon:"🔢",color:"#47B8E8",title:"Numbers & Shopping Basics",
 ruby:"Numbers are essential for the bazaar, Ruby! You'll need these at Khan el-Khalili market. 🛍️",
 vocab:[
  {ar:"واحد",ro:"Wahid",en:"One",ph:"WA-hid",tip:""},
  {ar:"إتنين",ro:"Itnein",en:"Two",ph:"it-NEIN",tip:"Egyptian: itnein, not ithnan"},
  {ar:"تلاتة",ro:"Talata",en:"Three",ph:"ta-LA-ta",tip:""},
  {ar:"أربعة",ro:"Arba'a",en:"Four",ph:"ar-BA-'a",tip:""},
  {ar:"خمسة",ro:"Khamsa",en:"Five",ph:"KHAM-sa",tip:"Also a good luck charm!"},
  {ar:"ستة",ro:"Sitta",en:"Six",ph:"SIT-ta",tip:""},
  {ar:"سبعة",ro:"Sab'a",en:"Seven",ph:"SAB-'a",tip:""},
  {ar:"تمانية",ro:"Tamanya",en:"Eight",ph:"ta-MA-nya",tip:""},
  {ar:"تسعة",ro:"Tis'a",en:"Nine",ph:"TIS-'a",tip:""},
  {ar:"عشرة",ro:"Ashara",en:"Ten",ph:"A-sha-ra",tip:""},
  {ar:"بكام؟",ro:"Bikam?",en:"How much?",ph:"bi-KAM",tip:"Most useful market phrase!"},
  {ar:"جنيه",ro:"Gineih",en:"Egyptian Pound",ph:"gi-NEIH",tip:"Currency of Egypt"},
 ],
 grammar:{title:"Egyptian Numbers & Gender Agreement",
  points:["Numbers 3-10 in Egyptian Arabic take the OPPOSITE gender of the noun (don't worry — this comes naturally!).","For prices, just say the number + gineih: khamsa gineih = 5 pounds.","Big numbers: 100 = miyya, 1000 = alf, 1,000,000 = milyun.","Bargaining culture: always start by asking bikam? then counter-offer with less!","Ruby tip: Smile and say 'ghali awi!' (too expensive!) — Egyptians love it. 😄"],
  table:[
   {form:"بكام؟",sound:"Bikam?",example:"Bikam da? — How much is this?"},
   {form:"غالي أوي",sound:"Ghali awi",example:"Ghali awi! — Too expensive!"},
   {form:"رخيص",sound:"Rikhis",example:"Rikhis! — Cheap!"},
   {form:"مية جنيه",sound:"Miyya gineih",example:"Miyya gineih — 100 pounds"},
   {form:"ألف",sound:"Alf",example:"Alf gineih — 1000 pounds"},
  ]},
 dialogue:[
  {spk:"A",ar:"بكام الفستان ده؟",ro:"Bikam el-fustan da?",en:"How much is this dress?"},
  {spk:"B",ar:"خمسمية جنيه.",ro:"Khamsmiyya gineih.",en:"Five hundred pounds."},
  {spk:"A",ar:"غالي أوي! مية وخمسين؟",ro:"Ghali awi! Miyya w-khamsin?",en:"Too expensive! One fifty?"},
  {spk:"B",ar:"تلتمية آخر سعر.",ro:"Tultumiyya akhir si'r.",en:"Three hundred, final price."},
  {spk:"A",ar:"تمام، اتفقنا!",ro:"Tamam, ittafaqna!",en:"OK, deal!"},
 ]},

{id:"family",week:1,level:"A1",icon:"👨‍👩‍👧",color:C.green,title:"Family & Relationships",
 ruby:"Family (أسرة) is everything in Egyptian culture, Ruby. Egyptians will always ask about your family — here's how to talk about yours! 💕",
 vocab:[
  {ar:"أمي",ro:"Ummi",en:"My mother",ph:"UM-mi",tip:""},
  {ar:"أبويا",ro:"Abouya",en:"My father",ph:"a-BOO-ya",tip:"Egyptian: abouya, not abi"},
  {ar:"أخويا",ro:"Akhouya",en:"My brother",ph:"a-KHOO-ya",tip:""},
  {ar:"أختي",ro:"Ukhti",en:"My sister",ph:"UKH-ti",tip:""},
  {ar:"جوزي",ro:"Gawzi",en:"My husband",ph:"GAW-zi",tip:""},
  {ar:"صاحبتي",ro:"Sahibti",en:"My (girl) friend",ph:"sa-HIB-ti",tip:""},
  {ar:"بنتي",ro:"Binti",en:"My daughter",ph:"BIN-ti",tip:""},
  {ar:"ابني",ro:"Ibni",en:"My son",ph:"IB-ni",tip:""},
  {ar:"جدتي",ro:"Gidditi",en:"My grandmother",ph:"gid-DI-ti",tip:""},
  {ar:"جدي",ro:"Giddi",en:"My grandfather",ph:"GID-di",tip:""},
  {ar:"عيلة",ro:"Eila",en:"Family",ph:"EI-la",tip:"Egyptian word for family"},
  {ar:"حبيبتي",ro:"Habibtي",en:"My darling (girl)",ph:"ha-BIB-ti",tip:"Term of endearment for girls"},
 ],
 grammar:{title:"Possession in Egyptian Arabic (-i / -ak / -ik)",
  points:["Add -i to a noun to mean 'my': beit = house → beiti = my house.","Add -ak for 'your' (to a man), -ik for 'your' (to a woman).","Ruby: people will say 'ismik eh?' = what is YOUR (girl's) name?","Add -u or -ha for 'his' / 'her': beitu = his house, beiha = her house.","No apostrophe or separate word needed — just glue it on!"],
  table:[
   {form:"-ي (-i)",sound:"my",example:"ummي (my mother), beiti (my house)"},
   {form:"-ك (-ak)",sound:"your (boy)",example:"ismak — your (boy's) name"},
   {form:"-ك (-ik)",sound:"your (girl)",example:"ismik — your (girl's) name ← Ruby's ending!"},
   {form:"-ه (-u)",sound:"his",example:"abuu — his father"},
   {form:"-ها (-ha)",sound:"her",example:"ummiha — her mother"},
  ]},
 dialogue:[
  {spk:"A",ar:"عندك إخوات؟",ro:"Andik ikhwat?",en:"Do you have siblings? (to Ruby)"},
  {spk:"B",ar:"أيوه، عندي أخ واحد وأختين.",ro:"Aywa, andi akh wahid wi ukhteen.",en:"Yes, I have one brother and two sisters."},
  {spk:"A",ar:"وأمك وأبوك فين؟",ro:"Wi ummik wi abouki fein?",en:"Where are your mum and dad?"},
  {spk:"B",ar:"في أستراليا. بتوحشوني أوي.",ro:"Fi Ustralia. Bitwahhashooni awi.",en:"In Australia. I miss them so much."},
 ]},

{id:"food",week:1,level:"A1",icon:"🍽️",color:"#E86047",title:"Food, Cafés & Restaurants",
 ruby:"Ruby, Egyptian food is AMAZING. Koshari, foul, tamiya... you're in for a treat! 🧆☕",
 vocab:[
  {ar:"كشري",ro:"Kushari",en:"Koshari (national dish)",ph:"KU-sha-ri",tip:"Rice, lentils, pasta, tomato sauce — unmissable!"},
  {ar:"فول",ro:"Foul",en:"Fava beans (breakfast)",ph:"foul",tip:"Egypt's favourite breakfast"},
  {ar:"طعمية",ro:"Ta'miya",en:"Egyptian falafel",ph:"ta-'MI-ya",tip:"Made with fava beans, not chickpeas"},
  {ar:"شاي",ro:"Shai",en:"Tea",ph:"shay",tip:"Very sweet — say 'bi sukkar shwayya' for less sugar"},
  {ar:"قهوة",ro:"Ahwa",en:"Coffee",ph:"AH-wa",tip:"Egyptian: ahwa, the ق becomes a glottal stop"},
  {ar:"عايزة إيه؟",ro:"'Aiza eh?",en:"What do you want? (to a girl)",ph:"'ai-za EH",tip:"'aiza = feminine of 'ayiz"},
  {ar:"عايزة",ro:"'Aiza",en:"I want (girl)",ph:"'AI-za",tip:"Ruby, this is YOUR form!"},
  {ar:"من غير",ro:"Min gheir",en:"Without",ph:"min GHEIR",tip:"Min gheir sukkar = without sugar"},
  {ar:"لذيذ",ro:"Laziiz",en:"Delicious",ph:"la-ZIIZ",tip:""},
  {ar:"الحساب",ro:"El-hisab",en:"The bill",ph:"el-hi-SAB",tip:""},
  {ar:"أكل",ro:"Akl",en:"Food",ph:"akl",tip:""},
  {ar:"جعان/ة",ro:"Ga'an/Ga'ana",en:"Hungry (m/f)",ph:"ga-'AN / ga-'A-na",tip:"Ga'ana = Ruby's form!"},
 ],
 grammar:{title:"Negation in Egyptian Arabic (مش / مش عايزة)",
  points:["Egyptian negation: put 'mish' (مش) before the word/verb.","Ana mish ga'ana = I'm not hungry (Ruby saying it!).","For verbs: wrap with ma-...-sh: Ana mabashrabsh ahwa = I don't drink coffee.","The -sh at the end is unique to Egyptian Arabic — it's like a double negative.","Simple rule for Ruby: just say MISH before anything to negate it!"],
  table:[
   {form:"مش",sound:"Mish",example:"Mish kwayyisa — not well"},
   {form:"مش عايزة",sound:"Mish 'aiza",example:"Mish 'aiza sukkar — I don't want sugar"},
   {form:"ما...ش",sound:"ma-...-sh",example:"Mabashrabsh — I don't drink"},
   {form:"مش عارفة",sound:"Mish 'arfa",example:"Mish 'arfa — I don't know (girl)"},
  ]},
 dialogue:[
  {spk:"A",ar:"أهلاً بيكي! عايزة إيه؟",ro:"Ahlan beeki! 'Aiza eh?",en:"Welcome! What would you like?"},
  {spk:"B",ar:"عايزة كشري من فضلك.",ro:"'Aiza kushari min fadlik.",en:"I'd like koshari please."},
  {spk:"A",ar:"وتشربي إيه؟",ro:"Wi tishribi eh?",en:"And what will you drink?"},
  {spk:"B",ar:"شاي من غير سكر.",ro:"Shai min gheir sukkar.",en:"Tea without sugar."},
  {spk:"A",ar:"حاضر! لحظة.",ro:"Hadir! Lahza.",en:"Coming right up! One moment."},
 ]},

// ══════════════════════════════════════════════════════════════════════════════
// WEEK 2 — GETTING AROUND
// ══════════════════════════════════════════════════════════════════════════════
{id:"directions",week:2,level:"A1",icon:"🗺️",color:C.teal,title:"Directions & Getting Around",
 ruby:"Cairo can be chaotic, Ruby! These phrases will save you when you're lost. Uber works great there too — but knowing these is still essential. 🚕",
 vocab:[
  {ar:"فين",ro:"Fein",en:"Where",ph:"fein",tip:"Egyptian: fein, not ayna"},
  {ar:"على طول",ro:"'Ala toul",en:"Straight ahead",ph:"'a-la TOOL",tip:""},
  {ar:"شمال",ro:"Shimal",en:"Left",ph:"SHI-mal",tip:""},
  {ar:"يمين",ro:"Yameen",en:"Right",ph:"ya-MEEN",tip:""},
  {ar:"هنا",ro:"Hena",en:"Here",ph:"HE-na",tip:""},
  {ar:"هناك",ro:"Hinak",en:"There",ph:"hi-NAK",tip:""},
  {ar:"قريب",ro:"Urayyib",en:"Near/close",ph:"u-RAI-yib",tip:""},
  {ar:"بعيد",ro:"Ba'iid",en:"Far",ph:"ba-'IID",tip:""},
  {ar:"عوّز أروح",ro:"'Awiz arooh",en:"I want to go to",ph:"'a-wiz a-ROOH",tip:"Use 'aiza (girl form)!"},
  {ar:"مترو",ro:"Metro",en:"Metro/subway",ph:"MET-ro",tip:"Cairo has a great metro!"},
  {ar:"تاكسي",ro:"Taksi",en:"Taxi",ph:"TAK-si",tip:""},
  {ar:"المحطة",ro:"El-mahatta",en:"The station",ph:"el-ma-HAT-ta",tip:""},
 ],
 grammar:{title:"Egyptian Questions: فين، إيه، مين، إمتى",
  points:["Egyptian question words come at the END or START of sentences.","Fein? = Where? → El-metro fein? = Where is the metro?","Eih? = What? → Da eih? = What is this?","Meen? = Who? → Inti meen? = Who are you?","Imta? = When? → Imta el-otobees? = When is the bus?","Leih? = Why? → Leih da? = Why this?"],
  table:[
   {form:"فين؟",sound:"Fein?",example:"El-hammam fein? — Where is the bathroom?"},
   {form:"إيه؟",sound:"Eih?",example:"Da eih? — What is this?"},
   {form:"مين؟",sound:"Meen?",example:"Inti meen? — Who are you?"},
   {form:"إمتى؟",sound:"Imta?",example:"Imta? — When?"},
   {form:"بكام؟",sound:"Bikam?",example:"Bikam el-taksi? — How much is the taxi?"},
  ]},
 dialogue:[
  {spk:"A",ar:"لو سمحت، المتحف المصري فين؟",ro:"Law samaht, el-mathaf el-masri fein?",en:"Excuse me, where is the Egyptian Museum?"},
  {spk:"B",ar:"على طول، وبعدين شمال.",ro:"'Ala toul, wi ba'dein shimal.",en:"Straight ahead, then left."},
  {spk:"A",ar:"بعيد؟",ro:"Ba'iid?",en:"Is it far?"},
  {spk:"B",ar:"لأ، قريب جداً. عشر دقايق مشي.",ro:"La', urayyib giddan. Ashar daqayi' mashi.",en:"No, very close. Ten minutes walking."},
  {spk:"A",ar:"شكراً جزيلاً!",ro:"Shukran gaziilan!",en:"Thank you so much!"},
 ]},

{id:"shopping",week:2,level:"A1",icon:"🛍️",color:C.rose,title:"Shopping & Bargaining",
 ruby:"Ruby, bargaining is an ART in Egypt! Never pay the first price. Smile, be playful, and walk away if needed — they'll call you back! 💅",
 vocab:[
  {ar:"عايزة أشتري",ro:"'Aiza ashtiri",en:"I want to buy (girl)",ph:"'ai-za ash-TI-ri",tip:"Ruby's exact phrase!"},
  {ar:"ممكن أشوف؟",ro:"Mumkin ashuf?",en:"Can I see/look?",ph:"MUM-kin a-SHUF",tip:""},
  {ar:"بيعمل إيه؟",ro:"Biy'mil eih?",en:"What does it do?",ph:"bi-YAM-mil EH",tip:""},
  {ar:"عجبني",ro:"'Agabni",en:"I like it (it pleased me)",ph:"'a-GAB-ni",tip:"Literally 'it pleased me'"},
  {ar:"مش عجبني",ro:"Mish 'agabni",en:"I don't like it",ph:"mish 'a-GAB-ni",tip:""},
  {ar:"كبير",ro:"Kibiir",en:"Big",ph:"ki-BIIR",tip:""},
  {ar:"صغير",ro:"Sughayyar",en:"Small",ph:"su-GHAY-yar",tip:""},
  {ar:"أحسن",ro:"Ahsan",en:"Better / best",ph:"AH-san",tip:""},
  {ar:"تاني",ro:"Tani",en:"Another / other",ph:"TA-ni",tip:"Fih tani? = Is there another?"},
  {ar:"لون",ro:"Loun",en:"Colour",ph:"loun",tip:""},
  {ar:"حلو",ro:"Hilw",en:"Nice / pretty / sweet",ph:"hilw",tip:"Hilwa (fem) — people will say this to Ruby!"},
  {ar:"بس",ro:"Bas",en:"Enough / just / only",ph:"bas",tip:"Bas! = Enough! / That's it!"},
 ],
 grammar:{title:"Adjectives in Egyptian Arabic",
  points:["Adjectives come AFTER the noun: el-beit el-kibiir = the big house.","Feminine nouns take feminine adjectives (add -a): el-bint el-hilwa = the pretty girl.","For colours: el-fustan el-ahmar = the red dress.","Comparatives: add -ahsan (better) or use aktar (more): aktar hilw = prettier.","Ruby, people will call you hilwa (pretty) and you can reply 'inti kaman!' = you too!"],
  table:[
   {form:"Noun + Adj",sound:"Adjective after noun",example:"el-beit el-kibiir — the big house"},
   {form:"Fem + -a",sound:"Feminine adjective",example:"el-bint el-hilwa — the pretty girl"},
   {form:"أحمر/ة",sound:"Ahmar/Hamra",example:"el-fustan el-ahmar — the red dress"},
   {form:"أحسن",sound:"Ahsan",example:"Da ahsan — This is better"},
   {form:"أكتر",sound:"Aktar",example:"Aktar hilw — prettier"},
  ]},
 dialogue:[
  {spk:"A",ar:"أهلاً بيكي! فيه إيه؟",ro:"Ahlan beeki! Fih eih?",en:"Welcome! What can I get you?"},
  {spk:"B",ar:"عايزة أشوف الشالات دول.",ro:"'Aiza ashuf el-shalat dool.",en:"I want to see those scarves."},
  {spk:"A",ar:"بكام الأحمر ده؟",ro:"Bikam el-ahmar da?",en:"How much is the red one?"},
  {spk:"B",ar:"تلتمية بس.",ro:"Tultumiyya bas.",en:"Only 300."},
  {spk:"A",ar:"غالي! مية وخمسين.",ro:"Ghali! Miyya w-khamsin.",en:"Expensive! 150."},
  {spk:"B",ar:"تمام، اتفقنا يا حلوة!",ro:"Tamam ittafaqna ya hilwa!",en:"OK deal, pretty lady!"},
 ]},

{id:"time",week:2,level:"A1",icon:"🕐",color:C.lavender,title:"Time, Days & Routine",
 ruby:"Egyptians have a famously relaxed relationship with time, Ruby — 'bukra' (tomorrow) is almost a philosophy! ⏰😄",
 vocab:[
  {ar:"إمتى؟",ro:"Imta?",en:"When?",ph:"IM-ta",tip:""},
  {ar:"دلوقتي",ro:"Dilwa'ti",en:"Now",ph:"dil-WA'-ti",tip:"Egyptian: dilwa'ti, not al-aan"},
  {ar:"بكرة",ro:"Bukra",en:"Tomorrow",ph:"BUK-ra",tip:"Famous Egyptian word — 'bukra fil mish-mish' = never!"},
  {ar:"إمبارح",ro:"Imbarih",en:"Yesterday",ph:"im-BA-rih",tip:""},
  {ar:"النهارده",ro:"El-naharда",en:"Today",ph:"en-na-HAR-da",tip:""},
  {ar:"الأسبوع",ro:"El-usbuu'",en:"The week",ph:"el-us-BOO'",tip:""},
  {ar:"الصبح",ro:"El-subh",en:"The morning",ph:"el-SUBH",tip:""},
  {ar:"بالليل",ro:"Bil-leil",en:"At night",ph:"bil-LEIL",tip:""},
  {ar:"الساعة كام؟",ro:"El-sa'a kam?",en:"What time is it?",ph:"el-SA-'a KAM",tip:""},
  {ar:"بدري",ro:"Badri",en:"Early",ph:"BAD-ri",tip:""},
  {ar:"متأخر",ro:"Mit'akhkhar",en:"Late",ph:"mit-AKH-khar",tip:""},
  {ar:"يوم الجمعة",ro:"Yom el-gum'a",en:"Friday (holy day)",ph:"yom el-GUM-'a",tip:"Like Sunday in Egypt"},
 ],
 grammar:{title:"Past Tense in Egyptian Arabic",
  points:["Egyptian past tense: add suffix to verb stem.","Ana + verb + t → Ana ruhti = I went (Ruby went!).","Hiyya + verb + it → Hiyya ruhit = She went.","Negative past: ma + verb + tish → Ma ruhtish = I didn't go.","Time words make it easy: imbарih = yesterday (auto-signals past tense)."],
  table:[
   {form:"أنا + فعل + ت",sound:"Ana + verb + t",example:"Ana ruhti — I went (girl saying it)"},
   {form:"هي + فعل + ت",sound:"Hiyya + verb + it",example:"Hiyya ruhit — She went"},
   {form:"إحنا + فعل + نا",sound:"Ihna + verb + na",example:"Ihna ruhna — We went"},
   {form:"ما + فعل + تيش",sound:"Ma + verb + tish",example:"Ma ruhtish — I didn't go"},
  ]},
 dialogue:[
  {spk:"A",ar:"الساعة كام دلوقتي؟",ro:"El-sa'a kam dilwa'ti?",en:"What time is it now?"},
  {spk:"B",ar:"الساعة تلاتة وربع.",ro:"El-sa'a talata w-rub'.",en:"It's quarter past three."},
  {spk:"A",ar:"إنتي رحتي الأهرامات إمبارح؟",ro:"Inti ruhti el-ahramat imbarih?",en:"Did you go to the pyramids yesterday?"},
  {spk:"B",ar:"أيوه! كانت رائعة جداً!",ro:"Aywa! Kanet ra'i'a giddan!",en:"Yes! They were absolutely amazing!"},
 ]},

{id:"health",week:2,level:"A1",icon:"🏥",color:C.green,title:"Health, Body & Wellbeing",
 ruby:"Knowing health vocab is essential when travelling, Ruby. Plus Egyptians will always ask if you're OK — here's how to respond! 💊",
 vocab:[
  {ar:"مش كويسة",ro:"Mish kwayyisa",en:"Not well (girl)",ph:"mish kwai-YI-sa",tip:"Ruby's feminine form"},
  {ar:"بوجعني",ro:"Biwga'ni",en:"It hurts me",ph:"bi-WAG-'a-ni",tip:"Add body part: rassi biwga'ni = my head hurts"},
  {ar:"دكتورة",ro:"Doktora",en:"Female doctor",ph:"dok-TO-ra",tip:"-a = feminine — request a doktora!"},
  {ar:"صيدلية",ro:"Saydalia",en:"Pharmacy",ph:"say-da-LI-ya",tip:"Very common in Egypt"},
  {ar:"دوا",ro:"Dawa",en:"Medicine",ph:"DA-wa",tip:""},
  {ar:"حرارة",ro:"Harara",en:"Fever/temperature",ph:"ha-RA-ra",tip:""},
  {ar:"تعبانة",ro:"Ta'bana",en:"Tired/unwell (girl)",ph:"ta'-BA-na",tip:"Ruby's form!"},
  {ar:"محتاجة",ro:"Muhtaga",en:"I need (girl)",ph:"muh-TA-ga",tip:"Muhtaga dawa = I need medicine"},
  {ar:"مستشفى",ro:"Mustashfa",en:"Hospital",ph:"mus-TASH-fa",tip:""},
  {ar:"حساسية",ro:"Hassasiyya",en:"Allergy",ph:"has-sa-SI-ya",tip:""},
  {ar:"عندي حساسية من",ro:"Andi hassasiyya min",en:"I'm allergic to",ph:"AN-di has-sa-SI-ya min",tip:""},
  {ar:"اتصلي بـ",ro:"Ittasali bi-",en:"Call (girl calling)",ph:"it-TA-sa-li bi",tip:"Ittasali bi doktora = Call a (female) doctor"},
 ],
 grammar:{title:"Expressing Need & Want: محتاجة / عايزة",
  points:["Two ways to express 'need' and 'want' as a girl in Egyptian Arabic.","'Aiza = I want (softer): 'Aiza ahsan dawa — I want better medicine.","Muhtaga = I need (stronger): Muhtaga dawa dilwa'ti — I need medicine now.","Ana + muhtaga + noun/verb: Ana muhtaga aruh el-mustashfa = I need to go to hospital.","Lazim = must/should: Lazim truhi el-doktora = You should go to the doctor."],
  table:[
   {form:"عايزة",sound:"'Aiza",example:"'Aiza dawa — I want medicine (girl)"},
   {form:"محتاجة",sound:"Muhtaga",example:"Muhtaga musaa'da — I need help (girl)"},
   {form:"لازم",sound:"Lazim",example:"Lazim aruh — I must go"},
   {form:"ممكن",sound:"Mumkin",example:"Mumkin tisa'idni? — Can you help me?"},
  ]},
 dialogue:[
  {spk:"A",ar:"إيه اللي بيوجعك يا روبي؟",ro:"Eih elli biwga'ik ya Ruby?",en:"What's hurting you, Ruby?"},
  {spk:"B",ar:"بطني بيوجعني ومش كويسة.",ro:"Batni biwga'ni wi mish kwayyisa.",en:"My stomach hurts and I'm not well."},
  {spk:"A",ar:"محتاجة تروحي الدكتورة.",ro:"Muhtaga truhi el-doktora.",en:"You need to go to the doctor."},
  {spk:"B",ar:"فيه صيدلية قريبة؟",ro:"Fih saydalia urayyiba?",en:"Is there a pharmacy nearby?"},
  {spk:"A",ar:"أيوه، على طول الشارع ده.",ro:"Aywa, 'ala toul el-shari' da.",en:"Yes, straight down this street."},
 ]},

// ══════════════════════════════════════════════════════════════════════════════
// WEEK 3 — SOCIAL & CULTURAL
// ══════════════════════════════════════════════════════════════════════════════
{id:"social",week:3,level:"A1",icon:"💬",color:C.rose,title:"Social Life & Making Friends",
 ruby:"Egyptians are the warmest people, Ruby! They'll invite you for tea, ask about your life, and become lifelong friends. 🌹",
 vocab:[
  {ar:"صاحبة",ro:"Sahba",en:"Friend (girl)",ph:"SAH-ba",tip:"Sahibiti = my friend (girl)"},
  {ar:"ممكن أجيب",ro:"Mumkin ageib",en:"Can I bring / get",ph:"MUM-kin a-GEIB",tip:""},
  {ar:"بتعملي إيه؟",ro:"Bit'amili eih?",en:"What do you do? (to a girl)",ph:"bit-'a-MI-li EH",tip:""},
  {ar:"بحب أوي",ro:"Bahib awi",en:"I love / really like",ph:"ba-HIB A-wi",tip:"Awi = very/a lot"},
  {ar:"ممكن أاخد",ro:"Mumkin aakhud",en:"Can I take",ph:"MUM-kin A-khud",tip:"Photo: mumkin aakhud soora?"},
  {ar:"بالتوفيق",ro:"Bel-tawfiq",en:"Good luck! / All the best!",ph:"bel-TAW-fiq",tip:""},
  {ar:"يلا",ro:"Yalla",en:"Let's go! / Come on!",ph:"YAL-la",tip:"Most energetic Egyptian word!"},
  {ar:"أوعى",ro:"Awa'",en:"Watch out! / Don't!",ph:"A-wa'",tip:""},
  {ar:"بجد؟",ro:"Bigad?",en:"Really? / Seriously?",ph:"bi-GAD",tip:""},
  {ar:"طبعاً",ro:"Tab'an",en:"Of course!",ph:"TAB-'an",tip:""},
  {ar:"ماشي",ro:"Mashi",en:"OK / Going / Walking",ph:"MA-shi",tip:"Most versatile Egyptian word!"},
  {ar:"إن شاء الله",ro:"In sha' Allah",en:"God willing / hopefully",ph:"in-SHA'-al-LAH",tip:"Used for future plans — always!"},
 ],
 grammar:{title:"Future Tense: هـ (ha-) prefix",
  points:["Egyptian future tense: put ha- before the present tense verb.","Ana haruh = I will go. Inti hateroohi = You (girl) will go.","No separate 'will' word needed — just ha- does it all!","With Ruby: Hatroohi fein? = Where will you go?","In sha' Allah is added to almost every future statement — it's respectful and natural."],
  table:[
   {form:"أنا + هـ + فعل",sound:"Ana + ha + verb",example:"Ana haruh — I will go"},
   {form:"إنتي + هتـ + فعل + ي",sound:"Inti + hate + verb + i",example:"Inti hateroohi — You (girl) will go"},
   {form:"هي + هتـ",sound:"Hiyya + hate",example:"Hiyya hateruh — She will go"},
   {form:"إحنا + هنـ",sound:"Ihna + han",example:"Ihna hanruh — We will go"},
   {form:"إن شاء الله",sound:"In sha' Allah",example:"Haruh bukra in sha' Allah — I'll go tomorrow, God willing"},
  ]},
 dialogue:[
  {spk:"A",ar:"يلا يا روبي! هنروح فين النهارده؟",ro:"Yalla ya Ruby! Hanruh fein el-naharда?",en:"Let's go Ruby! Where shall we go today?"},
  {spk:"B",ar:"عايزة أروح خان الخليلي!",ro:"'Aiza aruh Khan el-Khalili!",en:"I want to go to Khan el-Khalili!"},
  {spk:"A",ar:"تمام! بس الأسعار غالية.",ro:"Tamam! Bas el-as'ar ghalia.",en:"Great! But the prices are expensive."},
  {spk:"B",ar:"عارفة! هتفاصل معاهم.",ro:"'Arfa! Hatfasil ma'ahum.",en:"I know! I'll bargain with them."},
  {spk:"A",ar:"بالتوفيق! ماشي.",ro:"Bel-tawfiq! Mashi.",en:"Good luck! Let's go."},
 ]},

{id:"egypt",week:3,level:"A1",icon:"🏛️",color:C.gold,title:"Egypt: Culture & Sightseeing",
 ruby:"You're in one of the world's most magical countries, Ruby! Here's vocab for exploring ancient wonders. 🐪🏺",
 vocab:[
  {ar:"الأهرامات",ro:"El-ahramat",en:"The Pyramids",ph:"el-ah-ra-MAT",tip:"Wonder of the ancient world"},
  {ar:"أبو الهول",ro:"Abu el-Hol",en:"The Sphinx",ph:"A-bu el-HOL",tip:"Literally 'Father of Terror'"},
  {ar:"نهر النيل",ro:"Nahr el-Niil",en:"The River Nile",ph:"nahr en-NIIL",tip:""},
  {ar:"المتحف المصري",ro:"El-mathaf el-masri",en:"The Egyptian Museum",ph:"el-MAT-haf el-MAS-ri",tip:""},
  {ar:"خان الخليلي",ro:"Khan el-Khalili",en:"Khan el-Khalili bazaar",ph:"khan el-kha-LI-li",tip:"Best market in Cairo!"},
  {ar:"فرعون",ro:"Far'oun",en:"Pharaoh",ph:"far-'OUN",tip:""},
  {ar:"مومياء",ro:"Mumya",en:"Mummy",ph:"MUM-ya",tip:""},
  {ar:"معبد",ro:"Ma'bad",en:"Temple",ph:"MA'-bad",tip:""},
  {ar:"رحلة",ro:"Rihla",en:"Trip / journey",ph:"RIH-la",tip:""},
  {ar:"كاميرا",ro:"Kamira",en:"Camera",ph:"KA-mi-ra",tip:""},
  {ar:"صورة",ro:"Soora",en:"Photo / picture",ph:"SOO-ra",tip:"Mumkin aakhud soora? = Can I take a photo?"},
  {ar:"حلو أوي",ro:"Hilw awi",en:"So beautiful / amazing",ph:"hilw A-wi",tip:""},
 ],
 grammar:{title:"Describing with بتاع/بتاعت (possession helper)",
  points:["Egyptian Arabic uses bita' (m) / bita't (f) to mean 'of' or 'belonging to'.","El-kitab bita'i = My book (the book belonging to me).","El-camera bita'it Ruby = Ruby's camera.","This is more colloquial than the -i suffix and sounds very native!","El-akl bita' Masr = Egyptian food (food of Egypt)."],
  table:[
   {form:"بتاعي",sound:"Bita'i",example:"El-kitab bita'i — My book"},
   {form:"بتاعك (girl)",sound:"Bita'ik",example:"El-camera bita'ik — Your camera"},
   {form:"بتاعها",sound:"Bita'ha",example:"El-shanta bita'ha — Her bag"},
   {form:"بتاع مصر",sound:"Bita' Masr",example:"El-akl bita' Masr — Egyptian food"},
  ]},
 dialogue:[
  {spk:"A",ar:"شايفة الأهرامات؟ حلوة أوي!",ro:"Shaifa el-ahramat? Hilwa awi!",en:"Can you see the pyramids? So beautiful!"},
  {spk:"B",ar:"ما أجملها! عايزة أاخد صورة.",ro:"Ma agmaliha! 'Aiza aakhud soora.",en:"How gorgeous! I want to take a photo."},
  {spk:"A",ar:"يلا، أنا هاصورك!",ro:"Yalla, ana hasawwarak!",en:"Come on, I'll take your photo!"},
  {spk:"B",ar:"شكراً! مصر جميلة جداً.",ro:"Shukran! Masr gamila giddan.",en:"Thank you! Egypt is so beautiful."},
 ]},

{id:"feelings",week:3,level:"A2",icon:"💕",color:C.rose,title:"Feelings, Opinions & Emotions",
 ruby:"Ruby, Egyptians are very expressive — they love to know how you feel and share their emotions freely! 🌺💕",
 vocab:[
  {ar:"مبسوطة",ro:"Mabsouta",en:"Happy / pleased (girl)",ph:"mab-SOO-ta",tip:"Ruby's feminine form!"},
  {ar:"زعلانة",ro:"Za'lana",en:"Upset / sad (girl)",ph:"za'-LA-na",tip:""},
  {ar:"خايفة",ro:"Khaifa",en:"Scared (girl)",ph:"KHAI-fa",tip:""},
  {ar:"متحمسة",ro:"Mithamissa",en:"Excited (girl)",ph:"mit-ham-MI-sa",tip:""},
  {ar:"تعبانة",ro:"Ta'bana",en:"Tired (girl)",ph:"ta'-BA-na",tip:""},
  {ar:"بحس إن",ro:"Bahiss inn",en:"I feel that",ph:"ba-HISS inn",tip:""},
  {ar:"برأيي",ro:"Bi-ra'yi",en:"In my opinion",ph:"bi-RA'-yi",tip:""},
  {ar:"أحسن",ro:"Ahsan",example:"Better",ph:"AH-san",tip:""},
  {ar:"أجمل",ro:"Agmal",en:"More beautiful",ph:"AG-mal",tip:""},
  {ar:"مش فاهمة",ro:"Mish fahma",en:"I don't understand (girl)",ph:"mish FAH-ma",tip:"Very useful!"},
  {ar:"ممكن تعيد؟",ro:"Mumkin ti'iid?",en:"Can you repeat?",ph:"MUM-kin ti-'IID",tip:""},
  {ar:"بالبطء",ro:"Bil-but'",en:"Slowly",ph:"bil-BUT'",tip:"Itkalem bil-but' = Speak slowly"},
 ],
 grammar:{title:"Expressing Feelings: Adjective Agreement for Ruby",
  points:["Ruby, as a girl, almost every feeling-adjective ends in -a for you!","Mabsout (happy, masc) → Mabsouta (happy, Ruby).","Za'lan (upset, masc) → Za'lana (upset, Ruby).","This is actually very easy — just remember to add the -a!","Pattern: all feeling adjectives add -a when Ruby is talking about herself."],
  table:[
   {form:"مبسوط → مبسوطة",sound:"Mabsout → Mabsouta",example:"Ana mabsouta awi! — I'm so happy! (Ruby)"},
   {form:"زعلان → زعلانة",sound:"Za'lan → Za'lana",example:"Mish za'lana — I'm not upset (Ruby)"},
   {form:"خايف → خايفة",sound:"Khaif → Khaifa",example:"Ana mish khaifa — I'm not scared (Ruby)"},
   {form:"تعبان → تعبانة",sound:"Ta'ban → Ta'bana",example:"Ana ta'bana shwayya — I'm a little tired (Ruby)"},
  ]},
 dialogue:[
  {spk:"A",ar:"إنتي كويسة؟ شايفاكي زعلانة.",ro:"Inti kwayyisa? Shaifaiki za'lana.",en:"Are you OK? You look upset."},
  {spk:"B",ar:"لأ أنا مبسوطة! بس تعبانة شوية.",ro:"La', ana mabsouta! Bas ta'bana shwayya.",en:"No I'm happy! Just a little tired."},
  {spk:"A",ar:"إيه رأيك في مصر؟",ro:"Eih ra'yik fi Masr?",en:"What do you think of Egypt?"},
  {spk:"B",ar:"برأيي مصر أجمل بلد في العالم!",ro:"Bi-ra'yi Masr agmal balad fil-'alam!",en:"In my opinion Egypt is the most beautiful country in the world!"},
 ]},

// ══════════════════════════════════════════════════════════════════════════════
// WEEK 4 — A2 LEVEL
// ══════════════════════════════════════════════════════════════════════════════
{id:"work",week:4,level:"A2",icon:"💼",color:C.teal,title:"Work, Study & Daily Life",
 ruby:"A2 level, Ruby — you're doing amazing! 🌟 Here's vocab for talking about your life, work and ambitions.",
 vocab:[
  {ar:"بشتغل في",ro:"Bashtghil fi",en:"I work in",ph:"bash-TIGH-il fi",tip:""},
  {ar:"طبيبة",ro:"Tabiiba",en:"Female doctor",ph:"ta-BII-ba",tip:"-a = female professional"},
  {ar:"مهندسة",ro:"Muhandissa",en:"Female engineer",ph:"mu-han-DIS-sa",tip:""},
  {ar:"شركة",ro:"Sharika",en:"Company",ph:"sha-RI-ka",tip:""},
  {ar:"مشغولة",ro:"Mashghoula",en:"Busy (girl)",ph:"mash-GHOO-la",tip:"Ana mashghoula = I'm busy (Ruby)"},
  {ar:"موعد",ro:"Maw'id",en:"Appointment / meeting",ph:"MAW-'id",tip:""},
  {ar:"دراسة",ro:"Dirasa",en:"Study / studies",ph:"di-RA-sa",tip:""},
  {ar:"جامعة",ro:"Gam'a",en:"University",ph:"GAM-'a",tip:""},
  {ar:"فرصة",ro:"Fursa",en:"Opportunity / chance",ph:"FUR-sa",tip:"Fursa sa'iida = Nice to meet you (literally: happy opportunity)"},
  {ar:"مستقبل",ro:"Mustaqbal",en:"Future",ph:"mus-TAQ-bal",tip:""},
  {ar:"حلمي",ro:"Hilmi",en:"My dream",ph:"HIL-mi",tip:"Hilmi inn = My dream is that..."},
  {ar:"ناجحة",ro:"Nagha",en:"Successful (girl)",ph:"NA-gi-ha",tip:""},
 ],
 grammar:{title:"Complex Sentences with إن / لما / لو",
  points:["إن (inn) = that: Ana fakra inn = I think that...","لما (lamma) = when: Lamma aruh = When I go...","لو (law) = if: Law 'andak wa't = If you have time...","These connectors let you build longer, more fluent sentences.","Ruby example: Law ruhti Luxor, hatshoofi aagab haaga = If you go to Luxor, you'll see amazing things."],
  table:[
   {form:"إن",sound:"inn",example:"Fakra inn Masr hilwa — I think Egypt is beautiful"},
   {form:"لما",sound:"lamma",example:"Lamma aruh El-Qahira — When I go to Cairo"},
   {form:"لو",sound:"law",example:"Law 'andik wa't — If you have time (to a girl)"},
   {form:"عشان",sound:"'ashan",example:"'Ashan bahib Masr — Because I love Egypt"},
   {form:"بس",sound:"bas",example:"Kwayyisa bas ta'bana — Fine but tired"},
  ]},
 dialogue:[
  {spk:"A",ar:"بتشتغلي إيه يا روبي؟",ro:"Bitishtaghili eih ya Ruby?",en:"What do you work as, Ruby?"},
  {spk:"B",ar:"أنا طبيبة. بشتغل في مستشفى كبير.",ro:"Ana tabiiba. Bashtghil fi mustashfa kibiir.",en:"I'm a doctor. I work in a big hospital."},
  {spk:"A",ar:"ماشاء الله! ناجحة أوي.",ro:"Mashaa'Allah! Nagiha awi.",en:"MashAllah! Very successful."},
  {spk:"B",ar:"شكراً. لو عندي وقت أكتر، هاتعلم عربي أكتر!",ro:"Shukran. Law 'andi wa't aktar, hat'allim 'arabi aktar!",en:"Thanks. If I had more time, I'd learn more Arabic!"},
 ]},

{id:"advanced",week:4,level:"A2",icon:"🎓",color:C.lavender,title:"Expressing Complex Ideas",
 ruby:"Final week, Ruby! You've come so far. These are the phrases that'll make you sound truly fluent. 🎉✨",
 vocab:[
  {ar:"في رأيي",ro:"Fi ra'yi",en:"In my opinion",ph:"fi RA'-yi",tip:""},
  {ar:"من ناحية",ro:"Min nahya",en:"On one hand / in terms of",ph:"min NAH-ya",tip:""},
  {ar:"بالنسبة لـ",ro:"Bil-nisba li",en:"Regarding / as for",ph:"bil-NIS-ba li",tip:""},
  {ar:"الحقيقة",ro:"El-haqiqa",en:"The truth / honestly",ph:"el-ha-QI-qa",tip:"El-haqiqa, mish 'arfa = Honestly, I don't know"},
  {ar:"يعني",ro:"Ya'ni",en:"It means / like / you know",ph:"YA'-ni",tip:"Most used Egyptian filler word!"},
  {ar:"أصل",ro:"Asl",en:"The thing is / actually",ph:"asl",tip:"Asl ana ta'bana = The thing is, I'm tired"},
  {ar:"خالص",ro:"Khalas",en:"Finished / done / enough",ph:"KHA-las",tip:"Khalas! = Done! That's it!"},
  {ar:"أكيد",ro:"Akiid",en:"Sure / definitely",ph:"a-KIID",tip:""},
  {ar:"ممكن يكون",ro:"Mumkin yikuun",en:"It could be / maybe",ph:"MUM-kin yi-KUUN",tip:""},
  {ar:"على فكرة",ro:"'Ala fikra",en:"By the way",ph:"'a-la FIK-ra",tip:""},
  {ar:"زي ما قلت",ro:"Zayy ma'ult",en:"As I said",ph:"zaiy ma ULT",tip:""},
  {ar:"مستحيل",ro:"Mustahiil",en:"Impossible",ph:"mus-ta-HIIL",tip:""},
 ],
 grammar:{title:"Reported Speech & Opinion Phrases",
  points:["Use 'qulti inn' (I said that) to report speech: Qulti inn ana mabsouta = I said that I'm happy.","Compound opinions: Fi ra'yi + sentence: Fi ra'yi el-lugha el-masriyya gamila = In my opinion Egyptian Arabic is beautiful.","Ya'ni (يعني) is like 'like' in English — use it everywhere as a filler!","Khalas signals you're done: Khalas, ruhna! = OK that's it, let's go!","Ruby, you now have the full A1-A2 toolkit for Egyptian Arabic! مبروك! (Mabrook = Congratulations!)"],
  table:[
   {form:"في رأيي",sound:"Fi ra'yi",example:"Fi ra'yi, da ahsan — In my opinion, this is better"},
   {form:"يعني",sound:"Ya'ni",example:"Ya'ni, mish 'arfa — Like, I don't know"},
   {form:"أصل",sound:"Asl",example:"Asl, ana mashghoula — The thing is, I'm busy"},
   {form:"على فكرة",sound:"'Ala fikra",example:"'Ala fikra, fein Ruby? — By the way, where is Ruby?"},
   {form:"خلاص",sound:"Khalas",example:"Khalas! — Done! / That's it!"},
  ]},
 dialogue:[
  {spk:"A",ar:"في رأيك، إيه أصعب حاجة في العربي؟",ro:"Fi ra'yik, eih as'ab haga fil-'arabi?",en:"In your opinion, what's the hardest thing in Arabic?"},
  {spk:"B",ar:"يعني... الحروف! بس خلاص عدت عليها.",ro:"Ya'ni... el-huroof! Bas khalas, 'addit 'aliha.",en:"Like... the letters! But OK I've gotten past them."},
  {spk:"A",ar:"أصل العربية المصرية أسهل من الفصحى.",ro:"Asl el-'arabiyya el-masriyya ashal min el-fusha.",en:"The thing is, Egyptian Arabic is easier than MSA."},
  {spk:"B",ar:"أكيد! وعلى فكرة، بحبها أوي.",ro:"Akiid! Wi 'ala fikra, bahabbaha awi.",en:"Definitely! And by the way, I love it so much."},
  {spk:"A",ar:"مبروك يا روبي! إنتي بتتكلمي عربي دلوقتي!",ro:"Mabrook ya Ruby! Inti btitkalami 'arabi dilwa'ti!",en:"Congratulations Ruby! You're speaking Arabic now!"},
 ]},

{id:"phrases",week:4,level:"A2",icon:"🌟",color:C.sand,title:"Essential Egyptian Slang & Idioms",
 ruby:"These phrases will make Egyptians think you've lived there for years, Ruby! 😂🌺 They'll love you for these.",
 vocab:[
  {ar:"يسلم إيديكي",ro:"Yisallim ideiki",en:"Bless your hands (great food!)",ph:"yi-SAL-lim ee-DAI-ki",tip:"Say this after eating to compliment cooking"},
  {ar:"ربنا يخليكي",ro:"Rabbina yikhaliiki",en:"May God keep you (for a girl)",ph:"RAB-bi-na yi-KHA-LII-ki",tip:"Sweet blessing"},
  {ar:"عيني",ro:"'Eini",en:"My eye (term of endearment)",ph:"'EI-ni",tip:"Egyptians say this constantly!"},
  {ar:"يا ستي",ro:"Ya sitti",en:"Oh my goodness! (girl saying)",ph:"ya SIT-ti",tip:"Like 'oh my!'"},
  {ar:"والنبي",ro:"Welnabi",en:"I swear! (by the Prophet)",ph:"wal-NA-bi",tip:"Very strong agreement/emphasis"},
  {ar:"بقى",ro:"Ba'a",en:"So / then / already",ph:"BA-'a",tip:"Untranslatable filler — use it everywhere!"},
  {ar:"ياه!",ro:"Yah!",en:"Wow! Oh! (surprise)",ph:"yah",tip:""},
  {ar:"مش معقول",ro:"Mish ma'qoul",en:"Unbelievable! No way!",ph:"mish ma'-QOOL",tip:""},
  {ar:"جامد",ro:"Gamid",en:"Cool! Awesome! (slang)",ph:"GA-mid",tip:"Literally 'hard/solid' — means awesome"},
  {ar:"في الآخر",ro:"Fi el-akhir",en:"In the end / finally",ph:"fi el-A-khir",tip:""},
  {ar:"حبة حبة",ro:"Habba habba",en:"Little by little / step by step",ph:"HAB-ba HAB-ba",tip:"Perfect motto for language learning!"},
  {ar:"مبروك",ro:"Mabrook",en:"Congratulations!",ph:"ma-BROOK",tip:"Use for any good news"},
 ],
 grammar:{title:"Ruby's Egyptian Arabic Survival Guide 🌺",
  points:["You've completed A1-A2 Egyptian Arabic — مبروك Ruby! (Mabrook = Congratulations!).","Key reminders: Add -a to adjectives when describing yourself (you're a girl!).","Always use izzayik (not izzayak) when someone asks how you are.","Use Aywa (not na'am) for yes — it's more natural in Egyptian dialect.","Habba habba (little by little) — keep practising and you'll be fluent before you know it! 🌺"],
  table:[
   {form:"روبي بتتكلم عربي!",sound:"Ruby is speaking Arabic!",example:"You did it, Ruby! مبروك!"},
   {form:"Aywa not Na'am",sound:"Yes in Egyptian",example:"Aywa! — Yes! (Egyptian style)"},
   {form:"Izzayik = for Ruby",sound:"How are you (to a girl)",example:"Izzayik ya Ruby?"},
   {form:"Habba habba",sound:"Little by little",example:"Habba habba — you'll get there!"},
   {form:"مبروك",sound:"Mabrook",example:"Mabrook ya Ruby — Congratulations Ruby!"},
  ]},
 dialogue:[
  {spk:"A",ar:"يسلم إيديكي يا روبي! الأكل ده جامد.",ro:"Yisallim ideiki ya Ruby! El-akl da gamid.",en:"Bless your hands Ruby! This food is awesome."},
  {spk:"B",ar:"ياه! شكراً يا عيني!",ro:"Yah! Shukran ya 'eini!",en:"Wow! Thank you my dear!"},
  {spk:"A",ar:"مش معقول إنتي بتتكلمي عربي كده!",ro:"Mish ma'qoul inti btitkalami 'arabi keda!",en:"Unbelievable that you speak Arabic like this!"},
  {spk:"B",ar:"بقى! حبة حبة، في الآخر وصلت!",ro:"Ba'a! Habba habba, fi el-akhir wisilt!",en:"Well! Little by little, I finally got there!"},
  {spk:"A",ar:"مبروك يا روبي! ربنا يخليكي.",ro:"Mabrook ya Ruby! Rabbina yikhaliiki.",en:"Congratulations Ruby! May God keep you."},
 ]},
];

const LESSON_TYPES=[
  {id:"vocab",label:"Vocabulary",icon:"📚",xp:25},
  {id:"grammar",label:"Grammar",icon:"📐",xp:20},
  {id:"dialogue",label:"Dialogue",icon:"💬",xp:20},
  {id:"pronunciation",label:"Pronunciation",icon:"🎤",xp:15},
];

// ── UI PRIMITIVES ──────────────────────────────────────────────────────────────
function Pill({children,color=C.teal,style={}}){
  return <span style={{fontSize:11,fontWeight:600,letterSpacing:1.2,padding:"3px 10px",borderRadius:20,background:`${color}22`,color,border:`1px solid ${color}44`,...style}}>{children}</span>;
}
function Btn({children,onClick,variant="primary",disabled=false,full=false,style={}}){
  const v={
    primary:{background:`linear-gradient(135deg,${C.gold},#B8843A)`,color:"#1A0F0A",border:"none"},
    ghost:{background:"rgba(212,160,90,0.07)",color:C.text,border:`1px solid ${C.border}`},
    rose:{background:`${C.rose}22`,color:C.rose,border:`1px solid ${C.rose}44`},
  };
  return <button onClick={onClick} disabled={disabled} style={{padding:"13px 22px",borderRadius:14,fontWeight:600,fontSize:15,transition:"all 0.2s",cursor:disabled?"not-allowed":"pointer",opacity:disabled?0.4:1,width:full?"100%":"auto",...v[variant],...style}}>{children}</button>;
}
function Bar({pct,color=C.gold,h=5}){
  return <div style={{background:"rgba(212,160,90,0.12)",borderRadius:99,height:h,overflow:"hidden"}}>
    <div style={{height:"100%",width:`${pct}%`,background:color,borderRadius:99,transition:"width 0.6s ease"}}/>
  </div>;
}
function Toast({xp,onDone}){
  useEffect(()=>{const t=setTimeout(onDone,2000);return()=>clearTimeout(t);},[]);
  return <div style={{position:"fixed",top:68,left:"50%",transform:"translateX(-50%)",background:`linear-gradient(135deg,${C.gold},${C.rose})`,color:"#1A0F0A",fontWeight:700,fontSize:16,borderRadius:14,padding:"10px 24px",zIndex:999,animation:"pop 0.3s ease",whiteSpace:"nowrap"}}>⚡ +{xp} XP — أحسنتِ يا روبي!</div>;
}

// ── ARABIC DISPLAY CARD ─────────────────────────────────────────────────────
function ArabicCard({ar,ro,en,ph,tip,color,size="large"}){
  const big=size==="large";
  return <div style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:18,padding:big?"28px 22px":"16px 18px",textAlign:"center",position:"relative"}}>
    {/* Arabic script — right to left */}
    <div dir="rtl" style={{fontFamily:"'Scheherazade New','Amiri',serif,sans-serif",fontSize:big?52:32,color:C.sand,marginBottom:6,lineHeight:1.3,direction:"rtl"}}>{ar}</div>
    {/* Romanisation */}
    <div style={{color:C.gold,fontSize:big?18:15,fontWeight:600,marginBottom:4,fontStyle:"italic"}}>{ro}</div>
    {/* Phonetic */}
    {ph&&<div style={{color:C.muted,fontSize:13,marginBottom:8}}>[{ph}]</div>}
    {/* English */}
    {big&&<div style={{color:C.text,fontSize:16,marginBottom:tip?10:0}}>{en}</div>}
    {/* Tip */}
    {tip&&<div style={{background:`${C.rose}15`,border:`1px solid ${C.rose}30`,borderRadius:10,padding:"6px 12px",color:C.rose,fontSize:12,marginTop:8}}>💡 {tip}</div>}
    <div style={{position:"absolute",top:12,right:12}}><AudioBtn text={ar} color={C.gold}/></div>
  </div>;
}

// ── VOCAB MODULE ───────────────────────────────────────────────────────────────
function VocabModule({unit,srData,onSRUpdate,onDone}){
  const [phase,setPhase]=useState("flash");
  const [idx,setIdx]=useState(0);
  const [flipped,setFlipped]=useState(false);
  const [quizIdx,setQuizIdx]=useState(0);
  const [selected,setSelected]=useState(null);
  const [score,setScore]=useState(0);
  const [typeVal,setTypeVal]=useState("");
  const [typeResult,setTypeResult]=useState(null);

  const [quizzes]=useState(()=>{
    const qs=unit.vocab.map(item=>{
      const dis=unit.vocab.filter(v=>v.ro!==item.ro).sort(()=>Math.random()-0.5).slice(0,3);
      return{type:"mcq",item,choices:[item,...dis].sort(()=>Math.random()-0.5),correct:item.en};
    });
    const t=unit.vocab[Math.floor(Math.random()*unit.vocab.length)];
    qs.push({type:"type",item:t,correct:t.ro.toLowerCase().trim()});
    return qs;
  });

  const card=unit.vocab[idx];
  const q=quizzes[quizIdx];

  if(phase==="flash") return(
    <div className="fadeUp">
      <div style={{display:"flex",justifyContent:"space-between",marginBottom:14}}><Pill color={C.gold}>FLASHCARDS</Pill><span style={{color:C.muted,fontSize:13}}>{idx+1}/{unit.vocab.length}</span></div>
      <Bar pct={((idx+1)/unit.vocab.length)*100} color={unit.color}/>
      <div style={{marginTop:16,cursor:"pointer"}} onClick={()=>setFlipped(f=>!f)}>
        {!flipped?<ArabicCard {...card} color={unit.color}/>
        :<div style={{background:C.card,border:`1px solid ${unit.color}55`,borderRadius:18,padding:"28px 22px",textAlign:"center",animation:"pop 0.3s ease"}}>
          <div style={{fontFamily:"'Playfair Display',serif",fontSize:36,fontWeight:700,color:C.teal,marginBottom:8}}>{card.en}</div>
          <div style={{color:C.gold,fontStyle:"italic",marginBottom:4}}>{card.ro}</div>
          <div dir="rtl" style={{color:C.muted,fontSize:22}}>{card.ar}</div>
        </div>}
      </div>
      <div style={{fontSize:12,color:C.muted,textAlign:"center",marginTop:8}}>tap card to flip</div>
      <div style={{display:"flex",gap:10,marginTop:14}}>
        <Btn variant="ghost" onClick={()=>{setFlipped(false);if(idx>0)setIdx(i=>i-1);}} style={{flex:1}}>← Back</Btn>
        <Btn variant="primary" onClick={()=>{setFlipped(false);if(idx<unit.vocab.length-1)setIdx(i=>i+1);else setPhase("quiz");}} style={{flex:2}}>{idx<unit.vocab.length-1?"Next →":"Start Quiz →"}</Btn>
      </div>
    </div>
  );

  if(q.type==="type") return(
    <div className="fadeUp">
      <Pill color={C.lavender} style={{marginBottom:14}}>TYPING CHALLENGE</Pill>
      <div style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:16,padding:22,marginBottom:16,textAlign:"center"}}>
        <div style={{color:C.muted,fontSize:13,marginBottom:8}}>Type the romanisation for:</div>
        <div style={{fontFamily:"'Playfair Display',serif",fontSize:32,color:C.text,marginBottom:4}}>{q.item.en}</div>
        <div dir="rtl" style={{color:C.sand,fontSize:28,marginBottom:8}}>{q.item.ar}</div>
        <AudioBtn text={q.item.ar} color={C.gold}/>
      </div>
      <input value={typeVal} onChange={e=>setTypeVal(e.target.value)}
        onKeyDown={e=>{if(e.key==="Enter"&&typeVal&&!typeResult){const ok=typeVal.toLowerCase().trim()===q.correct;setTypeResult(ok?"correct":"wrong");setTimeout(()=>onDone(score+(ok?1:0)),1200);}}}
        placeholder="Type romanisation (e.g. Ahlan)..." disabled={!!typeResult} className={typeResult==="wrong"?"shake":""}
        style={{width:"100%",padding:"13px 16px",background:C.surface,border:`2px solid ${typeResult==="correct"?C.teal:typeResult==="wrong"?C.rose:C.border}`,borderRadius:12,color:C.text,fontSize:17,marginBottom:10,outline:"none"}}/>
      {typeResult&&<div style={{textAlign:"center",marginBottom:10,color:typeResult==="correct"?C.teal:C.rose,fontWeight:700}}>{typeResult==="correct"?"✓ Mashi! ماشي":"✗ Answer: "+q.item.ro}</div>}
      {!typeResult&&<Btn variant="primary" onClick={()=>{const ok=typeVal.toLowerCase().trim()===q.correct;setTypeResult(ok?"correct":"wrong");setTimeout(()=>onDone(score+(ok?1:0)),1200);}} disabled={!typeVal} full>Check Answer</Btn>}
    </div>
  );

  return(
    <div className="fadeUp">
      <div style={{display:"flex",justifyContent:"space-between",marginBottom:14}}><Pill color={C.gold}>QUIZ</Pill><span style={{color:C.muted,fontSize:13}}>{quizIdx+1}/{quizzes.length}</span></div>
      <Bar pct={(quizIdx/quizzes.length)*100} color={unit.color}/>
      <div style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:16,padding:20,margin:"14px 0",display:"flex",justifyContent:"space-between",alignItems:"center"}}>
        <div>
          <div dir="rtl" style={{fontFamily:"sans-serif",fontSize:28,color:C.sand,marginBottom:4}}>{q.item.ar}</div>
          <div style={{color:C.gold,fontStyle:"italic",fontSize:14}}>{q.item.ro}</div>
        </div>
        <AudioBtn text={q.item.ar} color={C.gold}/>
      </div>
      <div style={{display:"flex",flexDirection:"column",gap:10}}>
        {q.choices.map(c=>{
          let border=C.border,bg=C.surface;
          if(selected===c.en){bg=c.en===q.correct?`${C.teal}20`:`${C.rose}20`;border=c.en===q.correct?C.teal:C.rose;}
          else if(selected&&c.en===q.correct){bg=`${C.teal}20`;border=C.teal;}
          return <button key={c.en} onClick={()=>{
            if(selected)return;const correct=c.en===q.correct;setSelected(c.en);
            onSRUpdate(updateSR(srData,`${unit.id}_${q.item.ro}`,correct));
            if(correct)setScore(s=>s+1);
            setTimeout(()=>{if(quizIdx<quizzes.length-1){setQuizIdx(i=>i+1);setSelected(null);}else onDone(score+1);},900);
          }} style={{padding:"13px 16px",background:bg,border:`1.5px solid ${border}`,borderRadius:12,color:C.text,fontSize:15,textAlign:"left",display:"flex",justifyContent:"space-between",alignItems:"center",transition:"all 0.2s"}}>
            <span>{c.en}</span>{selected===c.en&&<span>{c.en===q.correct?"✓":"✗"}</span>}
          </button>;
        })}
      </div>
    </div>
  );
}

// ── GRAMMAR MODULE ─────────────────────────────────────────────────────────────
function GrammarModule({unit,onDone}){
  const [phase,setPhase]=useState("learn");
  const [answered,setAnswered]=useState(false);
  const [selected,setSelected]=useState(null);
  const g=unit.grammar;
  const qRow=g.table[Math.floor(Math.random()*g.table.length)];
  const correct=qRow.example;
  const choices=[correct,...g.table.filter(r=>r.example!==correct).map(r=>r.example).slice(0,3)].sort(()=>Math.random()-0.5);

  return(
    <div className="fadeUp">
      <div style={{marginBottom:14}}><Pill color={C.green}>GRAMMAR</Pill></div>
      <div style={{fontFamily:"'Playfair Display',serif",fontSize:20,fontWeight:700,marginBottom:14,color:C.sand}}>{g.title}</div>
      <div style={{background:`${unit.color}10`,border:`1px solid ${unit.color}30`,borderRadius:16,padding:18,marginBottom:14}}>
        {g.points.map((p,i)=><div key={i} style={{display:"flex",gap:10,marginBottom:10,color:C.muted,fontSize:14,lineHeight:1.75}}><span style={{color:unit.color,fontSize:14}}>›</span><span>{p}</span></div>)}
      </div>
      <div style={{overflowX:"auto",marginBottom:18}}>
        <table style={{width:"100%",borderCollapse:"collapse",fontSize:13}}>
          <thead><tr style={{borderBottom:`1px solid ${C.border}`}}>{["Form","Meaning","Example"].map(h=><th key={h} style={{padding:"8px 10px",textAlign:"left",color:C.muted,fontWeight:600}}>{h}</th>)}</tr></thead>
          <tbody>{g.table.map((r,i)=><tr key={i} style={{borderBottom:`1px solid ${C.border}22`}}>
            <td style={{padding:"9px 10px",color:unit.color,fontWeight:700,whiteSpace:"nowrap"}}>{r.form}</td>
            <td style={{padding:"9px 10px",color:C.muted}}>{r.sound}</td>
            <td style={{padding:"9px 10px",color:C.text,fontStyle:"italic",fontSize:12}}>{r.example}</td>
          </tr>)}</tbody>
        </table>
      </div>
      {phase==="learn"&&<Btn variant="primary" onClick={()=>setPhase("quiz")} full>Practice This Rule →</Btn>}
      {phase==="quiz"&&!answered&&<>
        <div style={{fontWeight:600,fontSize:15,marginBottom:12,color:C.text}}>Which example uses <span style={{color:unit.color}}>{qRow.form}</span> correctly?</div>
        <div style={{display:"flex",flexDirection:"column",gap:10}}>
          {choices.map(c=><button key={c} onClick={()=>{setSelected(c);setAnswered(true);}} style={{padding:"12px 16px",background:C.surface,border:`1.5px solid ${C.border}`,borderRadius:12,color:C.text,fontSize:13,textAlign:"left"}}>{c}</button>)}
        </div>
      </>}
      {answered&&<div style={{textAlign:"center",animation:"pop 0.3s ease",marginTop:8}}>
        <div style={{fontSize:44,marginBottom:8}}>{selected===correct?"🎯":"📚"}</div>
        <div style={{fontWeight:700,fontSize:17,color:selected===correct?C.teal:C.rose,marginBottom:6}}>{selected===correct?"Mashi! ماشي":"Not quite!"}</div>
        <div style={{color:C.muted,fontSize:13,marginBottom:18}}>Correct: <span style={{color:C.gold}}>{correct}</span></div>
        <Btn variant="primary" onClick={onDone} full>Collect XP →</Btn>
      </div>}
    </div>
  );
}

// ── DIALOGUE MODULE ────────────────────────────────────────────────────────────
function DialogueModule({unit,onDone}){
  const [lineIdx,setLineIdx]=useState(0);
  const [showEn,setShowEn]=useState(false);
  const [showRo,setShowRo]=useState(true);
  const [rolePlay,setRolePlay]=useState(false);
  const [rpIdx,setRpIdx]=useState(0);
  const [rpInput,setRpInput]=useState("");
  const [rpResult,setRpResult]=useState(null);
  const [done,setDone]=useState(false);
  const d=unit.dialogue;

  if(done)return(
    <div style={{textAlign:"center",padding:"36px 0",animation:"pop 0.35s ease"}}>
      <div style={{fontSize:52,marginBottom:10}}>💬</div>
      <div style={{fontFamily:"'Playfair Display',serif",fontSize:24,marginBottom:8}}>Dialogue complete!</div>
      <div style={{color:C.gold,fontSize:15,marginBottom:6}}>أحسنتِ يا روبي!</div>
      <div style={{color:C.muted,marginBottom:22,fontSize:14}}>You practised the full Egyptian Arabic conversation.</div>
      <Btn variant="primary" onClick={onDone} full>Collect XP →</Btn>
    </div>
  );

  if(rolePlay){
    const line=d[rpIdx];
    const submit=()=>{
      const ok=rpInput.toLowerCase().trim().replace(/['']/g,"'")===line.ro.toLowerCase().trim().replace(/['']/g,"'");
      setRpResult(ok?"correct":"wrong");
      setTimeout(()=>{if(rpIdx<d.length-1){setRpIdx(i=>i+1);setRpInput("");setRpResult(null);}else setDone(true);},1200);
    };
    return(
      <div className="fadeUp">
        <Pill color={C.rose} style={{marginBottom:14}}>🎭 ROLE PLAY — You are Person A</Pill>
        <div style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:14,padding:16,marginBottom:14}}>
          <div style={{color:C.muted,fontSize:12,marginBottom:6}}>English hint:</div>
          <div style={{fontSize:16,marginBottom:8}}>{line.en}</div>
          <div dir="rtl" style={{color:C.sand,fontSize:20}}>{line.ar}</div>
        </div>
        <div style={{color:C.muted,fontSize:12,marginBottom:8}}>Type the romanisation:</div>
        <input value={rpInput} onChange={e=>setRpInput(e.target.value)} onKeyDown={e=>e.key==="Enter"&&rpInput&&!rpResult&&submit()}
          placeholder="Type in romanised Arabic..." disabled={!!rpResult} className={rpResult==="wrong"?"shake":""}
          style={{width:"100%",padding:"13px 15px",background:C.surface,border:`2px solid ${rpResult==="correct"?C.teal:rpResult==="wrong"?C.rose:C.border}`,borderRadius:12,color:C.text,fontSize:16,outline:"none",marginBottom:10}}/>
        {rpResult&&<div style={{color:rpResult==="correct"?C.teal:C.rose,fontWeight:700,marginBottom:10}}>{rpResult==="correct"?"✓ Mashi! ماشي":"✗ Should be: "+line.ro}</div>}
        {!rpResult&&<Btn variant="primary" onClick={submit} disabled={!rpInput} full>Submit</Btn>}
      </div>
    );
  }

  return(
    <div className="fadeUp">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:14}}>
        <Pill color={C.rose}>DIALOGUE</Pill>
        <div style={{display:"flex",gap:6}}>
          <button onClick={()=>setShowRo(s=>!s)} style={{background:"none",border:`1px solid ${C.border}`,borderRadius:8,padding:"3px 9px",color:C.muted,fontSize:11}}>{showRo?"Hide":"Show"} Roman</button>
          <button onClick={()=>setShowEn(s=>!s)} style={{background:"none",border:`1px solid ${C.border}`,borderRadius:8,padding:"3px 9px",color:C.muted,fontSize:11}}>{showEn?"Hide":"Show"} English</button>
        </div>
      </div>
      <div style={{display:"flex",flexDirection:"column",gap:10,marginBottom:18}}>
        {d.slice(0,lineIdx+1).map((l,i)=>(
          <div key={i} className={i===lineIdx?"fadeUp":""} style={{alignSelf:l.spk==="A"?"flex-start":"flex-end",maxWidth:"88%",background:l.spk==="A"?`${C.rose}15`:`${C.teal}15`,border:`1px solid ${l.spk==="A"?C.rose:C.teal}40`,borderRadius:14,padding:"12px 16px",opacity:i<lineIdx?0.55:1}}>
            <div style={{fontSize:11,fontWeight:700,color:l.spk==="A"?C.rose:C.teal,marginBottom:5}}>PERSON {l.spk}</div>
            <div style={{display:"flex",alignItems:"flex-start",gap:8}}>
              <div style={{flex:1}}>
                <div dir="rtl" style={{fontSize:18,fontWeight:500,color:C.sand,marginBottom:3,direction:"rtl",textAlign:"right"}}>{l.ar}</div>
                {showRo&&<div style={{color:C.gold,fontStyle:"italic",fontSize:13,marginBottom:2}}>{l.ro}</div>}
                {showEn&&<div style={{color:C.muted,fontSize:13,fontStyle:"italic"}}>{l.en}</div>}
              </div>
              <AudioBtn text={l.ar} size={15} color={l.spk==="A"?C.rose:C.teal}/>
            </div>
          </div>
        ))}
      </div>
      <div style={{display:"flex",gap:10}}>
        <Btn variant="ghost" onClick={()=>setRolePlay(true)} style={{flex:1}}>🎭 Role Play</Btn>
        <Btn variant="primary" onClick={()=>{if(lineIdx<d.length-1)setLineIdx(i=>i+1);else setDone(true);}} style={{flex:2}}>{lineIdx<d.length-1?"Next →":"Finish →"}</Btn>
      </div>
    </div>
  );
}

// ── PRONUNCIATION MODULE ───────────────────────────────────────────────────────
function PronunciationModule({unit,onDone}){
  const [idx,setIdx]=useState(0);
  const [listening,setListening]=useState(false);
  const [heard,setHeard]=useState("");
  const recognitionRef=useRef(null);
  const item=unit.vocab[idx];

  const startListen=()=>{
    const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
    if(!SR){setHeard("(Speech recognition needs Chrome or Edge)");return;}
    const r=new SR();r.lang="ar-EG";r.interimResults=false;
    r.onresult=e=>setHeard(e.results[0][0].transcript);
    r.onerror=()=>setHeard("(couldn't hear — try again)");
    r.onend=()=>setListening(false);
    recognitionRef.current=r;setListening(true);setHeard("");r.start();
  };

  return(
    <div className="fadeUp">
      <div style={{display:"flex",justifyContent:"space-between",marginBottom:14}}><Pill color={C.gold}>PRONUNCIATION</Pill><span style={{color:C.muted,fontSize:13}}>{idx+1}/{unit.vocab.length}</span></div>
      <Bar pct={((idx+1)/unit.vocab.length)*100} color={unit.color}/>
      <div style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:20,padding:"26px 20px",textAlign:"center",margin:"16px 0"}}>
        <div dir="rtl" style={{fontFamily:"sans-serif",fontSize:52,color:C.sand,marginBottom:6,lineHeight:1.2}}>{item.ar}</div>
        <div style={{color:C.gold,fontSize:18,fontStyle:"italic",marginBottom:4}}>{item.ro}</div>
        <div style={{color:C.muted,fontSize:13,marginBottom:16}}>[{item.ph}]</div>
        <div style={{color:C.text,fontSize:15,marginBottom:18}}>{item.en}</div>
        <div style={{display:"flex",gap:12,justifyContent:"center"}}>
          <button onClick={()=>speak(item.ar,0.6)} style={{background:`${C.gold}18`,border:`1.5px solid ${C.gold}`,borderRadius:12,padding:"9px 18px",color:C.gold,fontWeight:600,fontSize:14}}>🔈 Slow</button>
          <button onClick={()=>speak(item.ar,0.88)} style={{background:`${C.gold}18`,border:`1.5px solid ${C.gold}`,borderRadius:12,padding:"9px 18px",color:C.gold,fontWeight:600,fontSize:14}}>🔊 Normal</button>
        </div>
      </div>
      <div style={{background:`${C.lavender}15`,border:`1px solid ${C.lavender}44`,borderRadius:14,padding:16,marginBottom:14,textAlign:"center"}}>
        <div style={{color:C.muted,fontSize:13,marginBottom:10}}>🎤 Practise your pronunciation (Chrome/Edge)</div>
        <button onClick={listening?()=>{recognitionRef.current?.stop();setListening(false);}:startListen}
          style={{background:listening?`${C.rose}20`:`${C.lavender}20`,border:`1.5px solid ${listening?C.rose:C.lavender}`,borderRadius:10,padding:"9px 20px",color:listening?C.rose:C.lavender,fontWeight:600,fontSize:14,animation:listening?"pulse 1s infinite":"none"}}>
          {listening?"⏹ Stop":"🎙 Speak"}
        </button>
        {heard&&<div style={{marginTop:10,color:C.text,fontSize:15}}>You said: <strong>{heard}</strong></div>}
      </div>
      <div style={{display:"flex",gap:10}}>
        {idx>0&&<Btn variant="ghost" onClick={()=>{setIdx(i=>i-1);setHeard("");}} style={{flex:1}}>←</Btn>}
        <Btn variant="primary" onClick={()=>{if(idx<unit.vocab.length-1){setIdx(i=>i+1);setHeard("");}else onDone();}} style={{flex:2}}>{idx<unit.vocab.length-1?"Next →":"Complete →"}</Btn>
      </div>
    </div>
  );
}

// ── REVIEW MODULE ──────────────────────────────────────────────────────────────
function ReviewModule({srData,allVocab,onDone}){
  const due=allVocab.filter(w=>{const sr=srData[`${w.unitId}_${w.ro}`];return !sr||sr.next<=Date.now();}).slice(0,15);
  const [idx,setIdx]=useState(0);const [flipped,setFlipped]=useState(false);
  const [newSR,setNewSR]=useState(srData);const [done,setDone]=useState(false);

  if(due.length===0)return <div style={{textAlign:"center",padding:40}}>
    <div style={{fontSize:52,marginBottom:10}} className="float">🌺</div>
    <div style={{fontFamily:"'Playfair Display',serif",fontSize:24,marginBottom:8}}>All caught up!</div>
    <div style={{color:C.gold,marginBottom:8}}>ماشي يا روبي!</div>
    <div style={{color:C.muted,marginBottom:20}}>No words due for review right now.</div>
    <Btn variant="primary" onClick={onDone}>Back to Home</Btn>
  </div>;

  if(done)return <div style={{textAlign:"center",padding:40,animation:"pop 0.3s ease"}}>
    <div style={{fontSize:52,marginBottom:10}}>✅</div>
    <div style={{fontFamily:"'Playfair Display',serif",fontSize:24,marginBottom:8}}>Review Done!</div>
    <div style={{color:C.gold,marginBottom:8}}>أحسنتِ يا روبي! — Well done Ruby!</div>
    <div style={{color:C.muted,marginBottom:20}}>Reviewed {due.length} words.</div>
    <Btn variant="primary" onClick={()=>onDone(newSR)}>Save & Back</Btn>
  </div>;

  const word=due[idx];
  const rate=(correct)=>{
    setNewSR(updateSR(newSR,`${word.unitId}_${word.ro}`,correct));
    setFlipped(false);
    if(idx<due.length-1)setIdx(i=>i+1);else setDone(true);
  };

  return <div className="fadeUp">
    <div style={{display:"flex",justifyContent:"space-between",marginBottom:14}}><Pill color={C.lavender}>SPACED REVIEW</Pill><span style={{color:C.muted,fontSize:13}}>{idx+1}/{due.length}</span></div>
    <Bar pct={(idx/due.length)*100} color={C.lavender}/>
    <div onClick={()=>setFlipped(f=>!f)} style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:20,minHeight:180,display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",padding:26,margin:"16px 0",cursor:"pointer"}}>
      {!flipped?<div style={{textAlign:"center"}}>
        <div dir="rtl" style={{fontSize:44,color:C.sand,marginBottom:8,fontFamily:"sans-serif"}}>{word.ar}</div>
        <div style={{color:C.gold,fontStyle:"italic",marginBottom:6}}>{word.ro}</div>
        <AudioBtn text={word.ar} color={C.gold} size={20}/>
        <div style={{color:C.muted,fontSize:12,marginTop:10}}>tap to reveal</div>
      </div>:<div style={{textAlign:"center",animation:"pop 0.3s ease"}}>
        <div style={{fontFamily:"'Playfair Display',serif",fontSize:32,color:C.teal,marginBottom:12}}>{word.en}</div>
        <div style={{color:C.muted,marginBottom:20}}>Did you remember it?</div>
        <div style={{display:"flex",gap:12}}>
          <button onClick={()=>rate(false)} style={{flex:1,padding:"10px",background:`${C.rose}18`,border:`1px solid ${C.rose}`,borderRadius:10,color:C.rose,fontWeight:600}}>Forgot ✗</button>
          <button onClick={()=>rate(true)} style={{flex:1,padding:"10px",background:`${C.teal}18`,border:`1px solid ${C.teal}`,borderRadius:10,color:C.teal,fontWeight:600}}>Got it ✓</button>
        </div>
      </div>}
    </div>
  </div>;
}

// ── LESSON SHELL ───────────────────────────────────────────────────────────────
function LessonShell({unit,lessonType,srData,onSRUpdate,onComplete,onBack}){
  const def=LESSON_TYPES.find(l=>l.id===lessonType);
  const done=(newSR)=>{if(newSR&&typeof newSR==="object"&&!Array.isArray(newSR))onSRUpdate(newSR);onComplete(def.xp);};
  return <div>
    <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:22}}>
      <button onClick={onBack} style={{background:"none",border:`1px solid ${C.border}`,borderRadius:8,padding:"5px 12px",color:C.muted,fontSize:13}}>← Back</button>
      <div style={{flex:1}}>
        <div style={{fontSize:11,color:C.muted,letterSpacing:1}}>{unit.title.toUpperCase()}</div>
        <div style={{fontWeight:600}}>{def.icon} {def.label}</div>
      </div>
      <Pill color={C.gold}>{def.xp} XP</Pill>
    </div>
    {lessonType==="vocab"&&<VocabModule unit={unit} srData={srData} onSRUpdate={onSRUpdate} onDone={done}/>}
    {lessonType==="grammar"&&<GrammarModule unit={unit} onDone={()=>done()}/>}
    {lessonType==="dialogue"&&<DialogueModule unit={unit} onDone={()=>done()}/>}
    {lessonType==="pronunciation"&&<PronunciationModule unit={unit} onDone={()=>done()}/>}
  </div>;
}

// ── MAIN APP ───────────────────────────────────────────────────────────────────
function App(){
  const [xp,setXP]=useState(()=>load("rb_xp",0));
  const [streak,setStreak]=useState(()=>load("rb_streak",1));
  const [completed,setCompleted]=useState(()=>load("rb_completed",{}));
  const [srData,setSrData]=useState(()=>load("rb_sr",{}));
  const [screen,setScreen]=useState("home");
  const [activeUnit,setActiveUnit]=useState(null);
  const [activeLesson,setActiveLesson]=useState(null);
  const [toast,setToast]=useState(null);

  useEffect(()=>{window.speechSynthesis?.getVoices();},[]);
  useEffect(()=>{save("rb_xp",xp);},[xp]);
  useEffect(()=>{save("rb_completed",completed);},[completed]);
  useEffect(()=>{save("rb_sr",srData);},[srData]);

  const handleComplete=(xpEarned)=>{
    setCompleted(c=>({...c,[`${activeUnit.id}_${activeLesson}`]:true}));
    setXP(x=>x+xpEarned);setToast(xpEarned);setScreen("unit");setActiveLesson(null);
  };
  const getPct=(unit)=>Math.round((LESSON_TYPES.filter(l=>completed[`${unit.id}_${l.id}`]).length/LESSON_TYPES.length)*100);
  const allVocab=CURRICULUM.flatMap(u=>u.vocab.map(v=>({...v,unitId:u.id})));
  const totalLessons=CURRICULUM.length*LESSON_TYPES.length;
  const doneLessons=Object.keys(completed).length;
  const totalWords=CURRICULUM.reduce((a,u)=>a+u.vocab.length,0);

  const topBar=(back,backFn,title)=>(
    <div style={{position:"sticky",top:0,background:`${C.bg}f0`,backdropFilter:"blur(20px)",borderBottom:`1px solid ${C.border}`,padding:"11px 16px",display:"flex",justifyContent:"space-between",alignItems:"center",zIndex:100}}>
      <div style={{display:"flex",alignItems:"center",gap:10}}>
        {back?<button onClick={backFn} style={{background:"none",border:`1px solid ${C.border}`,borderRadius:8,padding:"5px 12px",color:C.muted,fontSize:13}}>← {back}</button>
        :<div style={{display:"flex",alignItems:"center",gap:8}}>
          <span style={{fontSize:22}} className="float">🌺</span>
          <div>
            <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:16,color:C.sand}}>Ruby's Egyptian Arabic</div>
            <div style={{fontSize:10,color:C.muted,letterSpacing:2}}>A1 → A2 · 4 WEEKS</div>
          </div>
        </div>}
        {title&&<div style={{fontFamily:"'Playfair Display',serif",fontSize:15,color:C.sand}}>{title}</div>}
      </div>
      <div style={{display:"flex",gap:7,alignItems:"center"}}>
        <span style={{background:`${C.rose}20`,border:`1px solid ${C.rose}44`,borderRadius:20,padding:"3px 10px",fontSize:12,fontWeight:700,color:C.rose}}>🔥 {streak}</span>
        <span style={{background:`${C.gold}20`,border:`1px solid ${C.gold}44`,borderRadius:20,padding:"3px 10px",fontSize:12,fontWeight:700,color:C.gold}}>⚡ {xp} XP</span>
        {!back&&<>
          <button onClick={()=>setScreen("review")} style={{background:`${C.lavender}18`,border:`1px solid ${C.lavender}44`,borderRadius:8,padding:"4px 10px",color:C.lavender,fontSize:12,fontWeight:600}}>Review</button>
          <button onClick={()=>setScreen("stats")} style={{background:"rgba(212,160,90,0.07)",border:`1px solid ${C.border}`,borderRadius:8,padding:"4px 10px",color:C.muted,fontSize:12}}>Stats</button>
        </>}
      </div>
    </div>
  );

  // ── HOME ───────────────────────────────────────────────────────────────────
  if(screen==="home") return <div style={{minHeight:"100vh",background:C.bg}}>
    {toast&&<Toast xp={toast} onDone={()=>setToast(null)}/>}
    {topBar(null,null,null)}
    <div style={{maxWidth:540,margin:"0 auto",padding:"0 16px 60px"}}>

      {/* Hero */}
      <div style={{padding:"24px 4px 20px",borderBottom:`1px solid ${C.border}`,marginBottom:24}}>
        <div style={{fontFamily:"'Playfair Display',serif",fontSize:30,fontWeight:700,lineHeight:1.25,marginBottom:10}}>
          أهلاً يا روبي! 🌺<br/><span style={{color:C.gold,fontStyle:"italic"}}>Welcome to Egyptian Arabic</span>
        </div>
        <div style={{color:C.muted,fontSize:14,lineHeight:1.75,marginBottom:16}}>
          Personalised for <strong style={{color:C.rose}}>Ruby</strong> — {totalWords} words · 4 weeks · A1→A2 · All with audio · Egyptian dialect
        </div>
        <div style={{background:`${C.rose}12`,border:`1px solid ${C.rose}30`,borderRadius:14,padding:"12px 16px",marginBottom:16}}>
          <div style={{fontSize:13,color:C.rose,fontWeight:600,marginBottom:4}}>🌺 Ruby's Personalised Tips</div>
          <div style={{fontSize:13,color:C.muted,lineHeight:1.7}}>Throughout the lessons, watch for tips marked especially for you — like which verb endings to use as a girl, and how to introduce yourself as Ruby in Egyptian Arabic!</div>
        </div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:10}}>
          {[["📚",Object.keys(srData).length,"Words seen"],["✅",doneLessons,"Lessons done"],["🏆",Math.round((doneLessons/totalLessons)*100)+"%","Progress"]].map(([i,v,l])=>(
            <div key={l} style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:12,padding:"11px 8px",textAlign:"center"}}>
              <div style={{fontSize:18,marginBottom:2}}>{i}</div>
              <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:20,color:C.gold}}>{v}</div>
              <div style={{fontSize:11,color:C.muted}}>{l}</div>
            </div>
          ))}
        </div>
      </div>

      <Bar pct={(doneLessons/totalLessons)*100} color={C.gold} h={7}/>
      <div style={{fontSize:11,color:C.muted,textAlign:"right",marginTop:5,marginBottom:22}}>{doneLessons}/{totalLessons} lessons complete</div>

      {/* Week groups */}
      {[1,2,3,4].map(w=>(
        <div key={w} style={{marginBottom:28}}>
          <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:12}}>
            <div style={{height:1,flex:1,background:C.border}}/>
            <Pill color={w===1?C.gold:w===2?C.teal:w===3?C.rose:C.lavender}>
              WEEK {w} · {w===1?"Foundations":w===2?"Getting Around":w===3?"Social & Culture":"A2 Level"}
            </Pill>
            <div style={{height:1,flex:1,background:C.border}}/>
          </div>
          <div style={{display:"flex",flexDirection:"column",gap:10}}>
            {CURRICULUM.filter(u=>u.week===w).map(unit=>{
              const pct=getPct(unit);
              return <div key={unit.id} onClick={()=>{setActiveUnit(unit);setScreen("unit");}} style={{background:C.card,border:`1px solid ${pct>0?unit.color+"44":C.border}`,borderRadius:16,padding:"14px 16px",cursor:"pointer",display:"flex",alignItems:"center",gap:12,transition:"border 0.2s"}}>
                <div style={{fontSize:26,minWidth:36,textAlign:"center"}}>{unit.icon}</div>
                <div style={{flex:1,minWidth:0}}>
                  <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:6}}>
                    <div style={{fontWeight:600,fontSize:14}}>{unit.title}</div>
                    <Pill color={unit.color} style={{fontSize:9}}>{unit.level}</Pill>
                  </div>
                  <Bar pct={pct} color={unit.color}/>
                  <div style={{fontSize:11,color:C.muted,marginTop:4}}>{pct}% · {unit.vocab.length} words</div>
                </div>
                {pct===100&&<span style={{fontSize:18}}>⭐</span>}
              </div>;
            })}
          </div>
        </div>
      ))}

      {/* Egyptian Arabic note */}
      <div style={{background:`${C.gold}0D`,border:`1px solid ${C.gold}30`,borderRadius:16,padding:18,marginBottom:16}}>
        <div style={{fontWeight:700,marginBottom:10,color:C.sand}}>📌 Ruby's A1→A2 Grammar Roadmap</div>
        {[["Week 1","Alphabet intro, no 'to be', feminine -a endings, b- present tense"],["Week 2","Question words, past tense -t/-it, locative fein?, negation mish/ma-sh"],["Week 3","Future ha-, adjective agreement, bita' possession, feeling adjectives"],["Week 4","inn/lamma/law connectors, opinion phrases, reported speech, slang"]].map(([w,g])=>(
          <div key={w} style={{display:"flex",gap:10,marginBottom:6,fontSize:13}}>
            <span style={{color:C.gold,fontWeight:700,minWidth:54}}>{w}</span>
            <span style={{color:C.muted}}>{g}</span>
          </div>
        ))}
      </div>
    </div>
  </div>;

  // ── UNIT ───────────────────────────────────────────────────────────────────
  if(screen==="unit"&&activeUnit) return <div style={{minHeight:"100vh",background:C.bg}}>
    {toast&&<Toast xp={toast} onDone={()=>setToast(null)}/>}
    {topBar("Home",()=>setScreen("home"),null)}
    <div style={{maxWidth:540,margin:"0 auto",padding:"18px 16px 60px"}}>
      <div style={{display:"flex",alignItems:"center",gap:12,marginBottom:14}}>
        <span style={{fontSize:34}}>{activeUnit.icon}</span>
        <div>
          <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:19,color:C.sand}}>{activeUnit.title}</div>
          <Pill color={activeUnit.color} style={{fontSize:9,marginTop:4}}>{activeUnit.level}</Pill>
        </div>
      </div>

      {/* Ruby's personal message */}
      <div style={{background:`${C.rose}12`,border:`1px solid ${C.rose}30`,borderRadius:14,padding:"12px 16px",marginBottom:16}}>
        <div style={{fontSize:13,color:C.muted,lineHeight:1.7}}>{activeUnit.ruby}</div>
      </div>

      {/* Word preview */}
      <div style={{marginBottom:16}}>
        <div style={{color:C.muted,fontSize:12,marginBottom:8}}>Tap any word to hear it 🔊</div>
        <div style={{display:"flex",flexWrap:"wrap",gap:7}}>
          {activeUnit.vocab.slice(0,6).map(v=><button key={v.ro} onClick={()=>speak(v.ar)} style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:20,padding:"5px 12px",color:C.text,fontSize:13,display:"flex",alignItems:"center",gap:5}}>
            <span dir="rtl" style={{color:C.sand}}>{v.ar}</span>
            <span style={{color:C.gold,fontSize:10}}>🔊</span>
          </button>)}
        </div>
      </div>

      <div style={{display:"flex",flexDirection:"column",gap:10,marginBottom:18}}>
        {LESSON_TYPES.map(lt=>{
          const done=!!completed[`${activeUnit.id}_${lt.id}`];
          return <div key={lt.id} onClick={()=>{setActiveLesson(lt.id);setScreen("lesson");}} style={{background:done?`${activeUnit.color}10`:C.card,border:`1px solid ${done?activeUnit.color+"55":C.border}`,borderRadius:14,padding:"15px 18px",cursor:"pointer",display:"flex",alignItems:"center",gap:12}}>
            <span style={{fontSize:24}}>{lt.icon}</span>
            <div style={{flex:1}}>
              <div style={{fontWeight:600,fontSize:14}}>{lt.label}</div>
              <div style={{fontSize:12,color:C.muted,marginTop:2}}>
                {lt.id==="vocab"&&`${activeUnit.vocab.length} words + quiz + typing`}
                {lt.id==="grammar"&&activeUnit.grammar.title}
                {lt.id==="dialogue"&&`${activeUnit.dialogue.length} lines + role play`}
                {lt.id==="pronunciation"&&`${activeUnit.vocab.length} words · slow/normal + mic`}
              </div>
            </div>
            <div style={{display:"flex",alignItems:"center",gap:7}}>
              <Pill color={C.gold} style={{fontSize:10}}>+{lt.xp}XP</Pill>
              {done?<span style={{color:activeUnit.color,fontSize:17}}>✓</span>:<span style={{color:C.muted}}>›</span>}
            </div>
          </div>;
        })}
      </div>

      <div style={{background:`${activeUnit.color}0E`,border:`1px solid ${activeUnit.color}28`,borderRadius:14,padding:14}}>
        <div style={{fontWeight:700,color:activeUnit.color,marginBottom:4,fontSize:14}}>{activeUnit.grammar.title}</div>
        <div style={{color:C.muted,fontSize:13,lineHeight:1.7}}>{activeUnit.grammar.points[0]}</div>
      </div>
    </div>
  </div>;

  // ── LESSON ─────────────────────────────────────────────────────────────────
  if(screen==="lesson"&&activeUnit&&activeLesson) return <div style={{minHeight:"100vh",background:C.bg}}>
    {toast&&<Toast xp={toast} onDone={()=>setToast(null)}/>}
    {topBar(activeUnit.title,()=>{setScreen("unit");setActiveLesson(null);})}
    <div style={{maxWidth:540,margin:"0 auto",padding:"18px 16px 60px"}}>
      <LessonShell unit={activeUnit} lessonType={activeLesson} srData={srData} onSRUpdate={setSrData} onComplete={handleComplete} onBack={()=>{setScreen("unit");setActiveLesson(null);}}/>
    </div>
  </div>;

  // ── REVIEW ─────────────────────────────────────────────────────────────────
  if(screen==="review") return <div style={{minHeight:"100vh",background:C.bg}}>
    {topBar("Home",()=>setScreen("home"))}
    <div style={{maxWidth:540,margin:"0 auto",padding:"18px 16px 60px"}}>
      <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:22,marginBottom:6}}>🧠 Spaced Review</div>
      <div style={{color:C.muted,fontSize:13,marginBottom:20}}>Words scheduled for review today, Ruby!</div>
      <ReviewModule srData={srData} allVocab={allVocab} onDone={(newSR)=>{if(newSR)setSrData(newSR);setScreen("home");}}/>
    </div>
  </div>;

  // ── STATS ──────────────────────────────────────────────────────────────────
  if(screen==="stats") return <div style={{minHeight:"100vh",background:C.bg}}>
    {topBar("Home",()=>setScreen("home"))}
    <div style={{maxWidth:540,margin:"0 auto",padding:"18px 16px 60px"}}>
      <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:22,marginBottom:20}}>📊 Ruby's Progress</div>
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:22}}>
        {[["⚡",xp,"Total XP"],["📚",Object.keys(srData).length,"Words Seen"],["✅",doneLessons,"Lessons Done"],["🔥",streak,"Day Streak"],["🏆",Math.round((doneLessons/totalLessons)*100)+"%","Overall"],["🌟",Object.keys(srData).filter(k=>srData[k]&&srData[k].rep>=2).length,"Mastered"]].map(([i,v,l])=>(
          <div key={l} style={{background:C.card,border:`1px solid ${C.border}`,borderRadius:14,padding:16,textAlign:"center"}}>
            <div style={{fontSize:24,marginBottom:4}}>{i}</div>
            <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:24,color:C.gold}}>{v}</div>
            <div style={{fontSize:12,color:C.muted}}>{l}</div>
          </div>
        ))}
      </div>
      <div style={{fontWeight:700,marginBottom:12,color:C.sand}}>Unit Progress</div>
      {CURRICULUM.map(unit=>(
        <div key={unit.id} style={{marginBottom:11}}>
          <div style={{display:"flex",justifyContent:"space-between",fontSize:13,marginBottom:4}}>
            <span>{unit.icon} {unit.title}</span><span style={{color:unit.color}}>{getPct(unit)}%</span>
          </div>
          <Bar pct={getPct(unit)} color={unit.color}/>
        </div>
      ))}
      <div style={{marginTop:24,background:`${C.rose}12`,border:`1px solid ${C.rose}30`,borderRadius:14,padding:16,textAlign:"center"}}>
        <div style={{fontFamily:"'Playfair Display',serif",fontSize:18,color:C.sand,marginBottom:4}}>حبة حبة يا روبي! 🌺</div>
        <div style={{color:C.muted,fontSize:13}}>Little by little — you're doing amazing!</div>
      </div>
    </div>
  </div>;

  return null;
}

ReactDOM.createRoot(document.getElementById("root")).render(<App/>);
</script>
</body>
</html>
