# meusite-solar
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Energia Solar - Economize Já</title>
    <style>
        /* Estilo Geral */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            color: #333;
        }

        /* Cabeçalho / Hero */
        .hero {
            background: linear-gradient(rgba(0, 48, 73, 0.8), rgba(0, 48, 73, 0.8)), 
                        url('https://pexels.com');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            color: #ffcc00;
        }

        .hero p {
            font-size: 1.1rem;
            margin-bottom: 30px;
        }

        /* Formulário */
        .form-container {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            max-width: 400px;
            margin: 0 auto;
            color: #333;
        }

        .form-container h3 {
            margin-top: 0;
            color: #003049;
        }

        input {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 1rem;
        }

        button {
            width: 100%;
            padding: 15px;
            background-color: #28a745;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        button:hover {
            background-color: #218838;
        }

        /* Seção de Benefícios */
        .benefits {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            padding: 40px 20px;
            gap: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            width: 100%;
            max-width: 250px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .card span {
            display: block;
            font-size: 2rem;
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: #777;
        }
    </style>
</head>
<body>

    <section class="hero">
        <h1>Economize até 95% na sua Conta de Luz</h1>
        <p>Energia limpa, renovável e sem taxas abusivas. Peça seu estudo de viabilidade grátis!</p>

        <div class="form-container">
            <h3>Fale com um Especialista</h3>
            <input type="text" id="nome" placeholder="Seu nome completo">
            <input type="tel" id="whatsapp" placeholder="Seu WhatsApp com DDD">
            <button onclick="enviarWhatsApp()">SOLICITAR ORÇAMENTO</button>
        </div>
    </section>

    <section class="benefits">
        <div class="card">
            <span>💰</span>
            <strong>Economia Imediata</strong>
            <p>Pague apenas a taxa mínima da distribuidora.</p>
        </div>
        <div class="card">
            <span>☀️</span>
            <strong>Sustentabilidade</strong>
            <p>Ajude o planeta usando energia do sol.</p>
        </div>
        <div class="card">
            <span>🏠</span>
            <strong>Valorização</strong>
            <p>Seu imóvel valoriza até 10% após a instalação.</p>
        </div>
    </section>

    <footer>
        &copy; 2024 Consultoria Solar - Todos os direitos reservados.
    </footer>

    <script>
        function enviarWhatsApp() {
            const nome = document.getElementById('nome').value;
            const tel = document.getElementById('whatsapp').value;
            
            // Coloque o número da empresa abaixo (ex: 5511999999999)
            const numeroEmpresa = "5512991530842"; 

            if(nome === "" || tel === "") {
                alert("Por favor, preencha todos os campos para continuar.");
                return;
            }

            const mensagem = `Olá! Vi o anúncio da Energia Solar. 
Meu nome: ${nome}
Meu contato: ${tel}
Quero um orçamento gratuito!`;

            const url = `https://wa.me{numeroEmpresa}?text=${encodeURIComponent(mensagem)}`;
            
            window.open(url, '_blank');
        }
    </script>
</body>
</html>
