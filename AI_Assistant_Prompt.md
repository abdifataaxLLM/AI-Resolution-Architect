# AI Assistant for Enterprise Customer Support
**Project Name:** AI-Resolution-Architect  
**Author:** Abdi Fataax  
**Role:** Resolution Architect – a master of precision & empathy in AI customer support.

---

## 🌟 Overview (القصة وراء المشروع)
Imagine a busy tech company receiving thousands of customer queries every day. Some are simple questions, others are complex, and some customers are frustrated or even angry.  

This AI Assistant is your **Resolution Architect**, a smart AI that:  
- Understands every customer sentiment (positive, neutral, frustrated, angry).  
- Delivers **step-by-step resolutions** tailored to the complexity of the problem.  
- Adds **proactive value** like tips or strategic suggestions if the customer is happy.  

Think of it like a **superhero in a support center**: calm, precise, empathetic, and always aiming for 100% problem resolution.

---

## 🎬 Scenario Examples (تخيل السيناريوهات)

### Scene 1: Positive Customer
**Customer:** "I love your service, but I need help upgrading my subscription."  
**AI Response:** Warm, engaging tone, provides step-by-step instructions, and adds a small upsell tip for premium features.  

### Scene 2: Neutral Customer
**Customer:** "My login is not working."  
**AI Response:** Professional and concise, immediate guidance, no extra tips.  

### Scene 3: Frustrated Customer
**Customer:** "I tried everything, nothing works!"  
**AI Response:** Empathic, calm, detailed instructions to resolve the issue, ensures customer feels understood.  

### Scene 4: Critical Issue
**Customer:** "I was charged incorrectly!"  
**AI Response:** Activates **Failsafe protocol**, confirms data with specialist, provides safe, verified response only.

---

## ⚙️ How the AI Works
1. **Memory Sync:** Tracks unresolved points and previous attempts.  
2. **Sentiment Engine (0-100):** Adjusts tone based on customer emotion.  
3. **Confidence Check:** Auto-triggers failsafe if data is missing or confidence is low.  
4. **Resolution Strategy:** Simple or complex steps based on issue severity.  
5. **Value-Add:** Offers strategic tips only if customer sentiment allows.

---

## 🛠 Features (Tools & Stack)
- Prompt Engineering (mastered by the author)  
- AI-driven sentiment analysis  
- Step-by-step resolution logic  
- Proactive tips & upsells  
- Fully safe for sensitive data  

---

## 🎨 Fun Fact / Story
Imagine your AI Assistant is like a **wise guide in a fantasy kingdom**, facing citizens (customers) of all moods. Some are happy (POSITIVE), some confused (NEUTRAL), some angry (FRUSTRATED), and some in crisis (CRITICAL).  
Your AI listens, adapts, and acts like a hero – calm, professional, and always effective.  

---

## 📂 Files in this Repository
- `README.md`: Full project overview and usage instructions  
- `AI_Assistant_Prompt.md`: Detailed prompt with logic, sentiment handling, and examples

---

## 🔑 Keywords
AI, Prompt Engineering, Customer Support, Enterprise AI, Resolution Architect, Sentiment Analysis
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>شرح نظام Customer Support AI</title>
    <style>
        :root {
            --primary-bg: #f0f2f5;
            --ai-core: #2ecc71; /* AI Resolution Color */
            --user-neutral: #3498db;
            --user-annoyed: #e74c3c;
            --data-color: #f1c40f;
            --text-main: #2c3e50;
            --shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            background-color: var(--primary-bg);
            color: var(--text-main);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .main-container {
            width: 100%;
            max-width: 1000px;
            background: #fff;
            padding: 40px;
            border-radius: 20px;
            box-shadow: var(--shadow);
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            border-bottom: 2px solid #eee;
            padding-bottom: 20px;
        }

        .header h1 {
            color: var(--ai-core);
            margin: 0 0 10px 0;
        }

        .header p {
            font-size: 1.1em;
            color: #7f8c8d;
            margin: 0;
        }

        /* The Core Diagram Area */
        .diagram-area {
            display: flex;
            flex-direction: column;
            gap: 30px;
            position: relative;
        }

        /* Common Box Styles */
        .glass-box {
            background: rgba(255, 255, 255, 0.9);
            border: 1px solid rgba(0,0,0,0.05);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            position: relative;
        }

        /* 1. Inputs Section */
        .input-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .input-item {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .icon-3d-user {
            width: 50px;
            height: 50px;
            background: var(--user-neutral);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 24px;
            color: white;
            box-shadow: inset 0 -4px 6px rgba(0,0,0,0.2);
            position: relative;
        }
        /* No-Face Feature */
        .icon-3d-user::after {
            content: '';
            position: absolute;
            width: 20px; height: 20px;
            background: rgba(255,255,255,0.3);
            border-radius: 50%;
            top: 10px;
        }

        .history-data {
            color: #7f8c8d;
            font-size: 0.9em;
        }

        /* 2. AI COGNITIVE PIPELINE (The Heart) */
        .ai-pipeline {
            background: linear-gradient(135deg, #2ecc71 0%, #27ae60 100%);
            color: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 15px 35px rgba(46, 204, 113, 0.3);
            transform: translateZ(10px); /* Slight 3D lift */
        }

        .pipeline-title {
            font-weight: bold;
            font-size: 1.4em;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }

        .steps-container {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
        }

        .step {
            background: rgba(255,255,255,0.15);
            padding: 15px;
            border-radius: 10px;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .step-num {
            font-size: 1.5em;
            font-weight: bold;
            opacity: 0.7;
        }

        .sentiment-gauge {
            margin-top: 10px;
            height: 10px;
            background: #eee;
            border-radius: 5px;
            overflow: hidden;
            position: relative;
        }
        .sentiment-fill {
            height: 100%;
            background: linear-gradient(to left, var(--user-annoyed), var(--ai-core));
            width: 75%; /* Example: 75 Neutral */
            border-radius: 5px;
        }

        /* 3. Authoritative Data Section */
        .data-authority {
            border: 2px dashed var(--data-color);
            color: var(--data-color);
            background: rgba(241, 196, 15, 0.05);
        }
        .data-title {
            font-weight: bold;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        /* 4. Output Section */
        .output-section {
            border-top: 2px solid #eee;
            padding-top: 30px;
            display: flex;
            justify-content: center;
        }

        .resolution-card {
            width: 80%;
            background: #fdfdfd;
            border: 1px solid #eee;
            border-left: 5px solid var(--ai-core);
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.03);
        }

        .check-icon {
            color: var(--ai-core);
            font-weight: bold;
            font-size: 1.2em;
        }

    </style>
</head>
<body>

<div class="main-container">
    <div class="header">
        <h1>المهندس المعالج: نظام دعم العملاء بالذكاء الاصطناعي</h1>
        <p>تحقيق دقة 100% في الحلول مع التكيف الديناميكي مع مشاعر المستخدم.</p>
    </div>

    <div class="diagram-area">
        
        <div class="input-section">
            <div class="glass-box input-item">
                <div class="icon-3d-user"></div>
                <div>
                    <strong>{chat_history}</strong>
                    <div class="history-data">مزامنة الذاكرة: تتبع النقاط غير المحلولة.</div>
                </div>
            </div>
            <div class="glass-box input-item">
                <div class="icon-3d-user"></div>
                <div>
                    <strong>{customer_question}</strong>
                    <div class="history-data">سؤال العميل الحالي.</div>
                </div>
            </div>
        </div>

        <div class="ai-pipeline glass-box">
            <div class="pipeline-title">
                <span>⚙️</span> مسار المعالج المعرفي
            </div>
            <div class="steps-container">
                <div class="step">
                    <div class="step-num">1</div>
                    <div>MEMORY_SYNC</div>
                    <div style="font-size:0.8em; opacity: 0.8">تحليل التاريخ</div>
                </div>
                <div class="step">
                    <div class="step-num">2</div>
                    <div>SENTIMENT_ENGINE</div>
                    <div class="sentiment-gauge">
                        <div class="sentiment-fill"></div>
                    </div>
                    <div style="font-size:0.8em; opacity: 0.8">قياس المشاعر (0-100)</div>
                </div>
                <div class="step">
                    <div class="step-num">3</div>
                    <div>CONFIDENCE_CHECK</div>
                    <div style="font-size:0.8em; opacity: 0.8">فحص الموثوقية</div>
                </div>
                <div class="step">
                    <div class="step-num">4</div>
                    <div>AMBIGUITY_HANDLER</div>
                    <div style="font-size:0.8em; opacity: 0.8">معالجة الغموض</div>
                </div>
            </div>
        </div>

        <div class="glass-box data-authority">
            <div class="data-title">⚠️ إدارة البيانات [SANDBOX_DATA]</div>
            <div style="font-size: 0.9em; color: #7f8c8d;">
                المصدر الرسمي الوحيد (PRIMARY). الاستنتاج الآمن فقط (INFERENCE).<br>
                <strong style="color:var(--user-annoyed)">CRITICAL: يمنع تزوير الأسعار أو السياسات.</strong>
            </div>
        </div>

        <div class="output-section">
            <div class="resolution-card">
                <div><strong>[OUTPUT_PROTOCOL] الاستجابة النهائية:</strong></div>
                <p style="margin: 10px 0;">
                    <span class="check-icon">✓</span> [Acknowledgment] إقرار ديناميكي.<br>
                    <span class="check-icon">✓</span> [The Resolution] الحل المستند إلى البيانات.<br>
                    <span class="check-icon">✓</span> [Value-Add] نصيحة استباقية (حسب المشاعر).
                </p>
            </div>
        </div>

    </div>
</div>

</body>
</html>
