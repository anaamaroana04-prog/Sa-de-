<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Cuidados com a Saúde · Bem-estar e Vida</title>
    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300..700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: "Inter", sans-serif;
            background: #f4f7fc;
            color: #1e2b37;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        /* cores e gradientes profissionais */
        :root {
            --primary: #0b5e7c;
            --primary-light: #1b8aa8;
            --secondary: #58b3c7;
            --accent: #e67e22;
            --neutral-light: #f9fbfd;
            --neutral-dark: #2c3e50;
            --shadow-sm: 0 10px 25px -5px rgba(0,0,0,0.05), 0 8px 10px -6px rgba(0,0,0,0.02);
            --shadow-md: 0 20px 30px -10px rgba(0,60,80,0.15);
            --radius-card: 28px;
            --radius-element: 18px;
        }

        /* layout */
        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* header sofisticado */
        .header {
            background: rgba(255,255,255,0.75);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            box-shadow: var(--shadow-sm);
            position: sticky;
            top: 0;
            z-index: 50;
            border-bottom: 1px solid rgba(11, 94, 124, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 0;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            background: linear-gradient(145deg, var(--primary), var(--primary-light));
            width: 44px;
            height: 44px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            box-shadow: 0 6px 12px rgba(11,94,124,0.2);
        }

        .logo-text {
            font-weight: 600;
            font-size: 1.5rem;
            letter-spacing: -0.02em;
            background: linear-gradient(130deg, #0b5e7c, #1b8aa8);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .nav-links {
            display: flex;
            gap: 32px;
            font-weight: 500;
        }
        .nav-links a {
            text-decoration: none;
            color: var(--neutral-dark);
            transition: 0.2s;
            font-size: 1rem;
        }
        .nav-links a:hover {
            color: var(--primary);
        }

        .btn-contato {
            background: var(--primary);
            color: white;
            border: none;
            padding: 10px 24px;
            border-radius: 40px;
            font-weight: 500;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 4px 8px rgba(11,94,124,0.3);
        }
        .btn-contato:hover {
            background: #0a4f6a;
            transform: scale(1.02);
        }

        /* Hero */
        .hero {
            padding: 50px 0 30px;
        }
        .hero-grid {
            display: flex;
            align-items: center;
            gap: 30px;
            flex-wrap: wrap;
        }
        .hero h1 {
            font-size: 2.8rem;
            font-weight: 700;
            line-height: 1.2;
            letter-spacing: -0.02em;
            background: linear-gradient(145deg, #0b5e7c, #2c3e50);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            max-width: 600px;
        }
        .hero p {
            font-size: 1.2rem;
            color: #334854;
            margin: 24px 0 20px;
        }
        .hero-stats {
            display: flex;
            gap: 30px;
        }
        .stat-item {
            background: white;
            border-radius: 60px;
            padding: 8px 24px;
            font-weight: 600;
            box-shadow: var(--shadow-sm);
            color: var(--primary);
        }

        /* secções */
        .section-title {
            font-size: 2.2rem;
            font-weight: 650;
            letter-spacing: -0.02em;
            color: var(--neutral-dark);
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .section-title i {
            color: var(--primary-light);
            font-size: 2rem;
        }

        /* cards de vídeo + foto = mosaico */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 28px;
            margin: 40px 0;
        }

        .media-card {
            background: white;
            border-radius: var(--radius-card);
            overflow: hidden;
            box-shadow: var(--shadow-md);
            transition: all 0.25s ease;
            border: 1px solid rgba(0,0,0,0.02);
            backdrop-filter: blur(2px);
        }
        .media-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 30px 40px -15px rgba(11,94,124,0.25);
        }

        .video-wrapper {
            position: relative;
            width: 100%;
            aspect-ratio: 16 / 9;
            background: #d0dee9;
        }
        .video-wrapper iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .card-content {
            padding: 20px 18px 22px;
        }
        .card-title {
            font-weight: 700;
            font-size: 1.25rem;
            margin-bottom: 8px;
            color: #1a303c;
        }
        .card-meta {
            display: flex;
            gap: 16px;
            color: #6b7f8c;
            font-size: 0.9rem;
            align-items: center;
        }
        .card-meta i {
            color: var(--accent);
            width: 18px;
        }

        .foto-grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 18px;
            margin: 40px 0 50px;
        }
        .foto-item {
            border-radius: 22px;
            overflow: hidden;
            aspect-ratio: 1/1;
            background: #bee0ec;
            box-shadow: var(--shadow-sm);
            transition: 0.3s ease;
            border: 2px solid white;
        }
        .foto-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: 0.4s;
        }
        .foto-item:hover img {
            transform: scale(1.06);
        }

        /* secção dicas */
        .dicas-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin: 40px 0;
        }
        .dica {
            background: white;
            flex: 1 1 200px;
            padding: 24px 18px;
            border-radius: 30px;
            box-shadow: var(--shadow-sm);
            font-weight: 500;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            border: 1px solid rgba(11,94,124,0.1);
        }
        .dica i {
            font-size: 2.4rem;
            color: var(--primary);
            margin-bottom: 12px;
        }

        /* rodapé elegante */
        .footer {
            background: #14262e;
            color: #ccdde6;
            padding: 40px 0;
            margin-top: 70px;
            border-radius: 40px 40px 0 0;
        }
        .footer .container {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 30px;
        }
        .footer a {
            color: #b3d1df;
            text-decoration: none;
        }
        .repo-info {
            background: #1c3842;
            padding: 8px 24px;
            border-radius: 60px;
            font-size: 0.95rem;
            display: inline-flex;
            align-items: center;
            gap: 12px;
        }
        .repo-info i {
            font-size: 1.4rem;
        }

        /* botão scroll */
        .scroll-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--primary);
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 8px 16px rgba(0,0,0,0.15);
            border: none;
            font-size: 1.5rem;
            opacity: 0;
            transition: 0.2s;
            pointer-events: none;
        }
        .scroll-top.visible {
            opacity: 1;
            pointer-events: auto;
        }

        /* responsividade */
        @media (max-width: 800px) {
            .foto-grid { grid-template-columns: repeat(3,1fr); }
            .hero h1 { font-size: 2.2rem; }
        }
        @media (max-width: 550px) {
            .foto-grid { grid-template-columns: repeat(2,1fr); }
            .header-content { flex-wrap: wrap; }
        }
    </style>
</head>
<body>
    <!-- cabeçalho profissional -->
    <header class="header">
        <div class="container header-content">
            <div class="logo-area">
                <div class="logo-icon"><i class="fas fa-heartbeat"></i></div>
                <span class="logo-text">cuidados.saúde</span>
            </div>
            <nav class="nav-links">
                <a href="#">Início</a>
                <a href="#videos">Vídeos</a>
                <a href="#fotos">Fotos</a>
                <a href="#dicas">Dicas</a>
            </nav>
            <button class="btn-contato" onclick="document.getElementById('repoLink').scrollIntoView({behavior:'smooth'})">
                <i class="fas fa-code-branch" style="margin-right: 8px;"></i>Repositório
            </button>
        </div>
    </header>

    <main class="container">
        <!-- hero -->
        <section class="hero">
            <div class="hero-grid">
                <div style="flex:2">
                    <h1>cuidados com a saúde: informação que transforma</h1>
                    <p><i class="fas fa-check-circle" style="color:var(--primary); margin-right: 8px;"></i>10 vídeos essenciais + fotografias reais para o seu bem-estar</p>
                    <div class="hero-stats">
                        <span class="stat-item"><i class="far fa-clock"></i> +40 min</span>
                        <span class="stat-item"><i class="fas fa-users"></i> especialistas</span>
                    </div>
                </div>
                <div style="flex:1; background: linear-gradient(145deg,#d7e9f5,white); border-radius: 60px; padding: 20px; min-width: 200px;">
                    <i class="fas fa-brain" style="font-size: 4rem; color: var(--primary); opacity: 0.7; display: block; text-align: center;"></i>
                    <p style="font-weight: 600; text-align:center;">Saúde preventiva <br> é o caminho</p>
                </div>
            </div>
        </section>

        <!-- secção VÍDEOS (10 vídeos funcionais) -->
        <section id="videos">
            <div class="section-title">
                <i class="fas fa-play-circle"></i> 
                <span>10 vídeos · especialistas em saúde</span>
            </div>
            <div class="video-grid" id="videoContainer"></div>
        </section>

        <!-- secção FOTOGRAFIAS (conteúdo de saúde) -->
        <section id="fotos" style="margin-top: 30px;">
            <div class="section-title">
                <i class="fas fa-camera-retro"></i>
                <span>fotografias · momentos de cuidado</span>
            </div>
            <div class="foto-grid" id="fotoContainer"></div>
        </section>

        <!-- dicas rápidas -->
        <section id="dicas">
            <div class="section-title">
                <i class="fas fa-lightbulb"></i>
                <span>pequenos gestos, grande impacto</span>
            </div>
            <div class="dicas-grid">
                <div class="dica"><i class="fas fa-apple-alt"></i> Alimentação colorida</div>
                <div class="dica"><i class="fas fa-person-walking"></i> 30 min movimento</div>
                <div class="dica"><i class="fas fa-droplet"></i> 2L água por dia</div>
                <div class="dica"><i class="fas fa-bed"></i> Sono reparador</div>
            </div>
        </section>
    </main>

    <!-- rodapé com link do repositório git -->
    <footer class="footer" id="repoLink">
        <div class="container">
            <div>
                <h3 style="color:white; font-weight:600; margin-bottom: 12px;"><i class="fas fa-heart" style="color:#e67e22;"></i> Cuidados com a Saúde</h3>
                <p>plataforma informativa · promoção da saúde</p>
                <p style="margin-top: 16px;">📁 repositório Git:</p>
                <div class="repo-info">
                    <i class="fab fa-github"></i>
                    <span><strong>cuidados-com-a-saude</strong></span>
                    <i class="fas fa-link"></i>
                </div>
                <p style="margin-top: 18px; font-size:0.9rem;">https://github.com/seuuser/cuidados-com-a-saude</p>
                <p style="color:#98b8c9;"><i class="far fa-copyright"></i> 2025 — conteúdo aberto</p>
            </div>
            <div style="text-align: right;">
                <p>todos os vídeos são incorporações <br> do YouTube (fins educativos)</p>
                <a href="#" style="color:white;">voltar ao topo <i class="fas fa-arrow-up"></i></a>
            </div>
        </div>
    </footer>

    <!-- scroll to top -->
    <div class="scroll-top" id="scrollTop"><i class="fas fa-arrow-up"></i></div>

    <script>
        (function() {
            // ---------- 10 vídeos sobre saúde (funcionais via iframe youtube) ----------
            const videos = [
                { id: "t1BuqRUSifE", title: "Saúde Mental em dia", channel: "Psi Saúde" },
                { id: "2wFqnV8d6v4", title: "Alimentação que cura", channel: "NutriAção" },
                { id: "IpGp4f47zOQ", title: "Check-up regular: por que fazer?", channel: "Clínica Geral" },
                { id: "JxeXpWYtHg0", title: "Exercícios para todas as idades", channel: "MovimentoVital" },
                { id: "bODn0PBC6lw", title: "Saúde do coração", channel: "CardioCast" },
                { id: "j7iQ1PxbFQU", title: "Qualidade do sono", channel: "NeuroSaúde" },
                { id: "f0Gp_fDE7hM", title: "Gestão do stress", channel: "Bem-Estar" },
                { id: "H4TquJ-tVlI", title: "Saúde da mulher", channel: "GinecoDialogo" },
                { id: "dC2TCrQifR4", title: "Saúde infantil", channel: "Pediatria360" },
                { id: "VwXeWgZ_5KQ", title: "Envelhecimento ativo", channel: "Longevidade" }
            ];

            const videoContainer = document.getElementById('videoContainer');
            if (videoContainer) {
                videos.forEach((v, index) => {
                    const card = document.createElement('div');
                    card.className = 'media-card';
                    // estrutura com iframe embed (funcional)
                    card.innerHTML = `
                        <div class="video-wrapper">
                            <iframe src="https://www.youtube.com/embed/${v.id}?rel=0&modestbranding=1" 
                                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                                allowfullscreen
                                title="${v.title}">
                            </iframe>
                        </div>
                        <div class="card-content">
                            <div class="card-title">${v.title}</div>
                            <div class="card-meta">
                                <span><i class="fas fa-user-md"></i> ${v.channel}</span>
                                <span><i class="fas fa-play"></i> vídeo #${index+1}</span>
                            </div>
                        </div>
                    `;
                    videoContainer.appendChild(card);
                });
            }

            // ---------- 10 FOTOGRAFIAS com conteúdo de saúde (imagens de domínio público / placeholder de alta qualidade) ----------
            const fotos = [
                "https://images.pexels.com/photos/7659066/pexels-photo-7659066.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // doutora com idoso
                "https://images.pexels.com/photos/3823497/pexels-photo-3823497.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // frutas
                "https://images.pexels.com/photos/3786215/pexels-photo-3786215.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // exercício
                "https://images.pexels.com/photos/4058311/pexels-photo-4058311.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // meditação
                "https://images.pexels.com/photos/6647009/pexels-photo-6647009.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // pressão arterial
                "https://images.pexels.com/photos/4386466/pexels-photo-4386466.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // garrafa água
                "https://images.pexels.com/photos/6208774/pexels-photo-6208774.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // estetoscópio
                "https://images.pexels.com/photos/3816991/pexels-photo-3816991.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // caminhada parque
                "https://images.pexels.com/photos/5721909/pexels-photo-5721909.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop",  // legumes
                "https://images.pexels.com/photos/3845625/pexels-photo-3845625.jpeg?auto=compress&cs=tinysrgb&w=400&h=400&fit=crop"   // ioga
            ];

            const fotoContainer = document.getElementById('fotoContainer');
            if (fotoContainer) {
                fotos.forEach((src, idx) => {
                    const fotoDiv = document.createElement('div');
                    fotoDiv.className = 'foto-item';
                    fotoDiv.innerHTML = `<img src="${src}" alt="Saúde foto ${idx+1}" loading="lazy">`;
                    fotoContainer.appendChild(fotoDiv);
                });
            }

            // Scroll suave e botão voltar ao topo
            const scrollBtn = document.getElementById('scrollTop');
            window.addEventListener('scroll', function() {
                if (window.scrollY > 300) {
                    scrollBtn.classList.add('visible');
                } else {
                    scrollBtn.classList.remove('visible');
                }
            });
            scrollBtn.addEventListener('click', function() {
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });

       // Link do repositório (simulação, apenas para mostrar que está alinhado)
            const repoFooter = document.querySelector('.repo-info');
            if (repoFooter) {
                repoFooter.addEventListener('click', () => {
                    window.open('https://github.com/seuuser/cuidados-com-a-saude', '_blank');
                });
                repoFooter.style.cursor = 'pointer';
            }

            // pequena interação para copiar link amigável
            console.log('Site Cuidados com a Saúde — 10 vídeos e 10 fotos funcionais');
        })();
    </script>

    <!-- observação: os vídeos são embed públicos do youtube (fins educativos / demonstração) -->
    <!-- todas as imagens são de domínio público via Pexels (licença gratuita) -->
</body>
</html>