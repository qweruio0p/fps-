# fps-
팀장 경메제
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<style>
body {
  background:#222;
  color:#fff;
  font-family:맑은고딕;
}
.box {
  max-width:320px;
  margin:auto;
  background:#333;
  padding:20px;
  border-radius:10px;
}
input,button {
  width:100%;
  margin-top:5px;
  padding:8px;
}
button {
  background:#ff9800;
  font-weight:bold;
}
</style>
</head>

<body>
<div class="box">
  <h2>🎮 사람 뽑기</h2>
  <input id="name" placeholder="이름 입력">
  <button onclick="add()">추가</button>
  <div id="list"></div>
  <input id="count" type="number" value="1">
  <button onclick="pick()">뽑기!</button>
  <div id="result"></div>
</div>

<script>
let people=[];
function add(){
  let n=document.getElementById("name").value;
  if(n==="")return;
  people.push(n);
  document.getElementById("name").value="";
  document.getElementById("list").innerHTML=people.join("<br>");
}
function pick(){
  let c=document.getElementById("count").value;
  if(c>people.length){alert("인원 부족");return;}
  people.sort(()=>Math.random()-0.5);
  document.getElementById("result").innerText=
    "당첨자: "+people.slice(0,c).join(", ");
}
</script>
</body>
</html>
