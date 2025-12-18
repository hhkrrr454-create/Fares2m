
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>فحص دخول الروم</title>

<style>
body {
    background:#000;
    color:#fff; 
    text-align:center;
    font-family:sans-serif;
    padding:20px;
}

h2 {
    color:#0af;
    margin-top:20px;
}

.block-img {
    font-size:80px;
    margin:20px 0;
    display:none;
}

.block-text {
    color:#fff;
    font-size:22px;
    margin:10px 0;
    display:none;
}

.signature {
    color:#aaa;
    font-size:16px;
    margin-bottom:25px;
    display:none;
}

button {
    font-size:20px;
    padding:14px 30px;
    background:#111;
    color:gold;
    border:2px solid gold;
    border-radius:10px;
    margin-top:20px;
    cursor:pointer;
}
</style>
</head>

<body>

<h2>تسجيل الروم</h2>

<div class="block-img" id="blockIcon">🚫</div>

<div class="block-text" id="blockText">
❌ ممنوع دخول للفروخ
</div>

<div class="signature" id="blockSign">
تم ربط الفروخ من قبل عمك لحمصي
</div>

<p id="msg" style="color:#aaa;font-size:18px;"></p>

<button onclick="saveAndCheck()">حفظ</button>

<a id="goGeneralRoom" href="go:B" style="display:none;"></a>

<script>
/* 🔐 ختم حماية مخفي (ينشأ عند التحميل) */
(function(){
    if(!localStorage.getItem("_k")){
        localStorage.setItem("_k", btoa(navigator.userAgent.length + "_" + screen.width));
    }
})();

/* بصمة الجهاز */
function getFP(){
    return navigator.hardwareConcurrency + "x" +
           (navigator.deviceMemory || "0") + "x" +
           screen.width + "x" + screen.height + "x" +
           navigator.userAgent.length;
}

const CURRENT_FP = getFP();
const MAIN_FP = localStorage.getItem("MAIN_DEVICE_FP");

let ua = navigator.userAgent.toLowerCase();

/* كلمات VPN */
const vpnWords = [
"openvpn","wireguard","wg","psiphon","orbot","nord",
"expressvpn","surfshark","supervpn","proxy","vpn"
];

/* كلمات النسخ */
const multiWords = [
"parallel","dualspace","multi","clone","cloner",
"com.excelliance.multiaccounts"
];

function detect(list){
    return list.some(w => ua.includes(w));
}

let isVPN_JS = detect(vpnWords);
let isMulti = detect(multiWords);

/* فحص الدولة */
const ARAB_COUNTRIES = [
"SA","AE","KW","QA","BH","OM","EG","JO","LB","SY","IQ","YE",
"PS","MA","DZ","TN","LY","SD","SO","DJ","KM","MR"
];

async function isForeignServer(){
    try{
        const geo = await fetch("https://geolocation-db.com/json/");
        const data = await geo.json();
        return !ARAB_COUNTRIES.includes(data.country_code);
    }catch(e){
        return true;
    }
}

/* إظهار المنع */
function showBlock(){
    document.getElementById("blockIcon").style.display = "block";
    document.getElementById("blockText").style.display = "block";
    document.getElementById("blockSign").style.display = "block";
    document.getElementById("msg").innerHTML = "";
}

/* زر الحفظ */
function saveAndCheck(){

    /* 🔐 فحص الختم (كشف تعديل) */
    if(!localStorage.getItem("_k")){
        showBlock();
        return;
    }

    enterRoom();
}

/* دخول الروم */
async function enterRoom(){

    if(isMulti || isVPN_JS || await isForeignServer()){
        showBlock();
        return;
    }

    if(!MAIN_FP){
        localStorage.setItem("MAIN_DEVICE_FP", CURRENT_FP);
    }

    if(MAIN_FP && MAIN_FP !== CURRENT_FP){
        showBlock();
        return;
    }

    document.getElementById("msg").innerHTML = "✔ تم التحقق — جاري دخول الروم…";

    setTimeout(()=>{
        document.getElementById("goGeneralRoom").click();
    },700);
}
</script>

</body>
</html>
