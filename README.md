<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mini Web Project</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Mini Web Project</h1>
  </header>

  <!-- Navigation Tabs -->
  <nav>
    <button class="tab active" data-tab="responsive">Responsive</button>
    <button class="tab" data-tab="quiz">Quiz</button>
    <button class="tab" data-tab="api">API Fetch</button>
  </nav>

  <!-- Responsive Section -->
  <section id="responsive" class="active">
    <h2>Responsive Design Example</h2>
    <p>Resize the screen to see the boxes adjust for Desktop, Tablet, and Mobile.</p>
    <div class="container">
      <div class="box">Box 1</div>
      <div class="box">Box 2</div>
      <div class="box">Box 3</div>
    </div>
  </section>

  <!-- Quiz Section -->
  <section id="quiz">
    <h2>Interactive Quiz</h2>
    <div id="quiz-container"></div>
    <button onclick="submitQuiz()">Submit</button>
    <h3 id="result"></h3>
  </section>

  <!-- API Fetch Section -->
  <section id="api">
    <h2>Random Joke Generator</h2>
    <button onclick="getJoke()">Get Joke</button>
    <p id="joke"></p>
  </section>

  <script src="script.js"></script>
</body>
</html>
