<div align="center">
  <img src="./avatar-ascii.svg" width="300" alt="Retrato feito com letras" />
</div><!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="theme-color" content="#0b0e14" />
<title>ASCII Profile Studio — GitHub</title>
<style>
:root{--bg:#090c12;--panel:#111722;--panel2:#0d131d;--line:#253244;--text:#edf2f8;--muted:#91a0b3;--accent:#d97757;--pink:#db2777;--purple:#7c3aed;--green:#3ddc84;--radius:18px}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at 15% 0%,rgba(217,119,87,.14),transparent 34%),radial-gradient(ellipse at 90% 15%,rgba(124,58,237,.13),transparent 32%),var(--bg);color:var(--text);font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;min-height:100vh}
.shell{width:min(1180px,calc(100% - 30px));margin:auto;padding:26px 0 54px}
.topline{display:flex;align-items:center;justify-content:space-between;gap:14px;margin-bottom:20px}
.brand{display:flex;align-items:center;gap:12px}
.mark{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(135deg,var(--accent),var(--pink),var(--purple));font:800 17px ui-monospace,monospace;box-shadow:0 0 30px #d9775733}
.brand h1{font-size:16px;letter-spacing:.12em;margin:0}
.brand p{font-size:11px;color:var(--muted);margin:4px 0 0;letter-spacing:.08em}
.pill{border:1px solid #294235;background:#102219;color:#8ef0b4;border-radius:999px;padding:7px 11px;font-size:11px;letter-spacing:.07em;white-space:nowrap}
.hero{padding:27px;border:1px solid var(--line);border-radius:24px;background:linear-gradient(120deg,#121923ed,#10131bed);position:relative;overflow:hidden;margin-bottom:19px}
.hero:after{content:"</>";position:absolute;right:25px;top:-12px;font:900 110px ui-monospace,monospace;color:#ffffff08;pointer-events:none}
.eyebrow{color:var(--accent);font:700 11px ui-monospace,monospace;letter-spacing:.2em;text-transform:uppercase}
.hero h2{font-size:clamp(25px,4vw,39px);line-height:1.08;margin:11px 0 9px;max-width:700px}
.hero h2 span{background:linear-gradient(90deg,#f1a17e,#e45e9d,#a78bfa);background-clip:text;color:transparent}
.hero p{color:var(--muted);max-width:700px;line-height:1.6;margin:0;font-size:14px}
.grid{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(290px,.9fr);gap:18px;align-items:start}
.panel{border:1px solid var(--line);background:linear-gradient(180deg,#111823,#0d131c);border-radius:var(--radius);padding:20px;min-width:0}
.panel-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:16px}
.panel-head h3{font-size:14px;margin:0;letter-spacing:.08em}
.step{font:700 10px ui-monospace,monospace;color:var(--accent);border:1px solid #6b3c31;border-radius:7px;padding:5px 8px}
.drop{border:1px dashed #47566b;background:#0b111a;border-radius:15px;min-height:154px;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px;cursor:pointer;transition:.2s;position:relative}
.drop:hover,.drop.drag{border-color:var(--accent);background:#17141a}
.drop input{position:absolute;inset:0;width:100%;height:100%;opacity:0;cursor:pointer}
.upload-icon{font-size:27px;margin-bottom:8px}
.drop strong{display:block;font-size:13px}
.drop small{display:block;color:var(--muted);font-size:11px;margin-top:6px;line-height:1.5}
.fileline{display:flex;justify-content:space-between;gap:10px;margin-top:10px;color:var(--muted);font-size:11px;min-height:16px}
.fileline strong{color:#dbe5f1;font-weight:600;overflow-wrap:anywhere}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:13px 15px;margin-top:18px}
.control label{display:flex;justify-content:space-between;gap:8px;font-size:11px;color:#c5d0df;margin-bottom:8px}
.control output{font:11px ui-monospace,monospace;color:var(--accent)}
select,input[type=range]{width:100%}
select{background:#0b111a;border:1px solid #344256;color:#e7edf5;border-radius:9px;padding:10px;font-size:12px;outline:none}
input[type=range]{accent-color:var(--accent)}
.full{grid-column:1/-1}
.checkrow{display:flex;align-items:center;gap:8px;color:#c5d0df;font-size:11px}
.checkrow input{accent-color:var(--accent);width:15px;height:15px}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:19px}
.btn{border:1px solid #39475a;background:#182231;color:#eaf0f7;padding:11px 14px;border-radius:10px;font-size:12px;font-weight:700;cursor:pointer;transition:.18s}
.btn:hover{transform:translateY(-1px);border-color:#71839c}
.btn.primary{background:linear-gradient(100deg,#b65d43,#bd3477);border:0;color:white;box-shadow:0 8px 22px #bd34772b}
.btn:disabled{opacity:.4;cursor:not-allowed;transform:none}
.preview-wrap{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:280px;border:1px solid #263244;border-radius:15px;background:repeating-linear-gradient(135deg,#0b1119,#0b1119 10px,#0e1520 10px,#0e1520 20px);padding:18px;overflow:hidden}
.preview-empty{color:#69788c;text-align:center;font:12px ui-monospace,monospace;line-height:1.8}
.preview-empty b{font-size:30px;display:block;color:#526176;margin-bottom:9px}
#preview{display:none;width:min(100%,320px);aspect-ratio:1;object-fit:contain;filter:drop-shadow(0 12px 28px #0009);image-rendering:auto}
.preview-caption{font:10px ui-monospace,monospace;color:#718097;margin-top:12px;text-align:center}
.note{color:var(--muted);font-size:11px;line-height:1.6;margin:14px 0 0}
.note b{color:#e2eaf4}
.output-panel{margin-top:18px}
.tabs{display:flex;gap:6px;border-bottom:1px solid #273548;margin-bottom:13px}
.tab{padding:9px 12px;background:none;color:#8695a8;border:0;border-bottom:2px solid transparent;font-size:11px;cursor:pointer}
.tab.active{color:#f4a181;border-bottom-color:var(--accent)}
.out{width:100%;min-height:155px;resize:vertical;background:#080d14;border:1px solid #26364b;border-radius:11px;color:#cbd7e6;padding:13px;font:11px/1.55 ui-monospace,SFMono-Regular,Consolas,monospace;outline:none;white-space:pre;tab-size:2}
.out:focus{border-color:#b96550}
.out-label{color:#9eacbd;font-size:11px;margin:0 0 8px}
.status{min-height:18px;color:#8ef0b4;font-size:11px;margin-top:9px}
.readme-panel{margin-top:18px}
.readme-panel textarea{min-height:320px}
.readme-help{font-size:11px;color:var(--muted);line-height:1.6;margin:0 0 12px}
.footer{color:#647388;text-align:center;font:10px ui-monospace,monospace;letter-spacing:.1em;margin-top:24px}
@media(max-width:800px){
.grid{grid-template-columns:1fr}
.hero{padding:22px}
.hero:after{right:8px;font-size:78px}
.topline{align-items:flex-start}
.pill{font-size:9px}
.panel{padding:16px}
}
@media(max-width:430px){
.controls{grid-template-columns:1fr}
.full{grid-column:auto}
.shell{width:min(100% - 20px,1180px);padding-top:15px}
.brand h1{font-size:13px}
.hero p{font-size:12px}
}
</style>
</head>
<body>
<div class="shell">

<header class="topline">
<div class="brand">
<div class="mark">A_</div>
<div>
<h1>ASCII PROFILE STUDIO</h1>
<p>GITHUB / AVATAR GENERATOR</p>
</div>
</div>
<div class="pill">● PROCESSAMENTO LOCAL</div>
</header>

<section class="hero">
<div class="eyebrow">PERSONALIZAÇÃO DE PERFIL // 001</div>
<h2>Transforme sua foto em um retrato de <span>letras e código.</span></h2>
<p>Envie uma imagem, ajuste o estilo e gere um avatar tipográfico. O painel também monta seu README com o retrato no topo, antes de todo o restante do perfil.</p>
</section>

<main class="grid">

<section class="panel">
<div class="panel-head">
<h3>01 / IMAGEM DE ORIGEM</h3>
<span class="step">UPLOAD</span>
</div>

<label class="drop" id="dropzone">
<input type="file" id="file" accept="image/*" />
<div>
<div class="upload-icon">▧</div>
<strong>Toque para escolher sua foto</strong>
<small>PNG, JPG ou WEBP · funciona com arquivos do celular<br>Arraste uma imagem até aqui no computador</small>
</div>
</label>

<div class="fileline">
<span>ARQUIVO</span>
<strong id="filename">Nenhuma imagem selecionada</strong>
</div>

<div class="panel-head" style="margin-top:23px">
<h3>02 / AJUSTES DO RETRATO</h3>
<span class="step">CUSTOM</span>
</div>

<div class="controls">

<div class="control">
<label for="charset">Estilo das letras</label>
<select id="charset">
<option value="letters">Letras (recomendado)</option>
<option value="code">Código / números</option>
<option value="mixed">Letras + símbolos</option>
<option value="binary">0 e 1</option>
</select>
</div>

<div class="control">
<label for="color">Cor do retrato</label>
<select id="color">
<option value="#D97757">Laranja Claude</option>
<option value="#DB2777">Rosa</option>
<option value="#8B5CF6">Roxo</option>
<option value="#38BDF8">Ciano</option>
<option value="#3DDC84">Verde</option>
<option value="#E8EDF5">Branco</option>
</select>
</div>

<div class="control">
<label for="width">Detalhamento <output id="widthValue">64</output></label>
<input id="width" type="range" min="32" max="96" value="64" step="4" />
</div>

<div class="control">
<label for="contrast">Contraste <output id="contrastValue">1.2</output></label>
<input id="contrast" type="range" min="0.6" max="2.2" value="1.2" step="0.1" />
</div>

<div class="control">
<label for="background">Fundo</label>
<select id="background">
<option value="#0D1117">GitHub escuro</option>
<option value="#090C12">Preto</option>
<option value="#161B22">Cinza grafite</option>
<option value="#FFFFFF">Branco</option>
<option value="transparent">Transparente</option>
</select>
</div>

<div class="control">
<label for="shape">Formato</label>
<select id="shape">
<option value="circle">Circular</option>
<option value="square">Quadrado</option>
<option value="rounded">Cantos arredondados</option>
</select>
</div>

<div class="full checkrow">
<input type="checkbox" id="invert" />
<label for="invert">Inverter os tons (experimente se a imagem ficar muito escura)</label>
</div>

</div>

<div class="actions">
<button class="btn primary" id="generate" disabled>✦ GERAR RETRATO</button>
<button class="btn" id="reset">RESTAURAR AJUSTES</button>
</div>

<p class="note"><b>Privacidade:</b> sua foto é processada diretamente neste navegador. Ela não é enviada para servidor algum.</p>
</section>

<section class="panel">
<div class="panel-head">
<h3>03 / PRÉ-VISUALIZAÇÃO</h3>
<span class="step">LIVE PREVIEW</span>
</div>

<div class="preview-wrap">
<div class="preview-empty" id="empty">
<b>▦</b>
SEU RETRATO VAI APARECER AQUI<br>
Envie uma foto e toque em GERAR.
</div>
<img id="preview" alt="Prévia do retrato feito com letras" />
</div>

<div class="preview-caption" id="dimensions">AGUARDANDO IMAGEM // 0 × 0</div>

<div class="actions">
<button class="btn" id="downloadSvg" disabled>↓ BAIXAR AVATAR.SVG</button>
<button class="btn" id="downloadTxt" disabled>↓ BAIXAR ARTE.TXT</button>
</div>

<p class="note">O SVG mantém as letras nítidas em diferentes tamanhos. Adicione <b>avatar-ascii.svg</b> na mesma pasta do README no seu repositório.</p>
</section>

</main>

<section class="panel output-panel">
<div class="panel-head">
<h3>04 / CÓDIGO PARA O GITHUB</h3>
<span class="step">COPY / PASTE</span>
</div>

<div class="tabs">
<button class="tab active" data-tab="embed">Código da foto</button>
<button class="tab" data-tab="svg">Código SVG</button>
</div>

<p class="out-label" id="outLabel">Cole este bloco como a PRIMEIRA parte do seu README.md:</p>

<textarea class="out" id="codeOutput" readonly spellcheck="false" placeholder="Gere o retrato para criar o código automaticamente..."></textarea>

<div class="actions">
<button class="btn primary" id="copyCode" disabled>⧉ COPIAR CÓDIGO</button>
</div>

<div class="status" id="status" aria-live="polite"></div>
</section>

<section class="panel readme-panel">
<div class="panel-head">
<h3>05 / README COMPLETO</h3>
<span class="step">PROFILE BUILDER</span>
</div>

<p class="readme-help">O texto abaixo é a versão reorganizada do seu perfil. Você pode editar as informações. Ao gerar o README, o bloco da foto será colocado automaticamente antes de tudo.</p>

<textarea class="out" id="readmeBody" spellcheck="false"></textarea>

<div class="actions">
<button class="btn primary" id="buildReadme" disabled>GERAR README COM A FOTO NO TOPO</button>
<button class="btn" id="copyReadme" disabled>COPIAR README COMPLETO</button>
<button class="btn" id="downloadReadme" disabled>BAIXAR README.MD</button>
</div>

<textarea class="out" id="fullReadme" readonly spellcheck="false" style="margin-top:13px;min-height:190px" placeholder="O README final aparecerá aqui depois de gerar o retrato."></textarea>

<p class="note">Para publicar: envie <b>README.md</b> e <b>avatar-ascii.svg</b> para a raiz do repositório especial com o mesmo nome do seu usuário no GitHub.</p>
</section>

<div class="footer">ASCII PROFILE STUDIO // BUILT FOR GITHUB</div>
</div>

<canvas id="canvas" hidden></canvas>

<script>
(() => {
'use strict';

const $ = id => document.getElementById(id);

const bodyTemplate = `<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D97757,50:DB2777,100:7C3AED&height=240&section=header&text=Vibe%20Coder&fontSize=50&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Ideias%20transformadas%20em%20projetos&descSize=18&descAlignY=58" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=D97757&center=true&vCenter=true&width=650&lines=Transformo+ideias+em+projetos;Crio%2C+testo+e+melhoro;Tecnologia+%2B+criatividade+%2B+IA"/>

<br>

<img src="https://img.shields.io/badge/CLAUDE-Vibe_Coder-D97757?style=for-the-badge&logo=claude&logoColor=white&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/ANDROID-Apps-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/CYBER-Estudos-7C3AED?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=0D1117"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:D97757,50:DB2777,100:7C3AED&height=3" width="100%"/>

<h2 align="center">Sobre mim</h2>

\`\`\`ts
const perfil = {
  funcao: "Vibe coder com IA",
  metodo: ["imaginar", "planejar", "desenvolver", "testar", "melhorar"],
  interesses: ["IA", "apps", "sites", "cibersegurança", "design", "vídeos"],
  lema: "Ideias boas merecem virar projetos.",
};
\`\`\`

<h2 align="center">Fluxo de criação</h2>

\`\`\`mermaid
flowchart LR
    A([Ideia]) --> B([Planejamento]) --> C([Desenvolvimento]) --> D{Funcionou?}
    D -- Não --> E([Ajustes]) --> C
    D -- Sim --> F([Publicação])
    classDef etapa fill:#161B22,stroke:#D97757,stroke-width:2px,color:#ffffff
    class A,B,C,D,E,F etapa
\`\`\`

<h2 align="center">Projetos</h2>

| Projeto | Descrição | Status |
|:---|:---|:---:|
| **MaiTech** | Aplicativo com recursos de IA e site próprio. | Em evolução |
| **Caminho Seguro** | Projeto de cibersegurança com atividades interativas e quiz. | Em evolução |
| **Desenvolvedor de Sites** | Skill para auxiliar na criação de sites com IA e imagens. | Em evolução |

<h2 align="center">Ferramentas e tecnologias</h2>

<div align="center">

<img src="https://skillicons.dev/icons?i=androidstudio,kotlin,html,css,js,git,github,githubactions&perline=4&theme=dark"/>

<br><br>

<i>Obrigado pela visita.</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:DB2777,100:D97757&height=140&section=footer" width="100%"/>

</div>`;

$('readmeBody').value = bodyTemplate;

let sourceImage = null;
let svgText = '';
let asciiText = '';
let svgUrl = '';
let embedCode = '';
let currentTab = 'embed';

const palettes = {
letters: 'MWNXKQBDO0ZACGPRHUSVYFETLJI ',
code: 'MW@#%8&$B0QXKZODUPRAGHCSFETYVJIL123456789+-=:. ',
mixed: 'MW@#%8&$B0QXKZODUPRAGHCSFETYVJIL!;:,.+-=~_ ',
binary: '11111111110000000000 '
};

const escapeXml = value => value.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&apos;');

const setStatus = message => $('status').textContent = message;

function cropSquare(ctx, image, size) {
const iw = image.naturalWidth || image.width;
const ih = image.naturalHeight || image.height;
const side = Math.min(iw, ih);
const sx = (iw - side) / 2;
const sy = (ih - side) / 2;
ctx.clearRect(0, 0, size, size);
ctx.drawImage(image, sx, sy, side, side, 0, 0, size, size);
}

function buildArt() {
if (!sourceImage) return;

const cols = Number($('width').value);
const rows = Math.max(18, Math.round(cols * 0.56));
const canvas = $('canvas');

canvas.width = cols;
canvas.height = cols;

const ctx = canvas.getContext('2d', {willReadFrequently:true});
cropSquare(ctx, sourceImage, cols);

const pixels = ctx.getImageData(0,0,cols,cols).data;
const chars = palettes[$('charset').value] || palettes.letters;
const contrast = Number($('contrast').value);
const invert = $('invert').checked;
const bg = $('background').value;
const color = $('color').value;

const lines = [];
const svgWidth = cols * 6.1;
const lineHeight = 8.7;
const svgHeight = rows * lineHeight + 8;

for (let y=0; y<rows; y++) {
let line = '';
const sourceY = Math.min(cols - 1, Math.floor((y / rows) * cols));

for (let x=0; x<cols; x++) {
const idx = (sourceY * cols + x) * 4;
const r=pixels[idx], g=pixels[idx+1], b=pixels[idx+2];

let lum = (0.2126*r + 0.7152*g + 0.0722*b) / 255;
lum = Math.max(0, Math.min(1, (lum - 0.5) * contrast + 0.5));

let tone = (bg === '#FFFFFF') ? (1-lum) : lum;
if (invert) tone = 1-tone;

const charIndex = Math.max(0, Math.min(chars.length-1, Math.round((1-tone) * (chars.length-1))));
line += chars[charIndex];
}

lines.push(line);
}

asciiText = lines.join('\n');

const isTransparent = bg === 'transparent';
const shape = $('shape').value;

let defs = '';
let clipAttr = '';
let backgroundShape = '';

const cx=svgWidth/2, cy=svgHeight/2;

if (shape === 'circle') {
defs = `<defs><clipPath id="clip"><circle cx="${cx}" cy="${cy}" r="${Math.min(svgWidth,svgHeight)*0.49}"/></clipPath></defs>`;
clipAttr = ' clip-path="url(#clip)"';

if (!isTransparent) {
backgroundShape = `<circle cx="${cx}" cy="${cy}" r="${Math.min(svgWidth,svgHeight)*0.49}" fill="${bg}"/>`;
}

} else if (shape === 'rounded') {

defs = `<defs><clipPath id="clip"><rect x="0" y="0" width="${svgWidth}" height="${svgHeight}" rx="${Math.min(svgWidth,svgHeight)*0.12}"/></clipPath></defs>`;
clipAttr = ' clip-path="url(#clip)"';

if (!isTransparent) {
backgroundShape = `<rect width="${svgWidth}" height="${svgHeight}" rx="${Math.min(svgWidth,svgHeight)*0.12}" fill="${bg}"/>`;
}

} else if (!isTransparent) {
backgroundShape = `<rect width="${svgWidth}" height="${svgHeight}" fill="${bg}"/>`;
}

const textLines = lines.map((line,i)=>`<text x="${cx}" y="${12+i*lineHeight}" text-anchor="middle">${escapeXml(line)}</text>`).join('');

svgText = `<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="${svgWidth}" height="${svgHeight}" viewBox="0 0 ${svgWidth} ${svgHeight}" role="img" aria-label="Retrato feito com letras">
${defs}
${backgroundShape}
<g${clipAttr} fill="${color}" font-family="'Courier New',monospace" font-size="8" font-weight="700" letter-spacing="0.02">${textLines}</g>
</svg>`;

if (svgUrl) URL.revokeObjectURL(svgUrl);

svgUrl = URL.createObjectURL(new Blob([svgText], {type:'image/svg+xml;charset=utf-8'}));

$('preview').src = svgUrl;
$('preview').style.display = 'block';
$('empty').style.display = 'none';

$('dimensions').textContent = `RETRATO GERADO // ${cols} COLUNAS × ${rows} LINHAS // SVG`;

embedCode = `<div align="center">
  <img src="./avatar-ascii.svg" width="300" alt="Retrato feito com letras" />
</div>`;

$('downloadSvg').disabled = false;
$('downloadTxt').disabled = false;
$('copyCode').disabled = false;
$('buildReadme').disabled = false;

showCurrentOutput();

setStatus('Retrato atualizado. Agora você pode copiar o código ou gerar o README completo.');
}

function showCurrentOutput() {
$('codeOutput').value = currentTab === 'embed' ? embedCode : svgText;

$('outLabel').textContent = currentTab === 'embed'
? 'Cole este bloco como a PRIMEIRA parte do seu README.md:'
: 'Este é o conteúdo do arquivo avatar-ascii.svg. Você também pode baixá-lo pelo botão da prévia:';
}

function loadFile(file) {
if (!file) return;

if (!file.type.startsWith('image/')) {
setStatus('Escolha um arquivo de imagem válido.');
return;
}

const url = URL.createObjectURL(file);
const img = new Image();

img.onload = () => {
if (sourceImage && sourceImage._objectUrl) {
URL.revokeObjectURL(sourceImage._objectUrl);
}

sourceImage = img;
sourceImage._objectUrl = url;

$('filename').textContent = file.name;
$('generate').disabled = false;

buildArt();
};

img.onerror = () => {
URL.revokeObjectURL(url);
setStatus('Não foi possível abrir essa imagem. Tente outro arquivo.');
};

img.src = url;
}

function download(name, content, type) {
const blob = new Blob([content], {type});
const url = URL.createObjectURL(blob);

const a = document.createElement('a');
a.href=url;
a.download=name;

document.body.appendChild(a);
a.click();
a.remove();

setTimeout(()=>URL.revokeObjectURL(url),1000);
}

async function copyText(text) {
try {
if (!navigator.clipboard || !navigator.clipboard.writeText) {
throw new Error('Clipboard indisponível');
}

await navigator.clipboard.writeText(text);
setStatus('Copiado para a área de transferência.');

} catch(e) {

const temp = document.createElement('textarea');
temp.value = text;
temp.style.position = 'fixed';
temp.style.opacity = '0';

document.body.appendChild(temp);
temp.focus();
temp.select();

const ok = document.execCommand('copy');
temp.remove();

setStatus(ok
? 'Copiado para a área de transferência.'
: 'Não foi possível copiar automaticamente. Selecione e copie o texto.');
}
}

$('file').addEventListener('change', e => loadFile(e.target.files[0]));

const drop = $('dropzone');

['dragenter','dragover'].forEach(type=>drop.addEventListener(type,e=>{
e.preventDefault();
drop.classList.add('drag');
}));

['dragleave','drop'].forEach(type=>drop.addEventListener(type,e=>{
e.preventDefault();
drop.classList.remove('drag');
}));

drop.addEventListener('drop',e=>loadFile(e.dataTransfer.files[0]));

$('generate').addEventListener('click', buildArt);

['charset','color','width','contrast','background','shape','invert'].forEach(id=>{

$(id).addEventListener('input',()=>{

if (id==='width') {
$('widthValue').textContent=$('width').value;
}

if (id==='contrast') {
$('contrastValue').textContent=Number($('contrast').value).toFixed(1);
}

if (sourceImage) buildArt();

});

$(id).addEventListener('change',()=>{
if(sourceImage) buildArt();
});

});

$('reset').addEventListener('click',()=>{

$('charset').value='letters';
$('color').value='#D97757';
$('width').value=64;
$('contrast').value=1.2;
$('background').value='#0D1117';
$('shape').value='circle';
$('invert').checked=false;

$('widthValue').textContent='64';
$('contrastValue').textContent='1.2';

if(sourceImage) buildArt();

});

document.querySelectorAll('.tab').forEach(tab=>tab.addEventListener('click',()=>{

document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));

tab.classList.add('active');
currentTab=tab.dataset.tab;

showCurrentOutput();

}));

$('downloadSvg').addEventListener('click',()=>download('avatar-ascii.svg',svgText,'image/svg+xml;charset=utf-8'));

$('downloadTxt').addEventListener('click',()=>download('avatar-ascii.txt',asciiText,'text/plain;charset=utf-8'));

$('copyCode').addEventListener('click',()=>copyText(currentTab==='embed'?embedCode:svgText));

$('buildReadme').addEventListener('click',()=>{

const complete = `${embedCode}\n\n${$('readmeBody').value.trim()}\n`;

$('fullReadme').value=complete;

$('copyReadme').disabled=false;
$('downloadReadme').disabled=false;

setStatus('README montado: a imagem está na primeira linha, antes do cabeçalho.');

});

$('copyReadme').addEventListener('click',()=>copyText($('fullReadme').value));

$('downloadReadme').addEventListener('click',()=>download('README.md',$('fullReadme').value,'text/markdown;charset=utf-8'));

})();
</script>
</body>
</html>
