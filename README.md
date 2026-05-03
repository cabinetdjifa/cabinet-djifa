<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>DJIFA CONSULTING</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            line-height: 1.6;
            background-color: #f4f6f9;
            color: #333;
        }

        header {
            background: #0a2a43;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #08304d;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #00bcd4;
        }

        .hero {
            background: linear-gradient(rgba(10,42,67,0.8), rgba(10,42,67,0.8)),
                        url('https://images.unsplash.com/photo-1521791136064-7986c2920216');
            background-size: cover;
            color: white;
            padding: 80px 20px;
            text-align: center;
        }

        .hero h1 {
            font-size: 36px;
        }

        .btn {
            background: #00bcd4;
            color: white;
            padding: 12px 25px;
            display: inline-block;
            margin-top: 20px;
            text-decoration: none;
            border-radius: 5px;
        }

        section {
            padding: 50px 20px;
            max-width: 1100px;
            margin: auto;
        }

        h2 {
            color: #0a2a43;
            margin-bottom: 20px;
        }

        .services, .domains {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0px 2px 8px rgba(0,0,0,0.1);
        }

        footer {
            background: #0a2a43;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>DJIFA CONSULTING</h1>
    <p>Conseil – Accompagnement – Impact</p>
</header>

<nav>
    <a href="#about">À propos</a>
    <a href="#services">Services</a>
    <a href="#domains">Domaines</a>
    <a href="#projects">Projets</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero">
    <h1>Cabinet de conseil stratégique pluridisciplinaire</h1>
    <p>Expertise juridique, agricole, entrepreneuriale et environnementale</p>
    <a href="#contact" class="btn">Nous contacter</a>
</section>

<section id="about">
    <h2>À propos de nous</h2>
    <p>
        DJIFA CONSULTING est un cabinet de consultation pluridisciplinaire basé à Lomé (Agoè-Gbonvè),
        avec une vocation régionale et internationale. Nous accompagnons les institutions, ONG,
        entreprises et organisations dans leur développement à travers des solutions stratégiques,
        techniques et juridiques.
    </p>

    <p><strong>Vision :</strong> Être un cabinet de référence en Afrique de l’Ouest au service du développement durable.</p>

    <p><strong>Mission :</strong> Renforcer les capacités des acteurs, sécuriser leurs initiatives et améliorer leur impact durable.</p>
</section>

<section id="services">
    <h2>Nos Services</h2>

    <div class="services">
        <div class="card">
            <h3>Conseil juridique</h3>
            <p>Études, avis juridiques, rédaction de contrats et textes.</p>
        </div>

        <div class="card">
            <h3>Entrepreneuriat</h3>
            <p>Plans d’affaires, études de marché et accompagnement des PME.</p>
        </div>

        <div class="card">
            <h3>Agriculture</h3>
            <p>Formation et structuration des coopératives agricoles.</p>
        </div>

        <div class="card">
            <h3>Environnement</h3>
            <p>Études d’impact environnemental et social.</p>
        </div>

        <div class="card">
            <h3>Genre & Social</h3>
            <p>Leadership féminin et intégration du genre.</p>
        </div>

        <div class="card">
            <h3>Communication</h3>
            <p>Organisation d’événements et animation d’ateliers.</p>
        </div>
    </div>
</section>

<section id="domains">
    <h2>Domaines d’intervention</h2>

    <div class="domains">
        <div class="card">
            <h3>Expertise juridique & fiscale</h3>
        </div>

        <div class="card">
            <h3>Développement du secteur privé</h3>
        </div>

        <div class="card">
            <h3>Développement agricole</h3>
        </div>

        <div class="card">
            <h3>Environnement durable</h3>
        </div>

        <div class="card">
            <h3>Genre & inclusion sociale</h3>
        </div>
    </div>
</section>

<section id="projects">
    <h2>Réalisations</h2>
    <p>
        Formation des acteurs de la pêche artisanale au Togo (FENUCOOPTO) sur
        l’entrepreneuriat, le management et le genre.
    </p>

    <p>
        Formation des bénéficiaires du projet WACA : renforcement des capacités des coopératives
        de mareyeuses, maraîchers et pêcheurs sur la gestion coopérative.
    </p>
</section>

<section id="contact">
    <h2>Contact</h2>
    <p><strong>Adresse :</strong> Lomé, Agoè-Gbonvè</p>
    <p><strong>Téléphone :</strong> 93 92 25 91</p>
    <p><strong>Email :</strong> djifaconsulting21@gmail.com</p>
</section>

<footer>
    <p>© 2026 DJIFA CONSULTING - Tous droits réservés</p>
</footer>
<a href="http://www.djifaconsulting.tg" target="_blank">
    Visiter notre site officiel
</a>
</body>
</html>
