```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>丸山湧泉香魚 ayu wanshan | 官方訂購網站</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: 思源宋體 (Noto Serif TC) & 思源黑體 (Noto Sans TC) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500&family=Noto+Serif+TC:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FAF7F2',
                        creamDeep: '#F2ECE1',
                        coffee: '#5C4033',
                        coffeeLight: '#8C6D58',
                        coffeeDark: '#3D281E',
                        oceanBlue: '#1E3A8A',
                        slateBlue: '#3B82F6',
                        accentBlue: '#2563EB',
                        lineColor: '#D9D0C5'
                    },
                    fontFamily: {
                        serif: ['"Noto Serif TC"', 'serif'],
                        sans: ['"Noto Sans TC"', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        html, body {
            width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            background-color: #FAF7F2;
            color: #3D281E;
            font-family: 'Noto Sans TC', sans-serif;
        }
        .font-serif-custom {
            font-family: 'Noto Serif TC', serif;
        }
        /* 細框樣式 */
        .thin-border {
            border: 1px solid #D9D0C5;
        }
        .thin-border-b {
            border-bottom: 1px solid #D9D0C5;
        }
        .thin-border-t {
            border-top: 1px solid #D9D0C5;
        }
        .thin-border-r {
            border-right: 1px solid #D9D0C5;
        }
        /* 隱藏 Scrollbar 但可滾動 */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* 動態跑馬燈動畫 */
        @keyframes marqueeAnimation {
            0% { transform: translateX(100%); }
            100% { transform: translateX(-100%); }
        }
        .marquee-content {
            display: inline-block;
            white-space: nowrap;
            animation: marqueeAnimation 22s linear infinite;
        }
        .marquee-content:hover {
            animation-play-state: paused;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-coffee/10 w-full">

    <div id="app" class="flex-1 flex flex-col w-full">
        <!-- 頂部頁籤/提示 banner -->
        <header class="sticky top-0 z-40 bg-[#FAF7F2]/95 backdrop-blur-sm thin-border-b w-full">
            <!-- 品牌主 Banner -->
            <div class="max-w-7xl mx-auto px-4 sm:px-8 py-4 flex items-center justify-between w-full">
                <!-- 左側：品牌 Logo + 名稱 -->
                <div class="flex items-center space-x-3 cursor-pointer" onclick="switchPage('home')">
                    <div id="logo-preview-container" class="w-12 h-12 rounded-full border border-coffee/30 flex items-center justify-center overflow-hidden bg-white/50 shrink-0">
                        <img id="header-logo-img" src="https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=150&auto=format&fit=crop&q=80" alt="丸山湧泉香魚 Logo" class="w-full h-full object-cover">
                    </div>
                    <div class="flex flex-col">
                        <span class="font-serif-custom text-xl sm:text-2xl font-semibold tracking-widest text-coffeeDark" id="header-brand-cn">丸山湧泉香魚</span>
                        <span class="font-serif-custom text-xs tracking-wider text-coffeeLight uppercase" id="header-brand-en">ayu wanshan</span>
                    </div>
                </div>

                <!-- 中間：選單 (電腦版) -->
                <nav class="hidden md:flex items-center space-x-8 font-serif-custom text-sm tracking-wider">
                    <button onclick="switchPage('home')" class="nav-item transition-colors duration-200 hover:text-coffeeLight py-1" id="nav-home">品牌首頁</button>
                    <button onclick="switchPage('shop')" class="nav-item transition-colors duration-200 hover:text-coffeeLight py-1" id="nav-shop">商品訂購</button>
                    <button onclick="switchPage('faq')" class="nav-item transition-colors duration-200 hover:text-coffeeLight py-1" id="nav-faq">常見問題</button>
                    <button onclick="switchPage('track')" class="nav-item transition-colors duration-200 hover:text-coffeeLight py-1" id="nav-track">訂單查詢</button>
                    <button onclick="switchPage('contact')" class="nav-item transition-colors duration-200 hover:text-coffeeLight py-1" id="nav-contact">聯絡我們</button>
                </nav>

                <!-- 右側：購物車與手機選單鈕 -->
                <div class="flex items-center space-x-4">
                    <button onclick="toggleCartModal()" class="relative p-2 text-coffeeDark hover:text-oceanBlue transition-colors">
                        <i class="fa-solid fa-bag-shopping text-xl"></i>
                        <span id="cart-badge" class="absolute -top-1 -right-1 bg-oceanBlue text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-sans">0</span>
                    </button>
                    <button onclick="toggleMobileMenu()" class="md:hidden p-2 text-coffeeDark">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>

            <!-- 手機版下拉選單 -->
            <div id="mobile-menu" class="hidden md:hidden border-t border-coffee/10 bg-cream font-serif-custom px-6 py-4 space-y-3 w-full">
                <button onclick="switchPage('home'); toggleMobileMenu()" class="block w-full text-left py-2 border-b border-coffee/5">品牌首頁</button>
                <button onclick="switchPage('shop'); toggleMobileMenu()" class="block w-full text-left py-2 border-b border-coffee/5">商品訂購</button>
                <button onclick="switchPage('faq'); toggleMobileMenu()" class="block w-full text-left py-2 border-b border-coffee/5">常見問題</button>
                <button onclick="switchPage('track'); toggleMobileMenu()" class="block w-full text-left py-2 border-b border-coffee/5">訂單查詢</button>
                <button onclick="switchPage('contact'); toggleMobileMenu()" class="block w-full text-left py-2 border-b border-coffee/5">聯絡我們</button>
            </div>

            <!-- 動態動感跑馬燈 -->
            <div class="bg-coffee/5 text-coffeeDark text-xs sm:text-sm py-2 px-4 overflow-hidden thin-border-t thin-border-b relative flex items-center w-full">
                <div class="w-full overflow-hidden">
                    <span id="marquee-text" class="marquee-content tracking-widest">全館滿 $1500 免運費！新鮮湧泉養殖，現撈急凍直送！</span>
                </div>
            </div>
        </header>

        <!-- 主要內容區域 (切換 Page) -->
        <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-8 py-8 sm:py-12">
            
            <!-- 1. 品牌首頁 (Home) -->
            <section id="page-home" class="space-y-16 w-full">
                <!-- 封面區：左側相片輪播，右側標題與簡介 -->
                <div class="thin-border p-6 sm:p-10 bg-white/40 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center w-full">
                    <div class="lg:col-span-7 relative h-72 sm:h-96 w-full overflow-hidden border border-coffee/20 group">
                        <div id="hero-slider" class="w-full h-full flex transition-transform duration-700 ease-in-out">
                            <!-- JS 動態生成 -->
                        </div>
                        <button onclick="moveSlider(-1)" class="absolute left-3 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-cream/80 border border-coffee/30 flex items-center justify-center text-coffee hover:bg-cream transition-colors">
                            <i class="fa-solid fa-angle-left"></i>
                        </button>
                        <button onclick="moveSlider(1)" class="absolute right-3 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-cream/80 border border-coffee/30 flex items-center justify-center text-coffee hover:bg-cream transition-colors">
                            <i class="fa-solid fa-angle-right"></i>
                        </button>
                    </div>

                    <div class="lg:col-span-5 flex flex-col justify-between h-full space-y-6 sm:py-4">
                        <div class="space-y-4">
                            <span id="home-subtag" class="text-xs sm:text-sm tracking-widest text-coffeeLight uppercase block font-serif-custom">澄淨水源 • 自然滋養</span>
                            <h1 id="home-slogan" class="font-serif-custom text-2xl sm:text-3xl font-semibold leading-relaxed tracking-wider text-coffeeDark">
                                來自丸山湧泉的自然餽贈<br>旬味清甜，鮮美無比
                            </h1>
                            <p id="home-desc" class="text-xs sm:text-sm text-coffeeLight leading-relaxed tracking-wide pt-2">
                                堅持以雪山山脈孕育的天然湧泉水養殖，低密度優雅游動，每一尾香魚皆帶著淡淡西瓜香氣，肉質細緻綿密。
                            </p>
                        </div>

                        <div class="pt-6 flex flex-col sm:flex-row gap-4">
                            <button onclick="switchPage('shop')" class="flex-1 py-3 px-6 text-center font-serif-custom text-sm border border-coffee text-coffee hover:bg-coffee hover:text-white transition-all duration-300">
                                開始訂購
                            </button>
                            <a href="#brand-story" class="flex-1 py-3 px-6 text-center font-serif-custom text-sm border border-coffee/30 text-coffeeLight hover:border-coffee hover:text-coffee transition-all duration-300">
                                了解品牌故事
                            </a>
                        </div>
                    </div>
                </div>

                <div class="relative w-full my-12 flex items-center">
                    <div class="w-full border-t border-lineColor"></div>
                    <div class="absolute left-1/2 -translate-x-1/2 bg-cream px-4 text-xs font-serif-custom text-coffeeLight tracking-widest">❖</div>
                </div>

                <div id="brand-story" class="space-y-12 py-4 w-full">
                    <div class="max-w-2xl mx-auto text-center space-y-4">
                        <h2 class="font-serif-custom text-2xl font-semibold tracking-widest text-coffeeDark" id="story-title">純粹湧泉 • 堅持頂級質感</h2>
                        <p class="text-xs sm:text-sm text-coffeeLight leading-loose tracking-wide" id="story-content">
                            丸山湧泉香魚位於宜蘭山麓，擁有得天獨厚的純淨冷泉環境。我們秉持對自然生態的尊重，嚴格控管水質與養殖密度，讓香魚在優質的環境中健康成長。每一尾香魚出水後皆迅速急凍鎖鮮，將最完美的鮮甜口感完整呈現給您。
                        </p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 w-full">
                        <div class="thin-border p-6 bg-white/30 text-center space-y-4 hover:border-coffee transition-all">
                            <div class="h-44 w-full overflow-hidden border border-coffee/10 mb-4">
                                <img id="feat-img-1" src="https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=500&auto=format&fit=crop&q=80" alt="天然湧泉水質" class="w-full h-full object-cover">
                            </div>
                            <h3 id="feat-t1" class="font-serif-custom text-lg font-medium text-coffeeDark">天然湧泉水質</h3>
                            <p id="feat-d1" class="text-xs text-coffeeLight leading-relaxed">終年恆溫的清澈湧泉，孕育出香魚獨特的清甜風味與細緻肉質。</p>
                        </div>

                        <div class="thin-border p-6 bg-white/30 text-center space-y-4 hover:border-coffee transition-all">
                            <div class="h-44 w-full overflow-hidden border border-coffee/10 mb-4">
                                <img id="feat-img-2" src="https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=500&auto=format&fit=crop&q=80" alt="低密度友善養殖" class="w-full h-full object-cover">
                            </div>
                            <h3 id="feat-t2" class="font-serif-custom text-lg font-medium text-coffeeDark">低密度友善養殖</h3>
                            <p id="feat-d2" class="text-xs text-coffeeLight leading-relaxed">給予香魚充足活動空間，活力充沛，油脂分布均勻豐潤。</p>
                        </div>

                        <div class="thin-border p-6 bg-white/30 text-center space-y-4 hover:border-coffee transition-all">
                            <div class="h-44 w-full overflow-hidden border border-coffee/10 mb-4">
                                <img id="feat-img-3" src="https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?w=500&auto=format&fit=crop&q=80" alt="極速急速冷凍" class="w-full h-full object-cover">
                            </div>
                            <h3 id="feat-t3" class="font-serif-custom text-lg font-medium text-coffeeDark">極速急速冷凍</h3>
                            <p id="feat-d3" class="text-xs text-coffeeLight leading-relaxed">專業撈捕後立刻高科技極低溫冷凍，完美鎖住剛出水時的新鮮甜味。</p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 2. 商品訂購 (Shop) -->
            <section id="page-shop" class="hidden space-y-8 w-full">
                <div class="thin-border p-6 bg-white/50 space-y-4 w-full">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2">
                        <span class="font-serif-custom text-sm font-semibold tracking-wider text-coffeeDark">
                            <i class="fa-solid fa-truck-fast mr-2 text-oceanBlue"></i>運費計算說明：滿 $1500 免運費
                        </span>
                        <span class="text-xs text-coffeeLight">未達免運門檻：7-11 冷凍店到店 $149 / 冷凍宅配 $220</span>
                    </div>
                    <div class="space-y-1">
                        <div class="flex justify-between text-xs text-coffeeLight">
                            <span id="free-shipping-msg">購物車尚無商品，再消費 $1,500 即享免運！</span>
                            <span id="free-shipping-percent">0%</span>
                        </div>
                        <div class="w-full bg-coffee/10 h-1.5 rounded-full overflow-hidden">
                            <div id="free-shipping-bar" class="bg-oceanBlue h-full w-0 transition-all duration-500"></div>
                        </div>
                    </div>
                </div>

                <!-- 商品列表 -->
                <div id="product-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 w-full">
                    <!-- JS 動態渲染商品 -->
                </div>
            </section>

            <!-- 3. 常見問題 (FAQ) -->
            <section id="page-faq" class="hidden space-y-6 max-w-4xl mx-auto w-full">
                <div class="text-center space-y-2 mb-8">
                    <h2 class="font-serif-custom text-2xl font-semibold tracking-widest text-coffeeDark">常見問題 FAQ</h2>
                    <p class="text-xs text-coffeeLight">為您整理關於訂購、運送與保存香魚的常見解答</p>
                </div>
                <div id="faq-container" class="space-y-4 w-full">
                    <!-- JS 動態渲染 FAQ -->
                </div>
            </section>

            <!-- 4. 訂單查詢 (Order Tracking) -->
            <section id="page-track" class="hidden space-y-8 max-w-3xl mx-auto w-full">
                <div class="text-center space-y-2">
                    <h2 class="font-serif-custom text-2xl font-semibold tracking-widest text-coffeeDark">訂單查詢</h2>
                    <p class="text-xs text-coffeeLight">請輸入您的「訂單編號」或「收件人電話」查詢最新處理進度</p>
                </div>

                <div class="thin-border p-6 bg-white/40 space-y-4 w-full">
                    <div class="flex flex-col sm:flex-row gap-3">
                        <input type="text" id="track-input" placeholder="例如：202607311030005 或 0912345678" class="flex-1 bg-white border border-coffee/20 px-4 py-2 text-sm focus:outline-none focus:border-coffee">
                        <button onclick="searchOrders()" class="bg-coffee text-white font-serif-custom px-6 py-2 text-sm hover:bg-coffeeDark transition-colors">
                            查詢訂單
                        </button>
                    </div>
                </div>

                <div id="track-results" class="space-y-4 w-full">
                    <!-- JS 渲染查詢結果 -->
                </div>
            </section>

            <!-- 5. 聯絡我們 (Contact) - 點擊整個 LINE 方塊可直接開啟 LINE App -->
            <section id="page-contact" class="hidden space-y-8 max-w-4xl mx-auto w-full">
                <div class="text-center space-y-2">
                    <h2 class="font-serif-custom text-2xl font-semibold tracking-widest text-coffeeDark">聯絡我們</h2>
                    <p class="text-xs text-coffeeLight">歡迎透過以下社群平台與我們取得聯繫與關注最新優惠活動</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 w-full">
                    <!-- LINE (整個方塊覆蓋 <a>，點擊任一處均可跳轉) -->
                    <a href="https://lin.ee/pgcnbwd" target="_blank" rel="noopener noreferrer" class="thin-border p-6 bg-white/40 hover:border-emerald-600 hover:shadow-md transition-all group cursor-pointer block w-full">
                        <div class="flex items-center space-x-4 w-full">
                            <div class="w-12 h-12 rounded-full bg-emerald-50 border border-emerald-200 flex items-center justify-center text-emerald-600 group-hover:bg-emerald-600 group-hover:text-white transition-colors shrink-0">
                                <i class="fa-brands fa-line text-2xl"></i>
                            </div>
                            <div class="flex-1 min-w-0">
                                <h3 class="font-serif-custom font-medium text-coffeeDark">官方 LINE 帳號</h3>
                                <p class="text-xs text-coffeeLight font-mono">丸山湧泉香魚</p>
                                <span class="text-[10px] text-emerald-600 underline block mt-0.5">點擊前往官方 LINE ➔</span>
                            </div>
                        </div>
                    </a>

                    <!-- FB -->
                    <a href="https://www.facebook.com/share/1EEFZYX7Sk/?mibextid=wwXIfr" target="_blank" rel="noopener noreferrer" class="thin-border p-6 bg-white/40 hover:border-oceanBlue hover:shadow-md transition-all group cursor-pointer block w-full">
                        <div class="flex items-center space-x-4 w-full">
                            <div class="w-12 h-12 rounded-full bg-blue-50 border border-blue-200 flex items-center justify-center text-oceanBlue group-hover:bg-oceanBlue group-hover:text-white transition-colors shrink-0">
                                <i class="fa-brands fa-facebook-f text-xl"></i>
                            </div>
                            <div class="flex-1 min-w-0">
                                <h3 class="font-serif-custom font-medium text-coffeeDark">Facebook 粉絲專頁</h3>
                                <p class="text-xs text-coffeeLight">丸山湧泉香魚</p>
                                <span class="text-[10px] text-oceanBlue underline block mt-0.5">點擊前往粉專 ➔</span>
                            </div>
                        </div>
                    </a>

                    <!-- IG -->
                    <a href="https://www.instagram.com/ayu_wanshan?igsh=N2FlaWQzMDZhOG5o&utm_source=qr" target="_blank" rel="noopener noreferrer" class="thin-border p-6 bg-white/40 hover:border-pink-600 hover:shadow-md transition-all group cursor-pointer block w-full">
                        <div class="flex items-center space-x-4 w-full">
                            <div class="w-12 h-12 rounded-full bg-pink-50 border border-pink-200 flex items-center justify-center text-pink-600 group-hover:bg-pink-600 group-hover:text-white transition-colors shrink-0">
                                <i class="fa-brands fa-instagram text-2xl"></i>
                            </div>
                            <div class="flex-1 min-w-0">
                                <h3 class="font-serif-custom font-medium text-coffeeDark">Instagram</h3>
                                <p class="text-xs text-coffeeLight font-mono">@ayu_wanshan</p>
                                <span class="text-[10px] text-pink-600 underline block mt-0.5">點擊關注 IG ➔</span>
                            </div>
                        </div>
                    </a>

                    <!-- Threads -->
                    <a href="https://www.threads.com/@ayu_wanshan?igshid=NTc4MTIwNjQ2YQ==" target="_blank" rel="noopener noreferrer" class="thin-border p-6 bg-white/40 hover:border-black hover:shadow-md transition-all group cursor-pointer block w-full">
                        <div class="flex items-center space-x-4 w-full">
                            <div class="w-12 h-12 rounded-full bg-black flex items-center justify-center text-white group-hover:scale-105 transition-transform font-bold font-mono text-2xl shrink-0 leading-none pb-1">
                                @
                            </div>
                            <div class="flex-1 min-w-0">
                                <h3 class="font-serif-custom font-medium text-coffeeDark">Threads</h3>
                                <p class="text-xs text-coffeeLight font-mono">@ayu_wanshan</p>
                                <span class="text-[10px] text-black underline block mt-0.5">點擊前往 Threads ➔</span>
                            </div>
                        </div>
                    </a>
                </div>
            </section>

            <!-- 6. 後台賣家管理登入與儀表板 (Admin) -->
            <section id="page-admin" class="hidden w-full">
                <div id="admin-login-box" class="max-w-md mx-auto thin-border p-8 bg-white/80 space-y-6 w-full">
                    <div class="text-center space-y-1">
                        <h2 class="font-serif-custom text-2xl font-semibold text-coffeeDark">賣家後台管理登入</h2>
                        <p class="text-xs text-coffeeLight">請輸入管理員帳號與密碼</p>
                    </div>

                    <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                        <div class="space-y-1">
                            <label class="text-xs font-serif-custom text-coffeeDark">帳號</label>
                            <input type="text" id="admin-user" required class="w-full border border-coffee/20 px-3 py-2 text-sm focus:outline-none focus:border-coffee bg-white">
                        </div>
                        <div class="space-y-1">
                            <label class="text-xs font-serif-custom text-coffeeDark">密碼</label>
                            <input type="password" id="admin-pass" required class="w-full border border-coffee/20 px-3 py-2 text-sm focus:outline-none focus:border-coffee bg-white">
                        </div>
                        <button type="submit" class="w-full bg-coffee text-white font-serif-custom py-2 text-sm hover:bg-coffeeDark transition-colors">
                            登入系統
                        </button>
                    </form>
                </div>

                <!-- 管理儀表板 -->
                <div id="admin-dashboard" class="hidden space-y-8 w-full">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center thin-border-b pb-4 gap-4 w-full">
                        <div>
                            <h2 class="font-serif-custom text-2xl font-semibold text-coffeeDark">賣家管理系統控制台</h2>
                            <span class="text-xs text-coffeeLight">掌握訂單狀態、銷售統計、頁面全圖文與多圖庫存管理</span>
                        </div>
                        <div class="flex gap-3">
                            <button onclick="openPreviewModal()" class="px-4 py-2 border border-oceanBlue text-oceanBlue text-xs font-serif-custom hover:bg-oceanBlue hover:text-white transition-colors">
                                <i class="fa-solid fa-eye mr-1"></i>前台預覽
                            </button>
                            <button onclick="adminLogout()" class="px-4 py-2 border border-red-300 text-red-600 text-xs font-serif-custom hover:bg-red-50 transition-colors">
                                登出系統
                            </button>
                        </div>
                    </div>

                    <!-- 後台頁籤選單 -->
                    <div class="flex border-b border-coffee/20 text-sm font-serif-custom space-x-6 overflow-x-auto no-scrollbar w-full">
                        <button onclick="switchAdminTab('orders')" id="tab-btn-orders" class="pb-2 border-b-2 border-coffee text-coffee font-semibold whitespace-nowrap">訂單管理</button>
                        <button onclick="switchAdminTab('products')" id="tab-btn-products" class="pb-2 border-b-2 border-transparent text-coffeeLight hover:text-coffee whitespace-nowrap">商品與多圖庫存管理</button>
                        <button onclick="switchAdminTab('home-edit')" id="tab-btn-home-edit" class="pb-2 border-b-2 border-transparent text-coffeeLight hover:text-coffee whitespace-nowrap">首頁全圖文與頁尾編輯</button>
                        <button onclick="switchAdminTab('faq-edit')" id="tab-btn-faq-edit" class="pb-2 border-b-2 border-transparent text-coffeeLight hover:text-coffee whitespace-nowrap">常見問題編輯</button>
                        <button onclick="switchAdminTab('settings')" id="tab-btn-settings" class="pb-2 border-b-2 border-transparent text-coffeeLight hover:text-coffee whitespace-nowrap">帳密與匯款設定</button>
                    </div>

                    <!-- 1. 訂單管理分頁 -->
                    <div id="admin-tab-orders" class="space-y-6 w-full">
                        <div class="flex space-x-2 border-b border-coffee/10 pb-3 text-xs overflow-x-auto w-full">
                            <button onclick="filterOrders('all')" class="order-filter-btn px-3 py-1.5 border border-coffee bg-coffee text-white whitespace-nowrap" id="filter-all">全部訂單 (<span id="cnt-all">0</span>)</button>
                            <button onclick="filterOrders('對帳中')" class="order-filter-btn px-3 py-1.5 border border-coffee/20 text-coffeeLight hover:border-coffee whitespace-nowrap" id="filter-對帳中">對帳中 (<span id="cnt-對帳中">0</span>)</button>
                            <button onclick="filterOrders('備貨中')" class="order-filter-btn px-3 py-1.5 border border-coffee/20 text-coffeeLight hover:border-coffee whitespace-nowrap" id="filter-備貨中">備貨中 (<span id="cnt-備貨中">0</span>)</button>
                            <button onclick="filterOrders('已出貨')" class="order-filter-btn px-3 py-1.5 border border-coffee/20 text-coffeeLight hover:border-coffee whitespace-nowrap" id="filter-已出貨">已出貨 (<span id="cnt-已出貨">0</span>)</button>
                            <button onclick="filterOrders('已完成')" class="order-filter-btn px-3 py-1.5 border border-coffee/20 text-coffeeLight hover:border-coffee whitespace-nowrap" id="filter-已完成">已完成 (<span id="cnt-已完成">0</span>)</button>
                        </div>

                        <!-- 銷售統計 -->
                        <div id="sales-stats-box" class="thin-border p-5 bg-white/70 space-y-4 w-full">
                            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2 border-b border-coffee/10 pb-3">
                                <h3 class="font-serif-custom font-semibold text-coffeeDark text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-chart-line text-oceanBlue"></i>已完成訂單 • 商品規格銷售數量統計分析
                                </h3>
                                <div class="flex items-center space-x-2 text-xs">
                                    <span class="text-coffeeLight font-serif-custom">統計區間：</span>
                                    <select id="stats-time-range" onchange="renderSalesAnalytics()" class="border border-coffee/20 px-2 py-1 text-xs bg-white font-serif-custom">
                                        <option value="all">歷史全部時間</option>
                                        <option value="1year">一年之內</option>
                                        <option value="6months">半年之內</option>
                                        <option value="1month">一個月之內</option>
                                    </select>
                                </div>
                            </div>
                            <div id="stats-summary-container" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-3 w-full">
                                <!-- JS 動態計算 -->
                            </div>
                        </div>

                        <div id="admin-orders-list" class="space-y-4 w-full">
                            <!-- JS 動態生成 -->
                        </div>
                    </div>

                    <!-- 2. 商品與庫存管理分頁 -->
                    <div id="admin-tab-products" class="hidden space-y-6 w-full">
                        <div class="flex justify-between items-center w-full">
                            <h3 class="font-serif-custom text-lg text-coffeeDark">現有商品列表 (含多圖與庫存控制)</h3>
                            <button onclick="openProductModal()" class="bg-coffee text-white text-xs px-4 py-2 font-serif-custom hover:bg-coffeeDark shrink-0">
                                + 新增商品品項
                            </button>
                        </div>
                        <div id="admin-products-container" class="space-y-4 w-full">
                            <!-- JS 動態渲染 -->
                        </div>
                    </div>

                    <!-- 3. 首頁圖文與圖片編輯分頁 -->
                    <div id="admin-tab-home-edit" class="hidden space-y-6 max-w-3xl w-full">
                        <h3 class="font-serif-custom text-lg text-coffeeDark">首頁圖文、圖片網址與頁尾文案編輯</h3>
                        
                        <form onsubmit="saveHomeContent(event)" class="space-y-6 thin-border p-6 bg-white/60 w-full">
                            <div class="space-y-4 border-b border-coffee/10 pb-6">
                                <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">標頭與頂部圖片設定</h4>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">品牌 Logo 圖片 URL</label>
                                    <input type="text" id="edit-logo-url" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                                <div class="space-y-2">
                                    <label class="text-xs font-serif-custom text-coffeeDark font-semibold block">【首頁封面輪播照片】(每行輸入一張圖片 URL)</label>
                                    <textarea id="edit-slides" rows="4" placeholder="每行一張網址..." class="w-full border border-coffee/20 px-3 py-2 text-xs font-mono focus:outline-none focus:border-coffee bg-white"></textarea>
                                </div>
                            </div>

                            <div class="space-y-4 border-b border-coffee/10 pb-6">
                                <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">首頁文案與跑馬燈設定</h4>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">跑馬燈動態文字</label>
                                    <input type="text" id="edit-marquee" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div class="space-y-1">
                                        <label class="text-xs font-serif-custom text-coffeeDark">首頁小標註解</label>
                                        <input type="text" id="edit-subtag" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                    </div>
                                    <div class="space-y-1">
                                        <label class="text-xs font-serif-custom text-coffeeDark">首頁大標 Slogan</label>
                                        <input type="text" id="edit-slogan" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                    </div>
                                </div>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">首頁品牌敘述</label>
                                    <textarea id="edit-desc" rows="3" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white"></textarea>
                                </div>
                            </div>
                            
                            <div class="space-y-4 border-b border-coffee/10 pb-6">
                                <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">品牌故事與三大特色圖文設定</h4>
                                
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">品牌故事標題</label>
                                    <input type="text" id="edit-story-title" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">品牌故事內文</label>
                                    <textarea id="edit-story-content" rows="4" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white"></textarea>
                                </div>

                                <div class="space-y-3 pt-2">
                                    <label class="text-xs font-serif-custom text-coffeeDark font-semibold">【三大特色方塊圖片更換】</label>
                                    <div class="space-y-2">
                                        <div>
                                            <label class="text-[10px] text-coffeeLight">特色一圖片 URL (天然湧泉水質)</label>
                                            <input type="text" id="edit-feat-img1" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                        </div>
                                        <div>
                                            <label class="text-[10px] text-coffeeLight">特色二圖片 URL (低密度友善養殖)</label>
                                            <input type="text" id="edit-feat-img2" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                        </div>
                                        <div>
                                            <label class="text-[10px] text-coffeeLight">特色三圖片 URL (極速急速冷凍)</label>
                                            <input type="text" id="edit-feat-img3" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- 頁尾 Banner 文字編輯 -->
                            <div class="space-y-4">
                                <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">頁尾 Banner 文字內容設定</h4>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">頁尾 Slogan 文字</label>
                                    <input type="text" id="edit-footer-slogan" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">頁尾客服專線與服務時間</label>
                                    <input type="text" id="edit-footer-phone" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                                <div class="space-y-1">
                                    <label class="text-xs font-serif-custom text-coffeeDark">頁尾園區地址</label>
                                    <input type="text" id="edit-footer-address" class="w-full border border-coffee/20 px-3 py-2 text-xs focus:outline-none focus:border-coffee bg-white">
                                </div>
                            </div>

                            <button type="submit" class="bg-coffee text-white font-serif-custom px-6 py-2.5 text-xs hover:bg-coffeeDark">
                                儲存所有首頁內容與圖片變更
                            </button>
                        </form>
                    </div>

                    <!-- 4. 常見問題編輯分頁 -->
                    <div id="admin-tab-faq-edit" class="hidden space-y-6 max-w-3xl w-full">
                        <div class="flex justify-between items-center w-full">
                            <h3 class="font-serif-custom text-lg text-coffeeDark">常見問題 FAQ 管理</h3>
                            <button onclick="openFaqModal()" class="bg-coffee text-white text-xs px-4 py-2 font-serif-custom hover:bg-coffeeDark shrink-0">
                                + 新增 Q&A
                            </button>
                        </div>
                        <div id="admin-faq-list" class="space-y-4 w-full">
                            <!-- JS 動態渲染 -->
                        </div>
                    </div>

                    <!-- 5. 帳密與匯款設定分頁 -->
                    <div id="admin-tab-settings" class="hidden space-y-6 max-w-xl w-full">
                        <div class="thin-border p-6 bg-white/60 space-y-4 w-full">
                            <h3 class="font-serif-custom text-base font-semibold text-coffeeDark">修改賣家後台登入帳號密碼</h3>
                            <form onsubmit="saveAdminAuth(event)" class="space-y-3">
                                <div>
                                    <label class="text-xs font-serif-custom text-coffeeDark">新帳號</label>
                                    <input type="text" id="new-admin-user" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="text-xs font-serif-custom text-coffeeDark">新密碼</label>
                                    <input type="password" id="new-admin-pass" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                </div>
                                <button type="submit" class="bg-coffee text-white px-4 py-1.5 text-xs font-serif-custom hover:bg-coffeeDark">變更登入資料</button>
                            </form>
                        </div>

                        <div class="thin-border p-6 bg-white/60 space-y-4 w-full">
                            <h3 class="font-serif-custom text-base font-semibold text-coffeeDark">買家匯款銀行帳戶資訊編輯</h3>
                            <form onsubmit="saveBankInfo(event)" class="space-y-3">
                                <div>
                                    <label class="text-xs font-serif-custom text-coffeeDark">銀行名稱與代碼</label>
                                    <input type="text" id="edit-bank-name" placeholder="例如：台灣銀行 (004)" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="text-xs font-serif-custom text-coffeeDark">匯款帳號</label>
                                    <input type="text" id="edit-bank-acc" placeholder="例如：123-456-789012" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                </div>
                                <div>
                                    <label class="text-xs font-serif-custom text-coffeeDark">戶名</label>
                                    <input type="text" id="edit-bank-holder" placeholder="例如：丸山湧泉香魚" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                                </div>
                                <button type="submit" class="bg-coffee text-white px-4 py-1.5 text-xs font-serif-custom hover:bg-coffeeDark">儲存匯款資訊</button>
                            </form>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <!-- 頁尾 Banner -->
        <footer class="bg-coffeeDark text-cream thin-border-t py-12 px-4 sm:px-8 relative mt-16 w-full">
            <div class="max-w-7xl mx-auto flex flex-col items-center justify-center text-center space-y-6">
                <div class="space-y-1">
                    <h2 class="font-serif-custom text-2xl sm:text-3xl tracking-widest text-cream">丸山湧泉香魚</h2>
                    <p class="font-serif-custom text-xs tracking-widest text-coffeeLight uppercase">ayu wanshan</p>
                </div>

                <p id="footer-slogan-text" class="font-serif-custom text-xs sm:text-sm tracking-wider text-cream/80 max-w-md">
                    「源自純淨山麓冷泉，獻上最甜美的清香美味。」
                </p>

                <div class="text-xs text-cream/60 space-y-1 font-sans">
                    <p id="footer-phone-text">客服專線：0912-345-678 | 服務時間：週一至週日 08:00 - 18:00</p>
                    <p id="footer-address-text">園區地址：宜蘭縣冬山鄉丸山村湧泉路</p>
                </div>

                <div class="pt-4 border-t border-cream/10 w-full text-[10px] text-cream/40">
                    © 2026 丸山湧泉香魚 ayu wanshan. All Rights Reserved.
                </div>
            </div>

            <button onclick="switchPage('admin')" title="前往賣家後台管理" class="absolute bottom-6 right-6 p-3 bg-white/10 hover:bg-white/20 border border-white/20 rounded-full text-cream transition-all duration-300">
                <i class="fa-solid fa-user-gear text-base"></i>
            </button>
        </footer>
    </div>

    <!-- 購物車 Modal Drawer -->
    <div id="cart-modal" class="fixed inset-0 z-50 bg-black/40 backdrop-blur-sm hidden flex justify-end">
        <div class="w-full max-w-md bg-cream h-full flex flex-col justify-between p-6 shadow-2xl border-l border-coffee/20">
            <div class="flex justify-between items-center thin-border-b pb-4">
                <h3 class="font-serif-custom text-lg font-semibold text-coffeeDark">購物車內商品</h3>
                <button onclick="toggleCartModal()" class="text-coffeeDark hover:text-coffee">
                    <i class="fa-solid fa-xmark text-xl"></i>
                </button>
            </div>

            <div id="cart-items-container" class="flex-1 overflow-y-auto my-4 space-y-4 pr-1">
                <!-- JS 動態生成列表 -->
            </div>

            <div class="thin-border-t pt-4 space-y-3">
                <div class="flex justify-between text-sm font-serif-custom text-coffeeDark">
                    <span>商品總金額</span>
                    <span id="cart-subtotal" class="font-mono">NT$ 0</span>
                </div>
                <button onclick="openCheckoutModal()" class="w-full bg-coffee text-white font-serif-custom py-3 text-sm hover:bg-coffeeDark transition-colors">
                    前往結帳填寫資訊
                </button>
            </div>
        </div>
    </div>

    <!-- 結帳彈窗 Modal -->
    <div id="checkout-modal" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-sm hidden overflow-y-auto p-4 flex items-center justify-center">
        <div class="bg-cream max-w-2xl w-full thin-border p-6 sm:p-8 space-y-6 max-h-[90vh] overflow-y-auto my-8">
            <div class="flex justify-between items-center thin-border-b pb-4">
                <h3 class="font-serif-custom text-xl font-semibold text-coffeeDark">填寫訂購與配送資料</h3>
                <button onclick="closeCheckoutModal()" class="text-coffeeDark"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>

            <form id="checkout-form" onsubmit="submitOrder(event)" class="space-y-6">
                <div class="space-y-3">
                    <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">收件人基本資訊</h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="text-xs text-coffeeDark font-serif-custom">收件人姓名 *</label>
                            <input type="text" required id="cust-name" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white focus:outline-none focus:border-coffee">
                        </div>
                        <div>
                            <label class="text-xs text-coffeeDark font-serif-custom">連絡電話 *</label>
                            <input type="tel" required id="cust-phone" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white focus:outline-none focus:border-coffee">
                        </div>
                    </div>
                    <div>
                        <label class="text-xs text-coffeeDark font-serif-custom">LINE 姓名 / LINE ID *</label>
                        <input type="text" required id="cust-line" placeholder="供訂單核對使用" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white focus:outline-none focus:border-coffee">
                    </div>
                </div>

                <div class="space-y-3">
                    <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">運送方式</h4>
                    <select id="shipping-method" onchange="handleShippingChange()" class="w-full border border-coffee/20 px-3 py-2 text-xs bg-white focus:outline-none focus:border-coffee font-serif-custom">
                        <option value="冷凍宅配">冷凍宅配 (先匯款後出貨) - $220</option>
                        <option value="7-11店到店">7-11冷凍店到店 - $149</option>
                        <option value="預約漁場自取">預約漁場自取</option>
                    </select>
                </div>

                <div id="shipping-details-box" class="thin-border p-4 bg-white/40 space-y-4">
                    <!-- JS 動態寫入欄位 -->
                </div>

                <div id="payment-section" class="space-y-3">
                    <h4 class="font-serif-custom text-sm font-semibold text-coffeeDark border-l-2 border-coffee pl-2">付款方式與對帳資訊</h4>
                    <div id="payment-options" class="space-y-3">
                        <!-- JS 動態更新付款細節 -->
                    </div>
                </div>

                <div class="thin-border-t pt-4 space-y-2 text-xs text-coffeeDark font-serif-custom">
                    <div class="flex justify-between"><span>小計</span><span id="summary-subtotal">NT$ 0</span></div>
                    <div class="flex justify-between"><span>運費</span><span id="summary-shipping">NT$ 0</span></div>
                    <div class="flex justify-between text-base font-semibold pt-2 border-t border-coffee/10">
                        <span>應付總金額</span>
                        <span id="summary-total" class="text-oceanBlue font-mono">NT$ 0</span>
                    </div>
                </div>

                <button type="submit" class="w-full bg-coffee text-white font-serif-custom py-3 text-sm hover:bg-coffeeDark transition-colors">
                    確認送出訂單
                </button>
            </form>
        </div>
    </div>

    <!-- 訂購完成 Modal (整塊綠色方塊點擊任意處均可打開官方 LINE App) -->
    <div id="order-success-modal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm hidden p-4 flex items-center justify-center">
        <div class="bg-cream max-w-xl w-full thin-border p-6 sm:p-8 space-y-6 max-h-[90vh] overflow-y-auto">
            <div class="text-center space-y-2">
                <i class="fa-regular fa-circle-check text-4xl text-emerald-600"></i>
                <h3 class="font-serif-custom text-2xl font-semibold text-coffeeDark">訂購已成功送出！</h3>
                <p class="text-xs text-coffeeLight">感謝您的訂購，我們會盡快為您備貨出貨。</p>
            </div>

            <!-- 綠色提醒方塊 (整個 <a> 包覆，單擊方塊任意處跳轉至官方 LINE) -->
            <a href="https://lin.ee/pgcnbwd" target="_blank" rel="noopener noreferrer" class="thin-border p-5 bg-emerald-50/90 border-emerald-300 text-center space-y-3 block w-full hover:bg-emerald-100/90 hover:shadow-md transition-all group cursor-pointer">
                <p class="text-xs sm:text-sm text-emerald-950 font-semibold leading-relaxed">
                    【重要提醒】<br>將下方資訊複製並傳送至官方 LINE，<br>我們將於 24 小時內確認您的訂單
                </p>
                <div class="inline-flex items-center justify-center px-6 py-2.5 bg-emerald-600 text-white font-serif-custom text-xs rounded group-hover:bg-emerald-700 transition-colors shadow-sm gap-2">
                    <i class="fa-brands fa-line text-lg"></i>
                    <span>開啟官方 LINE</span>
                </div>
            </a>

            <!-- 一鍵複製訂單資訊按鈕方塊 -->
            <div class="thin-border p-4 bg-white/80 space-y-3">
                <div class="flex justify-between items-center">
                    <span class="font-serif-custom text-xs font-semibold text-coffeeDark">一鍵複製訂單完整文字</span>
                    <button onclick="copyOrderText()" class="bg-coffee text-white text-xs px-3 py-1 font-serif-custom hover:bg-coffeeDark transition-colors flex items-center gap-1">
                        <i class="fa-regular fa-copy"></i>
                        <span>複製資訊</span>
                    </button>
                </div>
                <textarea id="order-copy-textarea" readonly class="w-full h-32 p-2 border border-coffee/20 text-[11px] font-mono bg-cream text-coffeeDark resize-none focus:outline-none"></textarea>
            </div>

            <!-- 訂單明細內容 -->
            <div id="order-success-details" class="thin-border p-4 bg-white/60 space-y-3 text-xs text-coffeeDark font-mono">
                <!-- JS 填入 -->
            </div>

            <div class="flex gap-4">
                <button onclick="closeSuccessModalAndReset()" class="flex-1 bg-coffee text-white font-serif-custom py-2.5 text-xs hover:bg-coffeeDark">
                    返回商品訂購頁面
                </button>
            </div>
        </div>
    </div>

    <!-- 後台前台預覽 Modal -->
    <div id="preview-modal" class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm hidden p-4 sm:p-8 flex flex-col">
        <div class="bg-cream w-full h-full thin-border flex flex-col overflow-hidden">
            <div class="p-4 bg-coffee text-white flex justify-between items-center">
                <span class="font-serif-custom text-sm"><i class="fa-solid fa-eye mr-2"></i>前台實時預覽模式</span>
                <button onclick="closePreviewModal()" class="text-white hover:text-cream"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            <div class="flex-1 overflow-y-auto p-6" id="preview-content">
                <!-- 複製前台首頁內容進行實時預覽 -->
            </div>
        </div>
    </div>

    <!-- 編輯／新增商品 Modal -->
    <div id="product-modal" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-sm hidden p-4 flex items-center justify-center">
        <div class="bg-cream max-w-lg w-full thin-border p-6 space-y-4 max-h-[90vh] overflow-y-auto">
            <h3 class="font-serif-custom text-lg font-semibold text-coffeeDark" id="product-modal-title">新增/編輯商品</h3>
            <form onsubmit="saveProduct(event)" class="space-y-3">
                <input type="hidden" id="prod-id">
                <div>
                    <label class="text-xs font-serif-custom text-coffeeDark">商品名稱</label>
                    <input type="text" id="prod-title" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                </div>
                <div>
                    <label class="text-xs font-serif-custom text-coffeeDark block">商品多張圖片 URL (每行輸入一張圖片網址)</label>
                    <textarea id="prod-images" rows="3" placeholder="每行一張圖片網址..." required class="w-full border border-coffee/20 px-3 py-1.5 text-xs font-mono bg-white"></textarea>
                </div>
                <div>
                    <label class="text-xs font-serif-custom text-coffeeDark block mb-1">規格與價格 (格式: 規格名:價格:庫存數量, 每行一個)</label>
                    <textarea id="prod-specs" rows="4" placeholder="例如：&#10;四尾盒裝:350:20&#10;五尾盒裝:300:0" required class="w-full border border-coffee/20 px-3 py-1.5 text-xs font-mono bg-white"></textarea>
                    <span class="text-[10px] text-coffeeLight block mt-1">庫存設為 0 時前台將自動顯示「補貨中」並無法下單</span>
                </div>
                <div class="flex justify-end space-x-2 pt-2">
                    <button type="button" onclick="closeProductModal()" class="px-4 py-1.5 border border-coffee/20 text-xs">取消</button>
                    <button type="submit" class="bg-coffee text-white px-4 py-1.5 text-xs font-serif-custom">儲存</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 編輯／新增 FAQ Modal -->
    <div id="faq-modal" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-sm hidden p-4 flex items-center justify-center">
        <div class="bg-cream max-w-lg w-full thin-border p-6 space-y-4">
            <h3 class="font-serif-custom text-lg font-semibold text-coffeeDark" id="faq-modal-title">新增/編輯常見問題</h3>
            <form onsubmit="saveFaq(event)" class="space-y-3">
                <input type="hidden" id="faq-id">
                <div>
                    <label class="text-xs font-serif-custom text-coffeeDark">問題 (Q)</label>
                    <input type="text" id="faq-q" required class="w-full border border-coffee/20 px-3 py-1 text-xs bg-white">
                </div>
                <div>
                    <label class="text-xs font-serif-custom text-coffeeDark">回答 (A)</label>
                    <textarea id="faq-a" rows="3" required class="w-full border border-coffee/20 px-3 py-1 text-xs bg-white"></textarea>
                </div>
                <div class="flex justify-end space-x-2 pt-2">
                    <button type="button" onclick="closeFaqModal()" class="px-4 py-1.5 border border-coffee/20 text-xs">取消</button>
                    <button type="submit" class="bg-coffee text-white px-4 py-1.5 text-xs font-serif-custom">儲存</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // --- 預設系統資料 (State) ---
        let currentAdminUser = "ayuwanshan";
        let currentAdminPass = "ayu11251125";
        let isAdminLoggedIn = false;

        let bankInfo = {
            bankName: "台灣銀行 (004)",
            account: "123-456-789012",
            holder: "丸山湧泉香魚"
        };

        let homeData = {
            logoUrl: "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=150&auto=format&fit=crop&q=80",
            marquee: "滿$1500免運費！新鮮湧泉養殖，現撈急凍直送！",
            subtag: "澄淨水源 • 自然滋養",
            slogan: "來自丸山湧泉的自然餽贈\n旬味清甜，鮮美無比",
            desc: "堅持以雪山山脈孕育的天然湧泉水養殖，低密度優雅游動，每一尾香魚皆帶著淡淡西瓜香氣，肉質細緻綿密。",
            storyTitle: "純粹湧泉 • 堅持頂級質感",
            storyContent: "丸山湧泉香魚位於宜蘭山麓，擁有得天獨厚的純淨冷泉環境。我們秉持對自然生態的尊重，嚴格控管水質與養殖密度，讓香魚在優質的環境中健康成長。每一尾香魚出水後皆迅速急凍鎖鮮，將最完美的鮮甜口感完整呈現給您。",
            slideImages: [
                "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1000&auto=format&fit=crop&q=80",
                "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?w=1000&auto=format&fit=crop&q=80",
                "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=1000&auto=format&fit=crop&q=80"
            ],
            featImages: [
                "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=500&auto=format&fit=crop&q=80",
                "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=500&auto=format&fit=crop&q=80",
                "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?w=500&auto=format&fit=crop&q=80"
            ],
            footerSlogan: "「源自純淨山麓冷泉，獻上最甜美的清香美味。」",
            footerPhone: "客服專線：0912-345-678 | 服務時間：週一至週日 08:00 - 18:00",
            footerAddress: "園區地址：宜蘭縣冬山鄉丸山村湧泉路"
        };

        let products = [
            {
                id: 1,
                title: "手臂公香魚",
                images: [
                    "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=600&auto=format&fit=crop&q=80",
                    "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=600&auto=format&fit=crop&q=80"
                ],
                specs: [
                    { name: "四尾盒裝", price: 350, stock: 15 },
                    { name: "五尾盒裝", price: 300, stock: 20 },
                    { name: "六尾盒裝", price: 300, stock: 10 },
                    { name: "買四送一優惠組合", price: 1200, stock: 5 }
                ]
            },
            {
                id: 2,
                title: "抱蛋母香魚",
                images: [
                    "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=600&auto=format&fit=crop&q=80"
                ],
                specs: [
                    { name: "頂級抱蛋母香魚 (尚未開賣)", price: 0, stock: 0 }
                ]
            },
            {
                id: 3,
                title: "私房甘露煮",
                images: [
                    "https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?w=600&auto=format&fit=crop&q=80",
                    "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=600&auto=format&fit=crop&q=80"
                ],
                specs: [
                    { name: "單一規格 (300g)", price: 350, stock: 12 }
                ]
            }
        ];

        let productSliderIndex = {};

        let faqs = [
            { id: 1, q: "香魚該如何保存與解凍？", a: "收到商品後請立即放入冷凍庫 (-18°C) 保存。料理前請連同真空袋放入冷水中流水解凍約 15-20 分鐘即可退冰，切勿直接沖熱水或重複解凍以免影響品質。" },
            { id: 2, q: "運費如何計算？達到多少金額可以免運？", a: "全館消費滿 $1,500 即享免運優惠！未達免運門檻時，7-11 冷凍店到店運費為 $149，冷凍宅配運費為 $220。" },
            { id: 3, q: "下單後大約多久可以收到商品？", a: "完成匯款並經官方 LINE 確認後，我們會在 1-3 個工作天內為您包裝寄出。宅配約寄出後 1-2 天到貨，7-11 店到店約 2-3 天送達指定門市。" },
            { id: 4, q: "預約漁場自取的地點與時間為何？", a: "漁場自取地點位於宜蘭冬山丸山湧泉區，自取時間為週一至週六 08:00 - 19:00 (週日不開放自取)。" }
        ];

        let orders = [
            {
                id: "202607311030005",
                timestamp: new Date("2026-07-31T10:30:00").getTime(),
                date: "2026-07-31 10:30",
                custName: "陳大明",
                phone: "0912345678",
                line: "chen888",
                shipping: "冷凍宅配",
                address: "台北市信義區信義路五段7號",
                payment: "匯款 (帳號後五碼: 56789)",
                status: "對帳中",
                items: [{ title: "手臂公香魚", specName: "四尾盒裝", price: 350, qty: 2 }],
                total: 700 + 220
            },
            {
                id: "202607151420008",
                timestamp: new Date("2026-07-15T14:20:00").getTime(),
                date: "2026-07-15 14:20",
                custName: "林小姐",
                phone: "0987654321",
                line: "lin_fish",
                shipping: "7-11店到店",
                address: "7-11 [宜蘭縣] 丸山門市 (123456)",
                payment: "貨到付款",
                status: "已完成",
                items: [
                    { title: "手臂公香魚", specName: "四尾盒裝", price: 350, qty: 3 },
                    { title: "私房甘露煮", specName: "單一規格 (300g)", price: 350, qty: 1 }
                ],
                total: 1400
            }
        ];

        let cart = [];

        const taiwanCities = [
            "基隆市", "台北市", "新北市", "桃園市", "新竹市", "新竹縣", "苗栗縣", 
            "台中市", "彰化縣", "南投縣", "雲林縣", "嘉義市", "嘉義縣", "台南市", 
            "高雄市", "屏東縣", "宜蘭縣", "花蓮縣", "台東縣", "澎湖縣", "金門縣", "連江縣"
        ];

        const taiwanBanks = [
            "004 臺灣銀行", "005 臺灣土地銀行", "006 合作金庫商業銀行", "007 第一商業銀行", 
            "008 華南商業銀行", "009 彰化商業銀行", "011 上海商業儲蓄銀行", "012 台北富邦商業銀行", 
            "013 國泰世華商業銀行", "017 兆豐國際商業銀行", "021 花旗(台灣)商業銀行", "050 臺灣中小企業銀行", 
            "052 渣打國際商業銀行", "053 台中商業銀行", "054 京城商業銀行", "081 匯豐(台灣)商業銀行", 
            "102 華泰商業銀行", "103 臺灣新光商業銀行", "108 陽信商業銀行", "118 板信商業銀行", 
            "147 三信商業銀行", "700 中華郵政股份有限公司", "803 聯邦商業銀行", "805 遠東國際商業銀行", 
            "806 元大商業銀行", "807 永豐商業銀行", "808 玉山商業銀行", "809 凱基商業銀行", 
            "810 星展(台灣)商業銀行", "812 台新國際商業銀行", "816 安泰商業銀行", "822 中國信託商業銀行", 
            "823 將來商業銀行", "824 連線商業銀行 (LINE Bank)", "826 樂天國際商業銀行", "395 街口電子支付"
        ];

        // --- 頁面切換控制 (全螢幕不單獨放大) ---
        function switchPage(pageId) {
            const pages = ['home', 'shop', 'faq', 'track', 'contact', 'admin'];
            pages.forEach(p => {
                const el = document.getElementById(`page-${p}`);
                if (el) el.classList.add('hidden');
            });
            const target = document.getElementById(`page-${pageId}`);
            if (target) target.classList.remove('hidden');

            ['home', 'shop', 'faq', 'track', 'contact'].forEach(p => {
                const nav = document.getElementById(`nav-${p}`);
                if (nav) {
                    if (p === pageId) {
                        nav.classList.add('text-coffeeDark', 'font-semibold', 'border-b-2', 'border-coffee');
                        nav.classList.remove('text-coffeeLight');
                    } else {
                        nav.classList.remove('text-coffeeDark', 'font-semibold', 'border-b-2', 'border-coffee');
                        nav.classList.add('text-coffeeLight');
                    }
                }
            });

            window.scrollTo({ top: 0, behavior: 'instant' });
        }

        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // --- 首頁輪播邏輯 ---
        let currentSlide = 0;
        function renderHeroSlider() {
            const slider = document.getElementById('hero-slider');
            if (!slider) return;
            if (!homeData.slideImages || homeData.slideImages.length === 0) {
                slider.innerHTML = `<div class="w-full h-full bg-coffee/10 flex items-center justify-center text-xs text-coffeeLight">尚無輪播圖片</div>`;
                return;
            }
            slider.innerHTML = homeData.slideImages.map((imgUrl, i) => `
                <img src="${imgUrl}" alt="輪播圖 ${i+1}" class="w-full h-full object-cover flex-shrink-0">
            `).join('');
            currentSlide = 0;
            slider.style.transform = `translateX(0%)`;
        }

        function moveSlider(direction) {
            const slider = document.getElementById('hero-slider');
            if (!slider || !homeData.slideImages || homeData.slideImages.length === 0) return;
            const totalSlides = homeData.slideImages.length;
            currentSlide = (currentSlide + direction + totalSlides) % totalSlides;
            slider.style.transform = `translateX(-${currentSlide * 100}%)`;
        }

        // --- 商品照片多圖輪播切換邏輯 ---
        function moveProductSlide(prodId, direction) {
            const prod = products.find(p => p.id === prodId);
            if (!prod || !prod.images || prod.images.length <= 1) return;

            if (productSliderIndex[prodId] === undefined) {
                productSliderIndex[prodId] = 0;
            }

            const total = prod.images.length;
            productSliderIndex[prodId] = (productSliderIndex[prodId] + direction + total) % total;

            const sliderEl = document.getElementById(`prod-slider-${prodId}`);
            if (sliderEl) {
                sliderEl.style.transform = `translateX(-${productSliderIndex[prodId] * 100}%)`;
            }
        }

        // --- 渲染前台動態內容 ---
        function renderFrontend() {
            document.getElementById('header-logo-img').src = homeData.logoUrl;
            document.getElementById('marquee-text').innerText = homeData.marquee;
            
            renderHeroSlider();
            document.getElementById('home-subtag').innerText = homeData.subtag;
            document.getElementById('home-slogan').innerHTML = homeData.slogan.replace(/\n/g, '<br>');
            document.getElementById('home-desc').innerText = homeData.desc;
            document.getElementById('story-title').innerText = homeData.storyTitle;
            document.getElementById('story-content').innerText = homeData.storyContent;

            if (homeData.featImages && homeData.featImages.length >= 3) {
                document.getElementById('feat-img-1').src = homeData.featImages[0];
                document.getElementById('feat-img-2').src = homeData.featImages[1];
                document.getElementById('feat-img-3').src = homeData.featImages[2];
            }

            // 頁尾文案渲染
            document.getElementById('footer-slogan-text').innerText = homeData.footerSlogan || "「源自純淨山麓冷泉，獻上最甜美的清香美味。」";
            document.getElementById('footer-phone-text').innerText = homeData.footerPhone || "客服專線：0912-345-678 | 服務時間：週一至週日 08:00 - 18:00";
            document.getElementById('footer-address-text').innerText = homeData.footerAddress || "園區地址：宜蘭縣冬山鄉丸山村湧泉路";

            renderProductList();
            renderFaqList();
        }

        // 渲染商品列表 (支援多圖輪播)
        function renderProductList() {
            const container = document.getElementById('product-list');
            container.innerHTML = products.map(p => {
                const specOptions = p.specs.map(s => {
                    const isOutOfStock = s.stock <= 0 || s.price === 0;
                    return `<option value="${s.name}" ${isOutOfStock ? 'disabled' : ''}>
                        ${s.name} ${s.price > 0 ? '- $' + s.price : ''} ${isOutOfStock ? '(補貨中)' : ''}
                    </option>`;
                }).join('');

                const firstAvailableSpec = p.specs.find(s => s.stock > 0 && s.price > 0);
                const isAllOutOfStock = !firstAvailableSpec;

                const imgList = (p.images && p.images.length > 0) ? p.images : [p.image || "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=600&auto=format&fit=crop&q=80"];
                const hasMultipleImgs = imgList.length > 1;

                return `
                    <div class="thin-border bg-white/40 p-4 space-y-4 flex flex-col justify-between group hover:border-coffee transition-all w-full">
                        <div class="space-y-3">
                            <div class="h-56 w-full overflow-hidden border border-coffee/10 relative">
                                <div id="prod-slider-${p.id}" class="w-full h-full flex transition-transform duration-500 ease-in-out">
                                    ${imgList.map(img => `<img src="${img}" alt="${p.title}" class="w-full h-full object-cover flex-shrink-0">`).join('')}
                                </div>
                                ${hasMultipleImgs ? `
                                    <button onclick="moveProductSlide(${p.id}, -1)" class="absolute left-2 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-cream/80 border border-coffee/30 flex items-center justify-center text-coffee text-xs hover:bg-cream">
                                        <i class="fa-solid fa-angle-left"></i>
                                    </button>
                                    <button onclick="moveProductSlide(${p.id}, 1)" class="absolute right-2 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-cream/80 border border-coffee/30 flex items-center justify-center text-coffee text-xs hover:bg-cream">
                                        <i class="fa-solid fa-angle-right"></i>
                                    </button>
                                ` : ''}
                                ${isAllOutOfStock ? `<div class="absolute inset-0 bg-black/40 backdrop-blur-[2px] flex items-center justify-center font-serif-custom text-white tracking-widest text-sm">暫無庫存 / 補貨中</div>` : ''}
                            </div>
                            <h3 class="font-serif-custom text-lg font-semibold text-coffeeDark tracking-wide">${p.title}</h3>
                        </div>

                        <div class="space-y-3 pt-2">
                            <div>
                                <label class="text-[10px] text-coffeeLight block mb-1 font-serif-custom">選擇規格：</label>
                                <select id="prod-select-${p.id}" class="w-full border border-coffee/20 bg-white px-3 py-1.5 text-xs font-serif-custom text-coffeeDark focus:outline-none focus:border-coffee">
                                    ${specOptions}
                                </select>
                            </div>

                            <div class="flex items-center space-x-2">
                                <label class="text-[10px] text-coffeeLight font-serif-custom">數量：</label>
                                <input type="number" id="prod-qty-${p.id}" value="1" min="1" max="99" class="w-16 border border-coffee/20 px-2 py-1 text-xs text-center font-mono bg-white">
                            </div>

                            <button onclick="addToCart(${p.id})" ${isAllOutOfStock ? 'disabled' : ''} class="w-full py-2.5 font-serif-custom text-xs border border-coffee text-coffee hover:bg-coffee hover:text-white transition-all disabled:opacity-40 disabled:hover:bg-transparent disabled:hover:text-coffee">
                                ${isAllOutOfStock ? '尚無庫存' : '加入購物車'}
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderFaqList() {
            const container = document.getElementById('faq-container');
            container.innerHTML = faqs.map(f => `
                <div class="thin-border p-5 bg-white/40 space-y-2 w-full">
                    <div class="font-serif-custom text-base font-semibold text-coffeeDark flex items-start space-x-2">
                        <span class="text-oceanBlue font-mono">Q.</span>
                        <span>${f.q}</span>
                    </div>
                    <div class="text-xs text-coffeeLight leading-relaxed pl-6 font-sans">
                        <span class="font-mono text-coffeeDark">A. </span>${f.a}
                    </div>
                </div>
            `).join('');
        }

        // --- 購物車與訂購邏輯 ---
        function addToCart(prodId) {
            const prod = products.find(p => p.id === prodId);
            if (!prod) return;

            const selectEl = document.getElementById(`prod-select-${prodId}`);
            const specName = selectEl.value;
            const spec = prod.specs.find(s => s.name === specName);
            const qty = parseInt(document.getElementById(`prod-qty-${prodId}`).value) || 1;

            if (!spec || spec.stock <= 0) {
                alert("該規格目前庫存不足或補貨中！");
                return;
            }

            const existingInCart = cart.find(c => c.prodId === prodId && c.specName === specName);
            const currentQtyInCart = existingInCart ? existingInCart.qty : 0;

            if (currentQtyInCart + qty > spec.stock) {
                alert(`庫存不足！該規格目前僅剩 ${spec.stock} 件，您購物車內已有 ${currentQtyInCart} 件。`);
                return;
            }

            if (existingInCart) {
                existingInCart.qty += qty;
            } else {
                cart.push({
                    prodId: prod.id,
                    title: prod.title,
                    specName: spec.name,
                    price: spec.price,
                    qty: qty
                });
            }

            updateCartUI();
            toggleCartModal(true);
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-badge');
            const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
            badge.innerText = totalCount;

            const container = document.getElementById('cart-items-container');
            const subtotalEl = document.getElementById('cart-subtotal');

            let subtotal = 0;

            if (cart.length === 0) {
                container.innerHTML = `<div class="text-center text-xs text-coffeeLight py-12 font-serif-custom">您的購物車內尚無商品</div>`;
            } else {
                container.innerHTML = cart.map((item, index) => {
                    const itemTotal = item.price * item.qty;
                    subtotal += itemTotal;
                    return `
                        <div class="thin-border p-3 bg-white/50 flex justify-between items-center text-xs">
                            <div class="space-y-1">
                                <div class="font-serif-custom font-semibold text-coffeeDark">${item.title}</div>
                                <div class="text-[10px] text-coffeeLight">${item.specName} x ${item.qty}</div>
                                <div class="font-mono text-oceanBlue">NT$ ${itemTotal}</div>
                            </div>
                            <button onclick="removeFromCart(${index})" class="text-red-400 hover:text-red-600 p-2">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    `;
                }).join('');
            }

            subtotalEl.innerText = `NT$ ${subtotal}`;

            const freeThreshold = 1500;
            const bar = document.getElementById('free-shipping-bar');
            const msg = document.getElementById('free-shipping-msg');
            const percentEl = document.getElementById('free-shipping-percent');

            if (subtotal >= freeThreshold) {
                bar.style.width = '100%';
                percentEl.innerText = '100%';
                msg.innerText = '恭喜！您的訂單已達免運費門檻！';
            } else {
                const diff = freeThreshold - subtotal;
                const pct = Math.min(100, Math.round((subtotal / freeThreshold) * 100));
                bar.style.width = `${pct}%`;
                percentEl.innerText = `${pct}%`;
                msg.innerText = `還差 $${diff} 即享免運優惠！`;
            }
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartUI();
        }

        function toggleCartModal(forceOpen = false) {
            const modal = document.getElementById('cart-modal');
            if (forceOpen) {
                modal.classList.remove('hidden');
            } else {
                modal.classList.toggle('hidden');
            }
        }

        // --- 結帳與運費計算邏輯 ---
        function openCheckoutModal() {
            if (cart.length === 0) {
                alert("購物車內無商品，請先選擇商品加入購物車。");
                return;
            }
            toggleCartModal();
            document.getElementById('checkout-modal').classList.remove('hidden');
            handleShippingChange();
        }

        function closeCheckoutModal() {
            document.getElementById('checkout-modal').classList.add('hidden');
        }

        function handleShippingChange() {
            const shipMethod = document.getElementById('shipping-method').value;
            const detailsBox = document.getElementById('shipping-details-box');
            const paymentOptions = document.getElementById('payment-options');

            const subtotal = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
            let shippingFee = 0;

            if (shipMethod === '冷凍宅配') {
                shippingFee = subtotal >= 1500 ? 0 : 220;
                detailsBox.innerHTML = `
                    <div class="space-y-2">
                        <label class="text-xs font-serif-custom text-coffeeDark">宅配收件地址 *</label>
                        <input type="text" id="ship-address" required placeholder="請輸入完整的收件地址" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                    </div>
                `;
                paymentOptions.innerHTML = renderBankSelectHTML(true);

            } else if (shipMethod === '7-11店到店') {
                shippingFee = subtotal >= 1500 ? 0 : 149;
                const cityOptions = taiwanCities.map(c => `<option value="${c}">${c}</option>`).join('');
                
                detailsBox.innerHTML = `
                    <div class="space-y-3">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="text-xs font-serif-custom text-coffeeDark">選擇縣市 *</label>
                                <select id="ship-city" class="w-full border border-coffee/20 px-2 py-1.5 text-xs bg-white font-serif-custom">
                                    ${cityOptions}
                                </select>
                            </div>
                            <div>
                                <label class="text-xs font-serif-custom text-coffeeDark">7-11 門市名稱 / 店號 *</label>
                                <input type="text" id="ship-store" required placeholder="例如：丸山門市 (123456)" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white">
                            </div>
                        </div>
                        <div class="pt-1">
                            <a href="https://emap.pres.com.tw/emap.aspx" target="_blank" class="inline-flex items-center text-xs text-oceanBlue hover:underline font-serif-custom">
                                <i class="fa-solid fa-map-location-dot mr-1 text-emerald-600"></i>
                                點此打開 7-11 官方電子地圖門市查詢系統 ➔
                            </a>
                        </div>
                    </div>
                `;
                paymentOptions.innerHTML = `
                    <div class="space-y-3">
                        <div>
                            <label class="text-xs font-serif-custom text-coffeeDark">付款選擇 *</label>
                            <select id="711-pay-type" onchange="toggle711PayDetails()" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white font-serif-custom">
                                <option value="貨到付款">貨到付款</option>
                                <option value="先匯款">先匯款後出貨</option>
                            </select>
                        </div>
                        <div id="711-bank-box" class="hidden">
                            ${renderBankSelectHTML(false)}
                        </div>
                    </div>
                `;

            } else if (shipMethod === '預約漁場自取') {
                shippingFee = 0;
                
                let yearOptions = '';
                for (let y = 2026; y <= 2126; y++) {
                    yearOptions += `<option value="${y}">${y}年</option>`;
                }

                let timeOptions = '';
                for (let h = 8; h <= 19; h++) {
                    const hourStr = h < 10 ? `0${h}` : `${h}`;
                    timeOptions += `<option value="${hourStr}:00">${hourStr}:00</option>`;
                    if (h !== 19) timeOptions += `<option value="${hourStr}:30">${hourStr}:30</option>`;
                }

                detailsBox.innerHTML = `
                    <div class="space-y-3">
                        <label class="text-xs font-serif-custom text-coffeeDark">預約自取日期與時間段 (每週日公休不開放自取) *</label>
                        <div class="grid grid-cols-4 gap-2">
                            <select id="pickup-year" onchange="validatePickupDate()" class="border border-coffee/20 p-1.5 text-xs bg-white font-serif-custom">
                                ${yearOptions}
                            </select>
                            <select id="pickup-month" onchange="validatePickupDate()" class="border border-coffee/20 p-1.5 text-xs bg-white font-serif-custom">
                                ${Array.from({length:12}, (_,i)=>`<option value="${i+1}">${i+1}月</option>`).join('')}
                            </select>
                            <select id="pickup-day" onchange="validatePickupDate()" class="border border-coffee/20 p-1.5 text-xs bg-white font-serif-custom">
                                ${Array.from({length:31}, (_,i)=>`<option value="${i+1}">${i+1}日</option>`).join('')}
                            </select>
                            <select id="pickup-time" class="border border-coffee/20 p-1.5 text-xs bg-white font-serif-custom">
                                ${timeOptions}
                            </select>
                        </div>
                        <div class="text-[11px] text-coffeeDark pt-1">
                            自取地點：<a href="https://maps.app.goo.gl/SkTKJvqgcQou7ctR6?g_st=ic" target="_blank" class="text-oceanBlue underline hover:text-coffeeDark"><i class="fa-solid fa-location-dot mr-1 text-red-500"></i>丸山湧泉香魚漁場 (點此查看 Google 地圖)</a>
                        </div>
                    </div>
                `;
                paymentOptions.innerHTML = `
                    <div class="space-y-3">
                        <div>
                            <label class="text-xs font-serif-custom text-coffeeDark">付款選擇 *</label>
                            <select id="pickup-pay-type" onchange="togglePickupPayDetails()" class="w-full border border-coffee/20 px-3 py-1.5 text-xs bg-white font-serif-custom">
                                <option value="現場付款">現場付款 (自取時付清)</option>
                                <option value="先匯款">先匯款</option>
                            </select>
                        </div>
                        <div id="pickup-bank-box" class="hidden">
                            ${renderBankSelectHTML(false)}
                        </div>
                    </div>
                `;
            }

            document.getElementById('summary-subtotal').innerText = `NT$ ${subtotal}`;
            document.getElementById('summary-shipping').innerText = `NT$ ${shippingFee}`;
            document.getElementById('summary-total').innerText = `NT$ ${subtotal + shippingFee}`;
        }

        function validatePickupDate() {
            const y = parseInt(document.getElementById('pickup-year').value);
            const m = parseInt(document.getElementById('pickup-month').value);
            const d = parseInt(document.getElementById('pickup-day').value);

            const selectedDate = new Date(y, m - 1, d);
            if (selectedDate.getDay() === 0) {
                alert("【公休提醒】每週日為漁場保養公休日，無提供自取服務！請您重新選擇週一至週六的日期，感謝配合。");
                document.getElementById('pickup-day').value = (d === 31 ? 30 : d + 1);
            }
        }

        function renderBankSelectHTML(isMandatory = true) {
            const bankOptions = taiwanBanks.map(b => `<option value="${b}">${b}</option>`).join('');
            return `
                <div class="thin-border p-3 bg-oceanBlue/5 space-y-3 text-xs">
                    <div class="flex justify-between items-center border-b border-coffee/10 pb-1.5">
                        <div class="text-coffeeDark font-semibold">【賣家指定匯款帳戶】</div>
                        <button type="button" onclick="copyBankAccount()" class="bg-coffee text-white text-[10px] px-2.5 py-1 font-serif-custom hover:bg-coffeeDark transition-colors flex items-center gap-1">
                            <i class="fa-regular fa-copy"></i>
                            <span>複製匯款帳號</span>
                        </button>
                    </div>
                    <div class="text-coffeeLight space-y-0.5 font-mono">
                        <div>銀行：${bankInfo.bankName}</div>
                        <div>帳號：<span id="bank-acc-display" class="font-bold text-coffeeDark">${bankInfo.account}</span></div>
                        <div>戶名：${bankInfo.holder}</div>
                    </div>
                    <hr class="border-coffee/10">
                    <div class="space-y-2">
                        <div>
                            <label class="text-[10px] text-coffeeDark font-serif-custom">買家匯款銀行 (含代號) *</label>
                            <select id="buyer-bank-code" ${isMandatory ? 'required' : ''} class="w-full border border-coffee/20 px-2 py-1 text-xs bg-white font-serif-custom">
                                ${bankOptions}
                            </select>
                        </div>
                        <div>
                            <label class="text-[10px] text-coffeeDark font-serif-custom">匯款帳戶後五碼 *</label>
                            <input type="text" id="buyer-bank-5" maxlength="5" ${isMandatory ? 'required' : ''} placeholder="例如：56789" class="w-full border border-coffee/20 px-2 py-1 text-xs bg-white font-mono">
                        </div>
                    </div>
                </div>
            `;
        }

        function copyBankAccount() {
            const dummy = document.createElement("textarea");
            dummy.value = bankInfo.account;
            document.body.appendChild(dummy);
            dummy.select();
            document.execCommand("copy");
            document.body.removeChild(dummy);
            alert(`已成功複製匯款帳號：${bankInfo.account}`);
        }

        function toggle711PayDetails() {
            const val = document.getElementById('711-pay-type').value;
            const box = document.getElementById('711-bank-box');
            if (val === '先匯款') box.classList.remove('hidden');
            else box.classList.add('hidden');
        }

        function togglePickupPayDetails() {
            const val = document.getElementById('pickup-pay-type').value;
            const box = document.getElementById('pickup-bank-box');
            if (val === '先匯款') box.classList.remove('hidden');
            else box.classList.add('hidden');
        }

        // 送出訂單 (精簡格式：YYYYMMDDHHMMSS時間戳記 + 1位隨機數字)
        function submitOrder(e) {
            e.preventDefault();

            const name = document.getElementById('cust-name').value;
            const phone = document.getElementById('cust-phone').value;
            const line = document.getElementById('cust-line').value;
            const shipMethod = document.getElementById('shipping-method').value;

            const subtotal = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
            let shippingFee = 0;
            let addressOrStore = '';
            let paymentStr = '';

            if (shipMethod === '冷凍宅配') {
                shippingFee = subtotal >= 1500 ? 0 : 220;
                addressOrStore = document.getElementById('ship-address').value;
                const bankCode = document.getElementById('buyer-bank-code').value;
                const bank5 = document.getElementById('buyer-bank-5').value;
                paymentStr = `匯款 (${bankCode} / 後五碼: ${bank5})`;
            } else if (shipMethod === '7-11店到店') {
                shippingFee = subtotal >= 1500 ? 0 : 149;
                const city = document.getElementById('ship-city').value;
                const store = document.getElementById('ship-store').value;
                addressOrStore = `7-11 [${city}] ${store}`;
                const payType = document.getElementById('711-pay-type').value;
                if (payType === '先匯款') {
                    const bankCode = document.getElementById('buyer-bank-code').value;
                    const bank5 = document.getElementById('buyer-bank-5').value;
                    paymentStr = `先匯款 (${bankCode} / 後五碼: ${bank5})`;
                } else {
                    paymentStr = `貨到付款`;
                }
            } else if (shipMethod === '預約漁場自取') {
                shippingFee = 0;
                const y = document.getElementById('pickup-year').value;
                const m = document.getElementById('pickup-month').value;
                const d = document.getElementById('pickup-day').value;
                const t = document.getElementById('pickup-time').value;

                const selDate = new Date(parseInt(y), parseInt(m) - 1, parseInt(d));
                if (selDate.getDay() === 0) {
                    alert("選擇的日期為週日，請重新選擇週一至週六！");
                    return;
                }

                addressOrStore = `預約漁場自取 (${y}/${m}/${d} ${t})`;
                const payType = document.getElementById('pickup-pay-type').value;
                if (payType === '先匯款') {
                    const bankCode = document.getElementById('buyer-bank-code').value;
                    const bank5 = document.getElementById('buyer-bank-5').value;
                    paymentStr = `先匯款 (${bankCode} / 後五碼: ${bank5})`;
                } else {
                    paymentStr = `現場付款`;
                }
            }

            // 扣除庫存
            cart.forEach(cItem => {
                const prod = products.find(p => p.id === cItem.prodId);
                if (prod) {
                    const spec = prod.specs.find(s => s.name === cItem.specName);
                    if (spec) {
                        spec.stock = Math.max(0, spec.stock - cItem.qty);
                    }
                }
            });

            // 無字頭，格式為：YYYYMMDDHHMMSS (14位) + 1碼隨機號碼 (0-9)
            const now = new Date();
            const yyyy = now.getFullYear();
            const mm = String(now.getMonth() + 1).padStart(2, '0');
            const dd = String(now.getDate()).padStart(2, '0');
            const hh = String(now.getHours()).padStart(2, '0');
            const min = String(now.getMinutes()).padStart(2, '0');
            const ss = String(now.getSeconds()).padStart(2, '0');
            const random1 = Math.floor(Math.random() * 10);

            const orderId = `${yyyy}${mm}${dd}${hh}${min}${ss}${random1}`;

            const newOrder = {
                id: orderId,
                timestamp: now.getTime(),
                date: now.toLocaleString(),
                custName: name,
                phone: phone,
                line: line,
                shipping: shipMethod,
                address: addressOrStore,
                payment: paymentStr,
                status: "對帳中",
                items: JSON.parse(JSON.stringify(cart)),
                total: subtotal + shippingFee
            };

            orders.unshift(newOrder);

            closeCheckoutModal();
            showOrderSuccessModal(newOrder);

            cart = [];
            updateCartUI();
            renderProductList();
        }

        function showOrderSuccessModal(order) {
            const container = document.getElementById('order-success-details');
            const itemsHtml = order.items.map(i => `<div>• ${i.title} (${i.specName}) x ${i.qty} - $${i.price * i.qty}</div>`).join('');
            
            const copyText = `【丸山湧泉香魚 訂單確認資訊】
---------------------------
• 訂單編號：${order.id}
• 訂購姓名：${order.custName}
• 聯絡電話：${order.phone}
• LINE 名稱/ID：${order.line}
• 取貨方式：${order.shipping} (${order.address})
• 付款方式：${order.payment}
---------------------------
• 訂購品項：
${order.items.map(i => ` - ${i.title} [${i.specName}] x ${i.qty}`).join('\n')}
---------------------------
• 訂單總金額：NT$ ${order.total}`;

            document.getElementById('order-copy-textarea').value = copyText;

            container.innerHTML = `
                <div><span class="text-coffeeLight">訂單編號：</span><span class="text-oceanBlue font-bold font-mono">${order.id}</span></div>
                <div><span class="text-coffeeLight">訂購時間：</span>${order.date}</div>
                <hr class="border-coffee/10 my-1">
                <div><span class="text-coffeeLight">訂購人姓名：</span>${order.custName} (${order.phone})</div>
                <div><span class="text-coffeeLight">LINE 資訊：</span>${order.line}</div>
                <div><span class="text-coffeeLight">取貨/配送方式：</span>${order.shipping}</div>
                <div><span class="text-coffeeLight">取貨地址/門市：</span>${order.address}</div>
                <div><span class="text-coffeeLight">付款方式：</span>${order.payment}</div>
                <hr class="border-coffee/10 my-1">
                <div class="space-y-1">
                    <div class="text-coffeeLight">訂購品項：</div>
                    ${itemsHtml}
                </div>
                <div class="text-sm font-bold text-coffeeDark pt-2 text-right">訂單總金額：NT$ ${order.total}</div>
            `;
            document.getElementById('order-success-modal').classList.remove('hidden');
        }

        function copyOrderText() {
            const textarea = document.getElementById('order-copy-textarea');
            textarea.select();
            document.execCommand('copy');
            alert("訂單資訊已複製到剪貼簿！可直接貼上並傳送給官方 LINE 客服！");
        }

        function closeSuccessModalAndReset() {
            document.getElementById('order-success-modal').classList.add('hidden');
            switchPage('shop');
        }

        // --- 訂單查詢 ---
        function searchOrders() {
            const query = document.getElementById('track-input').value.trim();
            const resultsBox = document.getElementById('track-results');

            if (!query) {
                resultsBox.innerHTML = `<div class="text-xs text-red-500 text-center">請輸入訂單編號或手機號碼</div>`;
                return;
            }

            const matched = orders.filter(o => o.id.toLowerCase().includes(query.toLowerCase()) || o.phone.includes(query));

            if (matched.length === 0) {
                resultsBox.innerHTML = `<div class="text-xs text-coffeeLight text-center py-6 thin-border bg-white/40">查無對應的訂單紀錄，請確認編號或電話是否正確。</div>`;
                return;
            }

            resultsBox.innerHTML = matched.map(o => `
                <div class="thin-border p-5 bg-white/60 space-y-3 font-sans">
                    <div class="flex flex-col sm:flex-row justify-between border-b border-coffee/10 pb-2 gap-1">
                        <span class="font-mono text-xs font-bold text-coffeeDark">訂單編號：${o.id}</span>
                        <span class="text-xs px-2 py-0.5 border font-serif-custom ${
                            o.status === '已完成' ? 'border-emerald-500 text-emerald-600 bg-emerald-50' :
                            o.status === '已出貨' ? 'border-blue-500 text-blue-600 bg-blue-50' :
                            o.status === '備貨中' ? 'border-amber-500 text-amber-600 bg-amber-50' :
                            'border-coffee/30 text-coffeeLight'
                        }">${o.status}</span>
                    </div>
                    <div class="text-xs space-y-1 text-coffeeDark">
                        <div>收件人：${o.custName} (${o.phone})</div>
                        <div>方式：${o.shipping} (${o.address})</div>
                        <div>金額：<span class="font-mono font-bold text-oceanBlue">NT$ ${o.total}</span></div>
                    </div>
                </div>
            `).join('');
        }

        // --- 後台管理邏輯 ---
        function handleAdminLogin(e) {
            e.preventDefault();
            const u = document.getElementById('admin-user').value;
            const p = document.getElementById('admin-pass').value;

            if (u === currentAdminUser && p === currentAdminPass) {
                isAdminLoggedIn = true;
                document.getElementById('admin-login-box').classList.add('hidden');
                document.getElementById('admin-dashboard').classList.remove('hidden');
                renderAdminDashboard();
            } else {
                alert("帳號或密碼錯誤！");
            }
        }

        function adminLogout() {
            isAdminLoggedIn = false;
            document.getElementById('admin-login-box').classList.remove('hidden');
            document.getElementById('admin-dashboard').classList.add('hidden');
        }

        function switchAdminTab(tabName) {
            ['orders', 'products', 'home-edit', 'faq-edit', 'settings'].forEach(t => {
                document.getElementById(`admin-tab-${t}`).classList.add('hidden');
                const btn = document.getElementById(`tab-btn-${t}`);
                if (btn) {
                    btn.classList.remove('border-coffee', 'text-coffee', 'font-semibold');
                    btn.classList.add('border-transparent', 'text-coffeeLight');
                }
            });

            document.getElementById(`admin-tab-${tabName}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`tab-btn-${tabName}`);
            if (activeBtn) {
                activeBtn.classList.add('border-coffee', 'text-coffee', 'font-semibold');
                activeBtn.classList.remove('border-transparent', 'text-coffeeLight');
            }

            renderAdminDashboard();
        }

        function renderAdminDashboard() {
            document.getElementById('new-admin-user').value = currentAdminUser;
            document.getElementById('new-admin-pass').value = currentAdminPass;
            document.getElementById('edit-bank-name').value = bankInfo.bankName;
            document.getElementById('edit-bank-acc').value = bankInfo.account;
            document.getElementById('edit-bank-holder').value = bankInfo.holder;

            document.getElementById('edit-logo-url').value = homeData.logoUrl;
            document.getElementById('edit-slides').value = (homeData.slideImages || []).join('\n');
            document.getElementById('edit-marquee').value = homeData.marquee;
            document.getElementById('edit-subtag').value = homeData.subtag;
            document.getElementById('edit-slogan').value = homeData.slogan;
            document.getElementById('edit-desc').value = homeData.desc;
            document.getElementById('edit-story-title').value = homeData.storyTitle;
            document.getElementById('edit-story-content').value = homeData.storyContent;
            
            if (homeData.featImages && homeData.featImages.length >= 3) {
                document.getElementById('edit-feat-img1').value = homeData.featImages[0];
                document.getElementById('edit-feat-img2').value = homeData.featImages[1];
                document.getElementById('edit-feat-img3').value = homeData.featImages[2];
            }

            document.getElementById('edit-footer-slogan').value = homeData.footerSlogan || "";
            document.getElementById('edit-footer-phone').value = homeData.footerPhone || "";
            document.getElementById('edit-footer-address').value = homeData.footerAddress || "";

            renderAdminOrders();
            renderAdminProducts();
            renderAdminFaqs();
        }

        let currentOrderFilter = 'all';
        function filterOrders(status) {
            currentOrderFilter = status;
            ['all', '對帳中', '備貨中', '已出貨', '已完成'].forEach(s => {
                const btn = document.getElementById(`filter-${s}`);
                if (btn) {
                    if (s === status) {
                        btn.className = "order-filter-btn px-3 py-1.5 border border-coffee bg-coffee text-white whitespace-nowrap";
                    } else {
                        btn.className = "order-filter-btn px-3 py-1.5 border border-coffee/20 text-coffeeLight hover:border-coffee whitespace-nowrap";
                    }
                }
            });
            renderAdminOrders();
        }

        function renderAdminOrders() {
            document.getElementById('cnt-all').innerText = orders.length;
            document.getElementById('cnt-對帳中').innerText = orders.filter(o => o.status === '對帳中').length;
            document.getElementById('cnt-備貨中').innerText = orders.filter(o => o.status === '備貨中').length;
            document.getElementById('cnt-已出貨').innerText = orders.filter(o => o.status === '已出貨').length;
            document.getElementById('cnt-已完成').innerText = orders.filter(o => o.status === '已完成').length;

            const statsBox = document.getElementById('sales-stats-box');
            if (currentOrderFilter === '已完成' || currentOrderFilter === 'all') {
                statsBox.classList.remove('hidden');
                renderSalesAnalytics();
            } else {
                statsBox.classList.add('hidden');
            }

            const container = document.getElementById('admin-orders-list');
            const filtered = currentOrderFilter === 'all' ? orders : orders.filter(o => o.status === currentOrderFilter);

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-xs text-coffeeLight text-center py-8 thin-border bg-white/40">目前尚無此狀態之訂單紀錄</div>`;
                return;
            }

            container.innerHTML = filtered.map(o => `
                <div class="thin-border p-5 bg-white/60 space-y-4 font-sans text-xs w-full">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-coffee/10 pb-2 gap-2">
                        <div>
                            <span class="font-mono font-bold text-coffeeDark text-sm">${o.id}</span>
                            <span class="text-[10px] text-coffeeLight ml-2">(${o.date})</span>
                        </div>
                        <div class="flex items-center space-x-2">
                            <span class="text-coffeeLight">變更狀態：</span>
                            <select onchange="updateOrderStatus('${o.id}', this.value)" class="border border-coffee/20 px-2 py-1 text-xs bg-white font-serif-custom">
                                <option value="對帳中" ${o.status === '對帳中' ? 'selected' : ''}>對帳中</option>
                                <option value="備貨中" ${o.status === '備貨中' ? 'selected' : ''}>備貨中</option>
                                <option value="已出貨" ${o.status === '已出貨' ? 'selected' : ''}>已出貨</option>
                                <option value="已完成" ${o.status === '已完成' ? 'selected' : ''}>已完成</option>
                            </select>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div class="space-y-1">
                            <div><span class="text-coffeeLight">買家姓名：</span>${o.custName}</div>
                            <div><span class="text-coffeeLight">電話：</span>${o.phone}</div>
                            <div><span class="text-coffeeLight">LINE：</span>${o.line}</div>
                            <div><span class="text-coffeeLight">方式 / 地址：</span>${o.shipping} - ${o.address}</div>
                            <div><span class="text-coffeeLight">付款狀態：</span>${o.payment}</div>
                        </div>
                        <div class="space-y-1 border-t md:border-t-0 md:border-l border-coffee/10 pt-2 md:pt-0 md:pl-4">
                            <div class="text-coffeeLight">訂購細節：</div>
                            ${o.items.map(i => `<div>• ${i.title} [${i.specName}] x ${i.qty} = $${i.price * i.qty}</div>`).join('')}
                            <div class="font-bold text-coffeeDark pt-1 font-mono text-sm">總金額：NT$ ${o.total}</div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function renderSalesAnalytics() {
            const range = document.getElementById('stats-time-range').value;
            const now = new Date().getTime();
            
            let timeLimit = 0;
            if (range === '1month') timeLimit = now - (30 * 24 * 60 * 60 * 1000);
            else if (range === '6months') timeLimit = now - (180 * 24 * 60 * 60 * 1000);
            else if (range === '1year') timeLimit = now - (365 * 24 * 60 * 60 * 1000);

            const completedOrders = orders.filter(o => o.status === '已完成' && (range === 'all' || (o.timestamp && o.timestamp >= timeLimit)));

            const specStats = {};

            completedOrders.forEach(o => {
                o.items.forEach(item => {
                    const key = `${item.title} (${item.specName})`;
                    if (!specStats[key]) {
                        specStats[key] = { qty: 0, revenue: 0 };
                    }
                    specStats[key].qty += item.qty;
                    specStats[key].revenue += (item.price * item.qty);
                });
            });

            const container = document.getElementById('stats-summary-container');
            const keys = Object.keys(specStats);

            if (keys.length === 0) {
                container.innerHTML = `<div class="col-span-full text-xs text-coffeeLight text-center py-4">選定區間內尚無已完成的銷售統計數據</div>`;
                return;
            }

            container.innerHTML = keys.map(k => `
                <div class="thin-border p-3 bg-white/90 space-y-1">
                    <div class="font-serif-custom text-xs font-semibold text-coffeeDark border-b border-coffee/10 pb-1">${k}</div>
                    <div class="flex justify-between items-center text-xs pt-1">
                        <span class="text-coffeeLight">累積售出數量：</span>
                        <span class="font-mono font-bold text-emerald-700 text-sm">${specStats[k].qty} 盒/份</span>
                    </div>
                    <div class="flex justify-between items-center text-[11px] text-coffeeLight">
                        <span>小計金額：</span>
                        <span class="font-mono font-semibold text-coffeeDark">NT$ ${specStats[k].revenue}</span>
                    </div>
                </div>
            `).join('');
        }

        function updateOrderStatus(orderId, newStatus) {
            const order = orders.find(o => o.id === orderId);
            if (order) {
                order.status = newStatus;
                renderAdminOrders();
            }
        }

        function renderAdminProducts() {
            const container = document.getElementById('admin-products-container');
            container.innerHTML = products.map(p => {
                const specRows = p.specs.map(s => `
                    <div class="flex flex-wrap justify-between items-center text-xs py-1 border-b border-coffee/5 gap-2 w-full">
                        <span class="font-mono font-medium text-coffeeDark truncate max-w-[160px]">${s.name} - $${s.price}</span>
                        <span class="font-mono shrink-0 ${s.stock <= 0 ? 'text-red-500 font-bold' : 'text-emerald-700'}">
                            庫存: ${s.stock} ${s.stock <= 0 ? '(補貨中)' : ''}
                        </span>
                    </div>
                `).join('');

                const displayImg = (p.images && p.images.length > 0) ? p.images[0] : (p.image || "https://images.unsplash.com/photo-1534483509719-3feaee7c30da?w=150&auto=format&fit=crop&q=80");
                const imgCount = (p.images && p.images.length > 0) ? p.images.length : 1;

                return `
                    <div class="thin-border p-4 bg-white/60 flex flex-col md:flex-row justify-between items-start md:items-center gap-4 w-full">
                        <div class="flex items-start space-x-3 w-full min-w-0">
                            <div class="relative shrink-0">
                                <img src="${displayImg}" class="w-16 h-16 object-cover border border-coffee/10">
                                <span class="absolute bottom-0 right-0 bg-coffee/80 text-white text-[9px] px-1 font-mono">${imgCount}圖</span>
                            </div>
                            <div class="flex-1 min-w-0 pr-2">
                                <h4 class="font-serif-custom font-semibold text-coffeeDark text-sm">${p.title}</h4>
                                <div class="w-full mt-1 space-y-0.5">${specRows}</div>
                            </div>
                        </div>
                        <div class="flex space-x-2 w-full md:w-auto justify-end pt-2 md:pt-0 border-t md:border-t-0 border-coffee/10 shrink-0">
                            <button onclick="openProductModal(${p.id})" class="flex-1 md:flex-initial px-3 py-1.5 border border-coffee/30 text-xs font-serif-custom hover:border-coffee bg-white">編輯多圖/設庫存</button>
                            <button onclick="deleteProduct(${p.id})" class="flex-1 md:flex-initial px-3 py-1.5 border border-red-200 text-red-600 text-xs font-serif-custom hover:bg-red-50 bg-white">刪除品項</button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function openProductModal(prodId = null) {
            const modal = document.getElementById('product-modal');
            const titleEl = document.getElementById('product-modal-title');
            modal.classList.remove('hidden');

            if (prodId) {
                const prod = products.find(p => p.id === prodId);
                titleEl.innerText = "編輯商品多圖與庫存";
                document.getElementById('prod-id').value = prod.id;
                document.getElementById('prod-title').value = prod.title;
                
                const imgs = (prod.images && prod.images.length > 0) ? prod.images : [prod.image];
                document.getElementById('prod-images').value = imgs.join('\n');
                document.getElementById('prod-specs').value = prod.specs.map(s => `${s.name}:${s.price}:${s.stock}`).join('\n');
            } else {
                titleEl.innerText = "新增商品品項";
                document.getElementById('prod-id').value = "";
                document.getElementById('prod-title').value = "";
                document.getElementById('prod-images').value = "";
                document.getElementById('prod-specs').value = "";
            }
        }

        function closeProductModal() {
            document.getElementById('product-modal').classList.add('hidden');
        }

        function saveProduct(e) {
            e.preventDefault();
            const id = document.getElementById('prod-id').value;
            const title = document.getElementById('prod-title').value;
            const rawImages = document.getElementById('prod-images').value.trim().split('\n').map(s => s.trim()).filter(s => s.length > 0);
            const rawSpecs = document.getElementById('prod-specs').value.trim().split('\n');

            const specs = rawSpecs.map(line => {
                const parts = line.split(':');
                return {
                    name: parts[0] ? parts[0].trim() : "標準規格",
                    price: parts[1] ? parseInt(parts[1].trim()) || 0 : 0,
                    stock: parts[2] ? parseInt(parts[2].trim()) || 0 : 0
                };
            });

            if (id) {
                const prod = products.find(p => p.id === parseInt(id));
                if (prod) {
                    prod.title = title;
                    prod.images = rawImages;
                    prod.image = rawImages[0] || "";
                    prod.specs = specs;
                }
            } else {
                products.push({
                    id: Date.now(),
                    title: title,
                    images: rawImages,
                    image: rawImages[0] || "",
                    specs: specs
                });
            }

            closeProductModal();
            renderAdminProducts();
            renderProductList();
        }

        function deleteProduct(prodId) {
            if (confirm("確定要刪除此商品品項嗎？")) {
                products = products.filter(p => p.id !== prodId);
                renderAdminProducts();
                renderProductList();
            }
        }

        function renderAdminFaqs() {
            const container = document.getElementById('admin-faq-list');
            container.innerHTML = faqs.map(f => `
                <div class="thin-border p-4 bg-white/60 flex justify-between items-start space-x-4 w-full">
                    <div class="space-y-1">
                        <div class="font-serif-custom font-semibold text-coffeeDark text-xs">Q: ${f.q}</div>
                        <div class="text-xs text-coffeeLight">A: ${f.a}</div>
                    </div>
                    <div class="flex space-x-2 shrink-0">
                        <button onclick="openFaqModal(${f.id})" class="px-2 py-1 border border-coffee/30 text-[10px] font-serif-custom">編輯</button>
                        <button onclick="deleteFaq(${f.id})" class="px-2 py-1 border border-red-200 text-red-600 text-[10px] font-serif-custom">刪除</button>
                    </div>
                </div>
            `).join('');
        }

        function openFaqModal(faqId = null) {
            const modal = document.getElementById('faq-modal');
            modal.classList.remove('hidden');

            if (faqId) {
                const f = faqs.find(item => item.id === faqId);
                document.getElementById('faq-id').value = f.id;
                document.getElementById('faq-q').value = f.q;
                document.getElementById('faq-a').value = f.a;
            } else {
                document.getElementById('faq-id').value = "";
                document.getElementById('faq-q').value = "";
                document.getElementById('faq-a').value = "";
            }
        }

        function closeFaqModal() {
            document.getElementById('faq-modal').classList.add('hidden');
        }

        function saveFaq(e) {
            e.preventDefault();
            const id = document.getElementById('faq-id').value;
            const q = document.getElementById('faq-q').value;
            const a = document.getElementById('faq-a').value;

            if (id) {
                const f = faqs.find(item => item.id === parseInt(id));
                if (f) {
                    f.q = q;
                    f.a = a;
                }
            } else {
                faqs.push({ id: Date.now(), q: q, a: a });
            }

            closeFaqModal();
            renderAdminFaqs();
            renderFaqList();
        }

        function deleteFaq(faqId) {
            if (confirm("確定要刪除該常見問題嗎？")) {
                faqs = faqs.filter(f => f.id !== faqId);
                renderAdminFaqs();
                renderFaqList();
            }
        }

        function saveHomeContent(e) {
            e.preventDefault();
            homeData.logoUrl = document.getElementById('edit-logo-url').value;
            
            const slidesText = document.getElementById('edit-slides').value.trim();
            homeData.slideImages = slidesText ? slidesText.split('\n').map(s => s.trim()).filter(s => s.length > 0) : [];
            
            homeData.marquee = document.getElementById('edit-marquee').value;
            homeData.subtag = document.getElementById('edit-subtag').value;
            homeData.slogan = document.getElementById('edit-slogan').value;
            homeData.desc = document.getElementById('edit-desc').value;
            homeData.storyTitle = document.getElementById('edit-story-title').value;
            homeData.storyContent = document.getElementById('edit-story-content').value;

            homeData.featImages = [
                document.getElementById('edit-feat-img1').value,
                document.getElementById('edit-feat-img2').value,
                document.getElementById('edit-feat-img3').value
            ];

            homeData.footerSlogan = document.getElementById('edit-footer-slogan').value;
            homeData.footerPhone = document.getElementById('edit-footer-phone').value;
            homeData.footerAddress = document.getElementById('edit-footer-address').value;

            renderFrontend();
            alert("首頁圖文、全站圖片與頁尾文案變更已成功儲存！");
        }

        function saveAdminAuth(e) {
            e.preventDefault();
            currentAdminUser = document.getElementById('new-admin-user').value;
            currentAdminPass = document.getElementById('new-admin-pass').value;
            alert("管理員登入帳號密碼變更成功！");
        }

        function saveBankInfo(e) {
            e.preventDefault();
            bankInfo.bankName = document.getElementById('edit-bank-name').value;
            bankInfo.account = document.getElementById('edit-bank-acc').value;
            bankInfo.holder = document.getElementById('edit-bank-holder').value;
            alert("買家匯款銀行資訊已儲存！");
        }

        function openPreviewModal() {
            const previewBox = document.getElementById('preview-content');
            const homeSection = document.getElementById('page-home').cloneNode(true);
            homeSection.classList.remove('hidden');
            previewBox.innerHTML = '';
            previewBox.appendChild(homeSection);
            document.getElementById('preview-modal').classList.remove('hidden');
        }

        function closePreviewModal() {
            document.getElementById('preview-modal').classList.add('hidden');
        }

        window.onload = function() {
            renderFrontend();
            setInterval(() => {
                const homeEl = document.getElementById('page-home');
                if (homeEl && !homeEl.classList.contains('hidden')) {
                    moveSlider(1);
                }
            }, 5000);
        };
    </script>
</body>
</html>

```
