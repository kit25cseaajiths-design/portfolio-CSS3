<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfolio</title>
  <style>
    :root {
      --color-bg: #F0EDE8;
      --color-text: #0D1B2A;
      --color-accent: #00C9A7;
      --font-display: 'Syne', sans-serif;
      --font-body: 'Inter', sans-serif;
      --font-code: 'JetBrains Mono', monospace;
    }
    [data-theme="dark"] {
      --color-bg: #0D1B2A;
      --color-text: #F0EDE8;
      --color-accent: #00C9A7;
    }
    body {
      margin: 0;
      font-family: var(--font-body);
      background: var(--color-bg);
      color: var(--color-text);
    }
    .wrapper {
      display: grid;
      grid-template-columns: 1fr minmax(0, 1200px) 1fr;
      grid-template-rows: auto 1fr auto;
      min-height: 100vh;
    }
    header, footer {
      grid-column: 1 / -1;
      padding: 1rem;
      text-align: center;
    }
    nav ul {
      display: flex;
      flex-direction: column;
      gap: 1rem;
      list-style: none;
      padding: 0;
      margin: 0;
    }
    nav a {
      text-decoration: none;
      color: var(--color-text);
      font-weight: bold;
      position: relative;
    }
    nav a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 0%;
      height: 2px;
      background: var(--color-accent);
      transition: width 0.3s ease;
    }
    nav a:hover::after {
      width: 100%;
    }
    main {
      grid-column: 2;
      padding: 2rem;
    }
    .projects-grid {
      display: grid;
      gap: 1rem;
    }
    .project {
      padding: 1rem;
      border: 1px solid var(--color-accent);
    }
    .skills-tape {
      display: flex;
      gap: 1rem;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
    }
    .skills-tape img {
      flex: 0 0 auto;
      scroll-snap-align: center;
      filter: grayscale(100%);
      transition: filter 0.3s ease;
    }
    .skills-tape img:hover {
      filter: grayscale(0%) drop-shadow(0 0 5px var(--color-accent));
    }
    /* Mobile-first */
    @media (min-width: 600px) {
      nav ul { flex-direction: row; justify-content: center; }
    }
    @media (min-width: 1024px) {
      .projects-grid { grid-template-columns: repeat(3, 1fr); }
    }
  </style>
</head>
<body>
  <div class="wrapper">
    <header>
      <h1 style="font-family:var(--font-display)">My Portfolio</h1>
      <nav>
        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Projects</a></li>
          <li><a href="#">Skills</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
      <button id="theme-toggle">Toggle Theme</button>
    </header>
    <main>
      <section class="projects-grid">
        <div class="project">Project 1</div>
        <div class="project">Project 2</div>
        <div class="project">Project 3</div>
      </section>
      <section class="skills-tape">
        <img src="https://via.placeholder.com/80" alt="Skill 1">
        <img src="https://via.placeholder.com/80" alt="Skill 2">
        <img src="https://via.placeholder.com/80" alt="Skill 3">
      </section>
    </main>
    <footer>
      <small style="font-family:var(--font-code)">© 2026 My Portfolio</small>
    </footer>
  </div>
  <script>
    const toggle = document.getElementById('theme-toggle');
    toggle.addEventListener('click', () => {
      document.documentElement.dataset.theme =
        document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
    });
  </script>
</body>
</html>
