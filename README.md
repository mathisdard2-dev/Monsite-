<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Mini IA</title>

<style>
body{
font-family: Arial;
text-align:center;
background:#f0f0f0;
}

#boite{
margin-top:100px;
}

input{
padding:10px;
width:200px;
}

button{
padding:10px;
}

#reponse{
margin-top:20px;
font-size:20px;
}
</style>
</head>

<body>

<div id="boite">

<h1>Mini IA 🤖</h1>

<input id="question" placeholder="Pose ta question">

<button onclick="ia()">Envoyer</button>

<p id="reponse"></p>

</div>

<script>

function ia(){

let q = document.getElementById("question").value.toLowerCase();
let r = "Je ne comprends pas.";

if(q.includes("bonjour")){
r = "Bonjour 👋";
}

else if(q.includes("ça va")){
r = "Oui ça va bien !";
}

else if(q.includes("ton nom")){
r = "Je suis une mini IA.";
}

document.getElementById("reponse").innerText = r;

}

</script>

</body>
</html>
