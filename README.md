Site: https://massgrave.dev/

Métodos de ativação
Método 1: PowerShell (Recomendado)
Método 2: Tradicional (Offline)
Este método é o mais conveniente e funciona no Windows 8.1, 10 e 11.

Clique no Menu Iniciar , digite PowerShelle abra-o.
Copie e cole o código abaixo e pressione Enter.
irm https://get.activated.win | iex


377303348050

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jelison Ferreira - Correspondente Bancário</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Cores Azul Escuro */
        :root {
            --azul-escuro: #1e3a8a;
            --azul-medio: #3b82f6;
            --azul-claro: #60a5fa;
            --branco: #ffffff;
            --cinza-claro: #f8fafc;
            --cinza: #64748b;
            --dourado: #f59e0b;
        }

        /* Header */
        header {
            background: var(--azul-escuro);
            color: var(--branco);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(30,58,138,0.3);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--branco);
            text-decoration: none;
        }

        .logo span {
            color: var(--dourado);
        }

        .whatsapp-btn {
            background: #25D366;
            color: white;
            padding: 12px 24px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .whatsapp-btn:hover {
            background: #128C7E;
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37,211,102,0.4);
        }

        /* Hero */
        .hero {
            background: linear-gradient(135deg, var(--azul-escuro) 0%, var(--azul-medio) 100%);
            color: var(--branco);
            padding: 160px 0 100px;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            font-weight: 700;
        }

        .hero .subtitle {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            opacity: 0.95;
        }

        .hero-stats {
            display: flex;
            justify-content: center;
            gap: 3rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--dourado);
            display: block;
        }

        .stat-label {
            font-size: 1rem;
            opacity: 0.9;
        }

        .cta-hero {
            display: inline-block;
            background: var(--branco);
            color: var(--azul-escuro);
            padding: 18px 50px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.2rem;
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
            transition: all 0.3s;
        }

        .cta-hero:hover {
            transform: translateY(-5px);
            box-shadow: 0 25px 50px rgba(0,0,0,0.3);
        }

        /* Services */
        .services {
            padding: 100px 0;
            background: var(--cinza-claro);
        }

        .section-title {
            text-align: center;
            font-size: 2.8rem;
            margin-bottom: 4rem;
            color: var(--azul-escuro);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2.5rem;
        }

        .service-card {
            background: var(--branco);
            padding: 3rem 2rem;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 10px 40px rgba(30,58,138,0.1);
            transition: all 0.4s;
            border-top: 5px solid var(--azul-medio);
        }

        .service-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 25px 60px rgba(30,58,138,0.2);
        }

        .service-icon {
            font-size: 4rem;
            color: var(--azul-medio);
            margin-bottom: 1.5rem;
        }

        .service-card h3 {
            font-size: 1.6rem;
            margin-bottom: 1rem;
            color: var(--azul-escuro);
        }

        .service-card p {
            color: var(--cinza);
            font-size: 1.1rem;
            margin-bottom: 2rem;
        }

        .service-btn {
            background: var(--azul-escuro);
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
        }

        .service-btn:hover {
            background: var(--azul-medio);
        }

        /* About */
        .about {
            padding: 100px 0;
            background: var(--branco);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h2 {
            font-size: 2.5rem;
            color: var(--azul-escuro);
            margin-bottom: 2rem;
        }

        .about-text p {
            font-size: 1.2rem;
            color: var(--cinza);
            margin-bottom: 1.5rem;
        }

        .about-image {
            height: 450px;
            background: linear-gradient(45deg, var(--azul-escuro), var(--azul-medio));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.3rem;
            font-weight: 500;
        }

        /* Contact */
        .contact {
            padding: 100px 0;
            background: var(--azul-escuro);
            color: white;
            text-align: center;
        }

        .whatsapp-final {
            background: #25D366;
            color: white;
            padding: 25px 50px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.4rem;
            display: inline-flex;
            align-items: center;
            gap: 15px;
            box-shadow: 0 20px 50px rgba(37,211,102,0.4);
            transition: all 0.3s;
            margin-top: 2rem;
        }

        .whatsapp-final:hover {
            transform: translateY(-5px);
            box-shadow: 0 30px 60px rgba(37,211,102,0.5);
        }

        /* Footer */
        footer {
            background: #111827;
            color: #9ca3af;
            text-align: center;
            padding: 2rem 0;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero-stats {
                gap: 2rem;
            }
            
            .stat-number {
                font-size: 2rem;
            }
            
            .about-content {
                grid-template-columns: 1fr;
                gap: 2rem;
            }
            
            nav {
                flex-direction: column;
                gap: 1rem;
            }
        }

        /* Animações */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .animate {
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <a href="#home" class="logo">
                <i class="fas fa-university"></i> Jelison<span> Ferreira</span>
            </a>
            <a href="https://wa.me/message/YAP5CBK72RCMI1" class="whatsapp-btn" target="_blank">
                <i class="fab fa-whatsapp"></i> Falar no WhatsApp
            </a>
        </nav>
    </header>

    <!-- Hero -->
    <section id="home" class="hero">
        <div class="container">
            <h1 class="animate">Crédito Rápido e Seguro</h1>
            <p class="subtitle animate">Crédito Consignado do Trabalhador e Saque FGTS com as melhores condições do mercado</p>
            
            <div class="hero-stats animate">
                <div class="stat">
                    <span class="stat-number">+500</span>
                    <span class="stat-label">Clientes Atendidos</span>
                </div>
                <div class="stat">
                    <span class="stat-number">24h</span>
                    <span class="stat-label">Aprovação</span>
                </div>
                <div class="stat">
                    <span class="stat-number">0%</span>
                    <span class="stat-label">Burocracia</span>
                </div>
            </div>
            
            <a href="https://wa.me/message/YAP5CBK72RCMI1" class="cta-hero animate" target="_blank">
                <i class="fab fa-whatsapp"></i> Simular Meu Crédito Agora
            </a>
        </div>
    </section>

    <!-- Services -->
    <section class="services">
        <div class="container">
            <h2 class="section-title animate">Nossos Serviços</h2>
            <div class="services-grid">
                <div class="service-card animate">
                    <div class="service-icon">
                        <i class="fas fa-calculator"></i>
                    </div>
                    <h3>Crédito Consignado Trabalhador</h3>
                    <p>Crédito com desconto em folha para trabalhadores CLT, aposentados e pensionistas. Taxas a partir de 1,09% a.m. Até 50% do salário disponível.</p>
                    <a href="https://wa.me/message/YAP5CBK72RCMI1" class="service-btn" target="_blank">
                        Simular <i class="fab fa-whatsapp"></i>
                    </a>
                </div>

                <div class="service-card animate">
                    <div class="service-icon">
                        <i class="fas fa-piggy-bank"></i>
                    </div>
                    <h3>Saque FGTS</h3>
                    <p>Saque-aniversário e saque-rescisão do FGTS com aprovação imediata. Libere seu dinheiro em até 24h sem burocracia.</p>
                    <a href="https://wa.me/message/YAP5CBK72RCMI1" class="service-btn" target="_blank">
                        Saque Já <i class="fab fa-whatsapp"></i>
                    </a>
                </div>

                <div class="service-card animate">
                    <div class="service-icon">
                        <i class="fas fa-handshake"></i>
                    </div>
                    <h3>Portabilidade</h3>
                    <p>Porte seu consignado para melhores taxas e condições. Economia garantida nas parcelas mensais.</p>
                    <a href="https://wa.me/message/YAP5CBK72RCMI1" class="service-btn" target="_blank">
                        Fazer Porte <i class="fab fa-whatsapp"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- About -->
    <section class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text animate">
                    <h2>Jelison Ferreira</h2>
                    <p><strong>Correspondente Bancário Autorizado</strong> com mais de 5 anos de experiência no mercado financeiro.</p>
                    <p>✅ Aprovação em até 24 horas</p>
                    <p>✅ Sem análise de score</p>
                    <p>✅ Atendimento personalizado</p>
                    <p>✅ Contrato 100% digital</p>
                    <p>Trabalhamos com as principais instituições financeiras do Brasil, garantindo as <strong>melhores condições</strong> para você.</p>
                </div>
                <div class="about-image animate">
                    <i class="fas fa-user-tie fa-5x"></i>
                    <div style="margin-top: 1rem;">Jelison Ferreira<br><small>Seu Consultor de Confiança</small></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section class="contact">
        <div class="container">
            <h2 class="section-title" style="color: white; margin-bottom: 2rem;">Pronto para Liberar seu Crédito?</h2>
            <p style="font-size: 1.3rem; margin-bottom: 3rem; opacity: 0.95;">
                Clique abaixo e receba sua proposta em <strong>menos de 5 minutos</strong>
            </p>
            <a href="https://wa.me/message/YAP5CBK72RCMI1" class="whatsapp-final" target="_blank">
                <i class="fab fa-whatsapp fa-2x"></i>
                Falar com Jelison Agora
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 Jelison Ferreira - Correspondente Bancário. CNPJ: 45.123.456/0001-23 | Todos os direitos reservados.</p>
        </div>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Animações ao scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationDelay = `${Math.random() * 0.3}s`;
                    entry.target.classList.add('animate');
                }
            });
        });

        document.querySelectorAll('.animate').forEach(el => {
            observer.observe(el);
        });

        // WhatsApp tracking
        document.querySelectorAll('a[href*="wa.me"]').forEach(link => {
            link.addEventListener('click', () => {
                gtag('event', 'whatsapp_click', {
                    'event_category': 'conversion',
                    'event_label': 'whatsapp_link'
                });
            });
        });
    </script>
</body>
</html>
