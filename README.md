# Kuis_SepakBola
Lomba Arek AI

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>⚽ Kuis Timnas Indonesia</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: '#1e3a8a',
            secondary: '#eab308',
            accent: '#dc2626',
            bg: '#f9fafb'
          }
        }
      }
    }
  </script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #1e3a8a, #0f172a);
      color: #1e293b;
    }
    .btn-outline {
      border: 2px solid #eab308;
      color: #eab308;
    }
    .btn-outline:hover {
      background-color: #eab308;
      color: #0f172a;
    }
    .option-btn {
      transition: all 0.2s ease;
    }
    .option-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    }
    .option-btn.selected {
      background-color: #3b82f6;
      color: white;
      border-color: #2563eb;
    }
    .option-btn.correct {
      background-color: #10b981;
      color: white;
      border-color: #059669;
    }
    .option-btn.incorrect {
      background-color: #ef4444;
      color: white;
      border-color: #dc2626;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center text-gray-800">
  <div class="w-full max-w-2xl px-4">
    <!-- Header -->
    <div class="text-center mb-8">
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-2">
        ⚽ Kuis Timnas Indonesia
      </h1>
      <p class="text-yellow-200">
        Uji pengetahuanmu tentang Garuda! 10 soal, waktumu dimulai sekarang.
      </p>
    </div>

    <!-- Main Container -->
    <div id="quiz-container" class="bg-white rounded-2xl shadow-2xl overflow-hidden">
      <!-- Intro Screen -->
      <div id="intro-screen" class="p-8 text-center">
        <div class="mb-6">
          <img src="https://placehold.co/150x150/1e3a8a/white?text=🇮🇩" alt="Timnas Indonesia" class="mx-auto rounded-full border-4 border-yellow-400" />
        </div>
        <h2 class="text-2xl font-bold text-gray-800 mb-4">Siap Jadi Ahli Sepak Bola?</h2>
        <p class="text-gray-600 mb-6">
          Jawab 10 soal pilihan ganda tentang Timnas Indonesia. Setiap soal hanya punya 1 jawaban benar. Skor langsung dihitung!
        </p>
        <button id="start-btn" class="bg-primary hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full text-lg transition-all shadow-lg hover:shadow-xl">
          <i class="fas fa-play-circle mr-2"></i> Mulai Kuis!
        </button>
      </div>

      <!-- Quiz Screen -->
      <div id="quiz-screen" class="hidden p-6">
        <div class="flex justify-between items-center mb-6">
          <div class="text-sm font-medium text-gray-500">
            Soal <span id="current-question">1</span> dari <span id="total-questions">10</span>
          </div>
          <div class="flex items-center">
            <i class="fas fa-star text-yellow-500 mr-1"></i>
            <span id="score-display" class="font-bold text-lg">0</span>
          </div>
        </div>
        <div id="question-text" class="text-xl font-semibold text-gray-800 mb-6 min-h-[60px] flex items-center">
          <!-- Question text will be inserted here -->
        </div>
        <div id="options-container" class="space-y-3 mb-6">
          <!-- Options will be inserted here -->
        </div>
        <div class="flex justify-between">
          <button id="prev-btn" class="px-5 py-2 rounded-lg bg-gray-200 text-gray-700 font-medium hover:bg-gray-300 disabled:opacity-50 disabled:cursor-not-allowed">
            <i class="fas fa-arrow-left mr-1"></i> Sebelumnya
          </button>
          <button id="next-btn" class="px-5 py-2 rounded-lg bg-primary text-white font-medium hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed">
            Selanjutnya <i class="fas fa-arrow-right ml-1"></i>
          </button>
        </div>
      </div>

      <!-- Result Screen -->
      <div id="result-screen" class="hidden p-8 text-center">
        <div class="mb-6">
          <div id="result-icon" class="text-6xl mb-4">
            <i class="fas fa-medal text-yellow-500"></i>
          </div>
          <h2 id="result-title" class="text-2xl font-bold text-gray-800 mb-2">Selamat!</h2>
          <p id="result-message" class="text-gray-600 text-lg">
            Kamu menjawab <span id="correct-count">0</span> dari 10 soal dengan benar.
          </p>
        </div>
        <div class="bg-gray-50 rounded-xl p-6 mb-6">
          <div class="text-4xl font-bold text-primary mb-2" id="final-score">0%</div>
          <div class="w-full bg-gray-200 rounded-full h-4">
            <div id="score-bar" class="bg-gradient-to-r from-yellow-400 to-red-500 h-4 rounded-full" style="width: 0%"></div>
          </div>
        </div>
        <div class="space-y-3">
          <button id="restart-btn" class="bg-primary hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full text-lg w-full">
            <i class="fas fa-redo mr-2"></i> Coba Lagi
          </button>
          <button id="share-btn" class="bg-gray-800 hover:bg-black text-white font-medium py-2 px-6 rounded-lg w-full">
            <i class="fas fa-share-alt mr-2"></i> Bagikan Hasil
          </button>
        </div>
      </div>
    </div>

    <!-- Footer (simplified/minimal) -->
    <div class="mt-6 text-center text-white/60 text-xs">
      <p>Kuis interaktif untuk pecinta sepak bola Indonesia 🇮🇩</p>
    </div>
  </div>

  <script>
    // Soal Kuis — 10 soal tentang Timnas Indonesia
    const questions = [
      {
        question: "Apa julukan resmi Timnas Indonesia?",
        options: ["Merah Putih", "Garuda", "Elang Jawa", "Singa Asia"],
        correct: 1
      },
      {
        question: "Kapan terakhir kali Timnas Indonesia lolos ke Piala Asia?",
        options: ["2011", "2015", "2019", "2023"],
        correct: 3
      },
      {
        question: "Siapa pencetak gol terbanyak sepanjang sejarah Timnas Indonesia?",
        options: ["Bambang Pamungkas", "Cristian Gonzales", "Abdul Kadir", "Evan Dimas"],
        correct: 2
      },
      {
        question: "Di mana pertandingan internasional pertama Timnas Indonesia berlangsung?",
        options: ["Jakarta", "Singapura", "Manila", "Bangkok"],
        correct: 2
      },
      {
        question: "Apa nama stadion kebanggaan Timnas Indonesia di Jakarta?",
        options: ["Stadion Gelora Bung Karno", "Stadion Patriot", "Stadion Manahan", "Stadion Kanjuruhan"],
        correct: 0
      },
      {
        question: "Timnas Indonesia pernah menjadi finalis Piala Asia pada tahun?",
        options: ["1956", "1962", "1972", "Tidak pernah"],
        correct: 3
      },
      {
        question: "Siapa pelatih Timnas Indonesia saat lolos ke Piala Asia 2023?",
        options: ["Shin Tae-yong", "Luis Milla", "Simon McMenemy", "Alfred Riedl"],
        correct: 0
      },
      {
        question: "Berapa kali Timnas Indonesia menjadi juara SEA Games?",
        options: ["0", "1", "2", "4"],
        correct: 1 // Juara 1987 di Jakarta
      },
      {
        question: "Lawan pertama Timnas Indonesia di Piala Asia 2023 adalah?",
        options: ["Australia", "Qatar", "Tajikistan", "Lebanon"],
        correct: 1
      },
      {
        question: "Warna utama kostum Timnas Indonesia adalah?",
        options: ["Merah & Putih", "Merah & Hitam", "Putih & Biru", "Merah & Kuning"],
        correct: 0
      }
    ];

    // State
    let currentQuestionIndex = 0;
    let score = 0;
    let userAnswers = new Array(questions.length).fill(null);

    // DOM Elements
    const introScreen = document.getElementById('intro-screen');
    const quizScreen = document.getElementById('quiz-screen');
    const resultScreen = document.getElementById('result-screen');
    const startBtn = document.getElementById('start-btn');
    const prevBtn = document.getElementById('prev-btn');
    const nextBtn = document.getElementById('next-btn');
    const restartBtn = document.getElementById('restart-btn');
    const shareBtn = document.getElementById('share-btn');
    const questionText = document.getElementById('question-text');
    const optionsContainer = document.getElementById('options-container');
    const currentQuestionEl = document.getElementById('current-question');
    const totalQuestionsEl = document.getElementById('total-questions');
    const scoreDisplay = document.getElementById('score-display');
    const correctCountEl = document.getElementById('correct-count');
    const finalScoreEl = document.getElementById('final-score');
    const resultTitleEl = document.getElementById('result-title');
    const resultMessageEl = document.getElementById('result-message');
    const scoreBarEl = document.getElementById('score-bar');

    // Initialize
    totalQuestionsEl.textContent = questions.length;

    // Event Listeners
    startBtn.addEventListener('click', startQuiz);
    prevBtn.addEventListener('click', () => navigateQuestion(-1));
    nextBtn.addEventListener('click', () => navigateQuestion(1));
    restartBtn.addEventListener('click', startQuiz);
    shareBtn.addEventListener('click', shareResult);

    function startQuiz() {
      currentQuestionIndex = 0;
      score = 0;
      userAnswers = new Array(questions.length).fill(null);
      introScreen.classList.add('hidden');
      resultScreen.classList.add('hidden');
      quizScreen.classList.remove('hidden');
      loadQuestion();
    }

    function loadQuestion() {
      const q = questions[currentQuestionIndex];
      questionText.textContent = q.question;
      currentQuestionEl.textContent = currentQuestionIndex + 1;

      optionsContainer.innerHTML = '';
      q.options.forEach((option, index) => {
        const button = document.createElement('button');
        button.className = 'option-btn w-full p-4 text-left bg-gray-100 border-2 border-gray-300 rounded-xl font-medium transition-all';
        button.innerHTML = `
          <span class="font-bold mr-3">${String.fromCharCode(65 + index)}.</span> ${option}
        `;
        button.dataset.index = index;
        button.addEventListener('click', () => selectOption(button, index));
        
        if (userAnswers[currentQuestionIndex] === index) {
          button.classList.add('selected');
        }
        optionsContainer.appendChild(button);
      });

      prevBtn.disabled = currentQuestionIndex === 0;
      nextBtn.disabled = userAnswers[currentQuestionIndex] === null;
      scoreDisplay.textContent = score;
    }

    function selectOption(button, optionIndex) {
      const siblings = button.parentElement.children;
      for (let sibling of siblings) {
        sibling.classList.remove('selected', 'correct', 'incorrect');
      }

      button.classList.add('selected');
      userAnswers[currentQuestionIndex] = optionIndex;

      const isCorrect = optionIndex === questions[currentQuestionIndex].correct;
      if (isCorrect) {
        button.classList.add('correct');
        if (!isCorrectAnswerRecorded(currentQuestionIndex)) {
          score++;
          scoreDisplay.textContent = score;
        }
      } else {
        button.classList.add('incorrect');
        const correctBtn = siblings[questions[currentQuestionIndex].correct];
        correctBtn.classList.add('correct');
      }

      nextBtn.disabled = false;
    }

    function isCorrectAnswerRecorded(qIndex) {
      const correctIndex = questions[qIndex].correct;
      return userAnswers[qIndex] === correctIndex;
    }

    function navigateQuestion(direction) {
      if (direction === 1) {
        const q = questions[currentQuestionIndex];
        const userAns = userAnswers[currentQuestionIndex];
        if (userAns !== null && !isCorrectAnswerRecorded(currentQuestionIndex)) {
          if (userAns === q.correct) {
            score++;
            scoreDisplay.textContent = score;
          }
        }
      }

      currentQuestionIndex += direction;

      if (currentQuestionIndex < 0) {
        currentQuestionIndex = 0;
        return;
      }

      if (currentQuestionIndex >= questions.length) {
        showResult();
        return;
      }

      loadQuestion();
    }

    function showResult() {
      quizScreen.classList.add('hidden');
      resultScreen.classList.remove('hidden');

      const correctCount = userAnswers.filter((ans, i) => ans === questions[i].correct).length;
      const percentage = Math.round((correctCount / questions.length) * 100);

      correctCountEl.textContent = correctCount;
      finalScoreEl.textContent = `${percentage}%`;
      scoreBarEl.style.width = `${percentage}%`;

      let title, message, icon;
      if (percentage >= 90) {
        title = "Luar Biasa! 🏆";
        message = `Kamu jago banget tentang Timnas! ${correctCount} jawaban benar.`;
        icon = "fas fa-crown text-yellow-500";
      } else if (percentage >= 70) {
        title = "Hebat! 👏";
        message = `Pengetahuanmu tentang Garuda sangat solid. ${correctCount} benar.`;
        icon = "fas fa-star text-yellow-500";
      } else if (percentage >= 50) {
        title = "Bagus! 🌟";
        message = `Lumayan! Masih ada ruang untuk belajar lebih dalam. ${correctCount} benar.`;
        icon = "fas fa-medal text-blue-500";
      } else {
        title = "Jangan Menyerah! 💪";
        message = `Yuk, pelajari lebih banyak sejarah sepak bola Indonesia! ${correctCount} benar.`;
        icon = "fas fa-futbol text-red-500";
      }

      resultTitleEl.textContent = title;
      resultMessageEl.innerHTML = message;
      document.getElementById('result-icon').innerHTML = `<i class="${icon}"></i>`;
    }

    function shareResult() {
      const correctCount = userAnswers.filter((ans, i) => ans === questions[i].correct).length;
      const percentage = Math.round((correctCount / questions.length) * 100);
      const text = `Aku dapat ${correctCount}/10 (${percentage}%) di Kuis Timnas Indonesia! 🇮🇩⚽ Coba tantang dirimu!`;

      if (navigator.share) {
        navigator.share({ title: 'Kuis Timnas Indonesia', text }).catch(console.error);
      } else {
        navigator.clipboard.writeText(text).then(() => {
          alert('Hasil kuis telah disalin ke clipboard! 👍\nBagikan ke temanmu!');
        });
      }
    }
  </script>
</body>
</html>

