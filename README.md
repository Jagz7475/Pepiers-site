<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Plaquita para Mascotas</title>

<style>

body{
font-family: New Times Roman, Helvetica, sans-serif;
background: linear-gradient(135deg,#d3d3d3,#2193b0);
display:flex;
justify-content:center;
align-items:center;
height:100vh;
margin:0;
}

.contenedor{
background:white;
padding:30px;
border-radius:15px;
width:350px;
box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

h1{
text-align:center;
color:#2193b0;
}

label{
font-weight:bold;
margin-top:10px;
display:block;
}

input,select{
width:100%;
padding:8px;
margin-top:5px;
border-radius:8px;
border:1px solid #ccc;
}

button{
width:100%;
margin-top:20px;
padding:12px;
border:none;
border-radius:10px;
background:#25D366;
color:white;
font-size:16px;
cursor:pointer;
transition:0.3s;
}

button:hover{
background:#1ebe5d;
}

</style>
</head>

<body>

<div class="contenedor">

<h1>🐾 Plaquita para Mascotas</h1>

<label>Color de la plaquita</label>
<input type="text" id="color">

<label>Tamaño</label>
<select id="tamano">
<option value="">Selecciona</option>
<option value="Hueso chico">Hueso chico</option>
<option value="Hueso mediano">Hueso mediano</option>
<option value="Hueso grande">Hueso grande</option>
<option value="Carita de gato">Carita de gato</option>
<option value="Hueso con huellita">Hueso con huellita</option>
</select>

<label>Nombre de la mascota</label>
<input type="text" id="nombre">

<label>Número telefónico</label>
<input type="text" id="telefono">

<label>Decoración</label>
<select id="decoracion">
<option value="">Selecciona</option>
<option value="Mariposas">Mariposas</option>
<option value="Estrellas">Estrellas</option>
<option value="Diamantina">Diamantina</option>
</select>

<button onclick="enviarPedido()">Enviar pedido por WhatsApp</button>

</div>

<script>

function enviarPedido(){

let color=document.getElementById("color").value;
let tamano=document.getElementById("tamano").value;
let nombre=document.getElementById("nombre").value;
let telefono=document.getElementById("telefono").value;
let decoracion=document.getElementById("decoracion").value;

if(color=="" || tamano=="" || nombre=="" || telefono=="" || decoracion==""){
alert("Por favor llena todos los campos");
return;
}

let mensaje="Hola, quiero pedir una plaquita para mascota:%0A%0A";
mensaje+="Color: "+color+"%0A";
mensaje+="Tipo de plaquita: "+tamano+"%0A";
mensaje+="Nombre de la mascota: "+nombre+"%0A";
mensaje+="Telefono: "+telefono+"%0A";
mensaje+="Decoracion: "+decoracion;

let numero="523332561637";

let url="https://wa.me/"+numero+"?text="+mensaje;

window.open(url,"_blank");

}

</script>

</body>
</html>
