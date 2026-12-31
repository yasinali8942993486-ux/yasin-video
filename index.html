<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>YASIN VIDEO</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
body{margin:0;font-family:sans-serif;background:#0f0f0f;color:#fff;padding-bottom:30px}
header{padding:16px;font-size:24px;font-weight:bold;color:#ff0033}
.profile{text-align:center;padding:10px}
.profile img{width:110px;height:110px;border-radius:50%;object-fit:cover;background:#333;border:3px solid #ff0033}
.tabs{display:flex;gap:8px;padding:0 16px}
.tabs button{flex:1}
.box{padding:16px}
input,button{width:100%;padding:14px;margin:6px 0;border-radius:10px;border:0;font-size:16px;box-sizing:border-box}
button{background:#ff0033;color:#fff;font-weight:bold}
.gray{background:#333}
.card{margin:16px;background:#1c1c1c;border-radius:14px;overflow:hidden}
video{width:100%;max-height:70vh;background:#000}
.info{padding:12px}
.uname{color:#4da3ff;font-weight:bold;font-size:18px;cursor:pointer}
.comment{background:#2a2a2a;padding:8px;border-radius:8px;margin:6px 0;display:flex;gap:8px;align-items:center}
.comment img{width:34px;height:34px;border-radius:50%;object-fit:cover;background:#555}
</style>
</head>
<body>
<header>YASIN VIDEO</header>
<div class="profile">
<img id="avatar" src="">
<h3 id="pname">আমার প্রোফাইল</h3>
<p id="pcount"></p>
</div>
<div class="tabs">
<button onclick="showAll()">সব ভিডিও</button>
<button class="gray" onclick="showProfile()">আমার প্রোফাইল</button>
</div>
<div class="box">
<input id="name" placeholder="তোমার নাম" oninput="saveName()">
<input id="photo" type="file" accept="image/*">
<button class="gray" onclick="uploadPhoto()">ছবি বসাও</button>
<input id="title" placeholder="ভিডিওর নাম">
<input id="file" type="file" accept="video/*">
<button onclick="uploadVideo()">ভিডিও আপলোড করো</button>
<p id="msg"></p>
</div>
<h3 id="heading" style="padding:0 16px">সব ভিডিও</h3>
<div id="list"></div>
<script>
const db=supabase.createClient("https://tygxdcnldpxqpbfsfpxp.supabase.co","sb_publishable_zOV1Be4PoGQa7cNGtq0REw_LZE3oaQu");
let allVideos=[],mode="all",profileUser="";
document.getElementById("name").value=localStorage.getItem("myname")||"";
document.getElementById("avatar").src=localStorage.getItem("myphoto")||"";
function saveName(){
const n=document.getElementById("name").value.trim();
localStorage.setItem("myname",n);
if(mode!=="profile"){document.getElementById("pname").textContent=n||"আমার প্রোফাইল";}
}
saveName();
function esc(s){return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;");}
async function uploadPhoto(){
const f=document.getElementById("photo").files[0];
const msg=document.getElementById("msg");
if(!f){msg.textContent="আগে একটা ছবি বেছে নাও";return;}
msg.textContent="ছবি বসছে, অপেক্ষা করো...";
const path="photo_"+Date.now()+"_"+f.name.replace(/[^a-zA-Z0-9.]/g,"_");
const up=await db.storage.from("videos").upload(path,f);
if(up.error){msg.textContent=up.error.message;return;}
const url=db.storage.from("videos").getPublicUrl(path).data.publicUrl;
localStorage.setItem("myphoto",url);
document.getElementById("avatar").src=url;
msg.textContent="হয়ে গেছে! ছবিটা প্রোফাইলে বসে গেল।";
}
async function loadVideos(){
const r=await db.from("videos").select("*").order("created_at",{ascending:false});
if(r.error){document.getElementById("list").innerHTML="<p style='padding:16px'>"+r.error.message+"</p>";return;}
allVideos=r.data;render();
}
function findPhoto(user){
if(user===(localStorage.getItem("myname")||""))return localStorage.getItem("myphoto")||"";
for(const v of allVideos){for(const c of (v.comments||[])){if(c.name===user&&c.avatar)return c.avatar;}}
return "";
}
function render(){
let videos=allVideos;
if(mode==="profile"){
document.getElementById("heading").textContent=profileUser+" এর সব ভিডিও";
document.getElementById("pname").textContent=profileUser;
document.getElementById("avatar").src=findPhoto(profileUser);
videos=allVideos.filter(v=>(v.username||"").trim()===profileUser);
document.getElementById("pcount").textContent=videos.length+" টা ভিডিও";
}else{
document.getElementById("heading").textContent="সব ভিডিও";
document.getElementById("pname").textContent=document.getElementById("name").value.trim()||"আমার প্রোফাইল";
document.getElementById("avatar").src=localStorage.getItem("myphoto")||"";
document.getElementById("pcount").textContent="";
}
const list=document.getElementById("list");
if(!videos.length){list.innerHTML="<p style='padding:16px'>এখানে এখনো কোনো ভিডিও নেই।</p>";return;}
list.innerHTML=videos.map(v=>{
const comments=(v.comments||[]).map(c=>'<div class="comment">'+(c.avatar?'<img src="'+c.avatar+'">':'')+'<span><b>'+esc(c.name)+':</b> '+esc(c.text)+'</span></div>').join("");
return '<div class="card"><video src="'+v.video_url+'" controls playsinline></video><div class="info"><span class="uname" onclick="openProfile(decodeURIComponent(\''+encodeURIComponent(v.username||"")+'\'))">'+esc(v.username||"")+'</span><br><b>'+esc(v.title||"ভিডিও")+'</b><button onclick="likeVideo(\''+v.id+'\','+(v.likes||0)+')">❤️ লাইক ('+(v.likes||0)+')</button>'+comments+'<input id="c_'+v.id+'" placeholder="কমেন্ট লেখো"><button class="gray" onclick="addComment(\''+v.id+'\')">কমেন্ট করো</button></div></div>';
}).join("");
}
function showAll(){mode="all";render();window.scrollTo(0,0);}
function openProfile(user){
if(!user)return;
profileUser=user.trim();mode="profile";render();window.scrollTo(0,0);
}
function showProfile(){
const myname=document.getElementById("name").value.trim();
if(!myname){alert("আগে উপরে তোমার নাম লেখো");return;}
openProfile(myname);
}
async function likeVideo(id,likes){
const r=await db.from("videos").update({likes:likes+1}).eq("id",id);
if(r.error){alert(r.error.message);return;}
loadVideos();
}
async function addComment(id){
const text=document.getElementById("c_"+id).value.trim();
const name=document.getElementById("name").value.trim()||"অতিথি";
if(!text){alert("আগে কমেন্ট লেখো");return;}
const v=allVideos.find(x=>String(x.id)===String(id));
const comments=(v.comments||[]).concat([{name:name,text:text,avatar:localStorage.getItem("myphoto")||""}]);
const r=await db.from("videos").update({comments:comments}).eq("id",id);
if(r.error){alert(r.error.message);return;}
loadVideos();
}
async function uploadVideo(){
const f=document.getElementById("file").files[0];
const msg=document.getElementById("msg");
const name=document.getElementById("name").value.trim();
if(!name){msg.textContent="আগে তোমার নাম লেখো";return;}
if(!f){msg.textContent="আগে একটা ভিডিও বেছে নাও";return;}
msg.textContent="আপলোড হচ্ছে, অপেক্ষা করো...";
const path=Date.now()+"_"+f.name.replace(/[^a-zA-Z0-9.]/g,"_");
const up=await db.storage.from("videos").upload(path,f);
if(up.error){msg.textContent=up.error.message;return;}
const url=db.storage.from("videos").getPublicUrl(path).data.publicUrl;
const ins=await db.from("videos").insert({title:document.getElementById("title").value,username:name,video_url:url});
if(ins.error){msg.textContent=ins.error.message;return;}
msg.textContent="হয়ে গেছে! ভিডিওটা তোমার প্রোফাইলে থেকে গেল।";
profileUser=name;mode="profile";loadVideos();
}
loadVideos();
</script>
</body>
</html>
