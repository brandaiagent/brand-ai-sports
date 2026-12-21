---
title: "야구 WAR 뜻, 대체 선수보다 몇 승을 더 벌었나"
date: 2026-11-28T21:00:00
updated: 2026-12-21T12:50:00
category: "스포츠"
description: "WAR은 한 선수가 쉽게 구할 수 있는 대체 선수보다 팀에 몇 승을 더 안겨 줬는지 나타내는 숫자입니다. 계산 구조, 포지션 보정, 사이트마다 값이 다른 이유와 읽는 법을 정리했습니다."
affiliate: false
image: /images/war-meaning-baseball-thumb-p.webp
keyword: "WAR 뜻"
related: "야구 WAR 계산, 대체 선수, fWAR bWAR 차이, WAR 기준, 승리 기여도"
intent: "정보 탐색형"
type: "정리"
basis: "MLB.com 용어 사전·Baseball-Reference.com WAR Explained·FanGraphs Sabermetrics Library(WAR·Positional Adjustment)·KBO 누적 WAR은 스탯티즈 측정치(경향신문 인용, 위키트리 2026-12-11 보도)"
---
야구 기록의 **WAR(Wins Above Replacement, 대체 선수 대비 승리 기여)은 한 선수가 쉽게 구할 수 있는 대체 선수보다 팀에 몇 승을 더 가져다줬는지**를 나타냅니다. MLB.com 용어 사전에 따르면 WAR은 타격, 주루, 수비를 모두 합쳐 선수의 가치를 한 숫자로 보여 주는 지표입니다.

> **30초 요약**
> - WAR 0 = 대체 선수 수준, WAR 2 = 평균적인 주전, WAR 6 이상 = MVP급 (팬그래프 기준표)
> - 대략 **10점 = 1승**(베이스볼 레퍼런스). 평균보다 30점을 더 만들면 약 3승입니다.
> - 같은 성적이면 유격수가 유리: 팬그래프 포지션 보정은 유격수 **+7.5점**, 좌익수 **-7.5점**, 1루수 **-12.5점**(한 시즌 기준)
> - 불펜 투수는 **WAR 1만 넘어도 훌륭한** 편이고, 사이트끼리 섞어 비교하면 안 됩니다.

## 대체 선수란 누구인가

WAR의 기준이 되는 대체 선수는 평균 선수가 아닙니다. MLB.com은 대체 선수를 마이너리그에서 올라오는 선수나 쉽게 데려올 수 있는 FA처럼, 주전이 빠졌을 때 바로 메울 수 있는 수준의 선수로 설명합니다.

베이스볼 레퍼런스(Baseball-Reference)도 WAR이 알고 싶은 것은 "보통 대신 들어올 수 있는 선수보다 이 선수가 얼마나 나은가"라고 설명합니다. 먼저 선수를 평균과 비교하고, 그다음 이론상의 대체 선수를 평균과 비교해 두 결과를 더하는 구조입니다.

그래서 WAR 0은 "대체 선수 수준", 다시 말해 누구로 바꿔도 비슷한 선수라는 뜻입니다. WAR 3이라면 그 선수를 쓴 덕분에 팀이 대체 선수를 쓸 때보다 약 3승을 더 거뒀다고 읽습니다.

![WAR 계산 구조를 정리한 카드](/images/war-meaning-baseball-01-formula.webp)

## WAR은 어떻게 계산하나

MLB.com이 소개한 야수 WAR 계산의 뼈대는 다음과 같습니다.

**(타격·주루·수비에서 평균보다 더 만든 득점 + 포지션 보정 + 리그 보정 + 대체 선수 수준 득점) ÷ 1승에 필요한 득점**

득점을 승리로 바꾸는 마지막 단계가 중요합니다. 베이스볼 레퍼런스는 대략 10점이 1승에 해당한다고 설명합니다. 소수점까지 표시하는 이유도 득점 단위와 연결하기 위해서라고 밝혔습니다.

투수는 계산 방식이 다릅니다. MLB.com에 따르면 투수 WAR은 RA9(9이닝당 실점)이나 FIP(수비 무관 평균자책점)를 바탕으로 리그와 구장 차이를 보정한 뒤, 리그 평균과 투구 이닝을 이용해 몇 승의 가치였는지 계산합니다.

![베이스 태그 수비](/images/war-meaning-baseball-p1-shortstop.webp)

## 포지션 보정: 유격수가 유리한 이유

MLB.com은 유격수와 1루수가 공격·수비·주루에서 똑같은 성적을 냈다면 ==유격수의 WAR이 더 높다==고 설명합니다. 유격수 자리는 대체 선수의 성적 수준이 더 낮기 때문입니다.

쉽게 말해 잘 치는 1루수는 상대적으로 구하기 쉽지만, 잘 치면서 유격수 수비까지 되는 선수는 드뭅니다. WAR은 이 희소성을 포지션 보정으로 반영합니다. 그래서 같은 OPS라도 포지션에 따라 WAR이 달라집니다. 타격 지표만 궁금하다면 [야구 OPS 뜻과 계산법](/p/ops-meaning-calculation/)을 함께 보세요.

![경기장에서 타격하는 야구 선수](/images/war-meaning-baseball-02-batter.webp)

## WAR 몇이면 잘한 건가: 팬그래프 기준표

팬그래프(FanGraphs) 세이버메트릭스 사전은 야수와 선발 투수의 한 시즌 WAR을 아래처럼 읽으라고 안내합니다. 평균적인 풀타임 주전 야수와 평균적인 선발 투수가 각각 **약 2 WAR**이고, 벤치 선수는 보통 0~1 WAR입니다.

| 한 시즌 WAR | 팬그래프 표현 | 쉬운 말 |
| --- | --- | --- |
| 0~1 | Scrub | 대체 선수와 큰 차이 없음 |
| 1~2 | Role Player | 쓰임새 있는 백업 |
| 2~3 | Solid Starter | 믿을 만한 주전 |
| 3~4 | Good Player | 좋은 주전 |
| 4~5 | All-Star | 올스타급 |
| 5~6 | Superstar | 리그 최정상급 |
| 6 이상 | MVP | MVP 후보 |

자료: FanGraphs Sabermetrics Library 'What is WAR?'

**불펜 투수는 기준이 다릅니다.** 팬그래프는 구원 투수가 +1 WAR만 넘어도 훌륭하다고 봅니다. 던지는 이닝이 선발보다 훨씬 적어 쌓을 수 있는 WAR 자체가 작기 때문입니다. 그래서 마무리·셋업맨 계약 규모를 WAR만으로 선발과 견주면 불펜이 과소평가되기 쉽습니다. 실제로 불펜 투수가 큰 계약을 맺은 사례는 [전상현 KIA 4년 56억 비FA 다년계약](/p/jeon-sanghyun-kia-56-multi-year-contract/)에서 볼 수 있습니다.

## 계산 예시로 감 잡기 (직접 계산)

베이스볼 레퍼런스의 "약 10점 = 1승" 기준과 팬그래프 포지션 보정 값으로 단순화해 계산해 보면 이렇습니다. 실제 WAR에는 리그·구장 보정 등 더 많은 단계가 들어가므로, 숫자 감을 잡는 용도로만 보세요.

| 예시 | 평균 대비 득점 | 포지션 보정 | 대체 선수 보정 | 합계 | WAR(÷10) |
| --- | --- | --- | --- | --- | --- |
| 유격수 A | +10점 | +7.5점 | +20점 | 37.5점 | 약 3.8 |
| 1루수 B | +10점 | -12.5점 | +20점 | 17.5점 | 약 1.8 |
| 좌익수 C | +10점 | -7.5점 | +20점 | 22.5점 | 약 2.3 |

대체 선수 보정 20점은 계산을 보여 주려고 넣은 가정값입니다. 같은 "평균보다 10점 더"인데도 유격수와 1루수의 WAR이 약 2승 차이 나는 것이 포지션 보정의 효과입니다. 팬그래프는 이 보정을 한 시즌 162경기, 수비 1,458이닝 기준으로 잡고 실제 수비 이닝에 비례해 나눕니다. 예를 들어 1루수가 1,214이닝을 뛰면 보정은 -12.5 × 1,214 ÷ 1,458 ≈ **-10.4점**입니다(팬그래프 예시).

## 사이트마다 WAR이 다른 이유

WAR은 정답이 하나인 숫자가 아닙니다. MLB.com은 fWAR이 팬그래프(FanGraphs)의 WAR, bWAR 또는 rWAR이 베이스볼 레퍼런스의 WAR을 가리킨다고 설명합니다. 같은 선수라도 사이트마다 값이 조금씩 다릅니다.

베이스볼 레퍼런스는 WAR을 구하는 단계가 수백 개이고, 그 과정마다 합리적인 사람들끼리도 방법이 갈릴 수 있다고 밝혔습니다. 특히 투수를 실점(RA9) 기준으로 볼지, 수비 영향을 뺀 FIP 기준으로 볼지가 큰 차이를 만듭니다.

베이스볼 레퍼런스는 2013년 팬그래프 등과 논의해 대체 선수 수준을 맞췄고, 그 결과 2013년 메이저리그 전체 WAR이 1,000이 되도록 조정했다고 설명합니다. 사이트끼리 기준을 맞추려는 노력은 있지만 세부 계산은 여전히 다릅니다.

## KBO 누적 WAR로 읽기: 외국인 선수 순위

WAR은 시즌마다 더할 수 있어서 '통산 활약도'를 비교할 때도 씁니다. 2026 골든글러브 1루수 부문을 받은 LG 오스틴 딘(유효표 337표 중 317표)을 두고, 경향신문이 스탯티즈 측정치로 역대 외국인 선수 누적 WAR을 비교했습니다(위키트리 2026-12-11 보도 인용).

| 선수 | 누적 WAR(스탯티즈) | 비고 |
|---|---|---|
| 더스틴 니퍼트(투수) | 33.67 | 투타 통틀어 외국인 1위, 102승 51패 |
| 멜 로하스 주니어(타자) | 31.88 | 외국인 타자 1위, 골든글러브 3회 |
| 제이 데이비스(타자) | 29.04 | 외국인 타자 2위, 통산 979안타 |
| 케이시 켈리(투수) | 25.30 | LG 소속 선수 최고, 6년 73승 46패 |
| 오스틴 딘(타자) | 20.94 | 2023~2026년 4시즌, 골든글러브 3회 |
| 로베르토 페타지니(타자) | 9.76 | LG 타자 2시즌 합산 |

직접 계산해 보면, 오스틴의 4시즌 평균은 20.94 ÷ 4 ≈ **시즌당 5.2**입니다. 로하스와 차이는 31.88 − 20.94 = 10.94이니, 평균 페이스라면 10.94 ÷ 5.2 ≈ **2.1시즌**이 걸립니다. 보도가 "앞으로 2시즌 동안 평균치를 쌓으면 로하스에 도달할 수 있다"고 본 것과 맞는 계산입니다. ==골든글러브는 로하스와 똑같이 3회지만, 누적 WAR로는 아직 약 11 차이가 납니다.== 앞에서 본 것처럼 이 숫자도 스탯티즈 기준이라 다른 사이트 값과 섞으면 안 됩니다.

<div class="calc" id="wr-tool" style="border:1px solid #ddd;border-radius:4px;padding:16px;margin:16px 0;background:#f5f7fb">
<strong>누적 WAR 따라잡기 계산기</strong>
<div style="display:flex;flex-wrap:wrap;gap:6px;margin:10px 0">
<button type="button" data-p="20.94,31.88,5.2" style="padding:6px 12px;font-size:15px;border-radius:16px;border:1px solid #3b5bdb;background:#fff;color:#3b5bdb">오스틴 → 로하스</button>
<button type="button" data-p="20.94,33.67,5.2" style="padding:6px 12px;font-size:15px;border-radius:16px;border:1px solid #3b5bdb;background:#fff;color:#3b5bdb">오스틴 → 니퍼트</button>
<button type="button" data-p="20.94,25.30,5.2" style="padding:6px 12px;font-size:15px;border-radius:16px;border:1px solid #3b5bdb;background:#fff;color:#3b5bdb">오스틴 → 켈리</button>
</div>
<label>현재 누적 <input data-k="now" type="number" step="0.01" value="20.94" style="width:80px;padding:6px;font-size:15px"></label>
<label style="margin-left:6px">목표 <input data-k="goal" type="number" step="0.01" value="31.88" style="width:80px;padding:6px;font-size:15px"></label>
<label style="margin-left:6px">시즌당 <input data-k="per" type="number" step="0.1" value="5.2" style="width:64px;padding:6px;font-size:15px"></label>
<div data-out style="margin-top:12px;line-height:1.7"></div>
</div>
<script>(function(){var b=document.getElementById('wr-tool');if(!b)return;function v(k){return parseFloat(b.querySelector('[data-k="'+k+'"]').value);}function run(){var n=v('now'),g=v('goal'),p=v('per'),o=b.querySelector('[data-out]');if(isNaN(n)||isNaN(g)||isNaN(p)){o.textContent='숫자를 넣어 주세요.';return;}var gap=g-n;if(gap<0.005){o.textContent='이미 목표 이상입니다.';return;}if(!(p>0)){o.textContent='시즌당 WAR은 0보다 커야 합니다.';return;}var s=gap/p,full=Math.ceil(s-1e-9);o.innerHTML='남은 차이 <b>'+gap.toFixed(2)+'</b> ÷ 시즌당 '+p+' = <b>약 '+s.toFixed(1)+'시즌</b><br>시즌 단위로 보면 '+full+'시즌째에 넘어섭니다. 시즌당 1 낮으면 약 '+(p>1?(gap/(p-1)).toFixed(1)+'시즌':'계산 불가')+'.';}b.querySelectorAll('[data-p]').forEach(function(x){x.addEventListener('click',function(){var a=x.getAttribute('data-p').split(',');b.querySelector('[data-k="now"]').value=a[0];b.querySelector('[data-k="goal"]').value=a[1];b.querySelector('[data-k="per"]').value=a[2];run();});});b.querySelectorAll('input').forEach(function(i){i.addEventListener('input',run);});run();})();</script>

시즌당 값은 오스틴의 4시즌 평균(약 5.2)을 기본으로 넣었습니다. 실제 WAR은 해마다 오르내리므로 앞으로의 성적을 예측하는 숫자가 아니라, '이 페이스라면 몇 시즌'을 보는 단순 나눗셈입니다.

## WAR을 읽을 때 주의할 점

베이스볼 레퍼런스는 WAR이 근사치일 수밖에 없다며, 한 시즌 기준으로 두 선수 차이가 1~2승보다 작다면 확실한 차이로 보지 말라고 권합니다. 수비 지표가 들어가면 오차가 더 커진다는 설명도 덧붙였습니다.

이 글에서 권하는 판단 기준은 두 가지입니다. 첫째, ==WAR 차이가 1~2 이내면 비슷한 선수로 본다.== 둘째, ==사이트를 섞어 비교하지 않는다.== 팬그래프 값과 베이스볼 레퍼런스 값을 섞으면 실제보다 차이가 크거나 작게 보일 수 있습니다.

같은 이유로 선수끼리 비교할 때는 한 사이트의 값만 골라 쓰고, 그 사이트의 계산 방식 설명을 한 번 읽어 두면 숫자를 훨씬 정확하게 해석할 수 있습니다.

7가지 야구 지표를 한 표로 비교하려면 [야구 기록 지표 사전](/p/baseball-stats-dictionary/)을 보세요.

## 자주 묻는 질문

**KBO 외국인 선수 중 누적 WAR 1위는 누구인가요?**

스탯티즈 측정치 기준으로 투수 더스틴 니퍼트가 33.67로 투타를 통틀어 1위, 타자는 멜 로하스 주니어가 31.88로 1위입니다(경향신문 인용, 위키트리 2026-12-11 보도).

**WAR은 높을수록 좋은 건가요?**

네. 대체 선수보다 더 많은 승리를 가져왔다는 뜻이라 높을수록 좋습니다. 0은 대체 선수 수준, 마이너스는 대체 선수보다 못했다는 뜻입니다.

**fWAR과 bWAR은 무엇이 다른가요?**

MLB.com에 따르면 fWAR은 팬그래프, bWAR(rWAR)은 베이스볼 레퍼런스가 계산한 WAR입니다. 투수를 FIP로 볼지 실점으로 볼지 등 계산 방식이 달라 값이 다릅니다.

**불펜 투수 WAR 1은 낮은 건가요?**

아닙니다. 팬그래프는 구원 투수가 +1 WAR을 넘으면 훌륭한 수준으로 봅니다. 선발보다 던지는 이닝이 훨씬 적기 때문입니다.

**WAR 2는 어느 정도인가요?**

팬그래프 기준으로 평균적인 풀타임 주전 야수나 선발 투수가 약 2 WAR입니다.

**1승은 몇 점인가요?**

베이스볼 레퍼런스는 대략 10점이 1승에 해당한다고 설명합니다. 다만 리그 득점 환경에 따라 달라집니다.

**같은 성적인데 포지션에 따라 WAR이 다른 이유는요?**

포지션 보정 때문입니다. MLB.com은 유격수가 1루수보다 대체 선수 수준이 낮아, 같은 성적이면 유격수의 WAR이 더 높다고 설명합니다.

**WAR 1 차이는 큰 차이인가요?**

베이스볼 레퍼런스는 한 시즌 차이가 1~2승보다 작으면 확실한 차이로 보지 말라고 권합니다.

## 핵심 요약

- WAR(대체 선수 대비 승리 기여)은 MLB.com 정의에 따라 한 선수가 같은 포지션의 대체 선수보다 팀에 몇 승을 더 가져왔는지를 타격·주루·수비를 합쳐 나타낸 지표입니다.
- 베이스볼 레퍼런스에 따르면 WAR은 득점을 승리로 바꿔 계산하며 대략 10점이 1승에 해당합니다.
- fWAR(팬그래프)과 bWAR(베이스볼 레퍼런스)은 계산 방식이 달라 같은 선수도 값이 다르며, 한 시즌 1~2승 이내 차이는 확실한 차이로 보기 어렵습니다.

## 참고한 자료

- [Wins Above Replacement (WAR)](https://www.mlb.com/glossary/advanced-stats/wins-above-replacement) — MLB.com 용어 사전, 확인일 2026-11-28
- [WAR Explained](https://www.baseball-reference.com/about/war_explained.shtml) — Baseball-Reference.com, 확인일 2026-11-28
- [What is WAR?](https://library.fangraphs.com/misc/war/) — FanGraphs Sabermetrics Library, 확인일 2026-12-21
- [Positional Adjustment](https://library.fangraphs.com/misc/war/positional-adjustment/) — FanGraphs Sabermetrics Library, 확인일 2026-12-21
- [오스틴, 1루수 골든글러브 3회로 로하스와 외국인 최다 타이…WAR는 10 가까이 뒤져](https://www.wikitree.co.kr/articles/1182353) — 위키트리, 2026-12-11 보도(경향신문·스탯티즈 측정치 인용), 확인일 2026-12-21
- 사진 일부: Pixabay (무료 이용 허가 이미지)

정보 기준일: 2026-12-21. WAR 계산 방식은 사이트마다 바뀔 수 있으니 각 사이트의 설명 페이지를 함께 확인하세요.
