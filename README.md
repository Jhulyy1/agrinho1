<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agro Quest - Calculadora de Sementes</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <header>
        <h1>🌾 Agro Quest</h1>
        <p>Organização e Precisão no Campo</p>
    </header>

    <main class="container">
        <section class="card">
            <h2>Calculadora de Sementes</h2>
            <p class="instrucoes">Insira os dados abaixo para calcular a quantidade necessária para o seu plantio.</p>
            
            <form id="form-calculadora">
                <div class="grupo-input">
                    <label for="area">Área do Plantio (em Hectares):</label>
                    <input type="number" id="area" step="0.1" placeholder="Ex: 5.5" requ// Aguarda o usuário clicar no botão de calcular
document.getElementById('btn-calcular').addEventListener('click', function() {
    
    // Captura os dados digitados nos inputs
    const campoArea = document.getElementById('area');
    const campoDensidade = document.getElementById('densidade');
    
    const areaHectares = parseFloat(campoArea.value);
    const densidadeSementes = parseInt(campoDensidade.value);

    // Elementos que vão exibir a resposta
    const divResultado = document.getElementById('resultado');
    const spanArea = document.getElementById('res-area');
    const spanTotal = document.getElementById('total-sementes');

    /* ==========================================
       VALIDAÇÃO DE ERROS (Boa prática de mercado)
       ========================================== */
    if (isNaN(areaHectares) || isNaN(densidadeSementes) || areaHectares <= 0 || densidadeSementes <= 0) {
        alert("⚠️ Por favor, insira valores válidos e maiores que zero em todos os campos.");
        return; // Interrompe a execução para não fazer conta errada
    }

    /* ==========================================
       LÓGICA MATEMÁTICA
       ========================================== */
    // 1 Hectare equivale a exatamente 10.000 metros quadrados
    const metroQuadradoPorHectare = 10000;
    
    // Calcula o total de metros quadrados da propriedade
    const totalMetrosQuadrados = areaHectares * metroQuadradoPorHectare;
    
    // Calcula a quantidade total de sementes necessárias
    const totalSementesNecessarias = totalMetrosQuadrados * densidadeSementes;

    /* ==========================================
       EXIBIÇÃO DOS RESULTADOS NA TELA
       ========================================== */
    // .toLocaleString('pt-BR') adiciona os pontos de milhar automaticamente (ex: 100.000)
    spanArea.textContent = areaHectares.toLocaleString('pt-BR');
    spanTotal.textContent = totalSementesNecessarias.toLocaleString('pt-BR');

    // Remove a classe 'hidden' do CSS para fazer o bloco de resposta aparecer
    divResultado.classList.remove('hidden');
});ired>
                </div>

                <div class="grupo-input">
                    <label for="densidade">Sementes por Metro Quadrado ($m^2$):</label>
                    <input type="number" id="densidade" placeholder="Ex: 20" required>
                </div>

                <button type="button" id="btn-calcular">Calcular Total de Sementes</button>
            </form>

            <div id="resultado" class="hidden">
                <h3>📋 Resultado do Planejamento</h3>
                <p>Para uma área de <span id="res-area">0</span> hectares, você precisará de:</p>
                <div class="destaque-resultado">
                    <span id="total-sementes">0</span> sementes
                </div>
                <small>*Cálculo baseado em $1 \text{ hectare} = 10.000 m^2$.</small>
            </div>
        </section>
    </main>

    <footer>
        <p>Projeto Agro Quest &copy; 2026 - Estrutura Padrão de Mercado</p>
    </footer>

    <script src="js/calculadora-sementes.js"></script>
</body>
</html>/* ==========================================
   RESET E CONFIGURAÇÕES GLOBAIS
   ========================================== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f1f5f2; /* Tom cinza esverdeado claro background */
    color: #2b3a32; /* Verde escuro quase preto para leitura confortável */
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    min-height: 100vh;
    padding: 20px;
}

/* ==========================================
   HEADER & FOOTER
   ========================================== */
header {
    text-align: center;
    margin-top: 20px;
    margin-bottom: 20px;
}

header h1 {
    font-size: 2.5rem;
    color: #2e7d32; /* Verde padrão Agro */
    margin-bottom: 5px;
}

header p {
    color: #666;
    font-style: italic;
}

footer {
    margin-top: 40px;
    font-size: 0.85rem;
    color: #888;
    text-align: center;
}

/* ==========================================// Aguarda o usuário clicar no botão de calcular
document.getElementById('btn-calcular').addEventListener('click', function() {
    
    // Captura os dados digitados nos inputs
    const campoArea = document.getElementById('area');
    const campoDensidade = document.getElementById('densidade');
    
    const areaHectares = parseFloat(campoArea.value);
    const densidadeSementes = parseInt(campoDensidade.value);

    // Elementos que vão exibir a resposta
    const divResultado = document.getElementById('resultado');
    const spanArea = document.getElementById('res-area');
    const spanTotal = document.getElementById('total-sementes');

    /* ==========================================
       VALIDAÇÃO DE ERROS (Boa prática de mercado)
       ========================================== */
    if (isNaN(areaHectares) || isNaN(densidadeSementes) || areaHectares <= 0 || densidadeSementes <= 0) {
        alert("⚠️ Por favor, insira valores válidos e maiores que zero em todos os campos.");
        return; // Interrompe a execução para não fazer conta errada
    }

    /* ==========================================
       LÓGICA MATEMÁTICA
       ========================================== */
    // 1 Hectare equivale a exatamente 10.000 metros quadrados
    const metroQuadradoPorHectare = 10000;
    
    // Calcula o total de metros quadrados da propriedade
    const totalMetrosQuadrados = areaHectares * metroQuadradoPorHectare;
    
    // Calcula a quantidade total de sementes necessárias
    const totalSementesNecessarias = totalMetrosQuadrados * densidadeSementes;

    /* ==========================================
       EXIBIÇÃO DOS RESULTADOS NA TELA
       ========================================== */
    // .toLocaleString('pt-BR') adiciona os pontos de milhar automaticamente (ex: 100.000)
    spanArea.textContent = areaHectares.toLocaleString('pt-BR');
    spanTotal.textContent = totalSementesNecessarias.toLocaleString('pt-BR');

    // Remove a classe 'hidden' do CSS para fazer o bloco de resposta aparecer
    divResultado.classList.remove('hidden');
});
   LAYOUT DO CARD (FORMULÁRIO)
   ========================================== */
.container {
    width: 100%;
    max-width: 480px;
}

.card {
    background: #ffffff;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 8px 24px rgba(46, 125, 50, 0.08); /* Sombra suave esverdeada */
    border-top: 6px solid #2e7d32; /* Linha de destaque no topo */
}

.card h2 {
    color: #1b5e20;
    margin-bottom: 8px;
    font-size: 1.6rem;
}

.instrucoes {
    font-size: 0.9rem;
    color: #666;
    margin-bottom: 20px;
}

/* ==========================================
   FORMULÁRIO E INPUTS
   ========================================== */
form {// Aguarda o usuário clicar no botão de calcular
document.getElementById('btn-calcular').addEventListener('click', function() {
    
    // Captura os dados digitados nos inputs
    const campoArea = document.getElementById('area');
    const campoDensidade = document.getElementById('densidade');
    
    const areaHectares = parseFloat(campoArea.value);
    const densidadeSementes = parseInt(campoDensidade.value);

    // Elementos que vão exibir a resposta
    const divResultado = document.getElementById('resultado');
    const spanArea = document.getElementById('res-area');
    const spanTotal = document.getElementById('total-sementes');

    /* ==========================================
       VALIDAÇÃO DE ERROS (Boa prática de mercado)
       ========================================== */
    if (isNaN(areaHectares) || isNaN(densidadeSementes) || areaHectares <= 0 || densidadeSementes <= 0) {
        alert("⚠️ Por favor, insira valores válidos e maiores que zero em todos os campos.");
        return; // Interrompe a execução para não fazer conta errada
    }

    /* ==========================================
       LÓGICA MATEMÁTICA
       ========================================== */
    // 1 Hectare equivale a exatamente 10.000 metros quadrados
    const metroQuadradoPorHectare = 10000;
    
    // Calcula o total de metros quadrados da propriedade
    const totalMetrosQuadrados = areaHectares * metroQuadradoPorHectare;
    
    // Calcula a quantidade total de sementes necessárias
    const totalSementesNecessarias = totalMetrosQuadrados * densidadeSementes;

    /* ==========================================
       EXIBIÇÃO DOS RESULTADOS NA TELA
       ========================================== */
    // .toLocaleString('pt-BR') adiciona os pontos de milhar automaticamente (ex: 100.000)
    spanArea.textContent = areaHectares.toLocaleString('pt-BR');
    spanTotal.textContent = totalSementesNecessarias.toLocaleString('pt-BR');

    // Remove a classe 'hidden' do CSS para fazer o bloco de resposta aparecer
    divResultado.classList.remove('hidden');
});
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.grupo-input {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

label {
    font-weight: 600;
    font-size: 0.95rem;
}

input {
    padding: 12px;
    border: 2px solid #ced4da;
    border-radius: 6px;
    font-size: 1rem;
    transition: border-color 0.2s ease;
}

input:focus {
    outline: none;
    border-color: #2e7d32; /* Muda de cor ao clicar */
}

button {
    background-color: #2e7d32;
    color: white;
    padding: 14px;
    border: none;
    border-radius: 6px;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: background-color 0.2s ease, transform 0.1s ease;
}

button:hover {
    background-color: #1b5e20;
}

button:active {
    transform: scale(0.98); /* Efeito de clique físico */
}

/* ==========================================
   SESSÃO DE RESULTADO
   ========================================== */
.hidden {
    display: none !important;
}

#resultado {
    margin-top: 25px;
    padding: 20px;
    background-color: #e8f5e9; /* Fundo verde bem claro */
    border-left: 5px solid #2e7d32;
    border-radius: 6px;
    animation: fadeIn 0.4s ease forwards;
}

#resultado h3 {
    color: #1b5e20;
    margin-bottom: 10px;
    font-size: 1.1rem;
}

#resultado p {
    font-size: 1rem;
    margin-bottom: 10px;
}

.destaque-resultado {
    font-size: 1.8rem;
    font-weight: 800;
    color: #2e7d32;
    margin-bottom: 10px;
}

small {
    color: #777;
    font-size: 0.8rem;
}

/* Animação suave para exibir o resultado */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}// Aguarda o usuário clicar no botão de calcular
document.getElementById('btn-calcular').addEventListener('click', function() {
    
    // Captura os dados digitados nos inputs
    const campoArea = document.getElementById('area');
    const campoDensidade = document.getElementById('densidade');
    
    const areaHectares = parseFloat(campoArea.value);
    const densidadeSementes = parseInt(campoDensidade.value);

    // Elementos que vão exibir a resposta
    const divResultado = document.getElementById('resultado');
    const spanArea = document.getElementById('res-area');
    const spanTotal = document.getElementById('total-sementes');

    /* ==========================================
       VALIDAÇÃO DE ERROS (Boa prática de mercado)
       ========================================== */
    if (isNaN(areaHectares) || isNaN(densidadeSementes) || areaHectares <= 0 || densidadeSementes <= 0) {
        alert("⚠️ Por favor, insira valores válidos e maiores que zero em todos os campos.");
        return; // Interrompe a execução para não fazer conta errada
    }

    /* ==========================================
       LÓGICA MATEMÁTICA
       ========================================== */
    // 1 Hectare equivale a exatamente 10.000 metros quadrados
    const metroQuadradoPorHectare = 10000;
    
    // Calcula o total de metros quadrados da propriedade
    const totalMetrosQuadrados = areaHectares * metroQuadradoPorHectare;
    
    // Calcula a quantidade total de sementes necessárias
    const totalSementesNecessarias = totalMetrosQuadrados * densidadeSementes;

    /* ==========================================
       EXIBIÇÃO DOS RESULTADOS NA TELA
       ========================================== */
    // .toLocaleString('pt-BR') adiciona os pontos de milhar automaticamente (ex: 100.000)
    spanArea.textContent = areaHectares.toLocaleString('pt-BR');
    spanTotal.textContent = totalSementesNecessarias.toLocaleString('pt-BR');

    // Remove a classe 'hidden' do CSS para fazer o bloco de resposta aparecer
    divResultado.classList.remove('hidden');
});
