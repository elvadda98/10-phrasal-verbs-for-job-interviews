<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Job Interview Phrasal Verbs Practice</title>
  <link href="https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700&f[]=zodiak@400,700&display=swap" rel="stylesheet">
  <style>
    :root, [data-theme="light"] {
      --text-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
      --text-sm: clamp(0.875rem, 0.8rem + 0.35vw, 1rem);
      --text-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
      --text-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
      --text-xl: clamp(1.5rem, 1.2rem + 1.25vw, 2.25rem);
      --text-2xl: clamp(2rem, 1.2rem + 2.5vw, 3.5rem);
      --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem; --space-4: 1rem;
      --space-5: 1.25rem; --space-6: 1.5rem; --space-8: 2rem; --space-10: 2.5rem;
      --space-12: 3rem; --space-16: 4rem;
      --color-bg: #f7f6f2;
      --color-surface: #f9f8f5;
      --color-surface-2: #fbfbf9;
      --color-surface-offset: #edeae5;
      --color-border: #d4d1ca;
      --color-text: #28251d;
      --color-text-muted: #6d6a64;
      --color-text-faint: #9b988f;
      --color-primary: #01696f;
      --color-primary-hover: #0c4e54;
      --color-primary-highlight: #d9ece9;
      --color-success: #437a22;
      --color-warning: #964219;
      --color-error: #a12c7b;
      --radius-sm: 0.4rem; --radius-md: 0.7rem; --radius-lg: 1rem; --radius-xl: 1.4rem; --radius-full: 9999px;
      --shadow-sm: 0 1px 2px rgba(0,0,0,.06);
      --shadow-md: 0 10px 30px rgba(0,0,0,.08);
      --transition: 180ms cubic-bezier(0.16, 1, 0.3, 1);
      --font-body: 'Satoshi', system-ui, sans-serif;
      --font-display: 'Zodiak', Georgia, serif;
      --content: 1100px;
    }
    [data-theme="dark"] {
      --color-bg: #171614;
      --color-surface: #1c1b19;
      --color-surface-2: #201f1d;
      --color-surface-offset: #2a2926;
      --color-border: #393836;
      --color-text: #e4e1db;
      --color-text-muted: #b3aea4;
      --color-text-faint: #86827a;
      --color-primary: #4f98a3;
      --color-primary-hover: #78b5be;
      --color-primary-highlight: #24373a;
      --color-success: #86be63;
      --color-warning: #d28b60;
      --color-error: #d676b0;
      --shadow-sm: 0 1px 2px rgba(0,0,0,.3);
      --shadow-md: 0 10px 30px rgba(0,0,0,.35);
    }
    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; min-height: 100vh; background: var(--color-bg); color: var(--color-text);
      font-family: var(--font-body); font-size: var(--text-base); line-height: 1.6;
      background-image: radial-gradient(circle at top right, color-mix(in oklab, var(--color-primary) 10%, transparent), transparent 28%);
    }
    h1, h2, h3 { font-family: var(--font-display); line-height: 1.08; margin: 0; }
    p { margin: 0; max-width: 72ch; }
    button, input, select, textarea { font: inherit; }
    .skip-link {
      position: absolute; left: -9999px; top: var(--space-2); background: var(--color-primary); color: white;
      padding: var(--space-2) var(--space-4); border-radius: var(--radius-full); z-index: 1000;
    }
    .skip-link:focus { left: var(--space-2); }
    .wrap { max-width: var(--content); margin: 0 auto; padding: var(--space-4); }
    header {
      position: sticky; top: 0; z-index: 10; backdrop-filter: blur(12px);
      background: color-mix(in oklab, var(--color-bg) 82%, transparent);
      border-bottom: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
    }
    .topbar { display: flex; align-items: center; justify-content: space-between; gap: var(--space-4); padding: var(--space-3) var(--space-4); }
    .brand { display: flex; align-items: center; gap: var(--space-3); }
    .logo {
      width: 2.4rem; height: 2.4rem; border-radius: 0.8rem; display: grid; place-items: center;
      background: linear-gradient(135deg, var(--color-primary), color-mix(in oklab, var(--color-primary) 50%, white));
      color: white; box-shadow: var(--shadow-sm);
    }
    .brand-text strong { display: block; font-size: var(--text-sm); }
    .brand-text span { display: block; font-size: var(--text-xs); color: var(--color-text-muted); }
    .theme-toggle {
      min-width: 44px; min-height: 44px; border-radius: var(--radius-full); border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      background: var(--color-surface); color: var(--color-text); cursor: pointer;
    }
    main { padding-block: var(--space-8) var(--space-16); }
    .hero {
      display: grid; gap: var(--space-6); padding: var(--space-8); border-radius: var(--radius-xl);
      background: linear-gradient(180deg, color-mix(in oklab, var(--color-primary) 8%, var(--color-surface)), var(--color-surface));
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent); box-shadow: var(--shadow-md);
      margin-bottom: var(--space-8);
    }
    .eyebrow {
      display: inline-flex; width: fit-content; gap: var(--space-2); align-items: center; padding: 0.35rem 0.7rem;
      border-radius: var(--radius-full); background: var(--color-primary-highlight); color: var(--color-primary); font-size: var(--text-xs); font-weight: 700; letter-spacing: .04em; text-transform: uppercase;
    }
    .hero h1 { font-size: var(--text-2xl); max-width: 12ch; }
    .hero-grid { display: grid; grid-template-columns: 1.3fr .9fr; gap: var(--space-6); align-items: start; }
    .panel, .card {
      background: var(--color-surface); border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
      border-radius: var(--radius-lg); padding: var(--space-5); box-shadow: var(--shadow-sm);
    }
    .panel p + p, .card p + p { margin-top: var(--space-3); }
    .stats { display: grid; grid-template-columns: repeat(2, 1fr); gap: var(--space-3); }
    .stat {
      padding: var(--space-4); border-radius: var(--radius-md); background: var(--color-surface-2);
      border: 1px solid color-mix(in oklab, var(--color-text) 8%, transparent);
    }
    .stat strong { display: block; font-size: var(--text-lg); }
    .stat span { font-size: var(--text-sm); color: var(--color-text-muted); }
    .section { margin-top: var(--space-8); }
    .section-head { display: flex; justify-content: space-between; gap: var(--space-4); align-items: end; margin-bottom: var(--space-4); }
    .section-head h2 { font-size: var(--text-xl); }
    .muted { color: var(--color-text-muted); }
    .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: var(--space-4); }
    .exercise-card {
      background: var(--color-surface); border-radius: var(--radius-lg); padding: var(--space-5);
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
      box-shadow: var(--shadow-sm); content-visibility: auto;
    }
    .exercise-card h3 { font-size: var(--text-lg); margin-bottom: var(--space-2); }
    .chips { display: flex; flex-wrap: wrap; gap: var(--space-2); margin-top: var(--space-3); }
    .chip {
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent); background: var(--color-surface-2);
      color: var(--color-text); border-radius: var(--radius-full); padding: 0.45rem 0.75rem; font-size: var(--text-sm);
    }
    .options { display: grid; gap: var(--space-3); margin-top: var(--space-4); }
    .option-btn, .action-btn, .ghost-btn {
      min-height: 44px; border-radius: var(--radius-md); cursor: pointer; transition: transform var(--transition), background var(--transition), border-color var(--transition), color var(--transition);
    }
    .option-btn {
      text-align: left; padding: 0.9rem 1rem; border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      background: var(--color-surface-2); color: var(--color-text);
    }
    .option-btn:hover, .option-btn:focus-visible, .action-btn:hover, .ghost-btn:hover { transform: translateY(-1px); }
    .option-btn.correct, .answer.good { border-color: color-mix(in oklab, var(--color-success) 55%, var(--color-text) 5%); background: color-mix(in oklab, var(--color-success) 18%, var(--color-surface)); }
    .option-btn.wrong, .answer.bad { border-color: color-mix(in oklab, var(--color-error) 55%, var(--color-text) 5%); background: color-mix(in oklab, var(--color-error) 14%, var(--color-surface)); }
    .feedback { margin-top: var(--space-3); font-size: var(--text-sm); min-height: 1.5em; }
    .answer-row { display: flex; gap: var(--space-3); flex-wrap: wrap; margin-top: var(--space-4); }
    .blank {
      min-width: 180px; padding: 0.8rem 1rem; border-radius: var(--radius-md);
      border: 1px dashed color-mix(in oklab, var(--color-text) 18%, transparent); background: var(--color-surface-2); font-weight: 700;
    }
    .bank button {
      padding: 0.7rem 0.9rem; border-radius: var(--radius-full); border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      background: var(--color-surface-offset); cursor: pointer; color: var(--color-text);
    }
    .bank button.used { opacity: .45; pointer-events: none; }
    .action-btn {
      border: none; background: var(--color-primary); color: white; padding: 0.9rem 1.15rem; font-weight: 700;
    }
    .ghost-btn {
      border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent); background: transparent; color: var(--color-text); padding: 0.9rem 1rem;
    }
    textarea {
      width: 100%; min-height: 118px; resize: vertical; border-radius: var(--radius-md); padding: 0.9rem 1rem;
      border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent); background: var(--color-surface-2); color: var(--color-text);
    }
    .rubric { display: grid; gap: var(--space-3); margin-top: var(--space-4); }
    .rubric-item { padding: var(--space-3); border-radius: var(--radius-md); background: var(--color-surface-2); }
    .transcript {
      display: grid; gap: var(--space-3); margin-top: var(--space-4);
    }
    .bubble {
      padding: var(--space-4); border-radius: var(--radius-lg); max-width: 75ch;
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
    }
    .bubble.interviewer { background: color-mix(in oklab, var(--color-primary) 10%, var(--color-surface)); }
    .bubble.student { background: var(--color-surface-2); margin-left: auto; }
    .scorebar {
      width: 100%; height: 12px; border-radius: var(--radius-full); background: var(--color-surface-offset); overflow: hidden; margin-top: var(--space-3);
    }
    .scorefill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--color-primary), color-mix(in oklab, var(--color-success) 70%, var(--color-primary))); transition: width 500ms var(--transition); }
    .footer-note { margin-top: var(--space-8); color: var(--color-text-muted); font-size: var(--text-sm); }
    .inline-code {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: .92em; background: var(--color-surface-offset);
      padding: 0.15rem 0.4rem; border-radius: 0.4rem;
    }
    @media (max-width: 860px) {
      .hero-grid, .grid-2 { grid-template-columns: 1fr; }
      .section-head { align-items: start; flex-direction: column; }
      .hero { padding: var(--space-6); }
      .stats { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 560px) {
      .wrap { padding: var(--space-3); }
      .topbar { padding-inline: var(--space-3); }
      .stats { grid-template-columns: 1fr; }
      .blank { width: 100%; }
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#content">Skip to content</a>
  <header>
    <div class="wrap topbar">
      <div class="brand">
        <div class="logo" aria-hidden="true">
          <svg viewBox="0 0 32 32" width="22" height="22" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Interview practice logo">
            <path d="M6 23L16 7l10 16" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M11 18h10" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
          </svg>
        </div>
        <div class="brand-text">
          <strong>Interview Phrasal Verbs</strong>
          <span>Interactive speaking practice</span>
        </div>
      </div>
      <button class="theme-toggle" type="button" data-theme-toggle aria-label="Switch theme">◐</button>
    </div>
  </header>

  <main id="content" class="wrap">
    <section class="hero">
      <span class="eyebrow">Job interview English</span>
      <div class="hero-grid">
        <div>
          <h1>Practice the 10 phrasal verbs in a realistic interview flow.</h1>
          <p class="muted">Your student first notices meaning from context, then chooses the right verb, then produces original answers, and finally uses the vocabulary in a guided mock interview.</p>
          <div class="chips" aria-label="Target phrasal verbs">
            <span class="chip">carry out</span>
            <span class="chip">take on</span>
            <span class="chip">bring about</span>
            <span class="chip">follow up</span>
            <span class="chip">set up</span>
            <span class="chip">carry through</span>
            <span class="chip">work out</span>
            <span class="chip">bring in</span>
            <span class="chip">step up</span>
            <span class="chip">look into</span>
          </div>
        </div>
        <aside class="panel" aria-labelledby="plan-title">
          <h2 id="plan-title" style="font-size: var(--text-lg); margin-bottom: var(--space-3);">Lesson path</h2>
          <p><strong>1.</strong> Meaning check through interview-style scenarios.</p>
          <p><strong>2.</strong> Gap-fill practice with useful achievements language.</p>
          <p><strong>3.</strong> Personal speaking prompts for your student’s own answers.</p>
          <p><strong>4.</strong> Guided mock interview where she must use the verbs with you.</p>
          <div class="stats" style="margin-top: var(--space-4);">
            <div class="stat"><strong id="scoreNow">0 / 10</strong><span>Meaning quiz</span></div>
            <div class="stat"><strong id="gapNow">0 / 5</strong><span>Gap-fill</span></div>
          </div>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="section-head">
        <div>
          <h2>Exercise 1: Meaning match</h2>
          <p class="muted">Choose the phrasal verb that best completes each interview sentence.</p>
        </div>
      </div>
      <div id="mcqList" class="grid-2"></div>
    </section>

    <section class="section">
      <div class="section-head">
        <div>
          <h2>Exercise 2: Build the sentence</h2>
          <p class="muted">Click one phrasal verb from the bank to complete each answer the way a candidate might speak in an interview.</p>
        </div>
      </div>
      <div class="exercise-card">
        <p><strong>Word bank:</strong></p>
        <div class="chips bank" id="wordBank"></div>
        <div id="gapFillArea" class="grid-2" style="margin-top: var(--space-4);"></div>
        <div class="answer-row">
          <button class="action-btn" id="checkGaps" type="button">Check answers</button>
          <button class="ghost-btn" id="resetGaps" type="button">Reset gap-fill</button>
        </div>
        <div class="feedback" id="gapFeedback" aria-live="polite"></div>
      </div>
    </section>

    <section class="section">
      <div class="section-head">
        <div>
          <h2>Exercise 3: Personal speaking cards</h2>
          <p class="muted">Your student answers aloud. Encourage full sentences with a concrete result, number, or example.</p>
        </div>
      </div>
      <div id="speakingCards" class="grid-2"></div>
    </section>

    <section class="section">
      <div class="section-head">
        <div>
          <h2>Exercise 4: Guided mock interview</h2>
          <p class="muted">You play interviewer. She types brief notes first, then answers aloud using the target verbs naturally.</p>
        </div>
      </div>
      <div class="exercise-card">
        <label for="questionSelect"><strong>Choose an interviewer question</strong></label>
        <select id="questionSelect" style="margin-top: var(--space-3); min-height: 44px; width: 100%; border-radius: var(--radius-md); padding: 0.8rem 1rem; border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent); background: var(--color-surface-2); color: var(--color-text);"></select>
        <div class="transcript" id="transcript"></div>
        <label for="studentDraft" style="margin-top: var(--space-4); display: block;"><strong>Student note box</strong></label>
        <textarea id="studentDraft" placeholder="Write key ideas only. Example: carried out survey / followed up with clients / brought about improvement..."></textarea>
        <div class="answer-row">
          <button class="action-btn" id="analyzeDraft" type="button">Analyze verb use</button>
          <button class="ghost-btn" id="nextQuestion" type="button">Load another question</button>
        </div>
        <div class="feedback" id="draftFeedback" aria-live="polite"></div>
        <div class="scorebar" aria-hidden="true"><div class="scorefill" id="draftFill"></div></div>
        <div class="rubric">
          <div class="rubric-item"><strong>Teacher prompt:</strong> Ask follow-up questions such as <span class="inline-code">What result did that bring about?</span> or <span class="inline-code">How did you carry it through?</span></div>
          <div class="rubric-item"><strong>Student goal:</strong> Use at least two phrasal verbs in each answer and support them with evidence, numbers, or outcomes.</div>
          <div class="rubric-item"><strong>Extension:</strong> After the spoken answer, ask the student to reformulate one sentence with a different phrasal verb from the list.</div>
        </div>
      </div>
    </section>

    <p class="footer-note">This standalone file stores progress only while the page stays open. Use it live in class, project it on screen, or send it directly to your student.</p>
  </main>

  <script>
    const themeToggle = document.querySelector('[data-theme-toggle]');
    let theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    document.documentElement.setAttribute('data-theme', theme);
    themeToggle.addEventListener('click', () => {
      theme = theme === 'dark' ? 'light' : 'dark';
      document.documentElement.setAttribute('data-theme', theme);
    });

    const mcqs = [
      { q: 'In my previous role, I ____ a market research project to understand customer needs.', a: 'carried out', options: ['carried out', 'looked into', 'stepped up'] },
      { q: 'When my manager left unexpectedly, I ____ extra responsibility and led the team.', a: 'took on', options: ['brought in', 'took on', 'followed up'] },
      { q: 'My new scheduling system ____ a 20% reduction in delays.', a: 'brought about', options: ['worked out', 'brought about', 'set up'] },
      { q: 'After the networking event, I ____ with the recruiter by email the next day.', a: 'followed up', options: ['followed up', 'carried through', 'looked into'] },
      { q: 'I helped ____ an internal support system for faster customer responses.', a: 'set up', options: ['step up', 'set up', 'bring about'] },
      { q: 'We promised the client a difficult launch, and I made sure we ____ the whole plan successfully.', a: 'carried through', options: ['carried through', 'brought in', 'worked out'] },
      { q: 'My team had several logistics problems, but together we ____ a practical solution.', a: 'worked out', options: ['took on', 'worked out', 'carried out'] },
      { q: 'I ____ a new reporting method that made our workflow faster.', a: 'brought in', options: ['brought in', 'looked into', 'followed up'] },
      { q: 'During a busy season, I ____ and supported two departments instead of one.', a: 'stepped up', options: ['stepped up', 'set up', 'carried through'] },
      { q: 'I was asked to ____ several customer complaints and identify the main problem.', a: 'look into', options: ['look into', 'bring about', 'take on'] }
    ];

    const gapItems = [
      { text: 'To improve retention, I ________ employee feedback and identified the main causes of turnover.', answer: 'looked into' },
      { text: 'After testing three campaign ideas, we finally ________ a strategy that increased leads by 18%.', answer: 'worked out' },
      { text: 'I was proud to ________ a cross-functional project from planning to launch.', answer: 'carry through' },
      { text: 'Once the training program was approved, I helped ________ the onboarding system for new hires.', answer: 'set up' },
      { text: 'After the first interview, I always ________ with a concise thank-you message.', answer: 'follow up' }
    ];

    const bankWords = ['looked into', 'worked out', 'carry through', 'set up', 'follow up'];

    const speakingPrompts = [
      { verb: 'carry out', prompt: 'Tell me about a task or project you carried out successfully. What exactly did you do?' },
      { verb: 'take on', prompt: 'Describe a time you took on extra responsibility. Why did you accept it?' },
      { verb: 'bring about', prompt: 'What action did you take that brought about a positive change at work or school?' },
      { verb: 'follow up', prompt: 'When is it useful to follow up after an interview or meeting? Give a realistic example.' },
      { verb: 'set up', prompt: 'Describe something you set up, organized, or created to make work easier.' },
      { verb: 'carry through', prompt: 'Talk about a plan you carried through even when it became difficult.' },
      { verb: 'work out', prompt: 'Explain a problem you worked out with another person or team.' },
      { verb: 'bring in', prompt: 'What idea could you bring in to improve a company or classroom?' },
      { verb: 'step up', prompt: 'Describe a time you had to step up and show leadership.' },
      { verb: 'look into', prompt: 'What issue would you look into first if customers were unhappy?' }
    ];

    const interviewQuestions = [
      { q: 'Tell me about a time you improved a process.', cue: 'Good answers often use bring about, bring in, set up, or work out.' },
      { q: 'Describe a situation where you had to lead unexpectedly.', cue: 'Try step up, take on, and carry through.' },
      { q: 'How do you handle problems after receiving feedback?', cue: 'Try look into, work out, and follow up.' },
      { q: 'Give an example of a project you completed from beginning to end.', cue: 'Try carry out, carry through, and bring about.' },
      { q: 'What do you do after meeting a recruiter or client for the first time?', cue: 'Try follow up and bring in a measurable detail.' },
      { q: 'Describe a time when you accepted a difficult responsibility.', cue: 'Try take on, step up, and explain the result.' }
    ];

    let mcqScore = 0;
    const answeredMcq = new Set();
    const mcqList = document.getElementById('mcqList');

    mcqs.forEach((item, index) => {
      const card = document.createElement('article');
      card.className = 'exercise-card';
      card.innerHTML = `
        <h3>${index + 1}. ${item.q}</h3>
        <div class="options"></div>
        <div class="feedback" aria-live="polite"></div>
      `;
      const optionsWrap = card.querySelector('.options');
      const feedback = card.querySelector('.feedback');
      item.options.forEach(opt => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'option-btn';
        btn.textContent = opt;
        btn.addEventListener('click', () => {
          if (answeredMcq.has(index)) return;
          answeredMcq.add(index);
          const correct = opt === item.a;
          [...optionsWrap.children].forEach(el => {
            el.disabled = true;
            if (el.textContent === item.a) el.classList.add('correct');
            if (el.textContent === opt && !correct) el.classList.add('wrong');
          });
          if (correct) {
            mcqScore++;
            feedback.textContent = 'Correct. This phrasal verb matches the interview context.';
            feedback.style.color = 'var(--color-success)';
          } else {
            feedback.textContent = `Not quite. The best answer is “${item.a}.”`;
            feedback.style.color = 'var(--color-error)';
          }
          document.getElementById('scoreNow').textContent = `${mcqScore} / 10`;
        });
        optionsWrap.appendChild(btn);
      });
      mcqList.appendChild(card);
    });

    const wordBank = document.getElementById('wordBank');
    const gapFillArea = document.getElementById('gapFillArea');
    const selections = new Array(gapItems.length).fill('');
    let activeBlank = null;

    bankWords.forEach(word => {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.textContent = word;
      btn.addEventListener('click', () => {
        if (activeBlank === null || btn.classList.contains('used')) return;
        selections[activeBlank] = word;
        document.querySelector(`[data-blank="${activeBlank}"]`).textContent = word;
        btn.classList.add('used');
        activeBlank = null;
      });
      wordBank.appendChild(btn);
    });

    gapItems.forEach((item, index) => {
      const card = document.createElement('article');
      card.className = 'exercise-card';
      const sentence = item.text.replace('________', `<button type="button" class="blank" data-blank="${index}">Click here, then choose a verb</button>`);
      card.innerHTML = `<p>${sentence}</p>`;
      gapFillArea.appendChild(card);
    });

    document.querySelectorAll('.blank').forEach(blank => {
      blank.addEventListener('click', () => {
        document.querySelectorAll('.blank').forEach(b => b.style.outline = 'none');
        activeBlank = Number(blank.dataset.blank);
        blank.style.outline = '2px solid var(--color-primary)';
        blank.style.outlineOffset = '3px';
      });
    });

    document.getElementById('checkGaps').addEventListener('click', () => {
      let correct = 0;
      gapItems.forEach((item, index) => {
        const blank = document.querySelector(`[data-blank="${index}"]`);
        blank.classList.remove('good', 'bad');
        if (selections[index] === item.answer) {
          correct++;
          blank.classList.add('good');
        } else {
          blank.classList.add('bad');
        }
      });
      document.getElementById('gapNow').textContent = `${correct} / 5`;
      const fb = document.getElementById('gapFeedback');
      fb.textContent = correct === gapItems.length
        ? 'Excellent. Every phrasal verb fits the interview answer naturally.'
        : `You got ${correct} out of 5. Review the highlighted items and discuss why the correct verb fits the context.`;
      fb.style.color = correct === gapItems.length ? 'var(--color-success)' : 'var(--color-warning)';
    });

    document.getElementById('resetGaps').addEventListener('click', () => {
      selections.fill('');
      document.querySelectorAll('.blank').forEach((blank) => {
        blank.textContent = 'Click here, then choose a verb';
        blank.classList.remove('good', 'bad');
        blank.style.outline = 'none';
      });
      document.querySelectorAll('.bank button').forEach(btn => btn.classList.remove('used'));
      document.getElementById('gapNow').textContent = '0 / 5';
      document.getElementById('gapFeedback').textContent = '';
      activeBlank = null;
    });

    const speakingCards = document.getElementById('speakingCards');
    speakingPrompts.forEach(item => {
      const card = document.createElement('article');
      card.className = 'exercise-card';
      card.innerHTML = `
        <h3>${item.verb}</h3>
        <p>${item.prompt}</p>
        <div class="rubric" style="margin-top: var(--space-4);">
          <div class="rubric-item"><strong>Teacher follow-up:</strong> Ask for one result, one action, and one detail.</div>
          <div class="rubric-item"><strong>Challenge:</strong> The student must answer in 2 to 4 sentences and include a measurable outcome.</div>
        </div>
      `;
      speakingCards.appendChild(card);
    });

    const questionSelect = document.getElementById('questionSelect');
    interviewQuestions.forEach((item, i) => {
      const option = document.createElement('option');
      option.value = i;
      option.textContent = `${i + 1}. ${item.q}`;
      questionSelect.appendChild(option);
    });

    const transcript = document.getElementById('transcript');
    function renderQuestion(index) {
      const item = interviewQuestions[index];
      transcript.innerHTML = `
        <div class="bubble interviewer"><strong>Interviewer:</strong> ${item.q}</div>
        <div class="bubble student"><strong>Student task:</strong> Use at least two phrasal verbs from the list. ${item.cue}</div>
      `;
      document.getElementById('studentDraft').value = '';
      document.getElementById('draftFeedback').textContent = '';
      document.getElementById('draftFill').style.width = '0%';
    }
    renderQuestion(0);

    questionSelect.addEventListener('change', () => renderQuestion(questionSelect.value));
    document.getElementById('nextQuestion').addEventListener('click', () => {
      const next = (Number(questionSelect.value) + 1) % interviewQuestions.length;
      questionSelect.value = next;
      renderQuestion(next);
    });

    const targetVerbs = ['carry out','carried out','take on','took on','bring about','brought about','follow up','followed up','set up','carry through','carried through','work out','worked out','bring in','brought in','step up','stepped up','look into','looked into'];
    document.getElementById('analyzeDraft').addEventListener('click', () => {
      const text = document.getElementById('studentDraft').value.toLowerCase();
      const matches = targetVerbs.filter(v => text.includes(v));
      const uniqueBase = new Set(matches.map(v => {
        if (v.includes('carry out') || v.includes('carried out')) return 'carry out';
        if (v.includes('take on') || v.includes('took on')) return 'take on';
        if (v.includes('bring about') || v.includes('brought about')) return 'bring about';
        if (v.includes('follow up') || v.includes('followed up')) return 'follow up';
        if (v.includes('set up')) return 'set up';
        if (v.includes('carry through') || v.includes('carried through')) return 'carry through';
        if (v.includes('work out') || v.includes('worked out')) return 'work out';
        if (v.includes('bring in') || v.includes('brought in')) return 'bring in';
        if (v.includes('step up') || v.includes('stepped up')) return 'step up';
        if (v.includes('look into') || v.includes('looked into')) return 'look into';
        return v;
      }));
      const count = uniqueBase.size;
      const feedback = document.getElementById('draftFeedback');
      const fill = document.getElementById('draftFill');
      const percent = Math.min(100, count * 35);
      fill.style.width = percent + '%';
      if (!text.trim()) {
        feedback.textContent = 'Add a few notes first. Aim for key actions, results, and at least two phrasal verbs.';
        feedback.style.color = 'var(--color-warning)';
        fill.style.width = '0%';
        return;
      }
      if (count >= 2) {
        feedback.textContent = `Strong draft. You used ${count} target phrasal verbs: ${[...uniqueBase].join(', ')}. Now answer aloud and add one concrete result.`;
        feedback.style.color = 'var(--color-success)';
      } else if (count === 1) {
        feedback.textContent = `Good start. You used ${[...uniqueBase][0]}. Add one more phrasal verb and a measurable outcome.`;
        feedback.style.color = 'var(--color-warning)';
      } else {
        feedback.textContent = 'No target phrasal verbs detected yet. Add expressions such as “carried out,” “followed up,” or “stepped up.”';
        feedback.style.color = 'var(--color-error)';
      }
    });
  </script>
</body>
</html>
