# dflt.pwa
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IT-GIRL WELLNESS</title>
    
    <!-- PWA Manifest -->
    <link rel="manifest" href='data:application/manifest+json,{"name":"IT-GIRL WELLNESS","short_name":"ItGirl","start_url":".","display":"standalone","background_color":"#F5F1EA","theme_color":"#111111","icons":[{"src":"https://i.imgur.com/your-icon-link.png","sizes":"192x192","type":"image/png"}]}'>
    
    <!-- Design Guidelines Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,wght@0,400..900;1,400..900&family=JetBrains+Mono:wght@400;500&family=Manrope:wght@400;500;700&display=swap" rel="stylesheet">
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/framer-motion@10.16.4/dist/framer-motion.js"></script>

    <style>
        :root {
            --bg: #F5F1EA;
            --accent: #E84B37;
            --text: #111111;
        }
        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: 'Manrope', sans-serif;
            overflow-x: hidden;
        }
        .font-serif { font-family: 'Bodoni Moda', serif; }
        .font-mono { font-family: 'JetBrains Mono', monospace; }
        
        /* Smooth Scrolling Marquee */
        @keyframes marquee {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }
        .animate-marquee {
            display: inline-block;
            white-space: nowrap;
            animation: marquee 20s linear infinite;
        }
        
        .bento-border { border: 1px solid var(--text); }
        .rounded-none { border-radius: 0 !important; }
    </style>
</head>
<body class="selection:bg-[#E84B37] selection:text-white">

    <!-- 1. EDITORIAL MARQUEE -->
    <div class="border-b border-[#111111] py-3 bg-white overflow-hidden sticky top-0 z-50">
        <div class="animate-marquee font-mono text-[10px] tracking-[0.2em] uppercase">
            IT-GIRL WELLNESS — DAILY CHECK-IN — EDITORIAL FUTURE — ASPIRATIONAL WELLNESS — IT-GIRL WELLNESS — DAILY CHECK-IN — EDITORIAL FUTURE — ASPIRATIONAL WELLNESS —
        </div>
    </div>

    <main class="max-w-7xl mx-auto p-8 md:p-16">
        
        <!-- 2. HERO SECTION -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-12 mb-24">
            <div class="lg:col-span-8 flex flex-col justify-end order-2 lg:order-1">
                <h1 class="text-7xl md:text-[10rem] font-serif tracking-tighter leading-[0.8] mb-6">
                    The <br/> Daily <span class="italic text-[#E84B37]">Edit.</span>
                </h1>
                <p class="font-mono text-xs uppercase tracking-widest opacity-60">Volume 01 — Edition 2026</p>
            </div>
            <div class="lg:col-span-4 bento-border p-1 order-1 lg:order-2">
                <img 
                    src="https://images.unsplash.com/photo-1775891395012-b9edf8cecc1b?q=85" 
                    alt="Matcha" 
                    class="w-full aspect-[3/4] object-cover grayscale hover:grayscale-0 transition-all duration-700"
                >
            </div>
        </section>

        <!-- 3. HUGE STATS BENTO -->
        <div class="grid grid-cols-1 md:grid-cols-3 bento-border border-b-0">
            <div class="p-10 border-b md:border-b-0 md:border-r border-[#111111] md:col-span-2">
                <span class="font-mono text-[10px] uppercase tracking-[0.3em] block mb-8">Streak Status</span>
                <div class="flex items-baseline">
                    <span class="text-9xl md:text-[14rem] font-serif tracking-tighter leading-none">14</span>
                    <span class="text-2xl font-serif italic ml-4">Days Strong</span>
                </div>
            </div>
            <div class="p-10 border-b md:border-b-0 border-[#111111] bg-[#FAF8F5] flex flex-col justify-center items-center">
                <!-- Calorie/Energy Ring -->
                <svg class="w-40 h-40 -rotate-90">
                    <circle cx="80" cy="80" r="70" stroke="rgba(17,17,17,0.1)" stroke-width="1" fill="none" />
                    <circle cx="80" cy="80" r="70" stroke="#E84B37" stroke-width="2" fill="none" stroke-dasharray="440" stroke-dashoffset="110" />
                </svg>
                <p class="font-mono text-[10px] mt-6 tracking-widest uppercase text-[#555555]">Energy: 75%</p>
            </div>
        </div>

        <!-- 4. TRACKER LOG -->
        <div class="bento-border border-t-0 p-10 grid grid-cols-1 md:grid-cols-2 gap-10">
            <div class="space-y-8">
                <h3 class="text-2xl font-serif">Today's Habits</h3>
                <div class="space-y-4">
                    <label class="flex justify-between items-center border-b border-[#111111]/10 pb-4 cursor-pointer group">
                        <span class="text-lg group-hover:italic transition-all">Icy Matcha Morning</span>
                        <input type="checkbox" class="accent-[#E84B37] w-5 h-5 rounded-none">
                    </label>
                    <label class="flex justify-between items-center border-b border-[#111111]/10 pb-4 cursor-pointer group">
                        <span class="text-lg group-hover:italic transition-all">Sculpt & Flow</span>
                        <input type="checkbox" class="accent-[#E84B37] w-5 h-5 rounded-none" checked>
                    </label>
                    <label class="flex justify-between items-center border-b border-[#111111]/10 pb-4 cursor-pointer group">
                        <span class="text-lg group-hover:italic transition-all">Skin Routine: Glazed</span>
                        <input type="checkbox" class="accent-[#E84B37] w-5 h-5 rounded-none">
                    </label>
                </div>
            </div>
            <div class="bg-[#111111] p-8 text-[#F5F1EA] flex flex-col justify-between">
                <div>
                    <span class="font-mono text-[9px] uppercase tracking-widest text-[#E84B37]">AI Insight</span>
                    <p class="text-xl font-serif mt-4 italic leading-relaxed">
                        "The way you move today defines the way you show up tomorrow."
                    </p>
                </div>
                <button class="mt-8 border border-white py-3 font-mono text-[10px] uppercase tracking-widest hover:bg-[#E84B37] hover:border-[#E84B37] transition-all">
                    Expand Profile
                </button>
            </div>
        </div>
    </main>

    <!-- Service Worker Registration -->
    <script>
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                const swCode = `
                    self.addEventListener('install', (e) => {
                        e.waitUntil(caches.open('it-girl-v1').then(cache => cache.addAll(['/'])));
                    });
                    self.addEventListener('fetch', (e) => {
                        e.respondWith(caches.match(e.request).then(res => res || fetch(e.request)));
                    });
                `;
                const blob = new Blob([swCode], { type: 'text/javascript' });
                const swUrl = URL.createObjectURL(blob);
                navigator.serviceWorker.register(swUrl);
            });
        }
    </script>
</body>
</html>
