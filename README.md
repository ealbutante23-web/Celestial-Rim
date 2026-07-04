<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Celestial Rim</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cosmicBlue: '#0B1026',
                        starGold: '#FFD700',
                        nebulaPurple: '#4B0082',
                        deepSpace: '#050714',
                        lightBlue: '#A0D6FF',
                    },
                    fontFamily: {
                        cosmic: ['Orbitron', 'Rajdhani', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Rajdhani:wght@400;600&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Orbitron', sans-serif;
            overflow: hidden;
        }

        /* Shared Celestial Background */
        .celestial-bg {
            background: #000;
            background-image: url('/download (2).jpg');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            position: relative;
        }
        .celestial-bg::before {
            content: "";
            position: absolute;
            inset: 0;
            background: rgba(5, 8, 30, 0.6);
            z-index: 0;
        }
        .content-layer {
            position: relative;
            z-index: 2;
            width: 100%;
            height: 100%;
        }

        /* Glow & Animation Effects */
        .text-glow {
            text-shadow: 0 0 8px #FFD700, 0 0 15px #FFD700, 0 0 25px #4B0082, 0 0 35px #8A2BE2;
            transition: text-shadow 0.3s ease;
        }
        .text-glow:hover {
            text-shadow: 0 0 12px #FFF, 0 0 22px #FFD700, 0 0 35px #8A2BE2, 0 0 50px #4B0082;
        }
        .text-glow-subtle {
            text-shadow: 0 0 5px #A0D6FF, 0 0 10px #4B0082, 0 0 18px #2E4057;
            transition: text-shadow 0.3s ease;
        }
        .text-glow-subtle:hover {
            text-shadow: 0 0 8px #FFF, 0 0 16px #A0D6FF, 0 0 28px #4B0082;
        }

        /* Buttons */
        .btn-glow {
            box-shadow: 0 0 10px #FFD700, 0 0 20px #FFD700, 0 0 30px #4B0082, inset 0 0 5px #FFF;
            transition: all 0.3s ease;
        }
        .btn-glow:hover {
            box-shadow: 0 0 18px #FFF, 0 0 35px #FFD700, 0 0 50px #8A2BE2, 0 0 70px #4B0082;
            transform: scale(1.08);
        }
        .btn-round {
            width: 140px;
            height: 140px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 22px;
            letter-spacing: 1px;
            border: 2px solid rgba(255,215,0,0.7);
            background: linear-gradient(135deg, #121836, #241B54);
            color: #FFD700;
            cursor: pointer;
        }
        .btn-square {
            padding: 16px 28px;
            border-radius: 12px;
            font-weight: 600;
            font-size: 20px;
            border: 2px solid rgba(160, 214, 255, 0.6);
            background: rgba(10, 20, 50, 0.75);
            color: #A0D6FF;
            box-shadow: 0 0 8px #4B0082;
            transition: all 0.25s ease;
            cursor: pointer;
            min-width: 160px;
        }
        .btn-square:hover {
            background: rgba(20, 35, 80, 0.9);
            box-shadow: 0 0 14px #8A2BE2, 0 0 25px #4B0082;
            color: #FFF;
            transform: translateY(-2px);
        }
        .btn-go {
            background: linear-gradient(135deg, #102040, #201050);
            border-color: #FFD700;
            color: #FFD700;
            box-shadow: 0 0 10px #FFD700;
            font-size: 24px;
            padding: 18px 36px;
        }
        .btn-go:hover {
            box-shadow: 0 0 18px #FFD700, 0 0 30px #8A2BE2, 0 0 45px #4B0082;
        }
        /* Style para sa Back Button */
        .btn-back {
            position: absolute;
            top: 25px;
            left: 25px;
            padding: 10px 20px;
            font-size: 18px;
            border-radius: 8px;
            border: 2px solid rgba(255, 255, 255, 0.5);
            background: rgba(0, 0, 0, 0.6);
            color: #fff;
            box-shadow: 0 0 8px rgba(255, 255, 255, 0.3);
            transition: all 0.25s ease;
            cursor: pointer;
            z-index: 10;
        }
        .btn-back:hover {
            background: rgba(30, 40, 80, 0.8);
            box-shadow: 0 0 12px #A0D6FF;
            transform: translateX(-3px);
        }

        /* Page Transition Animations */
        .page {
            position: absolute;
            width: 100%;
            height: 100vh;
            top: 0;
            left: 0;
            transition: opacity 0.6s ease, transform 0.6s ease;
            opacity: 0;
            transform: scale(0.95);
            pointer-events: none;
        }
        .page.active {
            opacity: 1;
            transform: scale(1);
            pointer-events: auto;
        }
    </style>
</head>
<body>

    <!-- Page 1: Start Screen -->
    <section id="startPage" class="page active celestial-bg">
        <div class="content-layer flex flex-col items-center justify-center h-full text-center">
            <h1 class="text-[91.5px] font-black text-starGold text-glow leading-tight tracking-wider">
                CELESTIAL RIM
            </h1>
            <button id="startBtn" class="btn-round btn-glow mt-14">
                START
            </button>
        </div>
    </section>


    <!-- Page 2: Menu Screen -->
    <section id="menuPage" class="page celestial-bg">
        <button id="backToStartBtn" class="btn-back">
            <i class="fa fa-arrow-left mr-2"></i> Back
        </button>

        <div class="content-layer flex flex-col items-center justify-start pt-16 h-full">
            <div class="text-center mb-20">
                <h2 class="text-[58.6px] font-bold text-starGold text-glow tracking-wider">
                    CELESTIAL RIM
                </h2>
                <p class="text-[29.5px] text-lightBlue mt-5 text-glow-subtle">
                    Center of Travelling
                </p>
            </div>

            <div class="flex justify-between items-center w-full max-w-6xl mx-auto px-8 flex-wrap gap-10">
                <div class="flex flex-col gap-8">
                    <button class="btn-square">Mission</button>
                    <button class="btn-square">Story</button>
                </div>
                <div>
                    <button id="goBtn" class="btn-square btn-go">LET'S GO!</button>
                </div>
            </div>
        </div>
    </section>


    <!-- Page 3: Selection Screen (Mga Part) -->
    <section id="selectionPage" class="page celestial-bg">
        <button id="backToMenuBtn" class="btn-back">
            <i class="fa fa-arrow-left mr-2"></i> Back
        </button>

        <div class="content-layer flex flex-col items-center justify-center h-full">
            <h2 class="text-[58.6px] font-bold text-starGold text-glow mb-12">
                CHOOSE PART
            </h2>

            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
                <button class="btn-square btn-go text-xl">PART 1</button>
                <button class="btn-square btn-go text-xl">PART 2</button>
                <button class="btn-square btn-go text-xl">PART 3</button>
                <button class="btn-square btn-go text-xl">PART 4</button>
                <button class="btn-square btn-go text-xl">PART 5</button>
            </div>
        </div>
    </section>


    <script>
        // Mga Elemento
        const startPage = document.getElementById('startPage');
        const menuPage = document.getElementById('menuPage');
        const selectionPage = document.getElementById('selectionPage');

        // Start button
        document.getElementById('startBtn').addEventListener('click', () => {
            startPage.classList.remove('active');
            menuPage.classList.add('active');
        });

        // Back to Start
        document.getElementById('backToStartBtn').addEventListener('click', () => {
            menuPage.classList.remove('active');
            startPage.classList.add('active');
        });

        // Let's Go button
        document.getElementById('goBtn').addEventListener('click', () => {
            menuPage.classList.remove('active');
            selectionPage.classList.add('active');
        });

        // Back to Menu
        document.getElementById('backToMenuBtn').addEventListener('click', () => {
            selectionPage.classList.remove('active');
            menuPage.classList.add('active');
        });
    </script>

</body>
</html>
