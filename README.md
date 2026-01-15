<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Your Name</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<main>
  <h1>Your Name</h1>
  <p class="tagline">Short professional description.</p>

  <section>
    <p>
      A short paragraph about what you do, what you work on, and what you care about.
      Keep it precise. No marketing language.
    </p>
  </section>

  <section>
    <h2>Work</h2>
    <ul>
      <li>Project or affiliation</li>
      <li>Project or publication</li>
      <li>Newsletter / research / documentary</li>
    </ul>
  </section>

  <section>
    <h2>Contact</h2>
    <p>
      email@yourdomain.com
    </p>
  </section>
</main>

</body>
</html>
style.css
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
  background: #ffffff;
  color: #111;
  margin: 0;
  padding: 0;
}

main {
  max-width: 640px;
  margin: 80px auto;
  padding: 0 20px;
}

h1 {
  font-size: 2.4rem;
  margin-bottom: 0.5rem;
}

.tagline {
  font-size: 1.1rem;
  color: #555;
  margin-bottom: 2.5rem;
}

h2 {
  font-size: 1.2rem;
  margin-top: 2.5rem;
}

p, li {
  line-height: 1.6;
  font-size: 1rem;
}

ul {
  list-style: none;
  padding: 0;
}

li::before {
  content: "– ";
}
