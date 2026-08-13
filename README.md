<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Background Remover - Magic Eraser</title>
<meta name="description" content="Free online background remover and magic eraser. Remove image backgrounds directly in your browser and download transparent PNG images.">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:Inter,Arial,sans-serif;
  background:#f5f7fb;
  color:#172033;
}
header{
  background:#fff;
  border-bottom:1px solid #e7eaf0;
  padding:18px 5%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  position:sticky;
  top:0;
  z-index:10;
}
.logo{
  font-size:21px;
  font-weight:800;
}
.logo span{color:#635bff}
.header-btn{
  border:1px solid #ddd;
  background:#fff;
  padding:10px 16px;
  border-radius:10px;
  cursor:pointer;
}
.container{
  width:min(1200px,94%);
  margin:auto;
}
.hero{
  text-align:center;
  padding:45px 10px 25px;
}
.hero h1{
  font-size:clamp(30px,5vw,52px);
  line-height:1.05;
  margin-bottom:15px;
}
.hero h1 span{
  background:linear-gradient(90deg,#635bff,#9b5cff);
  -webkit-background-clip:text;
  color:transparent;
}
.hero p{
  color:#667085;
  max-width:650px;
  margin:auto;
  font-size:17px;
}
.upload-area{
  margin:25px auto;
  background:#fff;
  border:2px dashed #cfd4e2;
  border-radius:22px;
  padding:50px 20px;
  text-align:center;
  max-width:800px;
  transition:.2s;
}
.upload-area.drag{
  border-color:#635bff;
  background:#f4f2ff;
}
.upload-icon{
  width:70px;
  height:70px;
  border-radius:18px;
  background:#eeecff;
  display:grid;
  place-items:center;
  font-size:30px;
  margin:0 auto 15px;
}
.upload-area h2{
  font-size:22px;
  margin-bottom:8px;
}
.upload-area p{
  color:#7b8496;
  margin-bottom:20px;
}
.primary{
  background:#635bff;
  color:white;
  border:0;
  padding:13px 22px;
  border-radius:11px;
  font-weight:700;
  cursor:pointer;
  font-size:15px;
}
.primary:hover{opacity:.9}
#fileInput{display:none}

.editor{
  display:none;
  background:#fff;
  border:1px solid #e4e7ec;
  border-radius:20px;
  overflow:hidden;
  margin:30px auto 60px;
  box-shadow:0 10px 35px rgba(20,30,60,.06);
}
.toolbar{
  padding:14px;
  display:flex;
  flex-wrap:wrap;
  gap:9px;
  align-items:center;
  border-bottom:1px solid #e6e8ee;
}
.tool{
  border:1px solid #dfe3eb;
  background:#fff;
  padding:10px 13px;
  border-radius:9px;
  cursor:pointer;
}
.tool.active{
  background:#635bff;
  color:#fff;
  border-color:#635bff;
}
.tool:hover{background:#f1f2f7}
.tool.active:hover{background:#635bff}
.size-box{
  display:flex;
  align-items:center;
  gap:8px;
  margin-left:auto;
}
.size-box input{width:120px}
.workspace{
  min-height:520px;
  padding:25px;
  display:flex;
  justify-content:center;
  align-items:center;
  background:
    linear-gradient(45deg,#eee 25%,transparent 25%),
    linear-gradient(-45deg,#eee 25%,transparent 25%),
    linear-gradient(45deg,transparent 75%,#eee 75%),
    linear-gradient(-45deg,transparent 75%,#eee 75%);
  background-size:24px 24px;
  background-position:0 0,0 12px,12px -12px,-12px 0;
}
.canvas-wrap{
  max-width:100%;
  max-height:650px;
  overflow:auto;
  position:relative;
  box-shadow:0 8px 25px rgba(0,0,0,.18);
}
canvas{
  display:block;
  max-width:100%;
  height:auto;
  cursor:crosshair;
}
.bottom-bar{
  padding:15px;
  border-top:1px solid #e6e8ee;
  display:flex;
  flex-wrap:wrap;
  gap:10px;
  justify-content:space-between;
}
.status{
  color:#667085;
  font-size:14px;
  display:flex;
  align-items:center;
}
.danger{
  background:#fff;
  color:#d92d20;
  border:1px solid #f0b8b3;
}
footer{
  text-align:center;
  color:#7b8496;
  font-size:13px;
  padding:25px;
}
@media(max-width:700px){
  header{padding:15px}
  .hero{padding-top:30px}
  .workspace{padding:10px;min-height:350px}
  .toolbar{gap:6px}
  .tool{padding:8px 10px;font-size:13px}
  .size-box{width:100%;margin-left:0}
  .size-box input{flex:1}
  .bottom-bar{flex-direction:column}
  .bottom-bar .primary{width:100%}
}
</style>
</head>

<body>

<header>
  <div class="logo">Magic<span>Eraser</span></div>
  <button class="header-btn" onclick="newImage()">New Image</button>
</header>

<main class="container">

<section class="hero">
  <h1>Remove Background <span>Instantly</span></h1>
  <p>
    A simple browser-based Magic Eraser for removing unwanted parts
    of your images and creating transparent PNGs.
  </p>
</section>

<section class="upload-area" id="dropArea">
  <div class="upload-icon">✦</div>
  <h2>Upload your image</h2>
  <p>Drag & drop an image here or choose a file from your device</p>
  <button class="primary" onclick="fileInput.click()">Choose Image</button>
  <input type="file" id="fileInput" accept="image/*">
</section>

<section class="editor" id="editor">

  <div class="toolbar">

    <button class="tool active" id="eraseBtn" onclick="setMode('erase')">
      🧹 Erase
    </button>

    <button class="tool" id="restoreBtn" onclick="setMode('restore')">
      ↩ Restore
    </button>

    <button class="tool" onclick="undo()">
      ↶ Undo
    </button>

    <button class="tool" onclick="redo()">
      ↷ Redo
    </button>

    <button class="tool" onclick="resetImage()">
      ⟳ Reset
    </button>

    <button class="tool danger" onclick="clearImage()">
      Clear
    </button>

    <div class="size-box">
      <label>Brush:</label>
      <input type="range" id="brushSize" min="5" max="200" value="60">
      <span id="sizeValue">60px</span>
    </div>

  </div>

  <div class="workspace">
    <div class="canvas-wrap">
      <canvas id="canvas"></canvas>
    </div>
  </div>

  <div class="bottom-bar">
    <div class="status" id="status">
      Upload an image to begin editing.
    </div>

    <button class="primary" onclick="downloadImage()">
      Download Transparent PNG
    </button>
  </div>

</section>

</main>

<footer>
  Background Remover – Magic Eraser · Free browser-based image editing tool
</footer>

<script>
const fileInput = document.getElementById("fileInput");
const dropArea = document.getElementById("dropArea");
const editor = document.getElementById("editor");
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const brushSize = document.getElementById("brushSize");
const sizeValue = document.getElementById("sizeValue");
const statusBox = document.getElementById("status");

let originalImage = new Image();
let sourceCanvas = document.createElement("canvas");
let sourceCtx = sourceCanvas.getContext("2d");

let drawing = false;
let mode = "erase";
let history = [];
let redoStack = [];

fileInput.addEventListener("change", function(e){
  if(e.target.files[0]) loadImage(e.target.files[0]);
});

["dragenter","dragover"].forEach(event=>{
  dropArea.addEventListener(event,e=>{
    e.preventDefault();
    dropArea.classList.add("drag");
  });
});

["dragleave","drop"].forEach(event=>{
  dropArea.addEventListener(event,e=>{
    e.preventDefault();
    dropArea.classList.remove("drag");
  });
});

dropArea.addEventListener("drop",e=>{
  const file=e.dataTransfer.files[0];
  if(file && file.type.startsWith("image/")){
    loadImage(file);
  }
});

brushSize.addEventListener("input",()=>{
  sizeValue.textContent=brushSize.value+"px";
});

function loadImage(file){
  const reader=new FileReader();

  reader.onload=function(e){
    originalImage.onload=function(){

      let maxWidth=1100;
      let scale=Math.min(1,maxWidth/originalImage.width);

      canvas.width=originalImage.width*scale;
      canvas.height=originalImage.height*scale;

      sourceCanvas.width=canvas.width;
      sourceCanvas.height=canvas.height;

      sourceCtx.clearRect(0,0,sourceCanvas.width,sourceCanvas.height);
      sourceCtx.drawImage(
        originalImage,
        0,0,
        sourceCanvas.width,
        sourceCanvas.height
      );

      ctx.clearRect(0,0,canvas.width,canvas.height);
      ctx.drawImage(sourceCanvas,0,0);

      history=[];
      redoStack=[];
      saveState();

      dropArea.style.display="none";
      editor.style.display="block";

      statusBox.textContent =
        "Image loaded. Use Erase to remove unwanted areas.";
    };

    originalImage.src=e.target.result;
  };

  reader.readAsDataURL(file);
}

function setMode(newMode){
  mode=newMode;

  document.getElementById("eraseBtn").classList.toggle(
    "active",mode==="erase"
  );

  document.getElementById("restoreBtn").classList.toggle(
    "active",mode==="restore"
  );

  statusBox.textContent =
    mode==="erase"
    ? "Erase mode: paint over the area you want to remove."
    : "Restore mode: paint over an area to restore the original image.";
}

function getPosition(e){
  const rect=canvas.getBoundingClientRect();

  const scaleX=canvas.width/rect.width;
  const scaleY=canvas.height/rect.height;

  return {
    x:(e.clientX-rect.left)*scaleX,
    y:(e.clientY-rect.top)*scaleY
  };
}

function startDrawing(e){
  drawing=true;
  saveState();
  draw(e);
}

function stopDrawing(){
  if(!drawing)return;
  drawing=false;
  ctx.closePath();
}

function draw(e){
  if(!drawing)return;

  const pos=getPosition(e);
  const size=Number(brushSize.value);

  ctx.save();

  ctx.beginPath();
  ctx.arc(pos.x,pos.y,size/2,0,Math.PI*2);

  if(mode==="erase"){
    ctx.globalCompositeOperation="destination-out";
    ctx.fill();
  }else{
    ctx.globalCompositeOperation="source-over";
    ctx.clip();

    ctx.drawImage(
      sourceCanvas,
      0,0,
      canvas.width,
      canvas.height
    );
  }

  ctx.restore();
}

canvas.addEventListener("pointerdown",e=>{
  canvas.setPointerCapture(e.pointerId);
  startDrawing(e);
});

canvas.addEventListener("pointermove",draw);

canvas.addEventListener("pointerup",stopDrawing);
canvas.addEventListener("pointercancel",stopDrawing);
canvas.addEventListener("pointerleave",stopDrawing);

function saveState(){
  if(!canvas.width || !canvas.height)return;

  history.push(
    ctx.getImageData(0,0,canvas.width,canvas.height)
  );

  if(history.length>30){
    history.shift();
  }

  redoStack=[];
}

function undo(){
  if(history.length<=1){
    statusBox.textContent="Nothing to undo.";
    return;
  }

  const current=history.pop();
  redoStack.push(current);

  const previous=history[history.length-1];

  ctx.putImageData(previous,0,0);

  statusBox.textContent="Last action undone.";
}

function redo(){
  if(!redoStack.length){
    statusBox.textContent="Nothing to redo.";
    return;
  }

  const state=redoStack.pop();

  history.push(state);
  ctx.putImageData(state,0,0);

  statusBox.textContent="Action restored.";
}

function resetImage(){
  if(!sourceCanvas.width)return;

  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.drawImage(sourceCanvas,0,0);

  history=[];
  redoStack=[];
  saveState();

  statusBox.textContent="Image restored to original.";
}

function clearImage(){
  if(!canvas.width)return;

  saveState();

  ctx.clearRect(0,0,canvas.width,canvas.height);

  statusBox.textContent="Canvas cleared. Use Restore to bring the image back.";
}

function downloadImage(){
  if(!canvas.width)return;

  const link=document.createElement("a");

  link.download="background-removed.png";
  link.href=canvas.toDataURL("image/png");

  document.body.appendChild(link);
  link.click();
  link.remove();

  statusBox.textContent="Transparent PNG downloaded.";
}

function newImage(){
  fileInput.value="";
  editor.style.display="none";
  dropArea.style.display="block";

  ctx.clearRect(0,0,canvas.width,canvas.height);

  history=[];
  redoStack=[];

  statusBox.textContent="Upload an image to begin editing.";
}
  https://www.globaltoolsbox.online/2026/08/background-remover-magic-eraser.html
</script>

</body>
</html>
