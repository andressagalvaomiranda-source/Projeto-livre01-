# Projeto-livre01
-<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mundo Animal</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <h1>🐾 Mundo Animal</h1>
  <p>Conheça alguns animais incríveis!</p>
</header>

<div class="botoes">
  <button onclick="filtrar('todos')">Todos</button>
  <button onclick="filtrar('mamifero')">Mamíferos</button>
  <button onclick="filtrar('ave')">Aves</button>
  <button onclick="filtrar('marinho')">Marinhos</button>
</div>

<div class="cards" id="cards"></div>

<script src="script.js"></script>
</body>
</html> 
body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:#eef7ee;
}

header{
    background:#2e8b57;
    color:white;
    text-align:center;
    padding:20px;
}

.botoes{
    text-align:center;
    margin:20px;
}

button{
    padding:10px 18px;
    margin:5px;
    border:none;
    border-radius:8px;
    background:#2e8b57;
    color:white;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#256d46;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:20px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 10px rgba(0,0,0,.2);
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
}

.card img{
    width:100%;
    height:200px;
    object-fit:cover;
}

.card h2{
    margin:10px;
}

.card p{
    margin:10px;
}
const animais = [
{
nome:"Leão",
tipo:"mamifero",
imagem:"https://images.unsplash.com/photo-1546182990-dffeafbe841d?w=600",
descricao:"Conhecido como o rei da selva."
},
{
nome:"Águia",
tipo:"ave",
imagem:"https://images.unsplash.com/photo-1501706362039-c6e80948bb2f?w=600",
descricao:"Possui visão extremamente apurada."
},
{
nome:"Golfinho",
tipo:"marinho",
imagem:"https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=600",
descricao:"Animal inteligente e muito sociável."
},
{
nome:"Elefante",
tipo:"mamifero",
imagem:"https://images.unsplash.com/photo-1557050543-4d5f4e07ef46?w=600",
descricao:"O maior mamífero terrestre."
},
{
nome:"Pinguim",
tipo:"ave",
imagem:"https://images.unsplash.com/photo-1517783999520-f068d7431a60?w=600",
descricao:"Ave que não voa e vive em regiões frias."
},
{
nome:"Tartaruga Marinha",
tipo:"marinho",
imagem:"https://images.unsplash.com/photo-1437622368342-7a3d73a34c8f?w=600",
descricao:"Pode viver por muitas décadas."
}
];

function mostrar(lista){
const cards = document.getElementById("cards");

cards.innerHTML="";

lista.forEach(animal=>{
cards.innerHTML += `
<div class="card">
<img src="${animal.imagem}" alt="${animal.nome}">
<h2>${animal.nome}</h2>
<p>${animal.descricao}</p>
</div>
`;
});
}

function filtrar(tipo){
if(tipo==="todos"){
mostrar(animais);
}else{
mostrar(animais.filter(a=>a.tipo===tipo));
}
}

mostrar(animais);
