# ╔══════════════════════════════════════════════════════╗
# ║  충청북도 날씨 대시보드 — Colab HTML 렌더링 버전     ║
# ╚══════════════════════════════════════════════════════╝
#
# Google Colab 셀에 이 코드 전체를 붙여넣고 실행하세요.
# Chart.js 기반 인터랙티브 대시보드가 셀 출력으로 표시됩니다.

from IPython.display import HTML, display

html_code = """
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<style>
  *{box-sizing:border-box;margin:0;padding:0;font-family:'Noto Sans KR',sans-serif}
  body{background:#0d1b2a;color:#e0e8f0;padding:16px}
  .title{font-size:16px;font-weight:600;margin-bottom:4px}
  .sub{font-size:11px;color:#7a9bbf;margin-bottom:16px}
  .kpi-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:14px}
  .kpi{background:#1b2b3b;border-radius:8px;padding:14px 16px;border-left:3px solid}
  .kpi-label{font-size:11px;color:#7a9bbf;margin-bottom:6px}
  .kpi-val{font-size:22px;font-weight:600}
  .chart-row{display:grid;gap:12px;margin-bottom:12px}
  .row1{grid-template-columns:2fr 1fr}
  .row2{grid-template-columns:1fr 1fr}
  .card{background:#1b2b3b;border-radius:10px;padding:14px 16px}
  .card-title{font-size:11px;color:#7a9bbf;margin-bottom:8px;font-weight:500}
  .legend{display:flex;gap:12px;margin-bottom:6px;font-size:10px;color:#7a9bbf;flex-wrap:wrap}
  .ld{width:10px;height:10px;border-radius:2px;display:inline-block;margin-right:3px;vertical-align:middle}
  .meta{font-size:10px;color:#7a9bbf;text-align:center;margin-top:8px}
</style>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600&display=swap" rel="stylesheet">
</head>
<body>

<p class="title">충청북도 날씨 현황 대시보드</p>
<p class="sub">공공데이터 포털 API 15029361/v1 &nbsp;·&nbsp; 데모 데이터 (2018-07 ~ 2020-03)</p>

<div class="kpi-grid">
  <div class="kpi" style="border-left-color:#00b4d8">
    <div class="kpi-label">🌡 평균 기온</div>
    <div class="kpi-val" style="color:#00b4d8" id="kv1">—</div>
  </div>
  <div class="kpi" style="border-left-color:#f77f00">
    <div class="kpi-label">🔆 최고 기온</div>
    <div class="kpi-val" style="color:#f77f00" id="kv2">—</div>
  </div>
  <div class="kpi" style="border-left-color:#06d6a0">
    <div class="kpi-label">🌧 총 강수량</div>
    <div class="kpi-val" style="color:#06d6a0" id="kv3">—</div>
  </div>
  <div class="kpi" style="border-left-color:#ffd166">
    <div class="kpi-label">💧 평균 습도</div>
    <div class="kpi-val" style="color:#ffd166" id="kv4">—</div>
  </div>
</div>

<div class="chart-row row1">
  <div class="card">
    <div class="card-title">일별 기온 추이</div>
    <div class="legend">
      <span><span class="ld" style="background:#00b4d8"></span>평균기온</span>
      <span><span class="ld" style="background:#f77f00"></span>최고기온</span>
      <span><span class="ld" style="background:#06d6a0"></span>최저기온</span>
    </div>
    <div style="position:relative;height:190px"><canvas id="tempChart"></canvas></div>
  </div>
  <div class="card">
    <div class="card-title">월별 평균 기온</div>
    <div style="position:relative;height:210px"><canvas id="monthChart"></canvas></div>
  </div>
</div>

<div class="chart-row row2">
  <div class="card">
    <div class="card-title">일별 강수량</div>
    <div class="legend"><span><span class="ld" style="background:#06d6a0"></span>강수량 (mm)</span></div>
    <div style="position:relative;height:150px"><canvas id="precipChart"></canvas></div>
  </div>
  <div class="card">
    <div class="card-title">평균 습도 &amp; 풍속</div>
    <div class="legend">
      <span><span class="ld" style="background:#ffd166"></span>습도 (%)</span>
      <span><span class="ld" style="background:#ef476f"></span>풍속 (m/s)</span>
    </div>
    <div style="position:relative;height:150px"><canvas id="humWindChart"></canvas></div>
  </div>
</div>

<p class="meta" id="metaLine"></p>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
(function(){
  // ── 데모 데이터 생성 ──────────────────────────
  const seed=s=>{let x=s;return()=>{x=Math.sin(x)*10000;return x-Math.floor(x);}};
  const rng=seed(42);
  const rand=(a,b)=>a+(b-a)*rng();
  const randn=()=>{let u=0,v=0;while(!u)u=rng();while(!v)v=rng();
    return Math.sqrt(-2*Math.log(u))*Math.cos(2*Math.PI*v);};

  const days=[];
  for(let d=new Date('2018-07-01');d<=new Date('2020-03-31');d.setDate(d.getDate()+1))
    days.push(new Date(d));
  const n=days.length;

  const data=days.map(d=>{
    const mo=d.getMonth()+1;
    const base=12+14*Math.sin((mo-4)*Math.PI/6);
    const avg=+(base+randn()*2).toFixed(1);
    return{
      date:d,avg,
      mx:+(avg+rand(3,7)).toFixed(1),
      mn:+(avg-rand(3,7)).toFixed(1),
      pr:rng()<.2?+(-Math.log(rng())*8).toFixed(1):0,
      wi:+rand(.5,5).toFixed(1),
      hu:+(60+20*Math.sin((mo-7)*Math.PI/6)+randn()*5).toFixed(1)
    };
  });

  // ── KPI ──────────────────────────────────────
  const avg=(arr,k)=>(arr.reduce((s,r)=>s+r[k],0)/arr.length).toFixed(1);
  document.getElementById('kv1').textContent=avg(data,'avg')+' °C';
  document.getElementById('kv2').textContent=Math.max(...data.map(r=>r.mx)).toFixed(1)+' °C';
  document.getElementById('kv3').textContent=
    Math.round(data.reduce((s,r)=>s+r.pr,0)).toLocaleString()+' mm';
  document.getElementById('kv4').textContent=avg(data,'hu')+' %';
  document.getElementById('metaLine').textContent=
    '데이터 기간: 2018-07-01 ~ 2020-03-31  |  총 '+n.toLocaleString()+'건  |  생성: '+
    new Date().toLocaleString('ko-KR');

  // ── 공통 옵션 ─────────────────────────────────
  const gc='rgba(255,255,255,.08)', tc='#7a9bbf';
  const baseScale=(y2)=>({
    x:{ticks:{color:tc,font:{size:9},maxTicksLimit:10,maxRotation:30},grid:{color:gc}},
    y:{ticks:{color:tc,font:{size:9}},grid:{color:gc}},
    ...(y2?{y2:{position:'right',ticks:{color:tc,font:{size:9}},
      grid:{drawOnChartArea:false}}}:{})
  });

  const step=7;
  const sm=data.filter((_,i)=>i%step===0);
  const lbs=sm.map(r=>r.date.toISOString().slice(0,10));

  // ── 기온 시계열 ──────────────────────────────
  new Chart(document.getElementById('tempChart'),{
    type:'line',
    data:{labels:lbs,datasets:[
      {label:'평균기온',data:sm.map(r=>r.avg),borderColor:'#00b4d8',
       borderWidth:1.8,pointRadius:0,tension:.35,fill:false},
      {label:'최고기온',data:sm.map(r=>r.mx),borderColor:'#f77f00',
       borderWidth:1,pointRadius:0,tension:.35,fill:false,borderDash:[4,3]},
      {label:'최저기온',data:sm.map(r=>r.mn),borderColor:'#06d6a0',
       borderWidth:1,pointRadius:0,tension:.35,fill:false,borderDash:[2,3]},
    ]},
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{mode:'index',intersect:false,
        backgroundColor:'#1b2b3b',titleColor:'#e0e8f0',bodyColor:'#7a9bbf'}},
      scales:baseScale()}
  });

  // ── 월별 평균 기온 ────────────────────────────
  const mm={};const mo=[];
  data.forEach(r=>{const k=r.date.toISOString().slice(0,7);
    if(!mm[k]){mm[k]={s:0,c:0};mo.push(k);}mm[k].s+=r.avg;mm[k].c++;});
  const mv=mo.map(k=>(mm[k].s/mm[k].c).toFixed(1));
  const mc=mv.map(v=>+v>=20?'#f77f00':+v>=10?'#06d6a0':'#00b4d8');

  new Chart(document.getElementById('monthChart'),{
    type:'bar',
    data:{labels:mo,datasets:[{data:mv,backgroundColor:mc,borderRadius:3}]},
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{label:c=>c.raw+' °C'},
        backgroundColor:'#1b2b3b',titleColor:'#e0e8f0',bodyColor:'#7a9bbf'}},
      scales:{x:{ticks:{color:tc,font:{size:8},maxRotation:45},grid:{color:gc}},
        y:{ticks:{color:tc,font:{size:9}},grid:{color:gc}}}}
  });

  // ── 강수량 ────────────────────────────────────
  new Chart(document.getElementById('precipChart'),{
    type:'bar',
    data:{labels:lbs,datasets:[{data:sm.map(r=>r.pr),
      backgroundColor:'rgba(6,214,160,.7)',borderWidth:0}]},
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{backgroundColor:'#1b2b3b',
        titleColor:'#e0e8f0',bodyColor:'#7a9bbf'}},
      scales:baseScale()}
  });

  // ── 습도 & 풍속 ───────────────────────────────
  new Chart(document.getElementById('humWindChart'),{
    type:'line',
    data:{labels:lbs,datasets:[
      {label:'습도',data:sm.map(r=>r.hu),borderColor:'#ffd166',
       borderWidth:1.5,pointRadius:0,tension:.35,fill:false,yAxisID:'y'},
      {label:'풍속',data:sm.map(r=>r.wi),borderColor:'#ef476f',
       borderWidth:1.2,pointRadius:0,tension:.35,fill:false,yAxisID:'y2',borderDash:[4,3]},
    ]},
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{mode:'index',intersect:false,
        backgroundColor:'#1b2b3b',titleColor:'#e0e8f0',bodyColor:'#7a9bbf'}},
      scales:baseScale(true)}
  });
})();
</script>
</body>
</html>
"""

display(HTML(html_code))
