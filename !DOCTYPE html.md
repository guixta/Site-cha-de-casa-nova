<!DOCTYPE html>  
<html lang="pt-BR">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Chá de Casa Nova | Ana & Gustavo</title>  
  
<style>  
:root {  
  --rosa:#F4C2C2;  
  --azul:#CDE7F0;  
  --menta:#DFF2EA;  
  --creme:#FFF7E9;  
  --cinza:#6B6B6B;  
}  
  
body{  
  margin:0;  
  font-family:Poppins,Arial,sans-serif;  
  background:var(--creme);  
  color:var(--cinza);  
}  
  
header{  
  text-align:center;  
  padding:40px 20px;  
  background:linear-gradient(135deg,var(--rosa),var(--azul));  
}  
  
header h1{margin:0;font-size:2rem}  
header p{margin:8px 0}  
  
.container{  
  max-width:900px;  
  margin:auto;  
  padding:20px;  
}  
  
.grid{  
  display:grid;  
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));  
  gap:16px;  
}  
  
.card{  
  background:#fff;  
  border-radius:14px;  
  padding:14px;  
  text-align:center;  
  box-shadow:0 8px 20px rgba(0,0,0,.06);  
}  
  
.card img{  
  width:100%;  
  height:140px;  
  object-fit:cover;  
  border-radius:12px;  
}  
  
button{  
  margin-top:10px;  
  padding:10px 16px;  
  border:none;  
  border-radius:20px;  
  background:var(--menta);  
  cursor:pointer;  
}  
  
button:disabled{  
  background:#ddd;  
  cursor:not-allowed;  
}  
  
.modal{  
  position:fixed;  
  inset:0;  
  background:rgba(0,0,0,.5);  
  display:none;  
  align-items:center;  
  justify-content:center;  
}  
  
.modal-content{  
  background:#fff;  
  padding:20px;  
  border-radius:16px;  
  width:90%;  
  max-width:380px;  
}  
  
.modal-content input,  
.modal-content textarea{  
  width:100%;  
  margin-bottom:10px;  
  padding:10px;  
  border-radius:10px;  
  border:1px solid #ccc;  
}  
  
footer{  
  text-align:center;  
  padding:20px;  
  font-size:.85rem;  
}  
</style>  
</head>  
  
<body>  
  
<header>  
  <h1>💖 Chá de Casa Nova</h1>  
  <p>Ana & Gustavo</p>  
  <p>Estamos começando um novo lar e ficaremos felizes com seu carinho.</p>  
</header>  
  
<div class="container">  
  <h2>🎁 Lista de Presentes</h2>  
  <div class="grid" id="lista"></div>  
</div>  
  
<div class="modal" id="modal">  
  <div class="modal-content">  
    <h3>Confirmar Presente</h3>  
    <input id="nome" placeholder="Seu nome">  
    <input id="contato" placeholder="WhatsApp ou e-mail">  
    <textarea id="mensagem" placeholder="Mensagem (opcional)"></textarea>  
    <button onclick="confirmar()">Confirmar</button>  
  </div>  
</div>  
  
<footer>  
  Obrigado por fazer parte do nosso novo começo 💕  
</footer>  
  
<script>  
const presentes=[  
 {id:1,nome:"Jogo de Panelas",cat:"Cozinha",img:"https://via.placeholder.com/400",status:"livre"},  
 {id:2,nome:"Liquidificador",cat:"Cozinha",img:"https://via.placeholder.com/400",status:"livre"},  
 {id:3,nome:"Jogo de Cama",cat:"Quarto",img:"https://via.placeholder.com/400",status:"livre"}  
];  
  
let atual=null;  
  
function render(){  
 const lista=document.getElementById("lista");  
 lista.innerHTML="";  
 presentes.forEach(p=>{  
  const c=document.createElement("div");  
  c.className="card";  
  c.innerHTML=`  
   <img src="${p.img}">  
   <h3>${p.nome}</h3>  
   <small>${p.cat}</small><br>  
   <button ${p.status!=="livre"?"disabled":""}>  
    ${p.status==="livre"?"Quero presentear 💝":"Já escolhido 💖"}  
   </button>`;  
  if(p.status==="livre"){  
    c.querySelector("button").onclick=()=>abrir(p);  
  }  
  lista.appendChild(c);  
 });  
}  
  
function abrir(p){  
 atual=p;  
 document.getElementById("modal").style.display="flex";  
}  
  
function confirmar(){  
 if(!nome.value||!contato.value){  
  alert("Preencha nome e contato");  
  return;  
 }  
 atual.status="ocupado";  
 modal.style.display="none";  
 nome.value=contato.value=mensagem.value="";  
 render();  
}  
  
render();  
</script>  
  
</body>  
</html>  
