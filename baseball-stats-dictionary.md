---
title: "야구 기록 지표 사전, WAR·OPS·FIP·WHIP·BABIP·ERA+·wOBA 한 번에"
date: 2026-12-05T10:15:00
updated: 2026-12-22T17:20:00
category: "스포츠"
description: "WAR, OPS, wOBA, BABIP, FIP, WHIP, ERA+ 7가지 야구 기록 지표의 뜻, 계산식, 평균 기준, 높을수록 좋은지 낮을수록 좋은지를 한 표로 정리했습니다. MLB 공식 용어 사전과 팬그래프·베이스볼 레퍼런스·KBO 기록실 기준입니다."
affiliate: false
image: /images/baseball-stats-dictionary-thumb-p.webp
keyword: "야구 기록 지표"
related: "야구 지표 뜻, 세이버메트릭스 용어, WAR OPS 차이, FIP ERA 차이, 야구 기록 보는 법, wOBA BABIP"
intent: "정보 탐색형"
type: "정리"
basis: "MLB.com 공식 용어 사전, FanGraphs 세이버메트릭스 라이브러리, Baseball-Reference, KBO 공식 기록실"
---
야구 중계와 기사에 자주 나오는 지표 7가지는 **무엇을 재는지**에 따라 세 묶음으로 나뉩니다. ==타자의 공격은 OPS·wOBA, 운과 실력을 가르는 건 BABIP, 투수는 WHIP·FIP·ERA+, 선수 전체 가치는 WAR==로 보면 됩니다.

이 글은 이 사이트에 따로 정리한 지표 글 7편의 핵심을 **한 표에** 모은 사전입니다. 계산식과 기준값은 각 글에 적은 MLB 공식 용어 사전과 팬그래프(FanGraphs) 자료에서 가져왔고, 자세한 계산 예시는 지표마다 연결한 글에 있습니다.

![잔디 위에 놓인 야구공](/images/baseball-stats-dictionary-p1-ball.webp)

## 한눈에 보는 7가지 지표

| 지표 | 한 줄 뜻 | 좋은 쪽 | 평균 기준 | 자세히 |
| --- | --- | --- | --- | --- |
| **WAR** | 대체 선수보다 팀에 더 안긴 승수 | 높을수록 | 0이 대체 선수 수준 | [WAR 뜻](/p/war-meaning-baseball/) |
| **OPS** | 출루율 + 장타율 | 높을수록 | 리그마다 다름(OPS+는 100이 평균) | [OPS 계산법](/p/ops-meaning-calculation/) |
| **wOBA** | 출루 방법마다 가중치를 준 출루율 | 높을수록 | 대체로 .320 안팎 | [wOBA 계산법](/p/woba-meaning-calculation/) |
| **BABIP** | 인플레이 타구가 안타가 된 비율 | 해석에 따라 다름 | 보통 .300 안팎 | [BABIP 계산법](/p/babip-meaning-calculation/) |
| **WHIP** | 이닝당 볼넷+안타 허용 | 낮을수록 | 리그마다 다름 | [WHIP 계산법](/p/whip-meaning-calculation/) |
| **FIP** | 삼진·볼넷·사구·홈런만 본 평균자책점 | 낮을수록 | 리그 평균자책점과 같게 맞춤 | [FIP 계산법](/p/fip-meaning-calculation/) |
| **ERA+** | 리그·구장을 보정한 평균자책점 | 높을수록 | 100이 리그 평균 | [ERA+ 계산법](/p/era-plus-meaning-calculation/) |

==같은 투수 지표라도 WHIP·FIP는 낮을수록, ERA+는 높을수록 좋습니다.== ERA+는 리그 평균을 투수 평균자책점으로 나누는 구조라 방향이 반대입니다. 헷갈리기 쉬우니 이 칸부터 확인하세요.

## 계산식 모아 보기

| 지표 | 계산식 |
| --- | --- |
| 출루율(OBP) | (안타 + 볼넷 + 몸에 맞는 공) ÷ (타수 + 볼넷 + 몸에 맞는 공 + 희생플라이) |
| 장타율(SLG) | (1루타 + 2루타×2 + 3루타×3 + 홈런×4) ÷ 타수 |
| OPS | 출루율 + 장타율 |
| wOBA | (0.690×고의 아닌 볼넷 + 0.722×사구 + 0.888×단타 + 1.271×2루타 + 1.616×3루타 + 2.101×홈런) ÷ (타수 + 볼넷 − 고의4구 + 희생플라이 + 사구) |
| BABIP | (안타 − 홈런) ÷ (타수 − 삼진 − 홈런 + 희생플라이) |
| WHIP | (볼넷 + 피안타) ÷ 투구 이닝 |
| FIP | (13×홈런 + 3×(볼넷+사구) − 2×삼진) ÷ 이닝 + FIP 상수(보통 3.10 안팎) |
| ERA+ | (구장 보정 리그 평균자책점 ÷ 투수 평균자책점) × 100 |
| WAR | (타격·주루·수비 득점 + 포지션 보정 + 리그 보정 + 대체 선수 수준 득점) ÷ 1승에 필요한 득점 |

wOBA 가중치는 팬그래프가 시즌마다 새로 정하는 값이라, 위 숫자는 각 글에서 쓴 예시 기준입니다. FIP 상수도 시즌과 리그에 따라 바뀝니다.

## 직접 계산해 보기: 한 시즌 기록 넣으면 지표 5개 한 번에

위 계산식 가운데 기본 기록만으로 바로 구할 수 있는 타율·출루율·장타율·OPS·BABIP(타자)와 WHIP(투수)를 한 번에 계산합니다. wOBA·FIP·ERA+·WAR는 시즌마다 바뀌는 가중치·상수·리그 평균이 필요해 여기서는 뺐습니다. KBO 공식 기록실에서 선수 기록을 옮겨 넣어 보세요.

<div id="sd-tool" style="border:1px solid #d1d5db;border-radius:6px;padding:16px;margin:16px 0;background:#f4faf7">
<div style="font-weight:700;margin-bottom:8px">타자 기록</div>
<div style="display:flex;flex-wrap:wrap;gap:8px">
<label>타수 <input data-k="ab" type="number" min="0" value="500" style="width:70px;padding:4px"></label>
<label>안타 <input data-k="h" type="number" min="0" value="150" style="width:70px;padding:4px"></label>
<label>2루타 <input data-k="d" type="number" min="0" value="30" style="width:60px;padding:4px"></label>
<label>3루타 <input data-k="tr" type="number" min="0" value="3" style="width:60px;padding:4px"></label>
<label>홈런 <input data-k="hr" type="number" min="0" value="20" style="width:60px;padding:4px"></label>
<label>볼넷 <input data-k="bb" type="number" min="0" value="60" style="width:60px;padding:4px"></label>
<label>사구 <input data-k="hbp" type="number" min="0" value="5" style="width:60px;padding:4px"></label>
<label>희생플라이 <input data-k="sf" type="number" min="0" value="5" style="width:60px;padding:4px"></label>
<label>삼진 <input data-k="so" type="number" min="0" value="90" style="width:60px;padding:4px"></label>
</div>
<div style="font-weight:700;margin:12px 0 8px">투수 기록</div>
<div style="display:flex;flex-wrap:wrap;gap:8px">
<label>이닝 <input data-k="ip" type="number" min="0" step="0.1" value="150" style="width:70px;padding:4px"></label>
<label>피안타 <input data-k="ph" type="number" min="0" value="140" style="width:70px;padding:4px"></label>
<label>볼넷 <input data-k="pbb" type="number" min="0" value="45" style="width:60px;padding:4px"></label>
</div>
<div id="sd-out" style="margin-top:12px;line-height:1.8"></div>
</div>
<script>(function(){
var box=document.getElementById('sd-tool'),out=document.getElementById('sd-out');if(!box||!out)return;
function v(k){var e=box.querySelector('[data-k="'+k+'"]');var x=parseFloat(e&&e.value);return isNaN(x)?0:x;}
function r3(x){return isFinite(x)?x.toFixed(3).replace(/^0/,''):'-';}
function ipx(x){var w=Math.floor(x),f=Math.round((x-w)*10);if(f>2)f=0;return w+f/3;}
function draw(){var ab=v('ab'),h=v('h'),d=v('d'),tr=v('tr'),hr=v('hr'),bb=v('bb'),hbp=v('hbp'),sf=v('sf'),so=v('so');
var s1=h-d-tr-hr;var avg=h/ab,obp=(h+bb+hbp)/(ab+bb+hbp+sf),slg=(s1+2*d+3*tr+4*hr)/ab,babip=(h-hr)/(ab-so-hr+sf);
var ip=ipx(v('ip')),whip=(v('pbb')+v('ph'))/ip;
var bad=s1<0?'<div style="color:#b42318">안타 수가 2루타·3루타·홈런 합보다 작습니다.</div>':'';
out.innerHTML=bad+'타율 <b>'+r3(avg)+'</b> · 출루율 <b>'+r3(obp)+'</b> · 장타율 <b>'+r3(slg)+'</b> · OPS <b>'+r3(obp+slg)+'</b> · BABIP <b>'+r3(babip)+'</b><br>WHIP <b>'+(isFinite(whip)?whip.toFixed(2):'-')+'</b> <span style="color:#555;font-size:14px">(이닝 150.2는 150⅔이닝으로 계산)</span>';}
box.addEventListener('input',draw);draw();})();</script>

기본값으로 넣은 숫자는 계산 예시일 뿐 특정 선수 기록이 아닙니다. 이닝은 야구 표기대로 '150.1'이 150⅓이닝, '150.2'가 150⅔이닝으로 계산됩니다.

## 타자를 볼 때: OPS와 wOBA, 그리고 BABIP

OPS는 계산이 쉬워 중계 화면에 자주 나오고, KBO 공식 기록실도 OPS 순위를 보여 줍니다. 다만 출루율과 장타율을 그냥 더하기 때문에 볼넷과 홈런의 가치 차이를 정확히 반영하지는 못합니다. wOBA는 이 점을 보완해 출루 방법마다 득점 가치만큼 다른 가중치를 줍니다.

BABIP는 '이 성적이 운인가'를 따질 때 씁니다. 리그 평균이 보통 .300 안팎이라, 한 시즌 BABIP가 평소보다 크게 높거나 낮은 타자는 다음 시즌 성적이 평균 쪽으로 돌아올 가능성을 함께 생각해 봐야 합니다. 다만 강한 타구나 라인드라이브를 많이 만드는 타자는 평소 BABIP 자체가 높을 수 있어, 타자는 리그 평균보다 선수 본인의 통산 값과 비교하는 것이 좋습니다.

![글러브 안에 든 야구공](/images/koo-jawook-ssg-samsung-compensation-p2-glove.webp)

## 투수를 볼 때: WHIP, FIP, ERA+

| 알고 싶은 것 | 볼 지표 | 이유 |
| --- | --- | --- |
| 주자를 얼마나 내보냈나 | WHIP | 이닝당 볼넷과 안타를 셈 |
| 수비·운을 빼면 실력이 어떤가 | FIP | 투수가 혼자 결정하는 결과만 계산 |
| 시즌·구장이 달라도 비교하려면 | ERA+ | 리그 평균과 구장 효과로 보정 |

판단 기준은 이렇습니다. ==평균자책점보다 FIP가 크게 낮으면 수비나 운에 손해를 본 투수, 크게 높으면 덕을 본 투수일 가능성==을 생각해 봅니다. WHIP는 낮은데 평균자책점이 높다면 장타나 홈런 허용이 잦았는지 확인해 볼 만합니다.

## 선수 전체를 볼 때: WAR

WAR은 타격, 주루, 수비를 한 숫자로 합친 지표입니다. 기준이 평균 선수가 아니라 주전이 빠졌을 때 바로 데려올 수 있는 '대체 선수'라는 점이 핵심입니다. 투수 WAR은 RA9(9이닝당 실점)이나 FIP를 바탕으로 리그와 구장 차이를 보정해 계산합니다(MLB.com 기준). 팬그래프의 fWAR과 베이스볼 레퍼런스의 bWAR은 투수를 FIP로 볼지 실점으로 볼지 등 계산 방식이 달라 같은 선수도 값이 다릅니다. 베이스볼 레퍼런스는 한 시즌 기준 두 선수 차이가 1~2승보다 작으면 확실한 차이로 보지 말라고 권합니다.

## 어떤 질문에 어떤 지표를 쓸까

| 궁금한 것 | 먼저 볼 지표 | 함께 볼 지표 |
| --- | --- | --- |
| 이 타자가 공격을 잘하나 | OPS | wOBA |
| 올해 타율이 운으로 높은가 | BABIP | 통산 BABIP |
| 이 투수가 실제로 잘 던졌나 | FIP | 평균자책점, WHIP |
| 다른 시대·구장 투수와 비교 | ERA+ | FIP |
| FA 계약 가치를 따질 때 | WAR | 포지션, 나이 |

![눈 위에 놓인 낡은 야구공](/images/era-plus-meaning-calculation-p3-baseball.webp)

지표가 실제 계약 이야기에 어떻게 쓰이는지는 [구자욱 SSG 이적과 삼성 보상](/p/koo-jawook-ssg-samsung-compensation/)에서, 경기 속도를 바꾼 규칙은 [KBO 피치클락 규칙](/p/kbo-pitch-clock-rules-2026/)에서 볼 수 있습니다.

## 자주 묻는 질문

**OPS랑 BABIP를 한 번에 계산할 수 있나요?**

네. 위 계산기에 타수·안타·2루타·3루타·홈런·볼넷·사구·희생플라이·삼진을 넣으면 타율·출루율·장타율·OPS·BABIP가 한 번에 나옵니다. 투수는 이닝·피안타·볼넷으로 WHIP를 구합니다.

**야구 지표는 높을수록 좋은 건가요?**

지표마다 다릅니다. WAR, OPS, wOBA, ERA+는 높을수록 좋고 WHIP와 FIP는 낮을수록 좋습니다. BABIP는 높고 낮음보다 평균(.300 안팎)이나 선수 본인 통산 값과 얼마나 다른지를 봅니다.

**OPS와 wOBA 중 무엇을 봐야 하나요?**

빠르게 비교할 때는 OPS, 볼넷·단타·장타의 가치 차이까지 반영하려면 wOBA가 낫습니다. wOBA는 리그 평균 타자가 대체로 .320 안팎입니다.

**평균자책점(ERA)과 FIP는 무엇이 다른가요?**

평균자책점은 실제 내준 자책점을, FIP는 삼진·볼넷·몸에 맞는 공·홈런만으로 계산한 값입니다. FIP는 수비와 운의 영향을 뺀 투수 실력에 가깝습니다.

**WAR은 사이트마다 왜 다른가요?**

팬그래프(fWAR)와 베이스볼 레퍼런스(bWAR)가 투수를 FIP로 볼지 실점으로 볼지 등 계산 방식을 다르게 쓰기 때문입니다.

## 핵심 요약

- 야구 기록 지표는 타자 공격(OPS·wOBA), 운 판단(BABIP), 투수(WHIP·FIP·ERA+), 선수 전체 가치(WAR)로 나눠 보면 쉽습니다.
- WAR·OPS·wOBA·ERA+는 높을수록, WHIP·FIP는 낮을수록 좋고, ERA+는 100, wOBA는 .320 안팎, BABIP는 .300 안팎이 리그 평균 기준입니다.
- WAR은 팬그래프와 베이스볼 레퍼런스의 계산 방식이 달라 같은 선수도 값이 다르며, 한 시즌 1~2승 이내 차이는 확실한 차이로 보기 어렵습니다.

## 참고한 자료

- [MLB.com Glossary](https://www.mlb.com/glossary) — MLB 공식 용어 사전(WAR·OPS·wOBA·BABIP·WHIP·FIP·ERA+ 항목), 확인일 2026-12-22
- [Sabermetrics Library](https://library.fangraphs.com/) — FanGraphs(wOBA·BABIP·FIP 항목), 확인일 2026-12-22
- [WAR Explained](https://www.baseball-reference.com/about/war_explained.shtml) — Baseball-Reference.com, 확인일 2026-12-22
- [KBO 기록실 TOP5](https://www.koreabaseball.com/record/ranking/top5.aspx) — KBO 공식 기록실, 확인일 2026-12-22
- 사진 일부: Pixabay (무료 이용 허가 이미지)

정보 기준일: 2026년 12월 22일(계산기 추가, 참고 자료 재확인). 가중치와 상수는 시즌마다 바뀌므로 지표별 글에서 최신 값을 확인하세요.
