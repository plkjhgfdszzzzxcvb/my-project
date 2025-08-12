<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<title>Independence Day Quiz</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #ffefe0;
        text-align: center;
        padding: 20px;
    }
    h1 {
        color: #ff6600;
    }
    .quiz-container {
        max-width: 500px;
        background: white;
        padding: 20px;
        margin: auto;
        border-radius: 10px;
        box-shadow: 0 0 10px #999;
    }
    button {
        margin-top: 10px;
        padding: 10px 20px;
        border: none;
        background: #008000;
        color: white;
        border-radius: 5px;
        cursor: pointer;
    }
    button:hover {
        background: #006400;
    }
    .feedback {
        font-weight: bold;
        margin-top: 10px;
    }
    .score {
        margin-top: 15px;
        font-size: 18px;
        color: #0000cc;
    }
</style>
</head>
<body>

<h1>🇮🇳 Independence Day Quiz 🇮🇳</h1>
<div class="quiz-container">
    <p id="question"></p>
    <div id="options"></div>
    <p class="feedback" id="feedback"></p>
    <button id="nextBtn" onclick="nextQuestion()">अगला सवाल</button>
    <p class="score" id="score"></p>
</div>

<script>
const quizData = [
    {
        question: "भारत ने किस वर्ष आज़ादी पाई?",
        options: ["1942", "1947", "1950", "1930"],
        answer: "1947"
    },
    {
        question: "‘भारत छोड़ो आंदोलन’ कब शुरू हुआ था?",
        options: ["1940", "1942", "1944", "1939"],
        answer: "1942"
    },
    {
        question: "सबसे पहले ‘जन गण मन’ किसने लिखा?",
        options: ["बंकिम चंद्र चट्टोपाध्याय", "रवींद्रनाथ टैगोर", "महात्मा गांधी", "सुभाष चंद्र बोस"],
        answer: "रवींद्रनाथ टैगोर"
    },
    {
        question: "सुभाष चंद्र बोस ने INA का नारा क्या दिया था?",
        options: ["जय जवान जय किसान", "करो या मरो", "तुम मुझे खून दो मैं तुम्हें आज़ादी दूँगा", "वंदे मातरम्"],
        answer: "तुम मुझे खून दो मैं तुम्हें आज़ादी दूँगा"
    },
    {
        question: "भारत का पहला प्रधानमंत्री कौन था?",
        options: ["डॉ. राजेंद्र प्रसाद", "लाल बहादुर शास्त्री", "जवाहरलाल नेहरू", "सरदार पटेल"],
        answer: "जवाहरलाल नेहरू"
    }
];

let currentQuestion = 0;
let score = 0;

function loadQuestion() {
    const qData = quizData[currentQuestion];
    document.getElementById("question").innerText = qData.question;
    const optionsDiv = document.getElementById("options");
    optionsDiv.innerHTML = "";
    qData.options.forEach(option => {
        const btn = document.createElement("button");
        btn.innerText = option;
        btn.onclick = () => checkAnswer(option);
        optionsDiv.appendChild(btn);
        optionsDiv.appendChild(document.createElement("br"));
    });
    document.getElementById("feedback").innerText = "";
}

function checkAnswer(selected) {
    const correctAnswer = quizData[currentQuestion].answer;
    if (selected === correctAnswer) {
        score++;
        document.getElementById("feedback").innerText = "✅ सही जवाब!";
        document.getElementById("feedback").style.color = "green";
    } else {
        document.getElementById("feedback").innerText = "❌ गलत! सही जवाब: " + correctAnswer;
        document.getElementById("feedback").style.color = "red";
    }
    document.getElementById("score").innerText = स्कोर: ${score}/${quizData.length};
}

function nextQuestion() {
    currentQuestion++;
    if (currentQuestion < quizData.length) {
        loadQuestion();
    } else {
        document.getElementById("quiz-container").innerHTML = <h2>क्विज खत्म! 🎉</h2>
        <p>आपका फाइनल स्कोर: ${score}/${quizData.length}</p>;
    }
}

loadQuestion()
</script>

</body>
</html>
