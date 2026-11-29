<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Achiever's Academy | Borivali East, Mumbai</title>
  <style>
    body {
      font-family: "Palatino Linotype", "Book Antiqua", Palatino, serif;
      margin: 0;
      padding: 0;
      background-color: #f8f9fa;
      color: #222;
      line-height: 1.6;
    }
    header {
      background-color: #1b365d;
      color: #ffffff;
      text-align: center;
      padding: 2.5rem 1rem;
    }
    header h1 {
      margin: 0;
      font-size: 2.2rem;
      letter-spacing: 0.5px;
    }
    header p {
      margin: 0.5rem 0 0;
      font-size: 1.1rem;
      color: #dce6f2;
    }
    .container {
      max-width: 850px;
      margin: 2rem auto;
      padding: 0 1.2rem;
    }
    .card {
      background: #ffffff;
      border-radius: 8px;
      padding: 1.5rem 2rem;
      margin-bottom: 1.5rem;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
    }
    h2 {
      color: #1b365d;
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 0.4rem;
      margin-top: 0;
    }
    h3 {
      color: #1b365d;
      margin-top: 0;
      margin-bottom: 0.75rem;
      font-size: 1.15rem;
    }
    ul {
      padding-left: 1.2rem;
    }
    li {
      margin-bottom: 0.5rem;
    }
    .resource-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.2rem;
      margin-top: 1rem;
    }
    .resource-box {
      background-color: #f9fbfd;
      border: 1px solid #dce6f2;
      border-radius: 6px;
      padding: 1.1rem 1.3rem;
    }
    .resource-list {
      list-style: none;
      padding-left: 0;
      margin: 0;
    }
    .resource-list li {
      padding: 0.5rem 0;
      border-bottom: 1px dashed #d8e1eb;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
    }
    .resource-list li:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }
    .resource-link {
      display: inline-block;
      background-color: #1b365d;
      color: #ffffff;
      text-decoration: none;
      padding: 0.3rem 0.75rem;
      border-radius: 4px;
      font-size: 0.85rem;
      font-weight: bold;
      white-space: nowrap;
    }
    .resource-link:hover {
      background-color: #284b7e;
    }
    .test-link {
      background-color: #0f766e;
    }
    .test-link:hover {
      background-color: #115e59;
    }
    .cta-box {
      text-align: center;
      background-color: #eef4fb;
      border: 1px solid #c5d9f1;
    }
    .btn {
      display: inline-block;
      background-color: #1b365d;
      color: #ffffff;
      text-decoration: none;
      padding: 0.75rem 1.5rem;
      border-radius: 5px;
      font-weight: bold;
      margin: 0.5rem;
    }
    .btn-whatsapp {
      background-color: #25d366;
      color: #ffffff;
    }
    footer {
      text-align: center;
      padding: 1.5rem;
      font-size: 0.95rem;
      color: #555;
    }
  </style>
</head>
<body>

  <header>
    <h1>Achiever's Academy</h1>
    <p>Personalised Coaching for Academic Excellence &amp; Competitive Exams</p>
  </header>

  <div class="container">
    <div class="card">
      <h2>Classes &amp; Curricula</h2>
      <ul>
        <li><strong>School Batches:</strong> Standards 2nd, 4th, 5th, 6th, 7th, 8th, 9th &amp; 10th</li>
        <li><strong>Junior College:</strong> 11th Commerce</li>
        <li><strong>Boards Covered:</strong> ICSE, CBSE, and Maharashtra State Board</li>
        <li><strong>Subjects:</strong> Mathematics, Physics, Chemistry, Biology, English, Hindi, Marathi, History, Civics &amp; Geography</li>
      </ul>
    </div>

    <div class="card">
      <h2>Special Competitive Exam Batches</h2>
      <ul>
        <li>5th &amp; 7th Standard Maharashtra State Board Scholarship Exam</li>
        <li>Pradnyashodh (प्रज्ञाशोध) Examination</li>
        <li>Ganit Sambodh (गणित संबोध) Examination</li>
      </ul>
    </div>

    <div class="card">
      <h2>Student Resources &amp; Practice Zone</h2>
      <p>Download sample board-pattern worksheets or attempt quick online self-assessment quizzes.</p>
      
      <div class="resource-grid">
        <!-- Sample Worksheets Column -->
        <div class="resource-box">
          <h3>Sample Worksheets (PDF)</h3>
          <ul class="resource-list">
            <li>
              <span>Std 7 ICSE – Exponents &amp; Powers</span>
              <a href="worksheets/std7-icse-exponents.pdf" class="resource-link" download>Download</a>
            </li>
            <li>
              <span>Std 8 CBSE – Direct &amp; Inverse Proportion</span>
              <a href="worksheets/std8-cbse-proportion.pdf" class="resource-link" download>Download</a>
            </li>
            <li>
              <span>Std 10 SSC – Geometry Practice Set</span>
              <a href="worksheets/std10-ssc-geometry.pdf" class="resource-link" download>Download</a>
            </li>
          </ul>
        </div>

        <!-- Google Forms Tests Column -->
        <div class="resource-box">
          <h3>Online Practice Tests</h3>
          <ul class="resource-list">
            <li>
              <span>Std 7 Scholarship – Mental Ability Quiz</span>
              <a href="https://forms.gle/YOUR_FORM_LINK_1" target="_blank" rel="noopener" class="resource-link test-link">Start Test</a>
            </li>
            <li>
              <span>Std 8 Science – Force &amp; Pressure MCQ</span>
              <a href="https://forms.gle/YOUR_FORM_LINK_2" target="_blank" rel="noopener" class="resource-link test-link">Start Test</a>
            </li>
            <li>
              <span>Std 10 Geography – Board MCQ Drill</span>
              <a href="https://forms.gle/YOUR_FORM_LINK_3" target="_blank" rel="noopener" class="resource-link test-link">Start Test</a>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>Why Choose Achiever's Academy?</h2>
      <ul>
        <li>Regular board-pattern practice tests and structured worksheets</li>
        <li>Concept-first teaching with individual attention</li>
        <li>Consistent parent-teacher progress updates</li>
      </ul>
    </div>

    <div class="card cta-box">
      <h2>Admissions &amp; Batch Enquiries</h2>
      <p><strong>Address:</strong> Sai Srushti CHS, Kajupada, Borivali East, Mumbai – 400066</p>
      <p><strong>Contact:</strong> Parag Kambli | +91 90295 78487</p>
      <a href="tel:+919029578487" class="btn">Call Now</a>
      <a href="https://wa.me/919029578487?text=Hello%20Sir,%20I%20would%20like%20to%20enquire%20about%20classes%20at%20Achiever's%20Academy." class="btn btn-whatsapp">Enquire on WhatsApp</a>
    </div>
  </div>

  <footer>
    &copy; 2026 Achiever's Academy, Borivali East, Mumbai. All Rights Reserved.
  </footer>

</body>
</html>
