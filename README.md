<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Autoidentificação</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #4facfe, #00f2fe);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    background: white;
    width: 95%;
    max-width: 500px;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

h1 {
    text-align: center;
    margin-bottom: 10px;
}

.subtitulo {
    text-align: center;
    font-size: 14px;
    color: #555;
    margin-bottom: 20px;
}

.pergunta {
    margin-bottom: 20px;
}

.pergunta h3 {
    margin-bottom: 8px;
}

.opcoes label {
    display: block;
    margin-bottom: 5px;
    cursor: pointer;
}

input[type="text"], input[type="number"] {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    border-radius: 8px;
    border: 1px solid #ccc;
}

button {
    width: 100%;
    padding: 12px;
    background: #4facfe;
    border: none;
    color: white;
    border-radius: 10px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #3793e0;
}

#msg {
    margin-top: 15px;
    text-align: center;
    font-weight: bold;
    color: green;
}
</style>
</head>

<body>

<div class="container">

<h1>Autoidentificação</h1>
<p class="subtitulo">Suas respostas são privadas neste dispositivo</p>

<!-- RAÇA -->
<div class="pergunta">
<h3>Raça/Cor</h3>
<div class="opcoes">
<label><input type="radio" name="raca" value="Branco"> Branco</label>
<label><input type="radio" name="raca" value="Preto"> Preto</label>
<label><input type="radio" name="raca" value="Pardo"> Pardo</label>
<label><input type="radio" name="raca" value="Amarelo"> Amarelo</label>
<label><input type="radio" name="raca" value="Indígena"> Indígena</label>
<label><input type="radio" name="raca" value="Prefiro não dizer"> Prefiro não dizer</label>
</div>
</div>

<!-- GÊNERO -->
<div class="pergunta">
<h3>Gênero</h3>
<div class="opcoes">
<label><input type="radio" name="genero" value="Masculino"> Masculino</label>
<label><input type="radio" name="genero" value="Feminino"> Feminino</label>
<label><input type="radio" name="genero" value="Outro"> Outro</label>
<input type="text" id="outroGenero" placeholder="Se outro, escreva aqui">
<label><input type="radio" name="genero" value="Prefiro não dizer"> Prefiro não dizer</label>
</div>
</div>

<!-- SEXUALIDADE -->
<div class="pergunta">
<h3>Sexualidade</h3>
<div class="opcoes">
<label><input type="radio" name="sexualidade" value="Heterossexual"> Heterossexual</label>
<label><input type="radio" name="sexualidade" value="Homossexual"> Homossexual</label>
<label><input type="radio" name="sexualidade" value="Bissexual"> Bissexual</label>
<label><input type="radio" name="sexualidade" value="Outro"> Outro</label>
<label><input type="radio" name="sexualidade" value="Prefiro não dizer"> Prefiro não dizer</label>
</div>
</div>

<!-- IDADE -->
<div class="pergunta">
<h3>Idade</h3>
<input type="number" id="idade" placeholder="Digite sua idade">
</div>

<button onclick="enviar()">Enviar</button>

<p id="msg"></p>

</div>

<script>
function enviar() {
    let raca = document.querySelector('input[name="raca"]:checked');
    let genero = document.querySelector('input[name="genero"]:checked');
    let sexualidade = document.querySelector('input[name="sexualidade"]:checked');
    let idade = document.getElementById("idade").value;
    let outroGenero = document.getElementById("outroGenero").value;

    if (!raca || !genero || !sexualidade || idade === "") {
        alert("Preencha todas as informações!");
        return;
    }

    let generoFinal = genero.value;
    if (genero.value === "Outro" && outroGenero !== "") {
        generoFinal = outroGenero;
    }

    let dados = {
        raca: raca.value,
        genero: generoFinal,
        sexualidade: sexualidade.value,
        idade: idade
    };

    localStorage.setItem("dados", JSON.stringify(dados));

    document.getElementById("msg").innerText = "Respostas salvas com sucesso!";
}
</script>

</body>
</html>