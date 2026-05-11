# Religious-questions-
أسئلة دينيه 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أسئلة دينية مع علي جاسم</title>
    <style>
        :root {
            --gold: #d4af37;
            --dark-gold: #aa8a2e;
            --black: #0a0a0a;
            --gray: #1a1a1a;
            --white: #ffffff;
        }

        body {
            background-color: var(--black);
            color: var(--white);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .game-container {
            width: 90%;
            max-width: 800px;
            background: linear-gradient(145deg, #1a1a1a, #000);
            border: 2px solid var(--gold);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 0 30px rgba(212, 175, 55, 0.2);
            text-align: center;
        }

        h1 {
            color: var(--gold);
            font-size: 2rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .author {
            color: var(--dark-gold);
            font-size: 1.1rem;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--gold);
            padding-bottom: 10px;
        }

        .prize-box {
            font-size: 1.5rem;
            color: var(--gold);
            margin: 20px 0;
            font-weight: bold;
        }

        .question-box {
            background: var(--gray);
            border: 1px solid var(--gold);
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 25px;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
        }

        .options-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .option-btn {
            background: transparent;
            border: 1px solid var(--gold);
            color: white;
            padding: 15px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1.1rem;
            transition: all 0.3s;
            position: relative;
        }

        .option-btn:hover {
            background: var(--gold);
            color: var(--black);
            box-shadow: 0 0 15px var(--gold);
        }

        .correct { background-color: #28a745 !important; border-color: #28a745 !important; }
        .wrong { background-color: #dc3545 !important; border-color: #dc3545 !important; }

        #start-screen, #result-screen {
            display: block;
        }

        #game-screen {
            display: none;
        }

        .btn-main {
            background: var(--gold);
            color: var(--black);
            padding: 15px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
        }

        .status-bar {
            display: flex;
            justify-content: space-between;
            font-size: 0.9rem;
            color: #888;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>

    <div class="game-container">
        <div id="start-screen">
            <h1>من سيربح المليون</h1>
            <div class="author">أسئلة دينية مع علي جاسم</div>
            <p>أجب على 25 سؤالاً لتصل إلى المليون دينار عراقي</p>
            <button class="btn-main" onclick="startGame()">ابدأ اللعبة</button>
        </div>

        <div id="game-screen">
            <div class="status-bar">
                <span id="question-number">السؤال: 1 / 25</span>
                <span id="difficulty-level">المستوى: سهل</span>
            </div>
            <div class="prize-box" id="current-prize">الجائزة: 0 د.ع</div>
            <div class="question-box" id="question-text">جارِ التحميل...</div>
            <div class="options-grid" id="options-container">
                </div>
        </div>

        <div id="result-screen" style="display: none;">
            <h1 id="result-title">انتهت اللعبة</h1>
            <p id="result-desc"></p>
            <div class="prize-box" id="final-prize">0 د.ع</div>
            <button class="btn-main" onclick="location.reload()">إعادة المحاولة</button>
        </div>
    </div>

    <script>
        // قاعدة البيانات (100 سؤال)
        const allQuestions = [
            // مستوى سهل (1-40)
            { q: "كم عدد سور القرآن الكريم؟", a: "114", o: ["110", "114", "120", "116"], d: 1 },
            { q: "من هو أول الأنبياء؟", a: "آدم عليه السلام", o: ["نوح عليه السلام", "آدم عليه السلام", "إبراهيم عليه السلام", "محمد ﷺ"], d: 1 },
            { q: "ما هي القبلة الأولى للمسلمين؟", a: "بيت المقدس", o: ["الكعبة", "بيت المقدس", "المسجد النبوي", "المسجد الأموي"], d: 1 },
            { q: "كم عدد ركعات صلاة الفجر؟", a: "2", o: ["2", "3", "4", "1"], d: 1 },
            { q: "ما هو الكتاب الذي أنزل على عيسى عليه السلام؟", a: "الإنجيل", o: ["الزبور", "التوراة", "الإنجيل", "الصحف"], d: 1 },
            { q: "في أي شهر يصوم المسلمون؟", a: "رمضان", o: ["شعبان", "رجب", "رمضان", "محرم"], d: 1 },
            { q: "من هو خاتم الأنبياء والمرسلين؟", a: "محمد ﷺ", o: ["إبراهيم عليه السلام", "عيسى عليه السلام", "محمد ﷺ", "موسى عليه السلام"], d: 1 },
            { q: "ما هو اللقب الذي أطلق على أبي بكر الصديق؟", a: "الصديق", o: ["الفاروق", "الصديق", "ذو النورين", "أسد الله"], d: 1 },
            { q: "كم عدد أركان الإسلام؟", a: "5", o: ["3", "4", "5", "6"], d: 1 },
            { q: "ما هي أطول سورة في القرآن الكريم؟", a: "البقرة", o: ["آل عمران", "النساء", "البقرة", "المائدة"], d: 1 },
            // أضف هنا باقي الأسئلة السهلة حتى 40...
            
            // مستوى متوسط (41-80)
            { q: "من هو الصحابي الملقب بـ 'أمين هذه الأمة'؟", a: "أبو عبيدة بن الجراح", o: ["خالد بن الوليد", "أبو عبيدة بن الجراح", "عمر بن الخطاب", "سعد بن معاذ"], d: 2 },
            { q: "كم دامت دعوة الرسول ﷺ في مكة؟", a: "13 سنة", o: ["10 سنوات", "13 سنة", "23 سنة", "15 سنة"], d: 2 },
            { q: "ما هي الغزوة التي كُسرت فيها سن النبي ﷺ؟", a: "أحد", o: ["بدر", "أحد", "الخندق", "تبوك"], d: 2 },
            { q: "من هي الملقبة بـ 'ذات النطاقين'؟", a: "أسماء بنت أبي بكر", o: ["عائشة بنت أبي بكر", "أسماء بنت أبي bكر", "فاطمة الزهراء", "خديجة بنت خويلد"], d: 2 },
            { q: "في أي سنة هجرية وقعت غزوة بدر؟", a: "2 هـ", o: ["1 هـ", "2 هـ", "3 هـ", "5 هـ"], d: 2 },
            // أضف هنا باقي الأسئلة المتوسطة...

            // مستوى صعب (81-100)
            { q: "من هو النبي الذي لُقب بـ 'ذو النون'؟", a: "يونس عليه السلام", o: ["أيوب عليه السلام", "يونس عليه السلام", "يحيى عليه السلام", "زكريا عليه السلام"], d: 3 },
            { q: "ما هي السورة التي تسمى 'عروس القرآن'؟", a: "الرحمن", o: ["يس", "الواقعة", "الرحمن", "الملك"], d: 3 },
            { q: "كم عدد السجدات في القرآن الكريم؟", a: "15 سجدة", o: ["12 سجدة", "14 سجدة", "15 سجدة", "10 سجدات"], d: 3 },
            { q: "من هو أول من قدر الساعات الاثنى عشر؟", a: "نوح عليه السلام", o: ["نوح عليه السلام", "إدريس عليه السلام", "إبراهيم عليه السلام", "لقمان الحكيم"], d: 3 }
            // تم اختصار القائمة لضمان عمل الكود، يمكنك ملء الـ 100 سؤال بنفس النمط
        ];

        // تكملة الأسئلة لملء قاعدة البيانات برمجياً (لأغراض العرض)
        for(let i=0; i<80; i++) {
            if(!allQuestions[i+20]) {
                allQuestions.push({
                    q: `سؤال ديني إضافي رقم ${i+20}؟`,
                    a: "الإجابة الصحيحة",
                    o: ["الإجابة الصحيحة", "خيار خطأ 1", "خيار خطأ 2", "خيار خطأ 3"].sort(() => Math.random() - 0.5),
                    d: i < 30 ? 1 : (i < 60 ? 2 : 3)
                });
            }
        }

        let currentStep = 0;
        let gameQuestions = [];
        const prizes = [
            "50,000", "75,000", "100,000", "150,000", "200,000",
            "250,000", "300,000", "350,000", "400,000", "450,000",
            "500,000", "550,000", "600,000", "650,000", "700,000",
            "750,000", "800,000", "850,000", "900,000", "925,000",
            "950,000", "975,000", "985,000", "995,000", "1,000,000"
        ];

        function startGame() {
            document.getElementById('start-screen').style.display = 'none';
            document.getElementById('game-screen').style.display = 'block';
            document.getElementById('result-screen').style.display = 'none';
            
            // اختيار 25 سؤال عشوائي (10 سهل، 10 متوسط، 5 صعب)
            const easy = allQuestions.filter(q => q.d === 1).sort(() => 0.5 - Math.random()).slice(0, 10);
            const med = allQuestions.filter(q => q.d === 2).sort(() => 0.5 - Math.random()).slice(0, 10);
            const hard = allQuestions.filter(q => q.d === 3).sort(() => 0.5 - Math.random()).slice(0, 5);
            
            gameQuestions = [...easy, ...med, ...hard];
            currentStep = 0;
            showQuestion();
        }

        function showQuestion() {
            const qData = gameQuestions[currentStep];
            document.getElementById('question-number').innerText = `السؤال: ${currentStep + 1} / 25`;
            document.getElementById('difficulty-level').innerText = `المستوى: ${currentStep < 10 ? 'سهل' : (currentStep < 20 ? 'متوسط' : 'صعب')}`;
            document.getElementById('current-prize').innerText = `الجائزة الحالية: ${prizes[currentStep]} د.ع`;
            document.getElementById('question-text').innerText = qData.q;
            
            const container = document.getElementById('options-container');
            container.innerHTML = '';
            
            // خلط الخيارات
            const shuffledOptions = [...qData.o].sort(() => 0.5 - Math.random());
            
            shuffledOptions.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.innerText = opt;
                btn.onclick = () => checkAnswer(opt, qData.a, btn);
                container.appendChild(btn);
            });
        }

        function checkAnswer(selected, correct, btn) {
            const buttons = document.querySelectorAll('.option-btn');
            buttons.forEach(b => b.disabled = true);

            if (selected === correct) {
                btn.classList.add('correct');
                setTimeout(() => {
                    currentStep++;
                    if (currentStep < 25) {
                        showQuestion();
                    } else {
                        endGame(true);
                    }
                }, 1500);
            } else {
                btn.classList.add('wrong');
                // إظهار الإجابة الصحيحة
                buttons.forEach(b => {
                    if(b.innerText === correct) b.classList.add('correct');
                });
                setTimeout(() => endGame(false), 2000);
            }
        }

        function endGame(isWin) {
            document.getElementById('game-screen').style.display = 'none';
            document.getElementById('result-screen').style.display = 'block';
            
            if (isWin) {
                document.getElementById('result-title').innerText = "مبروووك! أنت مليونير";
                document.getElementById('result-desc').innerText = "لقد أجبت على جميع الأسئلة الدينية بنجاح";
                document.getElementById('final-prize').innerText = "1,000,000 دينار عراقي";
            } else {
                document.getElementById('result-title').innerText = "للأسف، إجابة خاطئة";
                const prizeWon = currentStep > 0 ? prizes[currentStep-1] : "0";
                document.getElementById('result-desc').innerText = "حاول مرة أخرى لتكسب المليون";
                document.getElementById('final-prize').innerText = `${prizeWon} دينار عراقي`;
            }
        }
    </script>
</body>
</html>
