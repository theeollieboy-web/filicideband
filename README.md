<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Filicide - Pantera Inspired</title>
<style>
    /* Two-color palette */
    :root {
        --primary: #FF0000; /* blood red accents */
        --secondary: #000000; /* black background */
    }

    /* Global styles */
    body {
        margin: 0;
        font-family: 'Impact', 'Arial Black', sans-serif;
        background-color: var(--secondary);
        color: var(--primary);
        letter-spacing: 1px;
    }

    /* Logo / Header */
    header {
        text-align: center;
        padding: 2rem 1rem;
        border-bottom: 3px solid var(--primary);
    }

    .logo {
        font-family: 'Impact', sans-serif;
        font-size: 4rem;
        letter-spacing: 5px;
        text-transform: uppercase;
        color: var(--primary);
        text-shadow: 2px 2px 0 var(--secondary);
    }

    nav {
        margin-top: 1rem;
    }

    nav a {
        color: var(--primary);
        text-decoration: none;
        margin: 0 1rem;
        font-size: 1.1rem;
        font-weight: bold;
        transition: 0.3s;
    }

    nav a:hover {
        color: var(--secondary);
        background-color: var(--primary);
        padding: 0.2rem 0.5rem;
    }

    /* Main content */
    main {
        max-width: 900px;
        margin: 2rem auto;
        text-align: center;
    }

    section {
        margin-bottom: 3rem;
    }

    section h2 {
        font-size: 2.5rem;
        border-bottom: 2px solid var(--primary);
        display: inline-block;
        padding-bottom: 0.5rem;
        margin-bottom: 1rem;
    }

    p {
        font-size: 1.1rem;
        line-height: 1.6;
    }

    .btn {
        display: inline-block;
        margin-top: 1rem;
        padding: 0.5rem 1rem;
        color: var(--secondary);
        background-color: var(--primary);
        text-decoration: none;
        font-weight: bold;
        transition: 0.3s;
    }

    .btn:hover {
        background-color: var(--secondary);
        color: var(--primary);
        border: 1px solid var(--primary);
    }

    /* Footer */
    footer {
        text-align: center;
        padding: 1rem;
        border-top: 3px solid var(--primary);
        margin-top: 2rem;
        font-size: 0.9rem;
    }

    /* Optional: grunge effect background */
    body::before {
        content: "";
        position: fixed;
        top: 0; left: 0;
        width: 100%; height: 100%;
        background: url('https://www.transparenttextures.com/patterns/asfalt-dark.png') repeat;
        opacity: 0.1;
        pointer-events: none;
    }
</style>
</head>
<body>

<header>
    <div class="logo">FILICIDE</div>
    <nav>
        <a href="#about">About</a>
        <a href="#music">Music</a>
        <a href="#tour">Tour</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>
    <section id="about">
        <h2>About</h2>
        <p>Filicide tears through heavy grooves with ferocity and aggression, channeling the spirit of Pantera into every riff and beat. Prepare for relentless energy and crushing metal.</p>
    </section>

    <section id="music">
        <h2>Music</h2>
        <p>Check out our latest tracks and brutal releases:</p>
        <a href="#" class="btn">Listen Now</a>
    </section>

    <section id="tour">
        <h2>Tour</h2>
        <p>Upcoming shows and live performances. Witness the chaos live.</p>
    </section>

    <section id="contact">
        <h2>Contact</h2>
        <p>Booking, merch, or general inquiries: <a href="mailto:filicide@example.com" style="color:var(--primary);">Email us</a></p>
    </section>
</main>

<footer>
    &copy; 2026 Filicide. All Rights Reserved.
</footer>

</body>
</html>
