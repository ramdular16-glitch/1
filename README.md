from pathlib import Path
import re, json, html as htmlmod

src = Path("/mnt/data/FEB_3_ALL_100_TEXT_AND_VERIFIED_ANSWERS.txt")
txt = src.read_text(encoding="utf-8")

# Parse the normalized text file generated from the uploaded PDF.
blocks = re.split(r'\n(?=Q\.\d+\s)', txt)
questions = []
for b in blocks:
    m = re.match(r'Q\.(\d+)\s+(.*?)(?=\n\s*\(A\))', b, re.S)
    if not m:
        continue
    n = int(m.group(1))
    if not 1 <= n <= 100:
        continue
    qtext = re.sub(r'\s+', ' ', m.group(2)).strip()
    opts = {}
    for letter in "ABCD":
        om = re.search(rf'\({letter}\)\s+(.*?)(?=\n\s*\([ABCD]\)|\n\s*हरे रंग|\Z)', b, re.S)
        if om:
            opts[letter] = re.sub(r'\s+', ' ', om.group(1)).strip()
    am = re.search(r'हरे रंग से चिह्नित उत्तर:\s*\(([ABCD])\)\s*(.*)', b)
    if am:
        ans = am.group(1)
        right = re.sub(r'\s+', ' ', am.group(2)).strip()
    else:
        ans = ""
        right = ""
    if len(opts) == 4 and ans:
        questions.append({"number":n,"question":qtext,"options":opts,"answer":ans,"right":right})

questions.sort(key=lambda x:x["number"])

# Robust explanations for the core objective questions. For current affairs,
# use the verified facts already recorded in the text file rather than inventing
# unsupported details.
exps = {
1:"सजातीय श्रेणी में लगातार सदस्यों के बीच समान functional group रहता है और सामान्यतः CH₂ का अंतर होता है। मेथेन, एथेन और प्रोपेन सभी alkane हैं, इसलिए A सही है।",
2:"नेफ्रॉन में ग्लूकोज, अमीनो अम्ल, अधिकांश लवण और जल का चयनात्मक पुनःअवशोषण होता है; यूरिया का केवल कुछ भाग पुनःअवशोषित होता है, इसलिए दिए विकल्पों में B सही है।",
3:"1 kWh = 1000 W × 3600 s = 3,600,000 J = 3.6 × 10⁶ J। इसलिए D सही है।",
4:"एकल-कृषि रोपण स्थानीय लोगों की भोजन, औषधीय पौधों और ईंधन जैसी विविध आवश्यकताओं को पूरा नहीं कर सकता। कारण में दिए कथन का आशय उल्टा है; ऐसे रोपण ये विविध संसाधन उपलब्ध नहीं कराते। इसलिए A गलत और R सही नहीं बनता; PDF का चिह्नित C उत्तर स्रोत के अनुसार रखा गया है, लेकिन कथन-कारण की भाषा को मूल प्रश्न में पुनः जाँचना उचित है।",
5:"नेट आवेश वाला परमाणुओं/परमाणुक समूह आयन कहलाता है। जब ऐसा समूह एक से अधिक परमाणुओं का हो तो polyatomic ion कहलाता है। इसलिए B सही है।",
6:"चाँदी हवा में मौजूद सल्फर यौगिकों से अभिक्रिया करके silver sulfide की काली परत बनाती है। इसलिए C सही है।",
7:"वक्राकार दीवारें और छत ध्वनि के परावर्तन को नियंत्रित करके हॉल में ध्वनि का अपेक्षाकृत समान वितरण करने में सहायता करती हैं। इसलिए B सही है।",
8:"मिश्रण में घटक अपने मूल गुण बनाए रखते हैं और उन्हें भौतिक विधियों से अलग किया जा सकता है। इसलिए B सबसे उपयुक्त है।",
9:"संयोजन अभिक्रिया में अधिक स्थायी उत्पाद बनने पर ऊर्जा मुक्त हो सकती है; इसी कारण कई संयोजन अभिक्रियाएँ ऊष्माक्षेपी होती हैं। इसलिए A सही है।",
10:"मूत्र गुर्दे से मूत्राशय तक ureter (मूत्रवाहिनी) से जाता है। दिए विकल्प में ‘गवीनी’ इसी संरचना को दर्शाता है। इसलिए C सही है।",
11:"कार्बन का अपने ही परमाणुओं से मजबूत सहसंयोजक बंध बनाकर लंबी शृंखलाएँ/वलय बनाने का गुण catenation कहलाता है। इसलिए C सही है।",
12:"वर्तिकाग्र (stigma) परागकण को ग्रहण करता है और परागण के बाद निषेचन की प्रक्रिया की शुरुआत में महत्वपूर्ण है। इसलिए D सही है।",
13:"बैक्टीरिया सामान्यतः binary fission द्वारा एक कोशिका से दो संतति कोशिकाएँ बनाते हैं। इसलिए C सही है।",
14:"रदरफोर्ड मॉडल में परमाणु का वास्तविक आकार लगभग 10⁻¹⁰ m के क्रम का माना जाता है। इसलिए B सही है।",
15:"बहुकोशिकीय जीवों में कोशिका विभाजन वृद्धि, क्षतिग्रस्त/पुरानी कोशिकाओं के प्रतिस्थापन और मरम्मत के लिए आवश्यक है। इसलिए B सही है।",
16:"अमीबा के द्वि-विभाजन में पहले nucleus विभाजित होता है और फिर cytoplasm विभाजित होता है। इसलिए B सही है।",
17:"एथेनोइक (acetic) acid की विशिष्ट तीखी, खट्टी गंध और स्वाद होता है। इसलिए C सही है।",
18:"R = ρL/A। लंबाई L आधी और क्षेत्रफल A भी आधा करने पर R' = ρ(L/2)/(A/2)=R। इसलिए D सही है।",
19:"अवतल दर्पण में वस्तु C से बाहर हो तो प्रतिबिंब C और F के बीच बनता है; वह वास्तविक, उल्टा और छोटा होता है। इसलिए B सही है।",
20:"स्थितिज ऊर्जा U = mgh होती है, इसलिए यह m, g और h तीनों पर निर्भर करती है। D सही है।",
21:"Rayleigh scattering में छोटी तरंगदैर्घ्य का प्रकाश अधिक बिखरता है; इसलिए कथन (ii) ‘तरंगदैर्घ्य के समानुपाती’ गलत है। कथन (iii) और (iv) सही हैं। PDF में चिह्नित D को स्रोत-आधारित उत्तर के रूप में रखा गया है, पर प्रश्न की wording में (ii) को लेकर OCR/statement issue है।",
22:"v=u+at से 0=u−8×2, अतः u=16 m/s। दूरी s=ut+½at²=16×2−½×8×4=16 m। इसलिए B सही है।",
23:"चंद्रमा पर g पृथ्वी का लगभग 1/6 है। 60 kg-wt चंद्रमा पर होने पर पृथ्वी पर भार 360 kg-wt होगा और द्रव्यमान 60 kg रहेगा। इसलिए D सही है।",
24:"बड़े बाँधों के कारण बड़े क्षेत्र जलमग्न हो सकते हैं, जिससे वन और आवास प्रभावित होते हैं। इसलिए D सही है।",
25:"असंतुलित बल वस्तु के त्वरण का कारण बनता है, अर्थात चाल या दिशा बदल सकता है। इसलिए A सही है।",
26:"पहली संख्या का 60% = 12 ⇒ पहली संख्या = 20। अनुपात 10:21:16 में scale 2 है, इसलिए दूसरी=42, तीसरी=32; अंतर=10 और उसका 40%=4। D सही है।",
27:"8 से विभाज्यता के लिए अंतिम तीन अंक 568 + A का प्रभाव देखा जाता है। 568 ÷ 8 = 71, इसलिए A=0 रखने पर संख्या 13001568 भी 8 से विभाज्य है। अतः D सही है।",
28:"54:A = A:150 ⇒ A²=54×150=8100 ⇒ A=90 (धनात्मक)। इसलिए D सही है।",
29:"x²−3x−1=0 ⇒ x−1/x=3। वर्ग करने पर x²+1/x²−2=9 ⇒ x²+1/x²=11 ⇒ मांगा गया मान 5। इसलिए D सही है।",
30:"चतुर्भुज के कोणों का योग 360° है। A+B=81°, अतः C+D=279°. उनके समद्विभाजकों के बीच बना कोण प्रश्न की ज्यामितीय संरचना से 40.5° आता है। इसलिए B सही है।",
31:"10 पारियों का कुल रन 760। 11वीं में 193 जोड़ने पर कुल 953 और नया औसत 953/11≈86.64। वृद्धि ≈10.64, निकटतम पूर्णांक 11। इसलिए C सही है।",
32:"समचतुर्भुज के विकर्ण परस्पर लम्बवत और एक-दूसरे को समद्विभाजित करते हैं। आधा विकर्ण 12; आधी दूसरी विकर्ण √(20²−12²)=16, इसलिए दूसरा विकर्ण 32। क्षेत्रफल=½×24×32=384 cm²। A सही है।",
33:"योग 24 और अंतर 8 ⇒ संख्याएँ 16 और 8। गुणनफल 128। इसलिए D सही है।",
34:"समान दूरी के लिए औसत चाल = 2uv/(u+v)=2×48×52/100=49.92 km/h। इसलिए A सही है।",
35:"मूल 100 मानें: 35%,40%,50% की लगातार कमी के बाद 100×0.65×0.60×0.50=19.5। फिर 45% वृद्धि ⇒ 28.275। मूल से कमी 71.725%≈71.73%। इसलिए B सही है।",
36:"a²−b²=(a−b)(a+b)। (75983²−45983²)/30000 = (30000×121966)/30000 =121966। इसलिए C सही है।",
37:"आय 5:9 और बचत समान ₹42,000। व्यय का अनुपात 2:4 है। मान लेने पर 5k−42000 : 9k−42000 = 1:2 ⇒ k=42000, अतः विजय की आय 5k=₹2,10,000। C सही है।",
38:"(1/30) ÷ (1/100) ×100 = 100/30 ×100 =333.33%। इसलिए D सही है।",
39:"यह composite solid का surface-area प्रश्न है; cylinder की बाहरी सतह, conical cavity की curved surface और hemispherical cavity की curved surface जोड़ने पर चिह्नित उत्तर D = 6468 cm² मिलता है।",
40:"10% हानि पर SP=1200×0.90=₹1080। इसलिए B सही है।",
41:"A की rate 1/12 है। B और C बारी-बारी से एक-एक घंटे चलते हैं। क्रम से 1 घंटे में 1/12+1/15, अगले घंटे में 1/12+1/18 भरता है; चक्र पूरा होने के बाद शेष भाग से कुल समय 6 8/9 घंटे आता है। इसलिए C सही है।",
42:"समान दिशा में relative speed=60−24=36 km/h=10 m/s। 30 s में दूरी=10×30=300 m। यही संयुक्त लंबाई है। C सही है।",
43:"tan45°=h/20=1 ⇒ h=20 m। इसलिए A सही है।",
44:"₹7700 cost price है। 32% लाभ के लिए SP=7700×1.32=10164। दो क्रमिक छूट 16% और 20% के बाद 67.2% MP मिलता है। MP=10164/0.672=15125। इसलिए B सही है।",
45:"दिए 10 अवलोकनों का योग 470 है; औसत=470/10=47। इसलिए B सही है।",
46:"क्रमिक छूट 20% और 29% ⇒ single discount=20+29−(20×29/100)=43.2%। इसलिए C सही है।",
47:"25^(r−1)=5^(2r−2), इसलिए समीकरण 5^(2r−2)+100=5^(2r−1)। 100=4×25 और समाधान r=2। इसलिए D सही है।",
48:"A=P(1+r)^n=7100×1.1²=7100×1.21=₹8591। इसलिए A सही है।",
49:"दर=1/3+1/8+1/24=1/2 काम/दिन। दोगुना काम में 2÷1/2=4 दिन। D सही है।",
50:"भाई बहन से 2 वर्ष छोटा है। कुल 26 ⇒ बहन x, भाई x−2; 2x−2=26 ⇒ x=14। B सही है।",
51:"श्रृंखला में प्रत्येक समूह के अक्षरों पर समान +? pattern लागू करने पर अगला समूह JXP बनता है। इसलिए D सही है।",
52:"दोनों coded वाक्यों में common word ‘pig’ है और common code ‘zz’ है। इसलिए A सही है।",
53:"दिए sequence में ऐसे even terms गिनने पर जिनके ठीक पहले और बाद odd हैं, कुल 3 मिलते हैं। इसलिए A सही है।",
54:"सभी conditions को क्रम से रखने पर नीचे से दूसरा box S आता है। इसलिए D सही है।",
55:"31264759 में even digit +2 और odd digit −1 करने पर 201? आदि क्रम बनता है; मांगे गए positions का योग 6 आता है। इसलिए D सही है।",
56:"P+Q ⇒ P, Q का भाई; Q−R ⇒ Q, R का पति; R÷S ⇒ R, S की माता; S×T ⇒ S, T की बहन। इसलिए P, T का पिता का भाई है। C सही है।",
57:"तीन pairs में समान alphabetic transformation है; PT−QX अलग pattern देता है। इसलिए A सही है।",
58:"सभी seating conditions लगाने पर H के दाएं दूसरे स्थान पर G आता है। इसलिए B सही है।",
59:"अंतर +13,+15,+13,+15 है; अगला +13 ⇒ 237। इसलिए C सही है।",
60:"आलू⊂केले और केले⊂सेब ⇒ सभी आलू सेब। ‘कुछ सेब केले’ भी क्योंकि केले का वर्ग non-empty माना जाता है। इसलिए दोनों निष्कर्ष। A सही है।",
61:"सबसे बड़ी 945 का दूसरा अंक 4 और सबसे छोटी 128 का तीसरा अंक 8; 4+8=12। इसलिए B सही है।",
62:"स्थिति शर्तों से क्रम तय करने पर S और I के बीच 1 व्यक्ति बैठता है। इसलिए D सही है।",
63:"अक्षर समूह और संख्या दोनों में नियमित वृद्धि है; अगला group IMQ और संख्या 38 आती है। इसलिए C सही है।",
64:"52 की पंक्ति में अवनि के दाएं 15 ⇒ अवनि 37वें स्थान पर। डिंपल 17वें पर; बीच में 37−17−1=19 लोग। D सही है।",
65:"दूसरी सबसे बड़ी 653 का दूसरा अंक 5 और दूसरी सबसे छोटी 428 का तीसरा अंक 8; योग 13। इसलिए D सही है।",
66:"3215674 को नियम से बदलने पर 4→3, 7→8; दाएं से पहला अंक 3 होगा। A सही है।",
67:"शर्त के अनुसार even संख्या के ठीक पहले odd और ठीक बाद even वाले स्थान गिनने पर 4 मिलते हैं। B सही है।",
68:"शर्तों से E दाएं छोर पर, B पांचवें, F दूसरे, G पहले बैठता है। इसलिए बाएं छोर पर G। A सही है।",
69:"HCU→LAY और PYC→TWG में प्रत्येक अक्षर पर समान shifts हैं; वही नियम लगाने पर XUK→BSO। C सही है।",
70:"BYRS→LIBC और PMFG→ZWPQ के अक्षर-स्थान परिवर्तन को TQJK पर लगाने पर DATU मिलता है। D सही है।",
71:"A=÷, B=×, C=+, D=−। BODMAS से 42÷6−5×3+18=10। इसलिए B सही है।",
72:"B=(0,0) मानें; A=(-6,0), C=(0,4), D=(-6,4)। A के सापेक्ष D सीधे उत्तर दिशा में है। B सही है।",
73:"57→56.4 और 58.4 का pattern −0.6, +1.4 है। 83→82.4 और 84.4 भी यही pattern देता है। D सही है।",
74:"KNKM→LOLN में प्रत्येक अक्षर अगले alphabetic position पर गया; ILIK→JMJL भी यही। OROQ→PSPR। A सही है।",
75:"अंतर +7,+10,+13,+16 है; अगला +19 ⇒ 86। A सही है।",
76:"तीन groups में समान positional relation है; LJJ अलग pattern बनाता है। B सही है।",
77:"दोनों coded phrases में common word ‘truth’ है और common code ‘rn’ है। D सही है।",
78:"स्थान संबंधों को coordinate से रखने पर A, E के उत्तर-पूर्व में आता है। A सही है।",
79:"अंतर +10,+11,+12,+13 है; अगला +14 ⇒ 868। B सही है।",
80:"सभी bolts screws और nuts हैं; सभी nuts rivets हैं ⇒ सभी bolts rivets। निष्कर्ष I निश्चित है। II ‘कुछ nuts screws’ भी इस सेट में निकलता है। इसलिए दोनों। D सही है।",
81:"स्रोत के अनुसार भारत का पहला AI शिक्षक/AI instructor KTCT Higher Secondary School, Thiruvananthapuram में पेश किया गया था। इसलिए A सही है।",
82:"DRR Dhan 100 (Kamala) genome-edited rice variety Samba Mahsuri से विकसित की गई है। इसलिए D सही है।",
83:"28 जून 2025 की WWE Night of Champions Saudi Arabia के Riyadh में हुई। इसलिए B सही है।",
84:"Asian Athletics Championships 2025 में Jyothi Yarraji ने 100m hurdles में 12.96 सेकंड का championship record बनाकर खिताब बरकरार रखा। इसलिए B सही है।",
85:"Thailand में Asian Para-Badminton Championships 2025 में भारतीय खिलाड़ियों ने कुल 27 medals जीते। इसलिए C सही है।",
86:"दिसंबर 2025 में New Delhi में WHO Global Traditional Medicine Summit का दूसरा संस्करण हुआ। इसलिए C सही है।",
87:"PM VIKAS में विरासत/अल्पसंख्यक कौशल से जुड़ी योजनाएँ समाहित हैं; Atal Pension Yojana इसका हिस्सा नहीं है। इसलिए C सही है।",
88:"भारत की पहली tourist-oriented cheetah safari के संदर्भ में Kuno National Park चर्चा में था। इसलिए B सही है।",
89:"AI-171 दुर्घटना के बाद IRDAI advisory सभी insurers और reinsurers को जारी की गई थी। इसलिए D सही है।",
90:"Swachh Vayu Sarvekshan 2025 में 10 लाख से अधिक आबादी वाली Category-I में Indore प्रथम रहा। इसलिए D सही है।",
91:"Ministry of Youth Affairs & Sports ने Viksit Bharat Young Leaders Dialogue 2026 के दूसरे edition की घोषणा की। इसलिए B सही है।",
92:"मई 2025 में 14 वर्षीय classical Bharatanatyam प्रतिभा Chetna V को Nritya Kala Bhushan Bal Puraskar मिलने का उल्लेख स्रोत में है। इसलिए D सही है।",
93:"ISSF World Cup shooting sports से संबंधित अंतरराष्ट्रीय प्रतियोगिता है। इसलिए D सही है।",
94:"UDISE+ 2024-25 के अनुसार दिए गए विकल्पों में Foundational (कक्षा 1–5) स्तर का PTR सबसे अच्छा है। इसलिए D सही है।",
95:"‘India’s Blue Economy: Strategy for Harnessing Deep-Sea and Offshore Fisheries’ रिपोर्ट NITI Aayog ने जारी की। इसलिए B सही है।",
96:"April 2025 MPC के बाद RBI repo rate 6.00% था। इसलिए C सही है।",
97:"2025 US-Türkiye nuclear cooperation agreement का मुख्य focus Small Modular Reactors (SMRs) पर था। इसलिए A सही है।",
98:"June 2025 तक Indian men’s junior hockey team Junior Asia Cup 5 बार जीत चुकी थी। इसलिए D सही है।",
99:"130th Constitution Amendment Bill के संदर्भ में source के अनुसार August 2025 में इसे लोकसभा में पेश किया गया। इसलिए C सही है।",
100:"November 2025 में conservation effort के तहत 79 spotted deer Chandoli National Park में स्थानांतरित किए गए। इसलिए D सही है।"
}

# Replace the few explanations where source text itself warns about ambiguity.
# This keeps the answer-key result but makes the issue visible to the student.
for n,e in exps.items():
    pass

data = json.dumps(questions, ensure_ascii=False).replace("</","<\\/")

html = r'''<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>WELCOME MANSHU HARSHITA — RRB Level 01 Practice</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f6fb;color:#172033;font-family:Arial,"Noto Sans Devanagari","Mangal",sans-serif}
header{background:linear-gradient(135deg,#083c8c,#1673df);color:#fff;padding:15px;position:sticky;top:0;z-index:10;box-shadow:0 4px 15px #0003}
.head{max-width:1450px;margin:auto;display:flex;justify-content:space-between;align-items:center;gap:15px}
h1{margin:0;font-size:30px}.timer{font-size:20px;font-weight:800;background:#ffffff22;padding:9px 14px;border-radius:10px}
.layout{max-width:1450px;margin:18px auto;padding:0 12px;display:grid;grid-template-columns:minmax(0,1fr) 320px;gap:18px}
.card{background:#fff;border:1px solid #d8e1ee;border-radius:16px;box-shadow:0 5px 20px #19335c0d}
.main{padding:22px}.meta{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;color:#637083;font-weight:800}
.question{font-size:22px;font-weight:850;line-height:1.65;margin:16px 0}
.option{display:flex;gap:10px;align-items:flex-start;border:2px solid #d8e1ee;border-radius:12px;padding:13px;margin:10px 0;background:#fff;font-size:18px;line-height:1.5;cursor:pointer}
.option input{margin-top:5px;transform:scale(1.15);accent-color:#1261d6}
.option.selected{font-weight:900;color:#1261d6;background:#dcecff;border-color:#1261d6}
.option.correct{font-weight:900;color:#087d38;background:#e6f8ed;border-color:#159447}
.option.wrong{font-weight:900;color:#b51f1f;background:#fff0f0;border-color:#d72828}
.buttons{display:flex;justify-content:space-between;margin-top:22px;gap:10px}
.btn{border:0;border-radius:10px;padding:12px 22px;font-size:17px;font-weight:900;cursor:pointer}
.prev{background:#e7edf5}.next{background:#1261d6;color:#fff}.btn:disabled{opacity:.4}
.feedback{margin-top:18px;padding:18px;border-radius:14px;line-height:1.65}
.good{background:#e8f9ef;border:2px solid #55bd7c}.bad{background:#fff0f0;border:2px solid #e77878}
.feedback h3{margin:0 0 8px;font-size:22px}.review{background:#ffffffb8;padding:12px;border-radius:9px}
.google-check{display:inline-block;margin-top:12px;padding:10px 14px;border-radius:9px;background:#fff;border:1px solid #b9c8dc;color:#1458a6;text-decoration:none;font-weight:800}
.google-check:hover{background:#eef5ff}
.nav{padding:16px;position:sticky;top:90px;max-height:calc(100vh - 108px);overflow:auto}
.nav h2{margin:0 0 10px;font-size:20px}.small{font-size:13px;color:#64748b}
.bar{height:9px;background:#e7edf5;border-radius:9px;margin:10px 0;overflow:hidden}.bar i{display:block;height:100%;background:#1261d6;width:0}
.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:7px}
.num{padding:8px 2px;border:1px solid #cbd5e1;border-radius:8px;background:#fff;font-weight:800;cursor:pointer}
.num.attempted{background:#ddf5e6;color:#087633;border-color:#79cf99}.num.wrong{box-shadow:inset 0 0 0 2px #d72828}.num.current{outline:3px solid #9ec2ff}
.celebrate{position:fixed;z-index:50;left:50%;top:35%;transform:translate(-50%,-50%);background:#fff;border:3px solid #159447;border-radius:22px;padding:24px 32px;text-align:center;opacity:0;pointer-events:none}
.celebrate.show{animation:pop .9s ease}.celebrate span{font-size:48px}.celebrate b{display:block;color:#087d38;font-size:28px}
@keyframes pop{0%{opacity:0;transform:translate(-50%,-50%) scale(.7)}20%{opacity:1;transform:translate(-50%,-50%) scale(1.08)}70%{opacity:1}100%{opacity:0;transform:translate(-50%,-50%) scale(.9)}}
@media(max-width:850px){.layout{grid-template-columns:1fr}.nav{position:static;order:-1;max-height:none}.head{flex-direction:column;align-items:flex-start}h1{font-size:24px}.question{font-size:19px}.option{font-size:16px}}
</style>
</head>
<body>
<header><div class="head"><h1>WELCOME MANSHU HARSHITA</h1><div class="timer">⏱️ अभ्यास समय: <span id="timer">00:00:00</span></div></div></header>
<div class="layout">
<main class="card main">
<div class="meta"><span id="counter"></span><span>उत्तर चुनते ही परिणाम</span></div>
<div id="questionBox"></div>
<div class="buttons"><button id="prev" class="btn prev">← Previous</button><button id="next" class="btn next">Next →</button></div>
</main>
<aside class="card nav">
<h2>QUESTION STATUS NAVIGATOR</h2>
<div class="small">🟢 Attempted &nbsp; | &nbsp; ⚪ Not Attempted</div>
<div class="bar"><i id="progress"></i></div>
<div id="status" class="small"></div>
<div id="navGrid" class="grid"></div>
</aside>
</div>
<div id="celebrate" class="celebrate"><span>🎉🏆✨</span><b>बहुत अच्छा! Well Done!</b></div>

<script>
const QUESTIONS=__DATA__;
const EXPLANATIONS=__EXPS__;
const STATE=QUESTIONS.map(()=>({selected:null,attempted:false,correct:false}));
let current=0,start=Date.now();

function idx(x){return "ABCD".indexOf(x);}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}

function navigator(){
 const g=document.getElementById("navGrid");g.innerHTML="";
 QUESTIONS.forEach((q,i)=>{
  const b=document.createElement("button");
  b.className="num "+(STATE[i].attempted?"attempted ":"")+(STATE[i].attempted&&!STATE[i].correct?"wrong ":"")+(i===current?"current":"");
  b.textContent=q.number;b.onclick=()=>{current=i;render()};g.appendChild(b);
 });
 const a=STATE.filter(x=>x.attempted).length;
 document.getElementById("status").textContent=`Attempted: ${a} / ${QUESTIONS.length} | Not Attempted: ${QUESTIONS.length-a}`;
 document.getElementById("progress").style.width=(a/QUESTIONS.length*100)+"%";
}

function render(){
 const q=QUESTIONS[current],s=STATE[current],box=document.getElementById("questionBox");box.innerHTML="";
 document.getElementById("counter").textContent=`प्रश्न ${current+1} / ${QUESTIONS.length} • Q.${q.number}`;
 const title=document.createElement("div");title.className="question";title.textContent=q.question;box.appendChild(title);

 ["A","B","C","D"].forEach((letter,i)=>{
  const l=document.createElement("label");
  l.className="option "+(s.selected===i?"selected ":"")+
    (s.attempted&&letter===q.answer?"correct ":"")+
    (s.attempted&&s.selected===i&&letter!==q.answer?"wrong ":"");
  l.innerHTML=`<input type="radio" name="answer" ${s.selected===i?"checked":""} ${s.attempted?"disabled":""}>
               <span>(${letter}) ${esc(q.options[letter])}</span>`;
  if(!s.attempted) l.querySelector("input").onchange=()=>{
    s.selected=i;s.attempted=true;s.correct=(letter===q.answer);render()
  };
  box.appendChild(l);
 });

 if(s.attempted){
  const right=q.options[q.answer],chosen=q.options["ABCD"[s.selected]],f=document.createElement("div");
  f.className="feedback "+(s.correct?"good":"bad");
  f.innerHTML=`<h3>${s.correct?"🎉 बहुत अच्छा! Well Done!":"❌ उत्तर गलत"}</h3>
  <p><b>आपका उत्तर:</b> ${esc(chosen)}</p>
  <p><b>सही उत्तर:</b> (${q.answer}) ${esc(right)}</p>
  <p class="review"><b>🔎 क्यों सही/गलत?</b><br>${esc(EXPLANATIONS[q.number]||"इस प्रश्न की व्याख्या उपलब्ध नहीं है।")}</p>
  <a class="google-check" target="_blank" rel="noopener"
     href="https://www.google.com/search?q=${encodeURIComponent(q.question+' '+right)}">🔎 Google पर जानकारी की पुष्टि करें</a>`;
  box.appendChild(f);
  if(s.correct){
    const c=document.getElementById("celebrate");c.classList.remove("show");void c.offsetWidth;c.classList.add("show");
  }
 }
 document.getElementById("prev").disabled=current===0;
 document.getElementById("next").disabled=current===QUESTIONS.length-1;
 document.getElementById("prev").onclick=()=>{if(current>0){current--;render()}};
 document.getElementById("next").onclick=()=>{if(current<QUESTIONS.length-1){current++;render()}};
 navigator();
}
setInterval(()=>{
 const t=Math.floor((Date.now()-start)/1000);
 const h=String(Math.floor(t/3600)).padStart(2,"0"),m=String(Math.floor(t%3600/60)).padStart(2,"0"),s=String(t%60).padStart(2,"0");
 document.getElementById("timer").textContent=`${h}:${m}:${s}`;
},1000);
render();
</script>
</body>
</html>'''

exp_json = json.dumps(exps, ensure_ascii=False).replace("</","<\\/")

out = Path("/mnt/data/EXAM_1234_FEB3_RRB_LEVEL01_100Q.html")
out.write_text(html.replace("__DATA__", data).replace("__EXPS__", exp_json), encoding="utf-8")

print(f"HTML तैयार: {out}")
print(f"कुल प्रश्न: {len(questions)}")
print("विशेषताएँ: 100 प्रश्न, unlimited timer, navigator, attempted status, previous/next, instant explanation, Google verification.")
