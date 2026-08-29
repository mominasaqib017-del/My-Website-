<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Score Your Day</title>

    <style>
        :root {
            --baby-pink: #ffd1dc;
            --soft-blue: #b3cde0;
            --pastel-accent: #ffb7c5;
            --deep-blue: #4a6fa5;
            --white: #ffffff;
            --text-dark: #414141;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Comic Sans MS', 'Chalkboard SE', 'Fredoka', cursive, sans-serif;
        }

        body {
            background: linear-gradient(135deg, var(--baby-pink), var(--soft-blue));
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow-x: hidden;
        }

        .card-container {
            background-color: var(--white);
            border-radius: 25px;
            padding: 40px 30px;
            max-width: 600px;
            width: 100%;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            border: 4px solid var(--white);
            text-align: center;
        }

        /* SLIDES */
        .slide {
            display: none;
            flex-direction: column;
            align-items: center;
            gap: 20px;
            animation: fadeIn 0.5s ease-in-out;
        }

        .slide.active {
            display: flex;
        }

        h1 {
            color: var(--deep-blue);
            font-size: 2rem;
            letter-spacing: 1px;
        }

        .quote {
            color: var(--text-dark);
            font-style: italic;
            font-size: 1.1rem;
            line-height: 1.4;
            background-color: #f9f0f5;
            padding: 15px;
            border-radius: 15px;
            border-left: 4px solid var(--pastel-accent);
        }

        /* INPUT */
        .input-group {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        label {
            color: var(--deep-blue);
            font-weight: bold;
            font-size: 0.95rem;
        }

        input[type="text"] {
            width: 100%;
            padding: 12px 18px;
            border: 2px solid var(--soft-blue);
            border-radius: 20px;
            outline: none;
            font-size: 1rem;
            text-align: center;
            transition: border-color 0.3s ease;
        }

        input[type="text"]:focus {
            border-color: var(--pastel-accent);
        }

        .sub-quote {
            font-size: 0.9rem;
            color: var(--deep-blue);
            opacity: 0.8;
        }

        /* BUTTON */
        .btn {
            background-color: var(--pastel-accent);
            color: var(--white);
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(255, 183, 197, 0.4);
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        .btn:hover {
            transform: translateY(-2px);
            background-color: #ff9ebb;
        }

        /* QUIZ */
        .quiz-container {
            text-align: left;
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-height: 500px;
            overflow-y: auto;
            padding-right: 10px;
            width: 100%;
        }

        .question-block {
            background-color: #f4f8fb;
            padding: 15px;
            border-radius: 12px;
            border: 1px solid var(--soft-blue);
        }

        .question-title {
            color: var(--deep-blue);
            font-weight: bold;
            font-size: 1rem;
            margin-bottom: 12px;
        }

        .option-label {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 8px;
            cursor: pointer;
            color: var(--text-dark);
            font-weight: normal;
        }

        input[type="checkbox"] {
            accent-color: var(--pastel-accent);
            width: 18px;
            height: 18px;
            cursor: pointer;
        }

        /* RESULTS */
        .user-greeting {
            color: var(--deep-blue);
            font-size: 1.1rem;
            font-weight: bold;
        }

        .percentage-display {
            font-size: 3.5rem;
            font-weight: bold;
            color: var(--pastel-accent);
            margin: 10px 0;
        }

        .remark-title {
            font-size: 1.4rem;
            font-weight: bold;
            color: var(--deep-blue);
        }

        .mood-summary {
            font-size: 1rem;
            color: #555555;
            background-color: #f4f8fb;
            padding: 12px;
            border-radius: 10px;
            border: 1px solid var(--soft-blue);
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>

<body>

    <div class="card-container">

        <!-- ========================= -->
        <!-- SLIDE 1: INTRO -->
        <!-- ========================= -->

        <div class="slide active" id="slide-1">

            <h1>Score Your Day</h1>

            <p class="quote">
                "Everyday is a blank page. What would your perfect day look like?"
            </p>

            <div class="input-group">

                <label for="username">Enter your name</label>

                <input
                    type="text"
                    id="username"
                    placeholder="Type here..."
                    required
                >

                <p class="sub-quote">
                    Everyday has the potential to be a good one
                </p>

            </div>

            <button class="btn" onclick="startQuiz()">
                Start Quiz
            </button>

        </div>


        <!-- ========================= -->
        <!-- SLIDE 2: QUIZ -->
        <!-- ========================= -->

        <div class="slide" id="slide-2">

            <h1>Score Your Day</h1>

            <p class="sub-quote">
                Answer these questions to see how today went!
            </p>

            <div class="quiz-container">

                <!-- Q1 -->
                <div class="question-block">
                    <p class="question-title">
                        1. How did your morning start?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q1" value="4" onclick="selectOnlyOne(this)">
                        Energetic and refreshed
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q1" value="3" onclick="selectOnlyOne(this)">
                        Calm and peaceful
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q1" value="2" onclick="selectOnlyOne(this)">
                        Stressed
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q1" value="1" onclick="selectOnlyOne(this)">
                        Feeling tired
                    </label>
                </div>


                <!-- Q2 -->
                <div class="question-block">
                    <p class="question-title">
                        2. Energy level today
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q2" value="1" onclick="selectOnlyOne(this)">
                        Level 1
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q2" value="2" onclick="selectOnlyOne(this)">
                        Level 2
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q2" value="3" onclick="selectOnlyOne(this)">
                        Level 3
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q2" value="4" onclick="selectOnlyOne(this)">
                        Level 4
                    </label>
                </div>


                <!-- Q3 -->
                <div class="question-block">
                    <p class="question-title">
                        3. How much did you accomplish today?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q3" value="1" onclick="selectOnlyOne(this)">
                        Level 1
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q3" value="2" onclick="selectOnlyOne(this)">
                        Level 2
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q3" value="3" onclick="selectOnlyOne(this)">
                        Level 3
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q3" value="4" onclick="selectOnlyOne(this)">
                        Level 4
                    </label>
                </div>


                <!-- Q4 -->
                <div class="question-block">
                    <p class="question-title">
                        4. Did you make time for something you genuinely like today?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q4" value="4" onclick="selectOnlyOne(this)">
                        Definitely
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q4" value="3" onclick="selectOnlyOne(this)">
                        A little
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q4" value="2" onclick="selectOnlyOne(this)">
                        Not really
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q4" value="1" onclick="selectOnlyOne(this)">
                        Not at all
                    </label>
                </div>


                <!-- Q5 -->
                <div class="question-block">
                    <p class="question-title">
                        5. Did you spend quality time with someone you care about?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q5" value="4" onclick="selectOnlyOne(this)">
                        Yes
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q5" value="3" onclick="selectOnlyOne(this)">
                        A little
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q5" value="2" onclick="selectOnlyOne(this)">
                        Not really
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q5" value="1" onclick="selectOnlyOne(this)">
                        I was mostly alone
                    </label>
                </div>


                <!-- Q6 -->
                <div class="question-block">
                    <p class="question-title">
                        6. Did you do something today just for yourself?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q6" value="4" onclick="selectOnlyOne(this)">
                        Yes
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q6" value="3" onclick="selectOnlyOne(this)">
                        A little
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q6" value="1" onclick="selectOnlyOne(this)">
                        Not at all
                    </label>
                </div>


                <!-- Q7 -->
                <div class="question-block">
                    <p class="question-title">
                        7. How stressed did you feel today?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q7" value="4" onclick="selectOnlyOne(this)">
                        Level 1
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q7" value="3" onclick="selectOnlyOne(this)">
                        Level 2
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q7" value="2" onclick="selectOnlyOne(this)">
                        Level 3
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q7" value="1" onclick="selectOnlyOne(this)">
                        Level 4
                    </label>
                </div>


                <!-- Q8 -->
                <div class="question-block">
                    <p class="question-title">
                        8. Did you step outside and enjoy the world around you?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q8" value="4" onclick="selectOnlyOne(this)">
                        Yes
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q8" value="3" onclick="selectOnlyOne(this)">
                        A little
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q8" value="2" onclick="selectOnlyOne(this)">
                        Not really
                    </label>
                </div>


                <!-- Q9 -->
                <div class="question-block">
                    <p class="question-title">
                        9. If you could relive your day today, would you do that?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q9" value="4" onclick="selectOnlyOne(this)">
                        Definitely
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q9" value="3" onclick="selectOnlyOne(this)">
                        Maybe
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q9" value="2" onclick="selectOnlyOne(this)">
                        Not really
                    </label>
                </div>


                <!-- Q10 -->
                <div class="question-block">
                    <p class="question-title">
                        10. What would you want more in your perfect day?
                    </p>

                    <label class="option-label">
                        <input type="checkbox" name="q10" value="4" onclick="selectOnlyOne(this)">
                        More fun
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q10" value="3" onclick="selectOnlyOne(this)">
                        More relaxation
                    </label>

                    <label class="option-label">
                        <input type="checkbox" name="q10" value="2" onclick="selectOnlyOne(this)">
                        More time with loved ones
                    </label>
                </div>

            </div>

            <button class="btn" onclick="submitQuiz()">
                Submit Quiz
            </button>

        </div>


        <!-- ========================= -->
        <!-- SLIDE 3: RESULTS -->
        <!-- ========================= -->

        <div class="slide" id="slide-3">

            <h1>Score Your Day</h1>

            <p class="user-greeting">
                Here is your score,
                <span id="userName">Friend</span>!
            </p>

            <div class="percentage-display" id="percentText">
                0%
            </div>

            <div class="remark-title" id="remarkText">
                Remark
            </div>

            <p class="quote" id="quoteText">
                "Quote goes here"
            </p>

            <div class="mood-summary" id="moodSummary">
                Overall State: Neutral Mood
            </div>

            <button class="btn" onclick="restartQuiz()">
                Retake Quiz
            </button>

        </div>

    </div>


    <script>

        /* =========================
           START QUIZ
        ========================= */

        function startQuiz() {

            const nameInput =
                document.getElementById('username').value.trim();

            if (nameInput === '') {

                alert('Please enter your name first!');

                return;
            }

            document.getElementById('slide-1')
                .classList.remove('active');

            document.getElementById('slide-2')
                .classList.add('active');
        }


        /* =========================
           ONLY ONE ANSWER PER QUESTION
        ========================= */

        function selectOnlyOne(checkbox) {

            const checkboxes =
                document.getElementsByName(checkbox.name);

            checkboxes.forEach(function(item) {

                if (item !== checkbox) {
                    item.checked = false;
                }

            });
        }


        /* =========================
           SCORE DATA
        ========================= */

        const scoreData = {

            10: {
                remark: "Not Your Day",
                quote: "Not every day is meant to be perfect.",
                mood: "Sad Mood"
            },

            20: {
                remark: "A Rough Start",
                quote: "Even the smallest good moment counts.",
                mood: "Sad Mood"
            },

            30: {
                remark: "Could Be Better",
                quote: "Tomorrow is another chance to make it yours.",
                mood: "Sad Mood"
            },

            40: {
                remark: "Finding Your Way",
                quote: "A little sunshine can change the whole day.",
                mood: "Neutral Mood"
            },

            50: {
                remark: "Halfway There",
                quote: "Some moments were perfect, others were simply life.",
                mood: "Neutral Mood"
            },

            60: {
                remark: "Pretty Good Day",
                quote: "You found a little happiness along the way.",
                mood: "Neutral Mood"
            },

            70: {
                remark: "A Good One",
                quote: "Not perfect, but definitely worth remembering.",
                mood: "Happy Mood"
            },

            80: {
                remark: "Almost Perfect",
                quote: "You made today count.",
                mood: "Happy Mood"
            },

            90: {
                remark: "Nearly Perfect",
                quote: "Today had almost everything you needed.",
                mood: "Happy Mood"
            },

            100: {
                remark: "Your Perfect Day",
                quote: "Today was everything you hoped it could be.",
                mood: "Happy Mood"
            }

        };


        /* =========================
           SUBMIT QUIZ
        ========================= */

        function submitQuiz() {

            const questions = [
                "q1",
                "q2",
                "q3",
                "q4",
                "q5",
                "q6",
                "q7",
                "q8",
                "q9",
                "q10"
            ];

            let totalScore = 0;
            let answeredQuestions = 0;

            questions.forEach(function(question) {

                const selected =
                    document.querySelector(
                        'input[name="' + question + '"]:checked'
                    );

                if (selected) {

                    totalScore += parseInt(selected.value);

                    answeredQuestions++;
                }

            });


            /* Make sure every question is answered */

            if (answeredQuestions < questions.length) {

                alert("Please answer all 10 questions before submitting!");

                return;
            }


            /*
                Maximum score = 40
                Convert score to percentage
            */

            let percentage =
                Math.round((totalScore / 40) * 100);


            /*
                Make percentage a multiple of 10
                so it matches the result table.
            */

            percentage =
                Math.round(percentage / 10) * 10;


            /* Prevent 0% */

            if (percentage < 10) {
                percentage = 10;
            }


            /* Save information */

            const name =
                document.getElementById('username')
                .value
                .trim();

            localStorage.setItem(
                'visitorName',
                name
            );

            localStorage.setItem(
                'dayPercentage',
                percentage
            );


            /* Show results */

            showResults(name, percentage);
        }


        /* =========================
           SHOW RESULTS
        ========================= */

        function showResults(name, percentage) {

            document.getElementById('slide-2')
                .classList.remove('active');

            document.getElementById('slide-3')
                .classList.add('active');


            document.getElementById('userName')
                .textContent = name;

            document.getElementById('percentText')
                .textContent = percentage + "%";


            const result =
                scoreData[percentage];


            if (result) {

                document.getElementById('remarkText')
                    .textContent = result.remark;

                document.getElementById('quoteText')
                    .textContent = '"' + result.quote + '"';

                document.getElementById('moodSummary')
                    .textContent =
                    "Overall State: " + result.mood;
            }
        }


        /* =========================
           RETAKE QUIZ
        ========================= */

        function restartQuiz() {

            localStorage.removeItem('visitorName');

            localStorage.removeItem('dayPercentage');


            /* Clear all answers */

            const checkboxes =
                document.querySelectorAll(
                    'input[type="checkbox"]'
                );

            checkboxes.forEach(function(box) {
                box.checked = false;
            });


            /* Clear name */

            document.getElementById('username')
                .value = "";


            /* Return to first slide */

            document.getElementById('slide-3')
                .classList.remove('active');

            document.getElementById('slide-1')
                .classList.add('active');
        }

    </script>

</body>
</html>
