<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Essência & Harmonia | Incensos Naturais</title>
    <link rel="stylesheet" href="style.css">
    <!-- Fontes elegantes do Google Fonts -->
    <link href="https://googleapis.com" rel="stylesheet">
</head>
<body>

    <header class="hero-incenso">
        <!-- Textos da Capa -->
        <div class="conteudo-texto">
            <span class="sub-tag">✨ Purificação & Bem-Estar</span>
            <h1>Transforme a energia do seu <span class="destaque">espaço sagrado</span></h1>
            <p>Descubra nossa coleção de incensos artesanais feitos com resinas naturais, ervas selecionadas e óleos essenciais puros.</p>
            <div class="botoes">
                <a href="#" class="btn-primary">Ver Coleção</a>
                <a href="#" class="btn-secondary">Conhecer Aromas</a>
            </div>
        </div>

        <!-- Elemento Visual: Incensário + Incenso + Fumaça Animada -->
        <div class="conteudo-visual">
            <div class="container-incenso">
                
                <!-- Fumaça (Efeito de partículas flutuantes) -->
                <div class="smoke-container">
                    <span class="fumaca f1"></span>
                    <span class="fumaca f2"></span>
                    <span class="fumaca f3"></span>
                </div>

                <!-- O Palito de Incenso -->
                <div class="palito-incenso">
                    <div class="ponta-acesa"></div>
                </div>

                <!-- O Incensário (Base de Madeira/Cerâmica) -->
                <div class="incensario">
                    <div class="detalhe-centro"></div>
                </div>

            </div>
        </div>
    </header>

</body>
</html>
/* Reset básico de página */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #0d0b0f; /* Fundo místico escuro */
    font-family: 'Montserrat', sans-serif;
    color: #f4f1f7;
    overflow-x: hidden;
}

/* Estrutura da Capa */
.hero-incenso {
    min-height: 100vh;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 5% 10%;
    background: radial-gradient(circle at 80% 50%, #201625 0%, #0d0b0f 70%);
    gap: 40px;
}

/* Bloco de Textos (Esquerda) */
.conteudo-texto {
    max-width: 550px;
    z-index: 10;
}

.sub-tag {
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: #d4af37; /* Dourado */
    font-weight: 600;
    display: block;
    margin-bottom: 15px;
}

.conteudo-texto h1 {
    font-family: 'Cinzel', serif;
    font-size: 3rem;
    line-height: 1.2;
    margin-bottom: 20px;
}

.destaque {
    color: #cc99ff; /* Roxo místico claro */
}

.conteudo-texto p {
    font-size: 1.1rem;
    line-height: 1.6;
    color: #c5b8cc;
    margin-bottom: 35px;
}

/* Botões */
.botoes {
    display: flex;
    gap: 15px;
}

.btn-primary, .btn-secondary {
    padding: 14px 28px;
    font-weight: 600;
    text-decoration: none;
    border-radius: 4px;
    font-size: 0.95rem;
    transition: all 0.3s ease;
}

.btn-primary {
    background-color: #d4af37;
    color: #0d0b0f;
}

.btn-primary:hover {
    background-color: #f3cb52;
    box-shadow: 0 0 15px rgba(212, 175, 55, 0.4);
}

.btn-secondary {
    border: 1px solid #c5b8cc;
    color: #f4f1f7;
}

.btn-secondary:hover {
    background-color: rgba(255, 255, 255, 0.05);
}

/* Bloco Visual do Incenso (Direita) */
.conteudo-visual {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 500px;
}

.container-incenso {
    position: relative;
    width: 300px;
    height: 400px;
}

/* O Incensário (Estilo Canoa de Madeira) */
.incensario {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    width: 260px;
    height: 14px;
    background: linear-gradient(to bottom, #4a2f13, #2b1a09);
    border-radius: 50% 50% 10px 10px;
    box-shadow: 0 10px 20px rgba(0,0,0,0.5);
}

.detalhe-centro {
    width: 80%;
    height: 3px;
    background-color: #1a0f05;
    margin: 2px auto 0 auto;
    border-radius: 50%;
}

/* O Palito do Incenso */
.palito-incenso {
    position: absolute;
    bottom: 50px;
    left: 45%;
    width: 4px;
    height: 180px;
    background: linear-gradient(to top, #c2996b 20%, #7d5934 20%, #543717 100%);
    transform: rotate(-25deg);
    transform-origin: bottom center;
    border-radius: 2px;
}

/* Ponta acesa vermelha/brasa */
.ponta-acesa {
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 4px;
    height: 6px;
    background-color: #ff5500;
    border-top-left-radius: 2px;
    border-top-right-radius: 2px;
    box-shadow: 0 0 8px #ff5500, 0 0 3px #ffffff;
}

/* Container da Fumaça */
.smoke-container {
    position: absolute;
    bottom: 215px; /* Alinhado com o topo do palito inclinado */
    left: 36%;
    width: 40px;
    height: 200px;
}

/* Estilização básica das vertentes de fumaça */
.fumaca {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 8px;
    height: 40px;
    background-color: rgba(230, 220, 240, 0.15);
    border-radius: 50%;
    filter: blur(5px);
    animation: subirFumaca 4s infinite linear;
}

/* Variações de tempo e posições para parecer natural */
.f1 { animation-delay: 0s; width: 6px; }
.f2 { animation-delay: 1.3s; width: 10px; left: 45%; animation-duration: 4.5s; }
.f3 { animation-delay: 2.6s; width: 8px; left: 55%; animation-duration: 3.8s; }

/* Animação da fumaça subindo, balançando e sumindo */
@keyframes subirFumaca {
    0% {
        transform: translateX(-50%) translateY(0) scaleX(1) scaleY(1);
        opacity: 0;
    }
    15% {
        opacity: 0.6;
    }
    50% {
        transform: translateX(-20px) translateY(-80px) scaleX(2.5) scaleY(1.5);
        opacity: 0.4;
    }
    75% {
        transform: translateX(15px) translateY(-140px) scaleX(4) scaleY(1.8);
        opacity: 0.15;
    }
    100% {
        transform: translateX(-10px) translateY(-200px) scaleX(6) scaleY(2);
        opacity: 0;
    }
}

/* Ajustes para Celulares (Responsivo) */
@media (max-width: 900px) {
    .hero-incenso {
        flex-direction: column;
        text-align: center;
        padding: 80px 20px 40px 20px;
        background: radial-gradient(circle at 50% 80%, #201625 0%, #0d0b0f 70%);
    }
    .conteudo-texto {
        max-width: 100%;
    }
    .botoes {
        justify-content: center;
    }
    .conteudo-visual {
        height: 350px;
        width: 100%;
    }
}
