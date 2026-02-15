# fictional-bassoon
Site web moderne HTML/CSS/JS
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Site Web Pro</title>
    <link rel="stylesheet" href="style.css">
    <!-- Font Awesome pour icônes sociales -->
    <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>Mon Site Web Pro</h1>
        <nav>
            <ul>
                <li><a href="#accueil">Accueil</a></li>
                <li><a href="#apropos">À propos</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Accueil -->
    <section id="accueil" class="section-bg">
        <h2>Bienvenue !</h2>
        <p>Découvrez mon site web moderne avec design et fonctionnalités avancées.</p>
        <button onclick="changerTheme()">Changer le thème</button>
    </section>

    <!-- À propos -->
    <section id="apropos">
        <h2>À propos</h2>
        <p>Je suis en apprentissage de développement web et ce projet sert à mettre en pratique HTML, CSS et JavaScript.</p>
        <ul>
            <li>HTML & CSS moderne</li>
            <li>JavaScript interactif</li>
            <li>Responsive design</li>
        </ul>
    </section>

    <!-- Contact -->
    <section id="contact" class="section-bg">
        <h2>Contact</h2>
        <p>Email : <a href="mailto:exemple@email.com">exemple@email.com</a></p>
        <div class="social-icons">
            <a href="#" target="_blank"><i class="fab fa-github"></i></a>
            <a href="#" target="_blank"><i class="fab fa-linkedin"></i></a>
            <a href="mailto:exemple@email.com"><i class="fas fa-envelope"></i></a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Mon Site Web Pro</p>
    </footer>

<script src="script.js"></script>
</body>
</html>
