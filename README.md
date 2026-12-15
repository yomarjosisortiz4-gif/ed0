<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Campo de soluciones</title>
<meta name="claude:search" content="Solucionador de ecuaciones diferenciales en español que funciona sin inteligencia artificial y sin conexión a servicios externos. Escribes la ecuación y obtienes la solución paso a paso y su gráfica con campo de pendientes. Lee ecuaciones desde una foto con un lector de texto del navegador. Resuelve lineales de primer y segundo orden con coeficientes constantes y separables sencillas. Incluye un formulario de EDO y a Euler, un asistente que explica cada paso.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef4f3;--card:#fff;--ink:#14213d;--soft:#56657f;--grid:#d5e3e2;--field:#4f8f95;--curve:#c2185b;--acc:#1d4ed8;--on:#fff;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1a2a;--card:#17253a;--ink:#e6eefb;--soft:#9fb0c9;--grid:#2a3b54;--field:#6fb3b8;--curve:#ff6b9d;--acc:#8ab0ff;--on:#0f1a2a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1a2a;--card:#17253a;--ink:#e6eefb;--soft:#9fb0c9;--grid:#2a3b54;--field:#6fb3b8;--curve:#ff6b9d;--acc:#8ab0ff;--on:#0f1a2a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.55 "Source Sans 3",system-ui,sans-serif}
.wrap{max-width:1120px;margin:auto;padding:16px}
h1,h2,h3{font-family:"Bricolage Grotesque",system-ui,sans-serif;line-height:1.15;margin:0}
h1{font-size:1.7rem;margin-right:auto}h2{font-size:1.25rem}h3{font-size:1.05rem}
claude-header{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
button,input,select{font:inherit;color:inherit}
button{border:1.5px solid var(--grid);background:var(--card);border-radius:8px;padding:7px 14px;cursor:pointer}
button.main,button[aria-pressed="true"]{background:var(--acc);border-color:var(--acc);color:var(--on);font-weight:600}
button:disabled{opacity:.5}
:focus-visible{outline:3px solid var(--curve);outline-offset:2px}
input,select{background:var(--bg);border:1.5px solid var(--grid);border-radius:8px;padding:8px 10px;min-width:0;width:100%}
.layout{display:grid;gap:16px;margin-top:16px;grid-template-areas:"f" "g" "s";grid-template-columns:minmax(0,1fr)}
@media(min-width:860px){.layout{grid-template-areas:"f g" "s g";grid-template-columns:minmax(0,1fr) minmax(0,1fr);grid-template-rows:auto 1fr}.graph{position:sticky;top:12px;align-self:start}}
.box{background:var(--card);border-radius:14px;padding:16px}
.form{grid-area:f}.graph{grid-area:g}.steps{grid-area:s}
.eq{display:flex;align-items:center;gap:10px;margin:10px 0}
.eq b{font:800 1.6rem "Bricolage Grotesque",serif;white-space:nowrap}
.eq input{font-size:1.25rem}
.row{display:flex;gap:8px;margin:8px 0;flex-wrap:wrap}
.row label{flex:1;min-width:80px;font-size:.9rem;color:var(--soft)}
small{color:var(--soft)}
.m p{line-height:1.45}
#drop{border:2px dashed var(--grid);border-radius:12px;padding:14px;text-align:center;cursor:pointer;display:block;margin:8px 0}
#drop.on,#drop:hover{border-color:var(--acc)}
#drop span{display:block;color:var(--soft);font-size:.92rem}
#pimg{max-width:100%;max-height:220px;border-radius:8px;display:block;margin:8px auto 0}
.foto h3{margin-top:4px}
hr{border:0;border-top:1.5px solid var(--grid);margin:14px 0}
li button{font-size:.85rem;padding:3px 10px}
@media(max-width:480px){h1{font-size:1.4rem}canvas{height:340px}#fab{font-size:.95rem}}
canvas{width:100%;height:420px;display:block;border-radius:8px;touch-action:manipulation;cursor:crosshair}
ol{list-style:none;padding:0;margin:0}
li{border-left:3px solid var(--field);padding:2px 0 2px 14px;margin:16px 0}
li p{white-space:pre-line;margin:6px 0;overflow-x:auto}
li.fin{border-color:var(--curve)}
mjx-container[display="true"]{overflow-x:auto;overflow-y:hidden;max-width:100%}
details{background:var(--card);border-radius:12px;padding:12px 16px;margin:10px 0}
summary{cursor:pointer;font:600 1.1rem "Bricolage Grotesque",sans-serif}
#formulas{margin-top:16px}
[hidden]{display:none!important}
.wrap{padding-bottom:96px}
.av{display:block;width:44px;height:44px;flex:none;border-radius:50%;background:#fff url(data:image/jpeg;base64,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) center/cover;border:2px solid var(--acc)}
#fab{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));display:flex;align-items:center;gap:8px;padding:6px 16px 6px 6px;border-radius:40px;box-shadow:0 6px 20px #0004;font-weight:600;z-index:20}
#chat{position:fixed;right:12px;bottom:calc(12px + env(safe-area-inset-bottom,0px));width:min(400px,calc(100% - 24px));height:min(600px,calc(100% - 24px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px)));display:flex;flex-direction:column;background:var(--card);border:1.5px solid var(--grid);border-radius:16px;box-shadow:0 10px 40px #0006;z-index:30}
#chat .row{padding:0 12px;flex-wrap:nowrap;align-items:center}
#msgs{flex:1;overflow-y:auto;padding:0 12px}
.m{display:flex;gap:8px;align-items:flex-start;margin:10px 0}
.m p{margin:0;padding:8px 12px;border-radius:12px;background:var(--bg);white-space:pre-wrap;overflow-x:auto;min-width:0}
.m.yo{justify-content:flex-end}.m.yo p{background:var(--acc);color:var(--on)}
.m .av{width:34px;height:34px}
.pensando .av{animation:bote .7s infinite alternate}@keyframes bote{to{transform:translateY(-5px)}}
@media(prefers-reduced-motion:reduce){.pensando .av{animation:none}}
#sug{display:flex;gap:6px;overflow-x:auto;padding:4px 12px;flex:none}
#sug button,#keys button{white-space:nowrap;font-size:.9rem;padding:4px 10px}
#pv{overflow-x:auto;min-height:1.6em}
</style>
</head>
<body>
<div class="wrap">
<claude-header>
<h1>Campo de soluciones</h1>
<button id="tr" aria-pressed="true">Resolver</button>
<button id="tf" aria-pressed="false">Fórmulas</button>
</claude-header>

<main id="resolver" class="layout">
<section class="box form">
<h2>Escribe tu ecuación</h2>
<div class="foto">
<h3>Resolver desde una foto</h3>
<label id="drop" for="pfile" tabindex="0"><b>Sube o toma una foto del ejercicio</b><span>Funciona mejor con texto impreso o escrito en computadora. También puedes arrastrarla o pegarla (Ctrl+V)</span><img id="pimg" alt="Foto del ejercicio" hidden></label>
<input type="file" id="pfile" accept="image/*" hidden>
<div class="row"><button class="main" id="pgo" disabled>Leer la foto</button><button id="pquita" hidden>Quitar foto</button></div>
</div>
<hr>
<h3>O escribe la ecuación</h3>
<div class="row"><select id="ord" aria-label="Orden"><option value="1">Primer orden</option><option value="2">Segundo orden</option></select></div>
<div class="eq"><b id="lhs">y′ =</b><input id="f" value="x - y" placeholder="Ej.: x - y   o   y'' + 3y' + 2y = 0" aria-label="Lado derecho de la ecuación" autocapitalize="off" spellcheck="false"></div>
<div id="pv" aria-label="Así se interpreta tu ecuación"></div><div class="row" id="keys"></div>
<div class="row">
<label>x₀<input id="x0" type="number" step="any" value="0"></label>
<label>y(x₀)<input id="y0" type="number" step="any" value="1"></label>
<label id="lv" hidden>y′(x₀)<input id="v0" type="number" step="any" value="0"></label>
</div>
<input id="met" hidden>
<div class="row"><button class="main" id="go">Resolver paso a paso</button></div>
<div class="row" id="ejs"><small>Ejemplos:</small></div>
</section>

<section class="box graph">
<h2>Gráfica</h2>
<div class="row"><label>x mínimo<input id="a" type="number" value="-5"></label><label>x máximo<input id="b" type="number" value="5"></label></div>
<div class="row"><button id="zi">Acercar</button><button id="zo">Alejar</button></div>
<canvas id="cv" role="img" aria-label="Gráfica de la solución"></canvas>
<small id="nota"></small>
</section>

<section class="box steps" aria-live="polite">
<h2>Paso a paso</h2>
<p id="estado">Pulsa «Resolver paso a paso» para ver el desarrollo completo. La gráfica se actualiza mientras escribes.</p>
<button id="vf" hidden>Ver fórmulas de este tema</button>
<ol id="pasos"></ol>
</section>
</main>

<main id="formulas" hidden></main>
</div>
<button id="fab" aria-label="Preguntarle a Euler"><span class="av"></span>Pregúntale a Euler</button>
<aside id="chat" hidden aria-label="Euler, tu tutor de ecuaciones">
<div class="row"><span class="av"></span><h3 style="flex:1">Euler</h3><button id="nuevo">Borrar</button><button id="cx" aria-label="Cerrar">✕</button></div>
<div id="msgs" aria-live="polite"></div>
<div id="sug"></div>
<div class="row"><input id="txt" placeholder="Escribe tu duda…" aria-label="Tu duda"><button class="main" id="env">Enviar</button></div>
</aside>

<script>
window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']],packages:{'[-]':['autoload','require']}},svg:{fontCache:'global'},options:{enableMenu:false}};
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/math.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg.js"></script>
<script>
const $=id=>document.getElementById(id);
let cola=Promise.resolve();
function tex(el){if(window.MathJax&&MathJax.startup)cola=cola.then(()=>MathJax.startup.promise).then(()=>MathJax.typesetPromise([el])).catch(()=>{})}

/* id, título, cuándo se usa, LaTeX, ejemplo [orden, f, x0, y0, y'0] */
const F=[
['separable','Variables separables','Cuando puedes dejar todo lo de y a un lado y lo de x al otro.',String.raw`\[\frac{dy}{dx}=g(x)\,h(y)\;\Rightarrow\;\int\frac{dy}{h(y)}=\int g(x)\,dx+C\]`,[1,'x*y',0,1]],
['lineal','Lineales de primer orden','Forma y′ + P(x)y = Q(x).',String.raw`\[\mu(x)=e^{\int P(x)\,dx}\]\[y=\frac{1}{\mu(x)}\left(\int\mu(x)\,Q(x)\,dx+C\right)\]`,[1,'x - y',0,1]],
['homogenea','Homogéneas','Cuando y′ depende solo de y/x.',String.raw`\[y=ux,\quad y'=u+xu'\]\[\int\frac{du}{F(u)-u}=\ln|x|+C\]`,[1,'(x+y)/x',1,1]],
['exacta','Exactas y factor integrante','Forma M dx + N dy = 0.',String.raw`\[\text{Exacta si }\frac{\partial M}{\partial y}=\frac{\partial N}{\partial x}\]\[F=\int M\,dx+g(y)=C,\quad \frac{\partial F}{\partial y}=N\]\[\mu(x)=e^{\int\frac{M_y-N_x}{N}dx}\qquad\mu(y)=e^{\int\frac{N_x-M_y}{M}dy}\]`,[1,'-(2*x*y)/(x^2+1)',0,2]],
['bernoulli','Bernoulli','Forma y′ + P(x)y = Q(x)yⁿ, con n distinto de 0 y 1.',String.raw`\[v=y^{1-n}\]\[v'+(1-n)P(x)\,v=(1-n)\,Q(x)\]`,[1,'y - y^2',0,0.2]],
['segundo','Segundo orden homogéneas','Coeficientes constantes: ay″ + by′ + cy = 0.',String.raw`\[ar^2+br+c=0\]\[r_1\ne r_2:\;y=C_1e^{r_1x}+C_2e^{r_2x}\]\[r_1=r_2=r:\;y=(C_1+C_2x)e^{rx}\]\[r=\alpha\pm i\beta:\;y=e^{\alpha x}(C_1\cos\beta x+C_2\sin\beta x)\]`,[2,"-2*y' - 5*y",0,1,0]],
['indeterminados','Coeficientes indeterminados','No homogéneas con g(x) polinomio, exponencial, seno o coseno. Si la propuesta repite la solución homogénea, multiplica por x.',String.raw`\[y=y_h+y_p\]\[g=P_n(x)\Rightarrow y_p=A_nx^n+\dots+A_0\]\[g=ke^{ax}\Rightarrow y_p=Ae^{ax}\]\[g=k\sin bx\text{ o }k\cos bx\Rightarrow y_p=A\cos bx+B\sin bx\]`,[2,"3*y' - 2*y + e^(3x)",0,1,0]],
['variacion','Variación de parámetros','Para y″ + p y′ + q y = g(x), con y₁, y₂ soluciones homogéneas.',String.raw`\[W=y_1y_2'-y_2y_1'\]\[y_p=-y_1\int\frac{y_2\,g}{W}dx+y_2\int\frac{y_1\,g}{W}dx\]`,[2,'-y + 1/cos(x)',0,1,0]],
['euler','Cauchy-Euler','Forma ax²y″ + bxy′ + cy = 0.',String.raw`\[y=x^m\Rightarrow am(m-1)+bm+c=0\]\[m_1\ne m_2:\;y=C_1x^{m_1}+C_2x^{m_2}\]\[m_1=m_2:\;y=(C_1+C_2\ln x)\,x^{m}\]\[m=\alpha\pm i\beta:\;y=x^{\alpha}\big(C_1\cos(\beta\ln x)+C_2\sin(\beta\ln x)\big)\]`,[2,"(2*x*y' - 2*y)/x^2",1,1,0]],
['laplace','Transformada de Laplace','Útil con condiciones iniciales en x = 0.',String.raw`\[\mathcal L\{y'\}=sY-y(0)\qquad\mathcal L\{y''\}=s^2Y-s\,y(0)-y'(0)\]\[\mathcal L\{1\}=\tfrac1s\quad\mathcal L\{t^n\}=\tfrac{n!}{s^{n+1}}\quad\mathcal L\{e^{at}\}=\tfrac1{s-a}\]\[\mathcal L\{\sin bt\}=\tfrac{b}{s^2+b^2}\quad\mathcal L\{\cos bt\}=\tfrac{s}{s^2+b^2}\]\[\mathcal L\{e^{at}f(t)\}=F(s-a)\]`,[2,'-4*y',0,1,2]],
['integrales','Integrales que más usarás','Para resolver los pasos de integración.',String.raw`\[\int x^n dx=\frac{x^{n+1}}{n+1}+C\;(n\ne-1)\qquad\int\frac{dx}{x}=\ln|x|+C\]\[\int e^{ax}dx=\frac{e^{ax}}{a}+C\qquad\int\frac{dx}{1+x^2}=\arctan x+C\]\[\int\sin x\,dx=-\cos x+C\qquad\int\cos x\,dx=\sin x+C\]\[\int u\,dv=uv-\int v\,du\]`]
];

function carga(e){$('ord').value=e[0];$('f').value=e[1];$('x0').value=e[2];$('y0').value=e[3];$('v0').value=e[4]||0;$('met').value='';orden();dibuja()}
F.forEach(([id,t,d,l,e])=>{
 const n=document.createElement('details');n.id='d-'+id;
 const s=document.createElement('summary');s.textContent=t;
 const p=document.createElement('p');p.textContent=d;
 const m=document.createElement('div');m.textContent=l;n.append(s,p,m);
 if(e){const b=document.createElement('button');b.textContent='Probar un ejemplo';b.onclick=()=>{carga(e);if(id==='laplace')$('met').value='Laplace';ve('resolver')};n.append(b)}
 $('formulas').append(n)});
tex($('formulas'));
[[0,'Separable'],[1,'Lineal'],[4,'Bernoulli'],[5,'2.º orden'],[8,'Cauchy-Euler'],[9,'Laplace']].forEach(([i,t])=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{carga(F[i][4]);if(F[i][0]==='laplace')$('met').value='Laplace'};$('ejs').append(b)});

function ve(v,sin){const f=v==='formulas';$('formulas').hidden=!f;$('resolver').hidden=f;$('tf').setAttribute('aria-pressed',f);$('tr').setAttribute('aria-pressed',!f);if(!sin)location.hash=v;if(!f)dibuja()}
$('tr').onclick=()=>ve('resolver');$('tf').onclick=()=>ve('formulas');
addEventListener('hashchange',()=>ve(location.hash==='#formulas'?'formulas':'resolver',1));

function orden(){const d=$('ord').value==='2';$('lhs').textContent=d?'y″ =':'y′ =';$('lv').hidden=!d}
function limpia(t){return t.toLowerCase().replace(/^\s*(?:(?:resolver|resuelve|resuelva|halla|hallar|encuentra|ejercicio|ecuaci[oó]n|problema|diferencial|la|el|siguiente)\s*[:.\-]?\s*)+/,'').replace(/[’′‘´`ʼ]/g,"'").replace(/″|"/g,"''").replace(/[−–—]/g,'-').replace(/[×·]/g,'*').replace(/÷/g,'/').replace(/²/g,'^2').replace(/³/g,'^3').replace(/[{\[]/g,'(').replace(/[}\]]/g,')')
 .replace(/d\s*(?:\^\s*2|2)\s*y\s*\/\s*d\s*x\s*(?:\^\s*2|2)/g,"y''").replace(/d\s*y\s*\/\s*d\s*x/g,"y'").replace(/y\s*\(\s*x\s*\)/g,'y')
 .replace(/y\s*'\s*'/g,' a ').replace(/y\s*'/g,' v ').replace(/xy/g,'x*y').replace(/yx/g,'y*x')
 .replace(/arc ?(sen|sin)/g,'asin').replace(/arc ?cos/g,'acos').replace(/arc ?(tan|tg)/g,'atan').replace(/sen/g,'sin').replace(/tg/g,'tan').replace(/ln/g,'log')}
function norm(){return limpia($('f').value)}
function mdn(s){
 if(/\b[va]\b/.test(s))return null;
 const t=s.replace(/\s+/g,'');let m=t.match(/^(.*?)\*?dx([+-].*?)\*?dy=0$/),M,N;
 if(m){M=m[1];N=m[2]}else{m=t.match(/^(.*?)\*?dy([+-].*?)\*?dx=0$/);if(!m)return null;N=m[1];M=m[2]}
 const fix=e=>{e=e.replace(/^\+/,'');if(e===''||e==='+')return'1';if(e==='-')return'-1';return e};
 return{M:fix(M),N:fix(N)};
}
function compila(){
 const raw=$('f').value,s=norm(),eq=raw.includes('=');
 const D=mdn(s);
 if(D){
  $('lhs').hidden=true;
  const cm=math.compile(D.M),cn=math.compile(D.N);
  const MN=(x,y)=>{const a=cm.evaluate({x,y}),b=cn.evaluate({x,y});if(typeof a!=='number'||typeof b!=='number')throw Error('no pude evaluar M y N.');return[a,b]};
  const t0=MN(1.234,.567);if(!Number.isFinite(t0[0])||!Number.isFinite(t0[1]))throw Error('no pude evaluar M y N.');
  if($('ord').value!=='1'){$('ord').value='1';orden()}
  const g=(x,y)=>{const q=MN(x,y);return-q[0]/q[1]};g.mn=MN;g.md=D;return g;
 }
 $('lhs').hidden=eq;
 if(eq){
  const p=s.split('=');if(p.length!==2||!p[0].trim()||!p[1].trim())throw Error('escribe la ecuación con un solo signo =.');
  if(!/\b[va]\b/.test(s))throw Error('no veo la derivada y′ o y″ en la ecuación.');
  const cl=math.compile(p[0]),cr=math.compile(p[1]),n=/\ba\b/.test(s)?2:1;
  const F=(x,y,v,a)=>{const sc={x,y,v,a},r=cl.evaluate(sc)-cr.evaluate(sc);return typeof r==='number'?r:NaN};
  const t0=F(1.234,.567,.89,.45);if(!Number.isFinite(t0))throw Error('no pude evaluar la ecuación.');
  if($('ord').value!==String(n)){$('ord').value=String(n);orden()}
  const d=n===2?F(1.234,.567,.89,1)-F(1.234,.567,.89,0):F(1.234,.567,1,0)-F(1.234,.567,0,0);
  if(!(Math.abs(d)>1e-9))throw Error('no puedo despejar la derivada de mayor orden.');
  return n===2?(x,y,v)=>-F(x,y,v,0)/(F(x,y,v,1)-F(x,y,v,0)):(x,y)=>-F(x,y,0,0)/(F(x,y,1,0)-F(x,y,0,0));
 }
 if(/\ba\b/.test(s))throw Error('para usar y″ escribe la ecuación completa con =.');
 if($('ord').value==='1'&&/\bv\b/.test(s))throw Error('En primer orden no uses y’ a la derecha.');
 const c=math.compile(s);c.evaluate({x:1.234,y:.567,v:.89});
 return(x,y,v)=>{const r=c.evaluate({x,y,v});return typeof r==='number'?r:NaN}}

const cv=$('cv');let M;
const paso=r=>{const p=10**Math.floor(Math.log10(r/6));return[1,2,5,10].map(k=>k*p).find(k=>r/k<=8)};
function dibuja(){
 const w=cv.clientWidth,h=cv.clientHeight;if(!w)return;
 const r=devicePixelRatio||1;cv.width=w*r;cv.height=h*r;const g=cv.getContext('2d');g.scale(r,r);
 const css=n=>getComputedStyle(document.documentElement).getPropertyValue(n).trim();
 let f;try{f=compila();previa();$('nota').textContent=''}catch(e){$('nota').textContent='Revisa la ecuación: '+e.message;return}
 const n=+$('ord').value,a=+$('a').value,b=+$('b').value,x0=+$('x0').value,y0=+$('y0').value;
 if(!(b>a)){$('nota').textContent='x máximo debe ser mayor que x mínimo.';return}
 const D=(x,s)=>n===1?[f(x,s[0])]:[s[1],f(x,s[0],s[1])],sum=(s,k,c)=>s.map((v,i)=>v+c*k[i]);
 const lado=fin=>{let x=x0,s=n===1?[y0]:[y0,+$('v0').value];const H=(fin-x0)/900,p=[[x,y0]];if(!H)return p;
  for(let i=0;i<900;i++){const k1=D(x,s),k2=D(x+H/2,sum(s,k1,H/2)),k3=D(x+H/2,sum(s,k2,H/2)),k4=D(x+H,sum(s,k3,H));
   const t=s.map((v,j)=>v+H/6*(k1[j]+2*k2[j]+2*k3[j]+k4[j]));
   if(!t.every(Number.isFinite)||Math.abs(t[0])>1e5||Math.abs(t[0]-s[0])>50)break;s=t;x+=H;p.push([x,s[0]])}
  return p};
 const pts=[...lado(a).reverse(),...lado(b)].filter(p=>p[0]>=a&&p[0]<=b);
 const ys=pts.map(p=>p[1]).filter(y=>Math.abs(y-y0)<=30).concat(y0);
 let lo=Math.min(...ys),hi=Math.max(...ys);const m=Math.max((hi-lo)*.2,2);lo-=m;hi+=m;
 const X=x=>(x-a)/(b-a)*w,Y=y=>h-(y-lo)/(hi-lo)*h;M={a,b,lo,hi,w,h};
 const linea=(x1,y1,x2,y2,c,t)=>{g.strokeStyle=c;g.lineWidth=t;g.beginPath();g.moveTo(x1,y1);g.lineTo(x2,y2);g.stroke()};
 g.font='12px sans-serif';
 for(let s=paso(b-a),x=Math.ceil(a/s)*s;x<=b;x+=s){linea(X(x),0,X(x),h,css('--grid'),1);g.fillStyle=css('--soft');g.fillText(+x.toFixed(6),X(x)+3,h-4)}
 for(let s=paso(hi-lo),y=Math.ceil(lo/s)*s;y<=hi;y+=s){linea(0,Y(y),w,Y(y),css('--grid'),1);g.fillStyle=css('--soft');g.fillText(+y.toFixed(6),3,Y(y)-3)}
 linea(X(0),0,X(0),h,css('--soft'),1.5);linea(0,Y(0),w,Y(0),css('--soft'),1.5);
 if(n===1)for(let i=.5;i<20;i++)for(let j=.5;j<18;j++){const x=a+(b-a)*i/20,y=lo+(hi-lo)*j/18,q=f(x,y);if(!Number.isFinite(q))continue;
  const dx=w/(b-a),dy=-q*h/(hi-lo),L=Math.hypot(dx,dy),u=dx/L*6,v=dy/L*6;linea(X(x)-u,Y(y)-v,X(x)+u,Y(y)+v,css('--field'),1.3)}
 g.strokeStyle=css('--curve');g.lineWidth=3;g.beginPath();pts.forEach((p,i)=>g[i?'lineTo':'moveTo'](X(p[0]),Y(p[1])));g.stroke();
 g.fillStyle=css('--curve');g.beginPath();g.arc(X(x0),Y(y0),5,0,7);g.fill();
 $('nota').textContent=n===1?'Las rayas son el campo de pendientes. Toca la gráfica para elegir otra condición inicial.':'La curva es la solución con tus condiciones iniciales.'}
cv.onclick=e=>{if($('ord').value!=='1'||!M)return;const r=cv.getBoundingClientRect();
 $('x0').value=(M.a+(e.clientX-r.left)/M.w*(M.b-M.a)).toFixed(2);$('y0').value=(M.hi-(e.clientY-r.top)/M.h*(M.hi-M.lo)).toFixed(2);dibuja();
 $('nota').textContent='Nueva condición inicial. Pulsa «Resolver paso a paso» para actualizar el desarrollo.'};
let raf=0;const luego=()=>{cancelAnimationFrame(raf);raf=requestAnimationFrame(dibuja)};
['f','x0','y0','v0','a','b'].forEach(i=>$(i).oninput=luego);
$('f').onkeydown=e=>{if(e.key==='Enter'&&!e.isComposing){e.preventDefault();$('go').click()}};
$('ord').onchange=()=>{orden();dibuja()};
new ResizeObserver(dibuja).observe(cv);
new MutationObserver(dibuja).observe(document.documentElement,{attributes:true,attributeFilter:['data-theme']});
matchMedia('(prefers-color-scheme: dark)').addEventListener('change',dibuja);

/* ===== Solucionador sin IA ===== */
const m_=s=>'\\('+s+'\\)',M_=s=>'\\['+s+'\\]';
function nf(v){
 if(Math.abs(v)<1e-12)return '0';
 const s=v<0?'-':'',a=Math.abs(v);
 for(let d=1;d<=24;d++){const n=Math.round(a*d);if(n>0&&Math.abs(a*d-n)<1e-9)return d===1?s+n:s+'\\frac{'+n+'}{'+d+'}'}
 return s+(+a.toPrecision(5));
}
const pr=v=>v<0?'('+nf(v)+')':nf(v);
const esExacto=v=>{for(let d=1;d<=24;d++){const n=Math.round(Math.abs(v)*d);if(Math.abs(Math.abs(v)*d-n)<1e-9)return true}return Math.abs(v)<1e-12};
function suma(parts){
 let out='';
 for(const [c,t] of parts){
  if(Math.abs(c)<1e-10)continue;
  const a=Math.abs(c),neg=c<0;
  const body=t===''?nf(a):(Math.abs(a-1)<1e-10?t:nf(a)+t);
  out+=(out===''?(neg?'-':''):(neg?'-':'+'))+body;
 }
 return out||'0';
}
function T(o){
 let t='';
 if(o.s>0)t+=o.s===1?'x':'x^{'+o.s+'}';
 if(o.k)t+='e^{'+(Math.abs(o.k-1)<1e-10?'':Math.abs(o.k+1)<1e-10?'-':nf(o.k))+'x}';
 if(o.tr)t+=(o.tr==='c'?'\\cos':'\\sin')+(Math.abs(o.w-1)<1e-10?' x':'('+nf(o.w)+'x)');
 return t;
}
const jpow=(n,x)=>[n===0?1:x**n,n===0?0:n*x**(n-1),n<2?0:n*(n-1)*x**(n-2)];
const jmul=(u,v)=>[u[0]*v[0],u[1]*v[0]+u[0]*v[1],u[2]*v[0]+2*u[1]*v[1]+u[0]*v[2]];
const jexp=(k,x)=>{const e=Math.exp(k*x);return[e,k*e,k*k*e]};
const jcos=(w,x)=>[Math.cos(w*x),-w*Math.sin(w*x),-w*w*Math.cos(w*x)];
const jsin=(w,x)=>[Math.sin(w*x),w*Math.cos(w*x),-w*w*Math.sin(w*x)];
function jet(o,x){
 let j=jpow(o.s||0,x);
 if(o.k)j=jmul(j,jexp(o.k,x));
 if(o.tr)j=jmul(j,o.tr==='c'?jcos(o.w,x):jsin(o.w,x));
 return j;
}
function gauss(A){
 const n=A.length;
 for(let i=0;i<n;i++){
  let p=i;for(let r=i+1;r<n;r++)if(Math.abs(A[r][i])>Math.abs(A[p][i]))p=r;
  [A[i],A[p]]=[A[p],A[i]];
  if(Math.abs(A[i][i])<1e-12)return null;
  for(let r=0;r<n;r++)if(r!==i){const f=A[r][i]/A[i][i];for(let c=i;c<=n;c++)A[r][c]-=f*A[i][c]}
 }
 return A.map((r,i)=>r[n]/r[i]);
}
function lstsq(fns,xs,ys){
 const n=fns.length,A=Array.from({length:n},()=>Array(n+1).fill(0));
 xs.forEach((x,i)=>{const row=fns.map(f=>f(x));for(let a=0;a<n;a++){for(let b=0;b<n;b++)A[a][b]+=row[a]*row[b];A[a][n]+=row[a]*ys[i]}});
 return gauss(A);
}
function polyFit(g,xs,maxd){
 const v=xs.map(g);if(v.some(t=>!Number.isFinite(t)))return null;
 const tol=1e-7*(1+Math.max(...v.map(Math.abs)));
 for(let d=0;d<=maxd;d++){
  const c=lstsq(Array.from({length:d+1},(_,j)=>x=>x**j),xs,v);
  if(c&&xs.every((x,i)=>Math.abs(c.reduce((s,a,j)=>s+a*x**j,0)-v[i])<tol))return c.map(a=>Math.abs(a)<1e-10?0:a);
 }
 return null;
}
function ajustaG(g,xs){
 const v=xs.map(g);if(v.some(t=>!Number.isFinite(t)))return null;
 const M=Math.max(...v.map(Math.abs)),tol=1e-7*(1+M);
 if(M<1e-9)return{tipo:'cero'};
 const pc=polyFit(g,xs,3);
 if(pc)return{tipo:'poly',c:pc};
 const x1=.3,x2=.9,g1=g(x1),g2=g(x2);
 if(g1*g2>0){
  const k=Math.log(g2/g1)/(x2-x1),A=g1/Math.exp(k*x1);
  if(xs.every((x,i)=>Math.abs(A*Math.exp(k*x)-v[i])<tol))return{tipo:'exp',A,k:Math.abs(k)<1e-10?0:k};
 }
 const h=.25;
 for(const x of xs){
  const gx=g(x);if(Math.abs(gx)<1e-2)continue;
  const cc=(g(x-h)+g(x+h))/(2*gx);
  if(Math.abs(cc)<=1){
   const w=Math.acos(cc)/h;
   if(w>1e-6){
    const c=lstsq([t=>Math.cos(w*t),t=>Math.sin(w*t)],xs,v);
    if(c&&xs.every((t,i)=>Math.abs(c[0]*Math.cos(w*t)+c[1]*Math.sin(w*t)-v[i])<tol))return{tipo:'trig',A:c[0],B:c[1],w};
   }
  }
  break;
 }
 return null;
}
function gTex(d){
 if(d.tipo==='cero')return '0';
 if(d.tipo==='poly')return suma(d.c.map((c,j)=>[c,T({s:j})]).reverse());
 if(d.tipo==='exp')return suma([[d.A,T({k:d.k})]]);
 return suma([[d.A,T({tr:'c',w:d.w})],[d.B,T({tr:'s',w:d.w})]]);
}

const KB_COMUN={
 car:'La ecuación característica sale de probar '+m_('y=e^{rx}')+' en la ecuación homogénea. Cada derivada aporta un factor '+m_('r')+', y '+m_('e^{rx}')+' nunca vale 0, así que queda un polinomio en '+m_('r')+'. Sus raíces dicen qué funciones forman la solución.',
 ci:'La solución general trae constantes libres ('+m_('C_1')+' y '+m_('C_2')+'). Las condiciones iniciales fijan una sola curva: se evalúa la solución (y su derivada) en el punto inicial, se igualan a los valores dados y se resuelve el sistema para las constantes.',
 cpx:'Si las raíces son complejas, '+m_('r=\\alpha\\pm i\\beta')+', la fórmula de Euler convierte '+m_('e^{i\\beta x}')+' en senos y cosenos. Por eso la solución oscila con frecuencia '+m_('\\beta')+' y la parte real '+m_('\\alpha')+' decide si la amplitud crece, decae o se mantiene.',
 dob:'Con una raíz doble solo se obtiene una solución, '+m_('e^{rx}')+'. La segunda se completa multiplicando por '+m_('x')+', y así las dos son independientes.',
 part:'La solución particular se busca con la misma forma que el lado derecho '+m_('g(x)')+', con coeficientes por determinar. Si esa forma ya es solución de la homogénea (resonancia), se multiplica por '+m_('x')+' tantas veces como haga falta.',
 euler:'Soy Euler, pero en este modo no uso inteligencia artificial: te explico cada paso con textos preparados. Prueba con las preguntas de abajo o escribe una palabra como «raíces», «condiciones», «particular» o «gráfica».'
};

/* ===== ecuaciones exactas M dx + N dy = 0 (M y N polinomios) ===== */
function lstsqRows(rows,ys){const n=rows[0].length,A=Array.from({length:n},()=>Array(n+1).fill(0));rows.forEach((row,i)=>{for(let a=0;a<n;a++){for(let b=0;b<n;b++)A[a][b]+=row[a]*row[b];A[a][n]+=row[a]*ys[i]}});return gauss(A)}
function polyFit2(g,maxd){
 const pts=[-1.4,-.9,-.4,.2,.7,1.2,1.7],X=[],V=[];
 for(const x of pts)for(const y of pts){const v=g(x,y);if(!Number.isFinite(v))return null;X.push([x,y]);V.push(v)}
 const tol=1e-7*(1+Math.max(...V.map(Math.abs)));
 for(let d=0;d<=maxd;d++){
  const mons=[];for(let t=0;t<=d;t++)for(let i=0;i<=t;i++)mons.push([i,t-i]);
  const rows=X.map(([x,y])=>mons.map(([i,j])=>x**i*y**j)),c=lstsqRows(rows,V);
  if(c&&rows.every((r,k)=>Math.abs(r.reduce((s,a,m)=>s+a*c[m],0)-V[k])<tol))
   return mons.map(([i,j],m)=>[i,j,Math.round(c[m]*1e8)/1e8]).filter(t=>Math.abs(t[2])>1e-9);
 }
 return null;
}
const pdY=P=>P.filter(t=>t[1]>0).map(([i,j,c])=>[i,j-1,c*j]);
const pdX=P=>P.filter(t=>t[0]>0).map(([i,j,c])=>[i-1,j,c*i]);
const pintX=P=>P.map(([i,j,c])=>[i+1,j,c/(i+1)]);
const pintY=P=>P.map(([i,j,c])=>[i,j+1,c/(j+1)]);
const pneg=P=>P.map(([i,j,c])=>[i,j,-c]);
function pmerge(...Ps){const m=new Map();for(const P of Ps)for(const [i,j,c] of P){const k=i+','+j;m.set(k,(m.get(k)||0)+c)}return[...m].map(([k,c])=>{const [i,j]=k.split(',').map(Number);return[i,j,c]}).filter(t=>Math.abs(t[2])>1e-9)}
const pev=(P,x,y)=>P.reduce((s,[i,j,c])=>s+c*x**i*y**j,0);
const monT=(i,j)=>(i?'x'+(i>1?'^{'+i+'}':''):'')+(j?'y'+(j>1?'^{'+j+'}':''):'');
const ptx=P=>suma([...P].sort((a,b)=>(b[0]+b[1])-(a[0]+a[1])||b[0]-a[0]).map(([i,j,c])=>[c,monT(i,j)]));
function exacta(f,x0,y0){
 const mn=f.mn,M=polyFit2((x,y)=>mn(x,y)[0],4),N=polyFit2((x,y)=>mn(x,y)[1],4);
 if(!M||!N||!N.length||!M.length)return null;
 const My=pdY(M),Nx=pdX(N);
 if(pmerge(My,pneg(Nx)).length)return null;
 const F1=pintX(M),gp=pmerge(N,pneg(pdY(F1)));
 if(gp.some(t=>t[0]>0))return null;
 const g=pintY(gp),F=pmerge(F1,g);
 for(const [x,y] of [[-1.1,.4],[.3,1.3],[1.4,-.7],[.8,.8]]){
  const m=mn(x,y);
  if(Math.abs(pev(pdX(F),x,y)-m[0])>1e-6*(1+Math.abs(m[0]))||Math.abs(pev(pdY(F),x,y)-m[1])>1e-6*(1+Math.abs(m[1])))return null;
 }
 const C=pev(F,x0,y0);
 const aprox=[...F,[0,0,C]].some(t=>!esExacto(t[2]));
 const maxj=Math.max(...F.map(t=>t[1]));
 let expl='';
 if(maxj===1){
  const A=F.filter(t=>t[1]===1).map(([i,j,c])=>[i,0,c]),B=F.filter(t=>t[1]===0);
  const num=pmerge([[0,0,C]],pneg(B));
  if(A.length&&Math.abs(pev(A,x0,0))>1e-9)expl='Despejando '+m_('y')+':'+M_('y=\\frac{'+ptx(num)+'}{'+ptx(A)+'}');
 }
 const gpTex=gp.length?ptx(gp):'0',gTex_=g.length?ptx(g):'0';
 const pasos=[
  {t:'Paso 1: identificar la ecuación',x:'Está escrita como '+m_('M\\,dx+N\\,dy=0')+' con:'+M_('M='+ptx(M)+',\\qquad N='+ptx(N)),ayuda:'La forma M dx + N dy = 0 se resuelve buscando una función F(x, y) cuyas derivadas parciales sean M y N.'},
  {t:'Paso 2: comprobar que es exacta',x:'Se calculan las derivadas cruzadas:'+M_('\\frac{\\partial M}{\\partial y}='+(My.length?ptx(My):'0')+',\\qquad\\frac{\\partial N}{\\partial x}='+(Nx.length?ptx(Nx):'0'))+'Son iguales, así que la ecuación es exacta.',ayuda:'Si las dos derivadas cruzadas coinciden, existe una función F con F_x = M y F_y = N. Si no coinciden, hace falta un factor integrante.'},
  {t:'Paso 3: hallar F(x, y)',x:'Se integra M respecto a x:'+M_('F=\\int M\\,dx='+(F1.length?ptx(F1):'0')+'+g(y)')+'Se deriva respecto a y y se iguala a N:'+M_('\\frac{\\partial F}{\\partial y}='+(pdY(F1).length?ptx(pdY(F1)):'0')+'+g\'(y)=N\\;\\Rightarrow\\; g\'(y)='+gpTex)+'Al integrar queda '+m_('g(y)='+gTex_)+' y entonces:'+M_('F(x,y)='+ptx(F)),ayuda:'La constante de integración de la integral en x puede depender de y, por eso se escribe g(y). Se descubre derivando respecto a y y comparando con N.'},
  {t:'Paso 4: solución general',x:'Las soluciones son las curvas de nivel de F:'+M_(ptx(F)+'=C'),ayuda:'Cada valor de C da una curva distinta. Es una solución implícita: y no está despejada.'},
  {t:'Paso 5: condición inicial',x:'Con '+m_('y('+nf(x0)+')='+nf(y0))+' se obtiene '+m_('C='+nf(C))+(aprox?' (valor aproximado)':'')+'.',ayuda:'Se sustituyen x e y por los valores iniciales en F para hallar C.'},
  {t:'Solución',x:M_(ptx(F)+'='+nf(C))+expl,ayuda:'Es la curva que pasa por tu punto inicial.'},
  {t:'Comprobación',x:'Se verificó en varios puntos que las derivadas parciales de F coinciden con M y con N.',ayuda:'Si F_x = M y F_y = N, derivar F(x, y) = C implícitamente reproduce la ecuación original.'},
  {t:'Cómo queda la gráfica',x:'La curva es el nivel '+m_('F(x,y)='+nf(C))+'. Donde '+m_('N=0')+' la pendiente '+m_('y\'=-M/N')+' no está definida y la curva tiene tangente vertical o asíntota.',ayuda:''}
 ];
 return{tema:'exacta',pasos,kb:{porque:'La ecuación está en la forma M dx + N dy = 0 y las derivadas cruzadas de M y N coinciden, así que es exacta y se resuelve con una función F.',grafica:'La solución son las curvas de nivel de F. Donde N vale 0 la pendiente no está definida y aparecen asíntotas verticales.',comprueba:'Se comprobó en varios puntos que F_x = M y F_y = N.'}};
}

function resuelveLocal(n,f,x0,y0,v0){
 const xs=[-1.7,-1.1,-.6,-.2,.3,.7,1.2,1.9,2.4,2.9];
 const msg='Sin IA, este modo resuelve: exactas M dx + N dy = 0 con M y N polinomios, lineales de 2.º orden con coeficientes constantes (el lado derecho puede ser polinomio, exponencial, seno o coseno), lineales de 1.er orden con coeficiente constante y separables del tipo y′ = p(x)·y con p polinomio. Esta ecuación no es de esos tipos. La gráfica numérica sí funciona.';
 const noG='El lado derecho de la ecuación no es de los que reconoce este modo (polinomio de grado 3 o menos, exponencial, o seno/coseno). La gráfica numérica sí funciona.';
 if(n===1&&f.mn){const ex=exacta(f,x0,y0);if(ex)return ex}
 let b=0,c=0,g,dg;
 if(n===2){
  g=x=>f(x,0,0);
  const al=f(.37,1,0)-f(.37,0,0),be=f(.37,0,1)-f(.37,0,0);
  const pts=[[-1.3,.8,-.4],[.9,-1.6,1.1],[2.2,.5,2.3],[.1,3,-2]];
  for(const [x,y,v] of pts){const r=f(x,y,v);if(!(Math.abs(r-(g(x)+al*y+be*v))<1e-7*(1+Math.abs(r))))return{error:msg}}
  b=-be;c=-al;
 }else{
  g=x=>f(x,0);
  const al=x=>f(x,1)-f(x,0);
  const pts=[[-1.3,.8],[.9,-1.6],[2.2,.5],[.1,3]];
  for(const [x,y] of pts){const r=f(x,y);if(!(Math.abs(r-(g(x)+al(x)*y))<1e-7*(1+Math.abs(r))))return{error:msg}}
  const a0=al(.37);
  if(xs.every(x=>Math.abs(al(x)-a0)<1e-7*(1+Math.abs(a0)))){c=-a0}
  else{
   const dg0=ajustaG(g,xs);
   if(!dg0||dg0.tipo!=='cero')return{error:msg};
   const pc=polyFit(al,xs,3);
   if(!pc)return{error:msg};
   return sepPoly(f,pc,x0,y0);
  }
 }
 dg=ajustaG(g,xs);
 if(!dg)return{error:noG};
 return cteCoef(n,f,b,c,g,dg,xs,x0,y0,v0);
}

function sepPoly(f,pc,x0,y0){
 const Pc=[0,...pc.map((a,j)=>a/(j+1))];
 const Pev=x=>Pc.reduce((s,a,j)=>s+a*x**j,0);
 const Ptex=suma(Pc.map((a,j)=>[a,T({s:j})]).reverse());
 const ptex=suma(pc.map((a,j)=>[a,T({s:j})]).reverse());
 const C=y0*Math.exp(-Pev(x0));
 const y=x=>C*Math.exp(Pev(x));
 let err=0;
 [x0-.4,x0+.3,x0+1].forEach(x=>{const h=1e-5,d=(y(x+h)-y(x-h))/(2*h),r=f(x,y(x));err=Math.max(err,Math.abs(d-r)/(1+Math.abs(r)))});
 err=Math.max(err,Math.abs(y(x0)-y0));
 if(!(err<1e-5))return{error:'No pude comprobar la solución obtenida, así que no la muestro. La gráfica numérica sí funciona.'};
 const solTex=y0===0?'y=0':'y='+suma([[C,'e^{'+Ptex+'}']]);
 const pasos=[
  {t:'Paso 1: identificar la ecuación',x:'Se puede escribir como '+m_('y\'=p(x)\\,y')+' con '+m_('p(x)='+ptex)+'. Es de variables separables.',ayuda:'Una ecuación es separable si puedes dejar todo lo de y a un lado y todo lo de x al otro. Aquí '+m_('\\frac{dy}{y}=p(x)\\,dx')+'.'},
  {t:'Paso 2: separar variables',x:M_('\\frac{dy}{y}='+'\\left('+ptex+'\\right)dx'),ayuda:'Se divide entre y (suponiendo y distinta de 0) y se multiplica por dx. Si y=0 es solución constante, se revisa aparte.'},
  {t:'Paso 3: integrar',x:'Se integra cada lado:'+M_('\\ln|y|='+Ptex+'+K')+'Se aplica exponencial y se agrupa la constante como '+m_('C=\\pm e^{K}')+':'+M_('y=C\\,e^{'+Ptex+'}'),ayuda:'La integral de '+m_('\\frac{1}{y}')+' es '+m_('\\ln|y|')+'. Al quitar el logaritmo con exponencial, la constante de integración pasa a multiplicar.'},
  {t:'Paso 4: condición inicial',x:'Con '+m_('y('+nf(x0)+')='+nf(y0))+' se obtiene '+m_('C='+nf(C))+(Math.abs(C-Math.round(C*1e5)/1e5)>1e-9?' (valor aproximado)':'')+'.',ayuda:'Se sustituye x y y por los valores iniciales en la solución general y se despeja C.'},
  {t:'Solución',x:M_(solTex),ayuda:'Es la solución particular: pasa por el punto inicial que diste.'},
  {t:'Comprobación',x:'Se derivó numéricamente la solución en varios puntos y se comparó con el lado derecho de la ecuación. La diferencia fue menor que '+m_('10^{-5}')+', y la solución cumple la condición inicial.',ayuda:'Comprobar es sustituir la solución en la ecuación original y ver que se cumple.'},
  {t:'Cómo queda la gráfica',x:'La curva es una exponencial de un polinomio. '+(Pc.length>2&&Pc[Pc.length-1]>0?'Crece muy rápido hacia los extremos.':Pc.length>2&&Pc[Pc.length-1]<0?'Tiene forma de campana y se aplana hacia los extremos.':'Crece o decae de forma exponencial.')+' Nunca cruza el eje x.',ayuda:''}
 ];
 return{tema:'separable',pasos,kb:{porque:'La ecuación tiene la forma '+m_('y\'=p(x)y')+', así que se pueden separar las variables e integrar cada lado.',grafica:'La solución es '+m_('y=Ce^{P(x)}')+'. Como la exponencial es siempre positiva, la curva no cruza el eje x y tiene el signo de la condición inicial.',comprueba:'Se compara la derivada de la solución con '+m_('p(x)y')+' en varios puntos. Aquí coincidieron.'}};
}

function cteCoef(n,f,b,c,g,dg,xs,x0,y0,v0){
 const rz=v=>Math.abs(v)<1e-12?0:v;
 let hb,tipo,r1,r2,al_,be_,D=0,reales=[];
 if(n===1){r1=rz(-c);hb=[{k:r1}];tipo='uno';reales=[r1]}
 else{
  D=rz(b*b-4*c);
  if(D>0){r1=rz((-b+Math.sqrt(D))/2);r2=rz((-b-Math.sqrt(D))/2);hb=[{k:r1},{k:r2}];tipo='dist';reales=[r1,r2]}
  else if(D===0){r1=rz(-b/2);hb=[{k:r1},{s:1,k:r1}];tipo='dob';reales=[r1,r1]}
  else{al_=rz(-b/2);be_=Math.sqrt(-D)/2;hb=[{k:al_,tr:'c',w:be_},{k:al_,tr:'s',w:be_}];tipo='cpx'}
 }
 const L=(o,x)=>{const j=jet(o,x);return n===2?j[2]+b*j[1]+c*j[0]:j[1]+c*j[0]};
 const mult=k=>reales.filter(r=>Math.abs(r-k)<1e-9).length;
 let bp=[],yp=[],resonancia=0;
 if(dg.tipo!=='cero'){
  if(dg.tipo==='poly'){resonancia=mult(0);bp=dg.c.map((_,j)=>({s:resonancia+j}))}
  else if(dg.tipo==='exp'){resonancia=mult(dg.k);bp=[{s:resonancia,k:dg.k}]}
  else{resonancia=(tipo==='cpx'&&Math.abs(al_)<1e-9&&Math.abs(be_-dg.w)<1e-7)?1:0;bp=[{s:resonancia,tr:'c',w:dg.w},{s:resonancia,tr:'s',w:dg.w}]}
  const cp=lstsq(bp.map(o=>x=>L(o,x)),xs,xs.map(g));
  if(!cp)return{error:'No pude calcular la solución particular. La gráfica numérica sí funciona.'};
  yp=bp.map((o,i)=>[cp[i],o]);
 }
 const sumJ=(parts,x)=>parts.reduce((s,[k,o])=>{const j=jet(o,x);return[s[0]+k*j[0],s[1]+k*j[1],s[2]+k*j[2]]},[0,0,0]);
 const p0=sumJ(yp,x0);
 let C;
 if(n===1){C=[(y0-p0[0])/jet(hb[0],x0)[0]]}
 else{
  const j1=jet(hb[0],x0),j2=jet(hb[1],x0),det=j1[0]*j2[1]-j2[0]*j1[1];
  C=[((y0-p0[0])*j2[1]-j2[0]*(v0-p0[1]))/det,(j1[0]*(v0-p0[1])-(y0-p0[0])*j1[1])/det];
 }
 const parts=hb.map((o,i)=>[C[i],o]).concat(yp);
 let err=0;
 [x0-.4,x0+.3,x0+1.1].forEach(x=>{
  const j=sumJ(parts,x),lhs=n===2?j[2]:j[1],rhs=n===2?f(x,j[0],j[1]):f(x,j[0]);
  err=Math.max(err,Math.abs(lhs-rhs)/(1+Math.abs(lhs)));
 });
 const j0=sumJ(parts,x0);
 err=Math.max(err,Math.abs(j0[0]-y0),n===2?Math.abs(j0[1]-v0):0);
 if(!(err<1e-6))return{error:'No pude comprobar la solución obtenida, así que no la muestro. La gráfica numérica sí funciona.'};

 const aprox=[...C,...yp.map(p=>p[0])].some(v=>!esExacto(v))||reales.some(v=>!esExacto(v))||(tipo==='cpx'&&(!esExacto(al_)||!esExacto(be_)));
 const letras=['A','B','C','D'];
 const gl=gTex(dg);
 const Y=n===2?'y\'\'':'y\'';
 const ec=n===2?suma([[1,'y\'\''],[b,'y\''],[c,'y']]):suma([[1,'y\''],[c,'y']]);
 const hom=suma(hb.map((o,i)=>[1,'C_{'+(i+1)+'}'+T(o)]).map(([a,t])=>[a,t]));
 const pasos=[];
 pasos.push({t:'Paso 1: identificar la ecuación',x:'Es una ecuación lineal de '+(n===2?'segundo':'primer')+' orden con coeficientes constantes. Pasando todo al lado izquierdo:'+M_(ec+'='+gl),
  ayuda:'«Coeficientes constantes» significa que los números que multiplican a '+m_(n===2?'y\'\',\\;y\',\\;y':'y\',\\;y')+' no dependen de x. Con eso se puede usar la ecuación característica.'});
 if(n===2){
  pasos.push({t:'Paso 2: ecuación característica',x:'Primero se resuelve la ecuación homogénea (lado derecho igual a 0). Se prueba '+m_('y=e^{rx}')+', lo que lleva a:'+M_(suma([[1,'r^2'],[b,'r'],[c,'']])+'=0'),ayuda:KB_COMUN.car});
  const disc='\\Delta='+pr(b)+'^2-4\\cdot'+pr(c)+'='+nf(b*b-4*c);
  let raiz;
  if(tipo==='dist')raiz='Como '+m_('\\Delta>0')+', hay dos raíces reales distintas:'+M_('r_{1,2}=\\frac{'+nf(-b)+'\\pm\\sqrt{'+nf(D)+'}}{2}')+M_('r_1='+nf(r1)+',\\qquad r_2='+nf(r2));
  else if(tipo==='dob')raiz='Como '+m_('\\Delta=0')+', hay una raíz doble:'+M_('r='+nf(r1));
  else raiz='Como '+m_('\\Delta<0')+', las raíces son complejas conjugadas:'+M_('r='+nf(al_)+'\\pm '+(Math.abs(be_-1)<1e-10?'':nf(be_))+'i');
  pasos.push({t:'Paso 3: raíces',x:'Se calcula el discriminante:'+M_(disc)+raiz+(aprox?'Los valores con decimales son aproximados.':''),
   ayuda:tipo==='dist'?'Con dos raíces reales distintas, cada una da una solución '+m_('e^{rx}')+'.':tipo==='dob'?KB_COMUN.dob:KB_COMUN.cpx});
  let fh;
  if(tipo==='dist')fh='Con dos raíces reales distintas:'+M_('y_h=C_1e^{r_1x}+C_2e^{r_2x}');
  else if(tipo==='dob')fh='Con raíz doble:'+M_('y_h=(C_1+C_2x)e^{rx}');
  else fh='Con raíces complejas:'+M_('y_h=e^{\\alpha x}\\left(C_1\\cos\\beta x+C_2\\sin\\beta x\\right)');
  pasos.push({t:'Paso 4: solución de la homogénea',x:fh+'Con los valores de este ejercicio:'+M_('y_h='+hom),ayuda:'La solución homogénea es la combinación de las dos soluciones independientes encontradas. '+m_('C_1')+' y '+m_('C_2')+' quedan libres hasta usar las condiciones iniciales.'});
 }else{
  pasos.push({t:'Paso 2: solución de la homogénea',x:'Se resuelve '+m_('y\'+'+pr(c)+'y=0')+'. Se prueba '+m_('y=e^{rx}')+' y sale '+m_('r='+nf(r1))+'. Entonces:'+M_('y_h='+hom),ayuda:KB_COMUN.car});
 }
 let k=n===2?5:3;
 if(dg.tipo!=='cero'){
  let prop,regla;
  if(dg.tipo==='poly'){const d=dg.c.length-1;regla='Como '+m_('g(x)')+' es un polinomio de grado '+d+', se propone un polinomio completo del mismo grado.';}
  else if(dg.tipo==='exp')regla='Como '+m_('g(x)')+' es una exponencial, se propone un múltiplo de la misma exponencial.';
  else regla='Como '+m_('g(x)')+' es un seno/coseno, se propone una combinación de seno y coseno con la misma frecuencia.';
  prop='y_p='+suma(bp.map((o,i)=>[1,letras[i]+T(o)]));
  const res=resonancia>0?' Esa forma ya aparece en la solución homogénea (resonancia), así que se multiplica por '+m_(resonancia===1?'x':'x^{'+resonancia+'}')+'.':'';
  pasos.push({t:'Paso '+k+': solución particular',x:regla+res+M_(prop)+'Se sustituye en la ecuación y se igualan coeficientes (aquí se resolvió el sistema de forma numérica). Resulta:'+M_('y_p='+suma(yp.map(([a,o])=>[a,T(o)])))+(aprox?'(valores con decimales aproximados)':''),ayuda:KB_COMUN.part});
  k++;
 }
 const gen=dg.tipo==='cero'?'y=y_h':'y=y_h+y_p';
 pasos.push({t:'Paso '+k+': condiciones iniciales',x:'La solución general es '+m_(gen)+'. Se usan '+m_('y('+nf(x0)+')='+nf(y0))+(n===2?' y '+m_('y\'('+nf(x0)+')='+nf(v0)):'')+' para hallar '+(n===2?'las constantes':'la constante')+':'+M_(n===2?'C_1='+nf(C[0])+',\\qquad C_2='+nf(C[1]):'C='+nf(C[0])),ayuda:KB_COMUN.ci});
 const sol=suma(parts.map(([a,o])=>[a,T(o)]));
 pasos.push({t:'Solución',x:M_('y='+sol),ayuda:'Es la solución particular del problema: cumple la ecuación y pasa por las condiciones iniciales.'});
 pasos.push({t:'Comprobación',x:'Se evaluó la solución y sus derivadas en tres puntos y se sustituyó en la ecuación original. La diferencia fue menor que '+m_('10^{-6}')+', y se cumplen las condiciones iniciales.',ayuda:'Comprobar es sustituir la solución en la ecuación y ver que el resultado coincide con el lado derecho.'});
 const mx=tipo==='uno'?r1:tipo==='dist'?Math.max(r1,r2):tipo==='dob'?r1:al_;
 let gr;
 if(mx<-1e-9)gr='Los términos de la homogénea se apagan al crecer x (tienden a 0)'+(dg.tipo==='cero'?', así que la curva tiende a 0.':', así que a la larga la curva sigue a la solución particular.');
 else if(mx>1e-9)gr='Algún término de la homogénea crece exponencialmente, así que la curva se dispara hacia arriba o hacia abajo al crecer x.';
 else gr=tipo==='dob'?'La homogénea crece de forma lineal con x.':'La homogénea no se apaga ni explota: se mantiene constante'+(tipo==='cpx'?' en amplitud':'')+'.';
 if(tipo==='cpx')gr+=' Oscila con frecuencia '+m_('\\beta='+nf(be_))+' (periodo aproximado '+(2*Math.PI/be_).toFixed(2)+').';
 pasos.push({t:'Cómo queda la gráfica',x:gr,ayuda:''});
 const grafKB=gr;
 return{tema:n===2?(dg.tipo==='cero'?'segundo':'indeterminados'):(dg.tipo==='cero'?'separable':'lineal'),pasos,
  kb:{porque:'La ecuación es lineal con coeficientes constantes. Para esas ecuaciones la solución es '+m_('y=y_h+y_p')+': la homogénea sale de la ecuación característica y la particular se propone con la forma del lado derecho.',grafica:grafKB,comprueba:'Se evaluó la solución y sus derivadas en tres puntos, se sustituyó en la ecuación y se revisaron las condiciones iniciales. Coincidieron.'}};
}

let ultima=null,antes='',tema;
/* ===== foto con lector de texto (OCR) en el navegador, sin IA de pago ===== */
let pfoto=null,purl='';
async function reduce(f){try{const bm=await createImageBitmap(f),k=Math.min(1,1800/Math.max(bm.width,bm.height)),c=document.createElement('canvas');c.width=Math.round(bm.width*k);c.height=Math.round(bm.height*k);const g=c.getContext('2d');g.fillStyle='#fff';g.fillRect(0,0,c.width,c.height);g.drawImage(bm,0,0,c.width,c.height);return await new Promise(r=>c.toBlob(b=>r(b||f),'image/png'))}catch(_){return f}}
function otsu(h,tot){let sum=0;for(let i=0;i<256;i++)sum+=i*h[i];let sB=0,wB=0,max=0,th=128;for(let t=0;t<256;t++){wB+=h[t];if(!wB)continue;const wF=tot-wB;if(!wF)break;sB+=t*h[t];const mB=sB/wB,mF=(sum-sB)/wF,v=wB*wF*(mB-mF)**2;if(v>max){max=v;th=t}}return th}
async function binariza(f){
 const bm=await createImageBitmap(f),k=Math.min(3,1800/Math.max(bm.width,bm.height)),c=document.createElement('canvas');
 c.width=Math.round(bm.width*k);c.height=Math.round(bm.height*k);const g=c.getContext('2d');g.fillStyle='#fff';g.fillRect(0,0,c.width,c.height);g.drawImage(bm,0,0,c.width,c.height);
 const im=g.getImageData(0,0,c.width,c.height),d=im.data,h=new Array(256).fill(0);
 for(let i=0;i<d.length;i+=4){const v=Math.round(.299*d[i]+.587*d[i+1]+.114*d[i+2]);d[i]=v;h[v]++}
 const th=otsu(h,d.length/4);
 for(let i=0;i<d.length;i+=4){const v=d[i]>th?255:0;d[i]=d[i+1]=d[i+2]=v;d[i+3]=255}
 g.putImageData(im,0,0);return await new Promise(r=>c.toBlob(r,'image/png'));
}
function cargaTess(){
 if(window.Tesseract)return Promise.resolve();
 return new Promise((ok,no)=>{
  const urls=['https://cdnjs.cloudflare.com/ajax/libs/tesseract.js/5.1.1/tesseract.min.js','https://cdn.jsdelivr.net/npm/tesseract.js@5.1.1/dist/tesseract.min.js'];let i=0;
  const sig=()=>{if(i>=urls.length)return no(Error('no se pudo cargar el lector de texto (revisa tu conexión)'));const s=document.createElement('script');s.src=urls[i++];s.onload=()=>ok();s.onerror=()=>{s.remove();sig()};document.head.append(s)};
  sig()});
}
async function ocr(blob,est){
 await cargaTess();
 const r=await Tesseract.recognize(blob,'eng',{logger:m=>{if(m.status==='recognizing text')est.textContent='Leyendo la foto… '+Math.round(m.progress*100)+'%';else if(m.status)est.textContent='Preparando el lector… ('+m.status+')'}});
 return r.data.text||'';
}
function fixOcr(t){
 t=t.replace(/([xy])\s*[>²]/g,'$1^2').replace(/([xy])\s*³/g,'$1^3');
 let d=0,o='';for(const c of t){if(c==='(')d++;else if(c===')')d=Math.max(0,d-1);o+=(c==='='&&d>0)?'-':c}
 return o.replace(/^\s*(?:(?:resolver|resuelve|resuelva|halla|hallar|encuentra|ejercicio|ecuaci[oó]n|problema|diferencial|la|el|siguiente)\s*[:.\-]?\s*)+/i,'');
}
function usaTexto(txt){
 const est=$('estado');
 let t=txt.replace(/[’′‘´`ʼ]/g,"'").replace(/″/g,"''").replace(/[−–—]/g,'-');
 const num='(-?\\d*\\.?\\d+)';
 let m=t.match(new RegExp("y\\s*'\\s*\\(\\s*"+num+"\\s*\\)\\s*=\\s*"+num));
 if(m){$('x0').value=m[1];$('v0').value=m[2];t=t.replace(m[0],' ')}
 m=t.match(new RegExp("y\\s*\\(\\s*"+num+"\\s*\\)\\s*=\\s*"+num));
 if(m){$('x0').value=m[1];$('y0').value=m[2];t=t.replace(m[0],' ')}
 const lin=t.split(/\n|;/).map(l=>fixOcr(l.trim())).map(l=>l.trim().replace(/^\s*(\d+|[a-z])[\).:]\s+/i,'').replace(/[.,;:]+$/,'').trim()).filter(l=>l.includes('=')&&/y/i.test(l));
 if(!lin.length){est.textContent='No encontré una ecuación con «=» en la foto. Esto leí: «'+txt.trim().replace(/\s+/g,' ').slice(0,160)+'». Prueba con una foto más nítida o escríbela a mano.';return}
 $('f').value=lin[0];dibuja();
 est.textContent='Leí: «'+lin[0]+'». Revisa que coincida con tu ejercicio (el lector se equivoca a veces), corrígela en el cuadro si hace falta y pulsa «Resolver paso a paso».';
}
async function ponFoto(f){if(!f||!/^image\//.test(f.type))return;pfoto=await reduce(f);if(purl)URL.revokeObjectURL(purl);purl=URL.createObjectURL(pfoto);
 $('pimg').src=purl;$('pimg').hidden=false;$('pgo').disabled=false;$('pquita').hidden=false;$('drop').firstElementChild.textContent='Foto lista. Pulsa «Leer la foto»'}
function quitaFoto(){pfoto=null;if(purl)URL.revokeObjectURL(purl);purl='';$('pimg').hidden=true;$('pimg').removeAttribute('src');$('pgo').disabled=true;$('pquita').hidden=true;$('drop').firstElementChild.textContent='Sube o toma una foto del ejercicio'}
$('pfile').onchange=()=>{ponFoto($('pfile').files[0]);$('pfile').value=''};
$('pquita').onclick=quitaFoto;
$('pgo').onclick=async()=>{
 if(!pfoto)return;const est=$('estado');$('pgo').disabled=true;
 try{
  est.textContent='Preparando la foto…';
  let txt=await ocr(await binariza(pfoto),est);
  if(!txt.includes('=')){txt=await ocr(pfoto,est)}
  usaTexto(txt);
 }catch(e){est.textContent='No pude leer la foto: '+(e&&e.message||'error')+'. Puedes escribir la ecuación a mano.'}
 finally{$('pgo').disabled=!pfoto}
};
$('drop').onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();$('pfile').click()}};
['dragenter','dragover'].forEach(v=>$('drop').addEventListener(v,e=>{e.preventDefault();$('drop').classList.add('on')}));
['dragleave','drop'].forEach(v=>$('drop').addEventListener(v,e=>{e.preventDefault();$('drop').classList.remove('on')}));
$('drop').addEventListener('drop',e=>ponFoto(e.dataTransfer.files[0]));
addEventListener('paste',e=>{const f=[...(e.clipboardData?e.clipboardData.files:[])][0];if(f&&$('resolver').hidden===false&&$('chat').hidden)ponFoto(f)});

$('vf').onclick=()=>{ve('formulas');const d=$('d-'+tema);if(d){d.open=true;d.scrollIntoView()}};
function previa(){const k=$('ord').value+norm();if(k===antes)return;antes=k;
 const s=norm(),fix=t=>math.parse(t).toTex().replace(/\bv\b/g,"y'").replace(/\ba\b/g,"y''");
 let tx;const D=mdn(s);
 if(D)tx='\\left('+fix(D.M)+'\\right)dx+\\left('+fix(D.N)+'\\right)dy=0';
 else if(s.includes('=')){const p=s.split('=');tx=fix(p[0])+'='+fix(p[1])}else tx=($('ord').value==='2'?"y''":"y'")+'='+fix(s);
 $('pv').textContent='\\['+tx+'\\]';tex($('pv'))}
['x','y',"y'",'^','*','/','(',')','sen(','cos(','ln(','e^'].forEach(t=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{const i=$('f');i.setRangeText(t,i.selectionStart,i.selectionEnd,'end');i.focus();dibuja()};$('keys').append(b)});
const zoom=k=>{const a=+$('a').value,b=+$('b').value,c=(a+b)/2,m=(b-a)/2*k;$('a').value=+(c-m).toFixed(2);$('b').value=+(c+m).toFixed(2);dibuja()};
$('zi').onclick=()=>zoom(.5);$('zo').onclick=()=>zoom(2);

$('go').onclick=()=>{
 const est=$('estado');
 let f;try{f=compila()}catch(e){est.textContent='Revisa la ecuación antes de resolver: '+e.message;return}
 $('pasos').textContent='';$('vf').hidden=true;ultima=null;
 const n=+$('ord').value;let r;
 try{r=resuelveLocal(n,f,+$('x0').value,+$('y0').value,+$('v0').value)}catch(e){r={error:'No pude resolver esta ecuación. La gráfica numérica sí funciona.'}}
 if(r.error){est.textContent=r.error;return}
 ultima=r;tema=r.tema;$('vf').hidden=!$('d-'+tema);
 r.pasos.forEach(p=>{const li=document.createElement('li'),h=document.createElement('h3'),q=document.createElement('p');
  h.textContent=p.t;q.textContent=p.x;if(/^Soluci/.test(p.t))li.className='fin';li.append(h,q);if(p.ayuda)li.append(duda(p));$('pasos').append(li);tex(li)});
 est.textContent='Solución lista.';
};

function burbuja(rol,t){const d=document.createElement('div'),p=document.createElement('p');d.className='m'+(rol==='user'?' yo':'');
 if(rol!=='user'){const a=document.createElement('span');a.className='av';d.append(a)}p.textContent=t;d.append(p);$('msgs').append(d);$('msgs').scrollTop=1e9;if(rol!=='user')tex(p);return d}
function abre(){$('chat').hidden=false;$('fab').hidden=true;if(!$('msgs').children.length)burbuja('assistant','¡Hola! Soy Euler. Te explico cada paso de la solución. Toca una pregunta o escríbeme una palabra como «raíces», «condiciones» o «gráfica».')}
function duda(p){const b=document.createElement('button');b.textContent='No entendí esto';b.onclick=()=>{abre();burbuja('user','No entendí «'+p.t+'»');burbuja('assistant',p.ayuda)};return b}
const EJ=[[1,'-2*y + 3',0,1],[1,'y + e^(2*x)',0,1],[1,'2*x*y',0,1],[1,'-y + x',0,1],[2,"-3*y' - 2*y",0,1,0],[2,'-4*y',0,1,2],[2,"-2*y' - 5*y",0,1,0],[2,"4*y' - 4*y",0,1,0],[2,'-y + 3*sen(2*x)',0,0,1],[2,"3*y' - 2*y + e^(3*x)",0,1,0]];
function otro(){const act=$('f').value;const l=EJ.filter(e=>e[1]!==act);const e=l[Math.floor(Math.random()*l.length)];carga(e);$('go').click();return 'Te puse este ejercicio: '+(e[0]===2?"y'' = ":"y' = ")+e[1]+'. Mira la solución y pregúntame lo que no entiendas.'}
function responde(t){
 const q=t.toLowerCase();const kb=ultima&&ultima.kb||{};
 if(/ejercicio|parecid|otro/.test(q))return otro();
 if(/gr[aá]fic|curva|pendiente|campo/.test(q))return kb.grafica||'Primero pulsa «Resolver paso a paso» y luego te explico la gráfica. Las rayitas son el campo de pendientes: cada una indica hacia dónde va la solución en ese punto.';
 if(/comprob|verific/.test(q))return kb.comprueba||KB_COMUN.euler;
 if(/por qu|m[eé]todo|c[oó]mo se resuelve/.test(q))return kb.porque||'Pulsa «Resolver paso a paso» y te digo qué método se usó y por qué.';
 if(/caracter|ra[ií]c|ra[ií]ces/.test(q))return KB_COMUN.car;
 if(/condici|constante|c1|c2/.test(q))return KB_COMUN.ci;
 if(/compleja|oscil|seno|coseno/.test(q))return KB_COMUN.cpx;
 if(/doble|repetid/.test(q))return KB_COMUN.dob;
 if(/particular|indetermin|resonan/.test(q))return KB_COMUN.part;
 return KB_COMUN.euler;
}
function envia(t){t=t.trim();if(!t)return;abre();$('txt').value='';burbuja('user',t);burbuja('assistant',responde(t))}
$('fab').onclick=()=>{abre();$('txt').focus()};$('cx').onclick=()=>{$('chat').hidden=true;$('fab').hidden=false};
$('nuevo').onclick=()=>{$('msgs').textContent='';abre()};
$('env').onclick=()=>envia($('txt').value);$('txt').onkeydown=e=>{if(e.key==='Enter'&&!e.isComposing)envia($('txt').value)};
['¿Por qué este método?','Explícame la gráfica','¿Cómo se comprueba?','Dame un ejercicio parecido'].forEach(t=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>envia(t);$('sug').append(b)});
orden();ve(location.hash==='#formulas'?'formulas':'resolver',1);
</script>
</body>
</html>
