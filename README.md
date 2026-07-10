<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Goodnight Morals</title>

    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>

<header>
    <h1>🌙 Goodnight Morals</h1>
    <p>Sleep with wisdom. Wake with purpose.</p>

    <input type="text"
           id="search"
           placeholder="Search morals...">

    <button id="darkBtn">
        <i class="fas fa-moon"></i> Dark Mode
    </button>
</header>

<nav>
    <button class="category active" data-category="all">All</button>
    <button class="category" data-category="Faith">Faith</button>
    <button class="category" data-category="Love">Love</button>
    <button class="category" data-category="Motivation">Motivation</button>
    <button class="category" data-category="Friendship">Friendship</button>
    <button class="category" data-category="Family">Family</button>
    <button class="category" data-category="Success">Success</button>
    <button class="category" data-category="Wisdom">Wisdom</button>
    <button class="category" data-category="Hope">Hope</button>
    <button class="category" data-category="Life">Life</button>
</nav>

<section class="random-box">
    <h2>✨ Moral of the Night</h2>

    <div id="randomMoral">
        Click the button below to receive tonight's moral.
    </div>

    <button id="randomBtn">
        Generate Moral
    </button>
</section>

<main id="moralsContainer">
    <!-- Morals appear here -->
</main>

<footer>
    <p>© 2026 Goodnight Morals | Rest peacefully and wake inspired.</p>
</footer>

<script src="script.js"></script>

</body>
</html> 
