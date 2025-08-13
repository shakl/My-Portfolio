<!DOCTYPE html>
<html lang="en">
<head>
  <!-- SEO-friendly metadata -->
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Personal portfolio showcasing projects, skills, and contact information.">
  <meta name="author" content="Shanice Chepkwony">
  <title>Shanice Chepkwony — Portfolio</title>
</head>
<body>
  <!-- Skip link for accessibility -->
  <a href="#main" class="skip-link">Skip to main content</a>

  <!-- Header landmark -->
  <header role="banner">
    <h1>Shanice Chepkwony</h1>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Main content landmark -->
  <main id="main" role="main">
    <!-- About section -->
    <section id="about" aria-labelledby="about-title">
      <h2 id="about-title">About Me</h2>
      <p>I am a web developer passionate about creating accessible, user-friendly websites. This page demonstrates HTML5 semantic structure, accessibility, and SEO basics.</p>
    </section>

    <!-- Projects section -->
    <section id="projects" aria-labelledby="projects-title">
      <h2 id="projects-title">Projects</h2>

      <article aria-labelledby="project1-title">
        <h3 id="project1-title">Project One</h3>
        <p>A brief description of Project One. It solves a real-world problem and is accessible to all users.</p>
      </article>

      <article aria-labelledby="project2-title">
        <h3 id="project2-title">Project Two</h3>
        <p>A short description of Project Two, focusing on usability and SEO-friendly content.</p>
      </article>
    </section>

    <!-- Contact section -->
    <section id="contact" aria-labelledby="contact-title">
      <h2 id="contact-title">Contact</h2>
      <p>Want to work together? Reach me at:</p>
      <address>
        <a href="mailto:shaznaz1026@gmail.com">shaznaz1026@gmail.com</a>
      </address>
    </section>
  </main>

  <!-- Footer landmark -->
  <footer role="contentinfo">
    <p>&copy; <time datetime="2025">2025</time> Shanice Chepkwony. All rights reserved.</p>
  </footer>
</body>
</html>

