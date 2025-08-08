# Protfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Rishikesh Prasad | Game Developer</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #0f2027 0%, #2c5364 100%);
      color: #ffffff;
      min-height: 100vh;
    }

    header {
      text-align: center;
      padding: 40px 20px;
      background: linear-gradient(135deg, #00bcd4 0%, #764ba2 100%);
      border-bottom-left-radius: 40px;
      border-bottom-right-radius: 40px;
      box-shadow: 0 8px 32px rgba(44, 83, 100, 0.15);
    }

    header img {
      width: 140px;
      height: 140px;
      border-radius: 50%;
      border: 4px solid #ffffff;
      object-fit: cover;
      margin-bottom: 18px;
      box-shadow: 0 4px 32px rgba(0,188,212,0.25);
    }

    header h1 {
      font-size: 36px;
      color: #fff;
      letter-spacing: 1px;
      margin-bottom: 8px;
    }

    header p {
      color: #f0f0f0;
      font-size: 18px;
      margin-bottom: 2px;
    }

    .download-btn {
      display: inline-block;
      margin-top: 15px;
      padding: 10px 22px;
      background: linear-gradient(90deg, #00bcd4 0%, #764ba2 100%);
      color: #fff;
      border: none;
      text-decoration: none;
      border-radius: 6px;
      font-weight: 500;
      box-shadow: 0 2px 8px rgba(0,188,212,0.21);
      transition: background 0.2s, color 0.2s;
    }
    .download-btn:hover {
      background: linear-gradient(90deg, #764ba2 0%, #00bcd4 100%);
      color: #ffd700;
    }

    .container {
      max-width: 950px;
      margin: 0 auto;
      padding: 40px 20px;
      display: flex;
      flex-direction: column;
      gap: 50px;
    }

    section {
      background: linear-gradient(135deg, rgba(44,83,100,0.22) 0%, rgba(118,75,162,0.10) 100%);
      border: 1px solid rgba(255, 255, 255, 0.07);
      border-radius: 18px;
      padding: 32px 28px;
      box-shadow: 0 2px 16px rgba(0,188,212,0.11);
      backdrop-filter: blur(6px);
    }

    h2 {
      color: #ffd700;
      font-size: 26px;
      margin-bottom: 15px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      padding-bottom: 8px;
      letter-spacing: 1px;
    }

    h3 {
      color: #00bcd4;
      margin-top: 22px;
      margin-bottom: 10px;
      font-size: 20px;
    }

    ul {
      margin-left: 22px;
      margin-bottom: 8px;
      color: #f3f3f3;
      font-size: 16px;
    }

    .works {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .work-item {
      background: linear-gradient(135deg, rgba(44,83,100,0.17) 0%, rgba(118,75,162,0.11) 100%);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 12px rgba(0,188,212,0.09);
      display: flex;
      flex-direction: column;
      min-height: 350px;
    }

    .work-item img {
      width: 100%;
      height: 170px;
      object-fit: cover;
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }

    .work-caption {
      padding: 16px;
      flex-grow: 1;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
    }

    .work-caption h4 {
      color: #ffd700;
      margin-bottom: 6px;
      font-size: 17px;
      font-weight: 600;
    }

    .work-caption p {
      color: #f0f0f0;
      font-size: 15px;
    }

    footer {
      text-align: center;
      padding: 22px 0;
      font-size: 15px;
      color: #bbbbbb;
      background: linear-gradient(90deg, #232526 0%, #414345 100%);
      margin-top: 50px;
      border-top-left-radius: 30px;
      border-top-right-radius: 30px;
      letter-spacing: 0.5px;
    }

    @media (max-width: 600px) {
      header h1 { font-size: 28px; }
      section { padding: 20px 10px; }
      .container { padding: 20px 5px; }
      h2 { font-size: 20px; }
      .work-caption h4 { font-size: 15px; }
      .work-caption p { font-size: 13px; }
    }
  </style>
</head>
<body>

  <header>
    <img src="![1000017550](https://github.com/user-attachments/assets/5fd5042b-4b7e-497d-93fa-accac434e054)
" alt="Rishikesh Prasad">
    <h1>Rishikesh Prasad</h1>
    <p>Aspiring Game Developer | Unreal Engine</p>
    <a class="download-btn" href="resume.pdf" download>📄 Download Resume</a>
  </header>

  <div class="container">

    <section>
      <h2>Summary</h2>
      <p>
        Aspiring game developer specializing in Unreal Engine, with a strong focus on level design. Passionate about crafting immersive environments using Blueprint Visual Scripting and advanced design tools. Known for a creative, solution-driven mindset and a commitment to enhancing game quality through innovative design and attention to detail.
      </p>
    </section>

    <section>
      <h2>Experience</h2>

      <h3>ASAP Training Program</h3>
      <ul>
        <li>Completed 1.5-month Unreal Engine training on 3D environment design, character development, and gameplay systems.</li>
        <li>Designed environments using foliage tools, mesh painting, and advanced lighting systems.</li>
        <li>Built interactive UI with Widget Blueprints and integrated Chaos physics for dynamic effects.</li>
      </ul>

      <h3>Malger Entertainment LLP – Internship</h3>
      <ul>
        <li>Built a 3D virtual level in Unreal Engine, optimizing lighting and camera setups for immersive scenes.</li>
        <li>Implemented green screen techniques for real-time compositing in virtual production pipelines.</li>
        <li>Synchronized real and virtual cameras to enable live tracking and seamless scene previews.</li>
      </ul>
    </section>

    <section>
      <h2>Works</h2>
      <div class="works">

        <div class="work-item">
          <img src="work1.jpg" alt="3D Environment">
          <div class="work-caption">
            <h4>Open World Scene</h4>
            <p>Utilized foliage tools, landscape sculpting, and dynamic lighting in Unreal Engine to create expansive, interactive environments.</p>
          </div>
        </div>

        <div class="work-item">
          <img src="work2.jpg" alt="Game UI">
          <div class="work-caption">
            <h4>Interactive Game UI</h4>
            <p>Developed responsive user interfaces using Blueprint-based widgets and integrated game logic for seamless player interaction.</p>
          </div>
        </div>

        <div class="work-item">
          <img src="work3.jpg" alt="Virtual Production">
          <div class="work-caption">
            <h4>Virtual Production</h4>
            <p>Integrated green screen technology and live camera synchronization to enhance virtual studio environments for production workflows.</p>
          </div>
        </div>

      </div>
    </section>

  </div>

  <footer>
    &copy; 2025 Rishikesh Prasad. All rights reserved.
  </footer>

</body>
</html>
