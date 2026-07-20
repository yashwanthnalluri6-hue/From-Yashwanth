<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I am Sincerely Sorry</title>
    <style>
        /* Reset and Base Styling */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            /* High-quality floral background via Unsplash */
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), 
                        url('https://unsplash.com') no-repeat center center fixed;
            background-size: cover;
            padding: 20px;
        }

        /* Card Container */
        .apology-card {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            max-width: 500px;
            width: 100%;
            padding: 40px 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.4);
            animation: fadeIn 1.2s ease-out;
        }

        /* Decorative Floral Icon Holder */
        .flower-icon {
            font-size: 3rem;
            margin-bottom: 15px;
            color: #d4a373;
            display: inline-block;
            animation: float 3s ease-in-out infinite;
        }

        /* Headings */
        h1 {
            color: #4a5759;
            font-size: 2.2rem;
            margin-bottom: 15px;
            font-weight: 600;
            letter-spacing: 1px;
        }

        /* Message Body */
        p {
            color: #4a4a4a;
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 25px;
        }

        /* Closing Signature */
        .signature {
            font-style: italic;
            font-weight: bold;
            color: #6b705c;
        }

        /* Animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        /* Mobile Optimization */
        @media (max-width: 480px) {
            .apology-card {
                padding: 30px 20px;
            }
            h1 {
                font-size: 1.8rem;
            }
            p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <div class="apology-card">
        <div class="flower-icon">🌸</div>
        <h1>I'm So Sorry</h1>
        <p>
            I never meant to upset you or cause any hurt. Your presence in my life means more to me than words can describe, and I truly regret my actions. Please accept my deepest, most sincere apologies. I hope you can forgive me.
        </p>
        <p class="signature">With love and regret,</p>
    </div>

</body>
</html>
