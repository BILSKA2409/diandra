<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Web Kuis Interaktif</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .quiz-container {
            background-color: #ffffff;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            width: 100%;
            max-width: 500px;
            padding: 25px;
        }

        h2 {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: #333;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 20px;
        }

        .btn-option {
            background-color: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            padding: 12px 15px;
            font-size: 1rem;
            text-align: left;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-option:hover {
            background-color: #e8f0fe;
            border-color: #1a73e8;
        }

        .btn-next {
            width: 100%;
            background-color: #1a73e8;
            color: white;
            border: none;
            border-radius: 8px;
            padding: 12px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            display: none; /* Muncul hanya setelah menjawab */
        }

        .btn-next:hover {
            background-color: #1557b0;
        }

        .score-section {
            text-align: center;
        }

        .score-section h3 {
            font-size: 1.8rem;
            color: #1a73e8;
            margin: 15px 0;
        }

        .btn-restart {
            background-color: #34a853;
            color: white;
            border: none;
            border-radius: 8px;
            padding: 10px 20px;
            font-size: 1rem;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <div class="quiz-container" id="quiz">
        <div id="question-section">
            <h2 id="question-text">Memuat pertanyaan...</h2>
            <div class="options-container" id="options-text">
                </div>
            <button class="btn-next" id="next-button" onclick="nextQuestion()">Pertanyaan Selanjutnya</button>
        </div>

        <div id="score-section" class="score-section" style="display: none;">
            <h2>Kuis Selesai!</h2>
            <p>Skor Kamu:</p>
            <h3 id="final-score">0 / 0</h3>
            <button class="btn-restart" onclick="restartQuiz()">Ulangi Kuis</button>
        </div>
    </div>

    <script>
        // 1. Data Pertanyaan (Bisa kamu tambah atau ubah sendiri kuisnya di sini)
        const quizData = [
            {
                question: "Apakah aniska suka bili",
                options: ["iya", "tidak salah lagi", "tidak perlu ditanya jelas iya", "semua bener"],
                correct: 0 // Index 0 berarti pilihan pertama yang benar
            },
            {
                question: "kapan diandra suka aniska",
                options: ["kemarin", "selamanya", "setiap hari", "sejak awal pertemuan"],
                correct: 2 // Index 2 berarti selamanya
            },
            {
                question: "kapan aniska cantik? ",
                options: ["setiap hari", "setiap saat", "kapan pun", "every day"],
                correct: 1 // Index 1 berarti setiap saat
