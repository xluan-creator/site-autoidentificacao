<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Autoidentificação</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
    text-align: center;
}

.container {
    max-width: 500px;
    margin: auto;
    background: white;
    color: black;
    padding: 20px;
    border-radius: 12px;
}

button {
    margin-top: 15px;
    padding: 10px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
}
</style>
</head>

<body>

<div class="container">
<h2>Autoidentificação</h2>

<p>Raça:</p>
<input type="radio" name="raca" value="Branco"> Branco<br>
<input type="radio" name="raca" value="Preto"> Preto<br>
<input type="radio" name="raca" value="Pardo"> Pardo<br>

<p>Gênero:</p>
<input type="radio" name="genero" value="Masculino"> Masculino<br>
<input type="radio" name="genero" value="Feminino"> Feminino<br>

<br>
<button onclick="salvar()">Enviar</button>

<p id="msg"></p>
</div>

<script>
function salvar() {
    let raca = document.querySelector('input[name="raca"]:checked');
    let genero = document.querySelector('input[name="genero"]:checked');

    if (!raca || !genero) {
        alert("Preencha tudo!");
        return;
    }

    document.getElementById("msg").innerHTML = "Resposta enviada!";
}
</script>

</body>
</html>