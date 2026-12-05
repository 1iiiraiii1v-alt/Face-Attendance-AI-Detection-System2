
# FaceTrack – AI Attendance System

FaceTrack is an AI-powered attendance management system that uses facial recognition technology to register people and mark attendance automatically. It provides a simple dashboard to manage attendance records, view reports, and export data.

## 🚀 Features

### 1. Face Registration
- Register people using their name and Roll Number/ID.
- Capture face samples using a webcam.
- Register faces using uploaded images.
- Store registered face data.
- View and remove registered users.

### 2. AI Face Recognition
- Real-time face detection using a camera.
- Facial landmark detection.
- Face matching with registered users.
- Automatic attendance marking.
- Photo-based attendance option.

### 3. Attendance Management
- Start and stop live attendance.
- View present and absent students.
- Display today's attendance statistics.
- View live attendance activity.

### 4. Attendance Records
- View complete attendance history.
- Search records by name or ID.
- Filter records by date.
- Export attendance records as CSV.
- Clear saved attendance data.

### 5. Attendance Reports
- Daily attendance charts.
- Person-wise attendance percentage.
- 7-day, 14-day, and 30-day reports.
- Present and absent statistics.

### 6. Modern Dashboard
- Responsive user interface.
- Dark theme design.
- Animated AI agent interface.
- Real-time status notifications.
- Interactive 4D visual animation.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and animations |
| JavaScript | Application functionality |
| Face API.js | Face detection and recognition |
| MediaDevices API | Camera access |
| LocalStorage | Store attendance data |

---

## 📁 Project Structure

```text
FaceTrack/
│
├── code.project.html
└── README.md
```

The complete application is contained in a single HTML file with integrated CSS and JavaScript.

---

## ⚙️ Installation and Setup

### Step 1: Download the Project

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the project folder in Visual Studio Code.

### Step 3: Run the Application

Use the Live Server extension in VS Code.

1. Open `code.project.html`.
2. Right-click the file.
3. Select **Open with Live Server**.
4. Open the application in your browser.

Alternatively, run a local server using Python:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000/code.project.html
```

---

## 📸 How to Use

### Register a Person
1. Open the Register section.
2. Enter the person's name.
3. Enter Roll Number or ID.
4. Start the camera.
5. Capture five face samples.
6. The person's face data will be registered.

You can also register using image files.

### Mark Attendance
1. Open the Attendance section.
2. Click Start Attendance.
3. Allow camera permission.
4. Show a registered face to the camera.
5. The system detects and matches the face.
6. Attendance is recorded for a recognized person.

You can also mark attendance using a photo.

### View Attendance Records
1. Open the Records section.
2. Search by name or ID.
3. Filter records by date.
4. Click CSV Export to download records.

### View Reports
1. Open the Report section.
2. Select 7, 14, or 30 days.
3. View daily attendance charts.
4. Check person-wise attendance percentages.

---

## 🧠 How Face Recognition Works

The application follows these steps:

```text
Camera / Uploaded Image
          |
          v
     Face Detection
          |
          v
   Facial Landmark Detection
          |
          v
    Face Descriptor Creation
          |
          v
   Compare Registered Faces
          |
          v
     Face Recognition
          |
          v
    Attendance Marking
```

The project uses Face API.js to detect faces and compare facial descriptors.

---

## 💾 Data Storage

The project uses browser LocalStorage to save information.

| Storage Key | Description |
|---|---|
| `ft_people` | Registered people and face descriptors |
| `ft_logs` | Attendance records |

**Note:** Data is stored locally in the browser. It is not automatically synchronized between different devices or browsers.

---

## 🌐 Requirements

- Modern web browser (Chrome, Edge, or Firefox).
- Internet connection to load Face API.js and AI model files.
- Webcam or camera-enabled device.
- Camera permission enabled.
- Localhost or HTTPS for camera access.

---

## ⚠️ Important Notes

- Face recognition accuracy depends on lighting and image quality.
- Camera access requires browser permission.
- Internet is required to load the external library and model files.
- Attendance data is stored in browser LocalStorage.
- Face descriptors are biometric-related data. Use the system with appropriate permission and protect stored data.
- This project is intended for academic and demonstration purposes.

---

## 🎯 Project Objective

The main objective of FaceTrack is to demonstrate how Artificial Intelligence and facial recognition can be used to simplify attendance management.

It helps reduce manual attendance work and provides a digital way to manage attendance records and reports.

---

## 👨‍💻 Developer

**Project Name:** FaceTrack – AI Attendance System

**Project Type:** AI-Based Web Application

**Technologies:** HTML, CSS, JavaScript, Face API.js

---

## 📜 License

No license has been specified for this project. Add a suitable open-source license if you want others to reuse or modify the code.

            <th>Time</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody id="records"></tbody>
      </table>
    </div>
  </div>
</section>

<!-- REPORT TAB -->
<section id="t4" class="tab">
  <div class="card">

    <div class="rhead">
      <h3>Attendance Report</h3>
      <select id="rRange">
        <option value="7">Last 7 days</option>
        <option value="14">Last 14 days</option>
        <option value="30">Last 30 days</option>
      </select>
    </div>

    <div class="stats" id="rStats"></div>

    <div class="legend">
      <span><i class="lp"></i>Present</span>
      <span><i class="la"></i>Absent</span>
    </div>

    <div class="chart" id="dChart"></div>
    <div class="xl" id="dLbl"></div>

    <h3 style="margin-top:22px">Person-wise Attendance</h3>
    <div id="pChart"></div>
  </div>
</section>

</main>

<div id="toast"></div>

<script>
/* FACE TRACK - AI ATTENDANCE SYSTEM */

const $=id=>document.getElementById(id);

let people=[];
let logs=[];
let modelsReady=false;
let streamA=null;
let streamR=null;
let busyA=false;
let busyR=false;
let lastMark={};

const MODEL_URL=
 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/model/';

const MODEL_FALLBACK=
 'https://justadudewhohacks.github.io/face-api.js/models/';

let faceapi=null;
let modelBase=MODEL_URL;

const MODEL_NAMES=[
 'tiny_face_detector_model-weights_manifest.json',
 'face_landmark_68_model-weights_manifest.json',
 'face_recognition_model-weights_manifest.json'
];

function today(){
 const d=new Date();
 return d.getFullYear()+'-'+
  String(d.getMonth()+1).padStart(2,'0')+'-'+
  String(d.getDate()).padStart(2,'0');
}

function nowTime(){
 return new Date().toLocaleTimeString();
}

function toast(s){
 const t=$('toast');
 t.textContent=s;
 t.classList.add('show');
 setTimeout(()=>t.classList.remove('show'),2600);
}

function setMsg(s){
 $('msg').textContent=s;
}

function setRMsg(s){
 $('rMsg').textContent=s;
}

function esc(s){
 return String(s).replace(/[&<>"']/g,c=>({
  '&':'&amp;',
  '<':'&lt;',
  '>':'&gt;',
  '"':'&quot;',
  "'":'&#39;'
 })[c]);
}

function save(){
 localStorage.setItem('ft_people',JSON.stringify(people));
 localStorage.setItem('ft_logs',JSON.stringify(logs));
}

function load(){
 try{
  people=JSON.parse(localStorage.getItem('ft_people')||'[]');
  logs=JSON.parse(localStorage.getItem('ft_logs')||'[]');
 }catch(e){
  people=[];
  logs=[];
 }
}

function setSystem(s,type=''){
 $('sys').textContent=s;
 $('sys').className=type;
}

function agentState(s,type=''){
 $('agent').className='card agent '+type;
 $('agTxt').textContent=s;
}

function terminal(s,type=''){
 const t=$('term');
 const d=document.createElement('div');
 d.textContent='> '+s;
 if(type)d.className=type;
 t.appendChild(d);
 while(t.children.length>6)t.removeChild(t.firstChild);
 t.scrollTop=t.scrollHeight;
}

function pipeStep(n){
 const p=$('pipe').children;
 [...p].forEach((e,i)=>{
  e.className=i<n?'done':i===n?'on':'';
 });
}

function setCameraPlaceholder(id,s){
 $(id).textContent=s;
 $(id).style.display='flex';
}

function hideCameraPlaceholder(id){
 $(id).style.display='none';
}

function stopStream(s){
 if(s){
  s.getTracks().forEach(t=>t.stop());
 }
}

async function camera(videoId,placeholderId){
 const v=$(videoId);
 try{
  const s=await navigator.mediaDevices.getUserMedia({
   video:{
    facingMode:'user',
    width:{ideal:640},
    height:{ideal:480}
   },
   audio:false
  });
  v.srcObject=s;
  await v.play();
  hideCameraPlaceholder(placeholderId);
  return s;
 }catch(e){
  setCameraPlaceholder(
   placeholderId,
   'Camera access nahi mila. Permission check karo.'
  );
  throw e;
 }
}

async function loadScript(url){
 return new Promise((resolve,reject)=>{
  const s=document.createElement('script');
  s.src=url;
  s.onload=resolve;
  s.onerror=reject;
  document.head.appendChild(s);
 });
}

async function loadFaceAPI(){
 try{
  await loadScript(
   'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/dist/face-api.js'
  );
  faceapi=window.faceapi;
 }catch(e){
  terminal('Primary AI library failed. Trying fallback.','warn');
  await loadScript(
   'https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/build/common-js/face-api.js'
  );
  faceapi=window.faceapi;
 }
 if(!faceapi)throw new Error('Face API load nahi hua');

 const nets=[
  faceapi.nets.tinyFaceDetector,
  faceapi.nets.faceLandmark68Net,
  faceapi.nets.faceRecognitionNet
 ];

 for(let i=0;i<nets.length;i++){
  try{
   await nets[i].loadFromUri(modelBase);
  }catch(e){
   if(modelBase===MODEL_URL){
    modelBase=MODEL_FALLBACK;
    for(let j=0;j<i;j++){
     await nets[j].loadFromUri(modelBase);
    }
    await nets[i].loadFromUri(modelBase);
   }else{
    throw e;
   }
  }
  terminal('AI model '+(i+1)+' loaded','ok');
 }
 modelsReady=true;
 setSystem('✓ AI Ready','ok');
 agentState('AI models ready','ok');
 terminal('Face recognition system ready','ok');
 $('startA').disabled=false;
 $('camR').disabled=false;
 $('photoA').disabled=false;
 $('photoR').disabled=false;
}

async function init(){
 load();
 renderAll();
 setSystem('⏳ AI models load ho rahe hain…');
 agentState('Loading AI models…','busy');
 terminal('Starting FaceTrack-X agent');
 try{
  await loadFaceAPI();
 }catch(e){
  console.error(e);
  setSystem('AI load failed','err');
  agentState('AI model load nahi hua','');
  terminal('Error: '+e.message,'warn');
  toast('Internet check karo, phir page reload karo.');
 }
}

function descriptorFromDetection(d){
 return Array.from(d.descriptor);
}

function averageDescriptors(ds){
 const n=ds.length;
 const len=ds[0].length;
 const out=new Array(len).fill(0);
 for(const d of ds){
  for(let i=0;i<len;i++)out[i]+=d[i]/n;
 }
 return out;
}

function distance(a,b){
 let sum=0;
 for(let i=0;i<a.length;i++){
  const v=a[i]-b[i];
  sum+=v*v;
 }
 return Math.sqrt(sum);
}

function matcher(desc){
 let best=null;
 let min=Infinity;
 people.forEach(p=>{
  if(!Array.isArray(p.desc))return;
  const d=distance(desc,p.desc);
  if(d<min){
   min=d;
   best=p;
  }
 });
 return min<0.55?{person:best,distance:min}:null;
}

async function detectFace(input){
 if(!modelsReady)throw new Error('AI models ready nahi hain');
 return await faceapi
  .detectSingleFace(
   input,
   new faceapi.TinyFaceDetectorOptions({
    inputSize:416,
    scoreThreshold:.45
   })
  )
  .withFaceLandmarks()
  .withFaceDescriptor();
}

async function captureSamples(video){
 const samples=[];
 for(let i=0;i<5;i++){
  setRMsg('Face sample '+(i+1)+' / 5 capture ho raha hai…');
  const d=await detectFace(video);
  if(!d)throw new Error('Face detect nahi hua. Camera ke saamne aao.');
  samples.push(descriptorFromDetection(d));
  await new Promise(r=>setTimeout(r,450));
 }
 return samples;
}

function renderPeople(){
 const body=$('pList');
 if(!people.length){
  body.innerHTML='<tr><td colspan="3" class="empty">Abhi koi registered nahi hai.</td></tr>';
  return;
 }
 body.innerHTML=people.map(p=>
  '<tr>'+
   '<td>'+esc(p.name)+'</td>'+
   '<td>'+esc(p.roll)+'</td>'+
   '<td><button class="x-btn" data-del="'+esc(p.id)+'">✕</button></td>'+
  '</tr>'
 ).join('');
 body.querySelectorAll('[data-del]').forEach(b=>{
  b.onclick=()=>{
   const id=b.dataset.del;
   if(!confirm('Is person ko delete karna hai?'))return;
   people=people.filter(p=>p.id!==id);
   logs=logs.filter(l=>l.pid!==id);
   save();
   renderAll();
   toast('Person deleted');
  };
 });
}

function renderStats(){
 const t=today();
 const todayLogs=logs.filter(l=>l.date===t);
 const present=new Set(todayLogs.map(l=>l.pid));
 $('sReg').textContent=people.length;
 $('sPre').textContent=present.size;
 $('sAbs').textContent=Math.max(0,people.length-present.size);
}

function renderAbsent(){
 const t=today();
 const present=new Set(
  logs.filter(l=>l.date===t).map(l=>l.pid)
 );
 const absent=people.filter(p=>!present.has(p.id));
 $('absList').innerHTML=absent.length?
  absent.map(p=>'<div>❌ '+esc(p.name)+' ('+esc(p.roll)+')</div>').join(''):
  '<div class="empty">Sabhi present hain 🎉</div>';
}

function renderLive(){
 const t=today();
 const rows=logs.filter(l=>l.date===t).slice().reverse().slice(0,10);
 $('liveLog').innerHTML=rows.length?
  rows.map(l=>
   '<tr><td>'+esc(l.name)+'</td>'+
   '<td>'+esc(l.roll)+'</td>'+
   '<td>'+esc(l.time)+'</td></tr>'
  ).join(''):
  '<tr><td class="empty">Aaj abhi attendance nahi lagi.</td></tr>';
}

function renderRecords(){
 const date=$('fDate').value;
 const q=$('fSearch').value.trim().toLowerCase();
 const rows=logs.filter(l=>
  (!date||l.date===date)&&
  (!q||l.name.toLowerCase().includes(q)||l.roll.toLowerCase().includes(q))
 ).slice().reverse();
 $('records').innerHTML=rows.length?
  rows.map(l=>
   '<tr>'+
    '<td>'+esc(l.name)+'</td>'+
    '<td>'+esc(l.roll)+'</td>'+
    '<td>'+esc(l.date)+'</td>'+
    '<td>'+esc(l.time)+'</td>'+
    '<td><span class="pill p">Present</span></td>'+
   '</tr>'
  ).join(''):
  '<tr><td colspan="5" class="empty">Koi record nahi mila.</td></tr>';
}

function renderAll(){
 renderPeople();
 renderStats();
 renderAbsent();
 renderLive();
 renderRecords();
 renderReport();
}

function markAttendance(p,source='Camera'){
 const t=today();
 if(logs.some(l=>l.pid===p.id&&l.date===t)){
  setMsg(p.name+' ki attendance aaj pehle se marked hai.');
  return false;
 }
 const l={
  pid:p.id,
  name:p.name,
  roll:p.roll,
  date:t,
  time:nowTime(),
  source
 };
 logs.push(l);
 save();
 renderAll();
 setMsg('✓ '+p.name+' ki attendance mark ho gayi!');
 toast(p.name+' present marked');
 terminal('Attendance marked: '+p.name,'ok');
 return true;
}

async function attendanceDetect(video){
 if(busyA||!streamA)return;
 busyA=true;
 try{
  agentState('Face scan running…','busy');
  pipeStep(0);
  const d=await detectFace(video);
  if(d){
   pipeStep(1);
   terminal('Face detected');
   pipeStep(2);
   const m=matcher(descriptorFromDetection(d));
   pipeStep(3);
   if(m){
    pipeStep(4);
    markAttendance(m.person);
    agentState('Matched: '+m.person.name,'ok');
   }else{
    setMsg('Unknown face. Pehle register karo.');
    agentState('Unknown face','');
    terminal('No matching registered face','warn');
   }
  }else{
   setMsg('Face detect nahi hua. Camera ke saamne aao.');
  }
 }catch(e){
  console.error(e);
  setMsg('Detection error: '+e.message);
 }finally{
  busyA=false;
 }
}

async function startAttendance(){
 if(!modelsReady)return;
 try{
  streamA=await camera('v1','ph1');
  $('startA').disabled=true;
  $('stopA').disabled=false;
  $('photoA').disabled=false;
  $('v1').onloadedmetadata=()=>{
   $('c1').width=$('v1').videoWidth;
   $('c1').height=$('v1').videoHeight;
  };
  setMsg('Camera ready. Face camera ki taraf rakho.');
  terminal('Attendance camera started','ok');
  window.attTimer=setInterval(()=>{
   if(streamA)attendanceDetect($('v1'));
  },1600);
 }catch(e){
  $('camErr').style.display='block';
  $('camErr').textContent=e.message;
  toast('Camera start nahi hua');
 }
}

function stopAttendance(){
 stopStream(streamA);
 streamA=null;
 clearInterval(window.attTimer);
 $('v1').srcObject=null;
 $('startA').disabled=false;
 $('stopA').disabled=true;
 setCameraPlaceholder('ph1','Camera band hai. "Start Attendance" dabao.');
 setMsg('Attendance camera stopped.');
 agentState('Waiting for scan','');
}

async function startRegisterCamera(){
 if(!modelsReady)return;
 try{
  streamR=await camera('v2','ph2');
  $('capR').disabled=false;
  setRMsg('Camera ready. Face ko center me rakho.');
 }catch(e){
  setRMsg('Camera error: '+e.message);
 }
}

function stopRegisterCamera(){
 stopStream(streamR);
 streamR=null;
 $('v2').srcObject=null;
 $('capR').disabled=true;
 setCameraPlaceholder('ph2','Camera start karo');
}

async function registerSamples(samples){
 const name=$('rName').value.trim();
 const roll=$('rRoll').value.trim();
 if(!name||!roll){
  setRMsg('Naam aur Roll / ID dono bharo.');
  return;
 }
 if(people.some(p=>p.roll.toLowerCase()===roll.toLowerCase())){
  setRMsg('Ye Roll / ID pehle se registered hai.');
  return;
 }
 const desc=averageDescriptors(samples);
 const p={
  id:'p'+Date.now(),
  name,
  roll,
  desc
 };
 people.push(p);
 save();
 renderAll();
 setRMsg('✓ '+name+' successfully registered!');
 toast('Registration successful');
 terminal('Registered: '+name,'ok');
 $('rName').value='';
 $('rRoll').value='';
}

async function captureRegister(){
 if(busyR||!streamR)return;
 busyR=true;
 $('capR').disabled=true;
 try{
  agentState('Capturing face samples…','busy');
  const samples=await captureSamples($('v2'));
  await registerSamples(samples);
  agentState('Registration complete','ok');
 }catch(e){
  setRMsg(e.message);
  toast('Face capture failed');
 }finally{
  busyR=false;
  $('capR').disabled=!streamR;
 }
}

function imageFromFile(file){
 return new Promise((resolve,reject)=>{
  const img=new Image();
  img.onload=()=>resolve(img);
  img.onerror=reject;
  img.src=URL.createObjectURL(file);
 });
}

async function photoAttendance(file){
 if(!file)return;
 try{
  const img=await imageFromFile(file);
  const d=await detectFace(img);
  if(!d){
   setMsg('Photo me face detect nahi hua.');
   return;
  }
  const m=matcher(descriptorFromDetection(d));
  if(!m){
   setMsg('Unknown face. Pehle register karo.');
   return;
  }
  markAttendance(m.person,'Photo');
 }catch(e){
  setMsg('Photo error: '+e.message);
 }
}

async function photoRegister(files){
 const name=$('rName').value.trim();
 const roll=$('rRoll').value.trim();
 if(!name||!roll){
  setRMsg('Naam aur Roll / ID dono bharo.');
  return;
 }
 if(people.some(p=>p.roll.toLowerCase()===roll.toLowerCase())){
  setRMsg('Ye Roll / ID pehle se registered hai.');
  return;
 }
 const ds=[];
 try{
  for(const file of files){
   const img=await imageFromFile(file);
   const d=await detectFace(img);
   if(d)ds.push(descriptorFromDetection(d));
  }
  if(!ds.length){
   setRMsg('Kisi photo me face detect nahi hua.');
   return;
  }
  await registerSamples(ds);
 }catch(e){
  setRMsg('Photo registration error: '+e.message);
 }
}
