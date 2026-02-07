[code.html](https://github.com/user-attachments/files/25154393/code.html)# WEB-HOTEL[code.html](https://github.com/user-attachments/files/25154384/code.html)
<!DOCTYPE html>[Uploadi<!DOCTYPE html>
<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Inicio Ridaura Beach Resort</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&amp;family=Playfair+Display:ital,wght@0,400;0,700;1,400&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#1162d4",
                        "navy-luxury": "#0A1D37",
                        "accent-gold": "#C5A059",
                        "background-light": "#f6f7f8",
                        "background-dark": "#101822",
                    },
                    fontFamily: {
                        "display": ["Plus Jakarta Sans", "sans-serif"],
                        "serif": ["Playfair Display", "serif"]
                    },
                    borderRadius: {
                        "DEFAULT": "0.25rem",
                        "lg": "0.5rem",
                        "xl": "0.75rem",
                        "full": "9999px"
                    },
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        .serif-heading {
            font-family: 'Playfair Display', serif;
        }
        .hero-gradient {
            background: linear-gradient(rgba(16, 24, 34, 0.3), rgba(16, 24, 34, 0.5));
        }
        .glass-nav {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
        }
        .dark .glass-nav {
            background: rgba(16, 24, 34, 0.9);
            backdrop-filter: blur(10px);
        }#chat-toggle:checked ~ #chat-window {
            display: flex;
        }
        #chat-toggle:checked ~ label[for="chat-toggle"] {
            transform: rotate(90deg);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#111418] dark:text-gray-100 transition-colors duration-300 relative">
<header class="fixed top-0 left-0 right-0 z-50 glass-nav border-b border-gray-200 dark:border-gray-800">
<div class="max-w-7xl mx-auto px-6 lg:px-10 h-20 flex items-center justify-between">
<div class="flex items-center gap-3">
<div class="text-primary">
<svg class="w-8 h-8" fill="currentColor" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z"></path>
</svg>
</div>
<h1 class="text-xl font-bold tracking-tight dark:text-white uppercase font-display">Ridaura</h1>
</div>
<nav class="hidden md:flex items-center gap-10">
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Nuestros Hoteles</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Experiencias</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Galería</a>
</nav>
<div class="flex items-center gap-6">
<button class="hidden sm:flex bg-primary hover:bg-primary/90 text-white px-8 py-2.5 rounded-lg text-sm font-bold tracking-wide transition-all shadow-lg shadow-primary/20">
                    Reservar Ahora
                </button>
<div class="h-10 w-10 rounded-full bg-cover bg-center border border-gray-200 dark:border-gray-700" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBTsVYEs-PKRU42lIkugJ4GAwC_1iL9I0h6kTP8FQ5_7qbK_cpSoJlq4pLMjyVFEprJDCHI0MbQUGxFu5HIcoSdPG96qCq78NOE1392OBoxgbKkaBUBNRkOVOSKBom9PtlNjiJiQIa5TDX72rZ2gwELkyIOZHeRMVQQLD2dCserZ8U0xGxM6DFFZSwgblNix2Ft44BjNtzoC7JLdNryk-5yXF-gDZBWoTsHwYdc3zKZD3BLyd8EHaAH9V5r9YNRfXvM9h8pm-Br9zjd')"></div>
</div>
</div>
</header>
<section class="relative h-screen w-full flex items-center justify-center overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDcxd8EuLgY30u2kRFxC6dHWYDuK1HyBVJOerUbckpvCbiWuG658V_4iRmWMgcJeWVnuUVgOC4Ip2GnMXWpQhIpAGzi-t3UnKC04V_eQ-z0H6GYuxE0gYSN2QYDAbILjwaFsVjqrzjQUGltx2keQq9tBvSFJjNHHTVlhAUH6hhPu07faRae59FTi4HEe2j22VPHosYFRswcPZ2tGsVbghEnJ2C7iDejchuRfvRtnH1RMKjCcFWYBxwIkHyqCHWsfKfJ34tQeQW35BN7');">
<div class="absolute inset-0 hero-gradient"></div>
</div>
<div class="relative z-10 text-center px-4 max-w-5xl mx-auto">
<span class="text-accent-gold uppercase tracking-[0.3em] text-sm font-bold mb-6 block">Bienvenidos a Ridaura Beach Resort</span>
<h1 class="serif-heading text-5xl md:text-8xl text-white font-bold leading-tight mb-8">
                Donde el Mediterráneo <br/> Se Vuelve Infinito
            </h1>
<p class="text-lg md:text-xl text-gray-200 font-light mb-12 max-w-3xl mx-auto leading-relaxed">
                Descubra la exclusividad entre acantilados salvajes y aguas turquesas. Una experiencia inigualable en el corazón de la Costa Brava.
            </p>
<div class="flex flex-col sm:flex-row items-center justify-center gap-4">
<button class="w-full sm:w-auto bg-white text-background-dark hover:bg-gray-100 px-10 py-4 rounded-lg font-bold transition-all shadow-xl">
                    Explorar el Resort
                </button>
<button class="w-full sm:w-auto border border-white/40 hover:border-white text-white px-10 py-4 rounded-lg font-bold backdrop-blur-sm transition-all">
                    Ver Galería
                </button>
</div>
</div>
<div class="absolute bottom-10 left-1/2 -translate-x-1/2 text-white animate-bounce">
<span class="material-symbols-outlined text-3xl">keyboard_arrow_down</span>
</div>
</section>
<div class="relative z-20 -mt-12 max-w-5xl mx-auto px-4">
<div class="bg-white dark:bg-background-dark shadow-2xl rounded-xl p-4 md:p-6 grid grid-cols-1 md:grid-cols-4 gap-4 border border-gray-100 dark:border-gray-800">
<div class="flex flex-col gap-1 px-4 border-r border-gray-100 dark:border-gray-800 last:border-0">
<label class="text-[10px] font-bold uppercase tracking-wider text-gray-400">Destino</label>
<select class="bg-transparent border-0 p-0 font-semibold focus:ring-0 text-gray-800 dark:text-gray-200">
<option>Ridaura Cala S'Alguer</option>
<option>Ridaura Cap de Creus</option>
</select>
</div>
<div class="flex flex-col gap-1 px-4 border-r border-gray-100 dark:border-gray-800 last:border-0">
<label class="text-[10px] font-bold uppercase tracking-wider text-gray-400">Entrada</label>
<input class="bg-transparent border-0 p-0 font-semibold focus:ring-0 text-gray-800 dark:text-gray-200" type="date" value="2024-07-15"/>
</div>
<div class="flex flex-col gap-1 px-4 border-r border-gray-100 dark:border-gray-800 last:border-0">
<label class="text-[10px] font-bold uppercase tracking-wider text-gray-400">Huéspedes</label>
<select class="bg-transparent border-0 p-0 font-semibold focus:ring-0 text-gray-800 dark:text-gray-200">
<option>2 Adultos, 0 Niños</option>
<option>1 Adulto</option>
<option>2 Adultos, 1 Niño</option>
</select>
</div>
<button class="bg-primary text-white font-bold rounded-lg hover:bg-primary/90 transition-colors py-3 md:py-0">
                Consultar Disponibilidad
            </button>
</div>
</div>
<section class="py-24 px-6 lg:px-10 max-w-7xl mx-auto">
<div class="text-center mb-16">
<h2 class="serif-heading text-4xl md:text-5xl font-bold mb-4 text-gray-900 dark:text-white">Destinos Icónicos</h2>
<div class="h-1 w-20 bg-accent-gold mx-auto mb-6"></div>
<p class="text-gray-500 dark:text-gray-400 max-w-2xl mx-auto italic text-lg">
                Cada propiedad es una obra maestra que armoniza el legado local de la Costa Brava con el lujo contemporáneo más exigente.
            </p>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 gap-12">
<div class="group relative overflow-hidden rounded-xl shadow-2xl">
<div class="aspect-[4/5] overflow-hidden">
<img alt="Cala S'Alguer Costa Brava" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" src="https://lh3.googleusercontent.com/aida-public/AB6AXuB4lsQidPUIpc10fTnco2ZcP6UXPuzuxs1rA-6fU3ckAlH3ixiqFe7flhHXWlotbwCBzUQKKIHqNIGzafQN9bGbilXZIIPsh8kOtQdrC3PduHldIc751GUhxWqwBV8MOOYWAAKCtuh847MIawRJxP6fNHxNFO5WtbyxX6bDm_n_1xj-D-XjAmW84XzQ1Raq23gFZd14WrbJBSfHV1QuvGB6APWWNVf7gSj-ZNuVKbHZDsT3zKx8PkSV8Gw6aY8SC32MuCaCK5xLuBXj"/>
</div>
<div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/30 to-transparent flex flex-col justify-end p-10 text-white">
<span class="text-accent-gold text-sm font-bold uppercase tracking-widest mb-2">Palamós, Costa Brava</span>
<h3 class="serif-heading text-4xl font-bold mb-4">Ridaura Cala S'Alguer</h3>
<p class="text-gray-200 font-light mb-8 max-w-sm">Un refugio histórico entre casas de pescadores y pinos centenarios que susurran historias de tranquilidad.</p>
<a class="flex items-center gap-2 font-bold group/link" href="#">
                        Descubra la Serenidad 
                        <span class="material-symbols-outlined group-hover/link:translate-x-2 transition-transform">trending_flat</span>
</a>
</div>
</div>
<div class="group relative overflow-hidden rounded-xl shadow-2xl">
<div class="aspect-[4/5] overflow-hidden">
<img alt="Cap de Creus Costa Brava" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDRVucZfeK8sfceshgsnWHdrLGPbBQr_9sUqPyqOY1Zi5GCMGmWt8Tu9ZV-2ewqiva5O4UFLAwoX1b-ubGxDvZcX7G1wmDgwOzSux8iSnvANEaElckUaqPRJT66iRfR4LcYj1Rk7qpywKlE4h8YspdlWaNqU62VhCCIxqN91OpydCyZrCjnWVX74VIGJ5_1UOeANcX0khgRXO-bGZtEyW8POuQp1aUUPpkZbHxUZGgXYsAWWrMNmqD9GkyEfK46xXlNjss_w8TGRTak"/>
</div>
<div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/30 to-transparent flex flex-col justify-end p-10 text-white">
<span class="text-accent-gold text-sm font-bold uppercase tracking-widest mb-2">Cadaqués, Costa Brava</span>
<h3 class="serif-heading text-4xl font-bold mb-4">Ridaura Cap de Creus</h3>
<p class="text-gray-200 font-light mb-8 max-w-sm">Donde la roca salvaje se funde con la vanguardia arquitectónica en un paisaje esculpido por la tramontana.</p>
<a class="flex items-center gap-2 font-bold group/link" href="#">
                        Vivir el Lujo 
                        <span class="material-symbols-outlined group-hover/link:translate-x-2 transition-transform">trending_flat</span>
</a>
</div>
</div>
</div>
</section>
<section class="bg-white dark:bg-[#151f2b] py-24">
<div class="max-w-7xl mx-auto px-6 lg:px-10">
<div class="flex flex-col lg:flex-row items-end justify-between mb-16 gap-8">
<div class="max-w-2xl">
<h2 class="serif-heading text-4xl md:text-5xl font-bold mb-6">Experiencias Exclusivas</h2>
<p class="text-gray-500 dark:text-gray-400 text-lg leading-relaxed">
                        Más allá del alojamiento, curamos momentos inolvidables. Desde alta gastronomía con estrellas Michelin hasta retiros de bienestar holístico, descubra el alma del Empordà.
                    </p>
</div>
<a class="text-primary font-bold border-b-2 border-primary/20 hover:border-primary transition-all pb-1 mb-2" href="#">Ver Todas las Experiencias</a>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
<div class="group cursor-pointer">
<div class="aspect-video rounded-xl overflow-hidden mb-6 shadow-xl">
<img alt="Alta gastronomía mediterránea" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDmbCw_wwZ9eK1Eh1AR2Hr1LLgof-bL9w0iblt0ckoYj-vseIgys_eA5zfhEVgzYxyj9DRDiE5ExCICY5Fpl-S3UnSIa9Mj1EbxDPj_kTsxI7U0w0XNajR_V8kGdu-Di2MMM7D5JCz2hpHn-I2m6P2JSRc3HZt61b0V1rbZEHmcOulCP3BdRng_Bt6cXcwgrWdAJv2XtksMTPHbL0iS3oUGBmHc9OmFcc6YtYmGm-RRw2aCR99mhCiLyO69F-DLhf0FijdSQuEaGVPr"/>
</div>
<h4 class="text-xl font-bold mb-2 font-display">Gastronomía de Autor</h4>
<p class="text-gray-500 dark:text-gray-400 text-sm leading-relaxed">Una sinfonía de sabores locales reinterpretados por chefs de renombre internacional.</p>
</div>
<div class="group cursor-pointer">
<div class="aspect-video rounded-xl overflow-hidden mb-6 shadow-xl">
<img alt="Spa de lujo" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBs-uMGZ85YTdTfNM56TitrikwyBpJKRnCoGcSbHGIA--Lr8KB7acyVKNpNmqkjZbp6Lp19l4pKbXyiBzXlnQFl8mAI-c_5bZ7URDVKPDMe6mmQTme_7WZMkucWjm-8T1ln2OiQ1bGkHuAxvMp_HFi5cwnZvVwMEWxw40Nxr7vHf_bCuyTqtK79LkA5WLtKd8MGUq4-5GuaEmpE8SgQUtOZHhZ7UKRDimIMEra7xojLupe0pGtTCr-cA8x8jkbtAh9c1YFFOZJhOSIJ"/>
</div>
<h4 class="text-xl font-bold mb-2 font-display">Bienestar Holístico</h4>
<p class="text-gray-500 dark:text-gray-400 text-sm leading-relaxed">Rejuvenezca en nuestras instalaciones de spa diseñadas para la sanación profunda del alma.</p>
</div>
<div class="group cursor-pointer">
<div class="aspect-video rounded-xl overflow-hidden mb-6 shadow-xl">
<img alt="Yate privado Costa Brava" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuB6JNcF2u0AnDL3x8bCvbzoA2jV33q7wutGmOHal1sjEp1X8LkmKKQNxbfzxdTSaVcgfePGasrdleWr58K1ScVPmrflLppKgGEIx-2y4P2Kx_USHbl4cgsxbj9Ye4UhGTJAcWgbINg8OVoyR1Rs93s15eOBvGo1SFBHMs6M1B1XOE9aqlvITYfr7TOhNUqalC2Fd6YEmW6hGdFijU7jQ7sgmrgmMYwqG9GLxM8tis5hGVod_H7rwxw5fRCYChV7MkqD8atY-T6Rk7C-"/>
</div>
<h4 class="text-xl font-bold mb-2 font-display">Travesías Privadas</h4>
<p class="text-gray-500 dark:text-gray-400 text-sm leading-relaxed">Excursiones marítimas en yates privados para explorar las calas más recónditas de la costa.</p>
</div>
</div>
</div>
</section>
<footer class="bg-background-dark text-white py-20">
<div class="max-w-7xl mx-auto px-6 lg:px-10">
<div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
<div class="col-span-1 md:col-span-1">
<div class="flex items-center gap-3 mb-8">
<div class="text-primary">
<svg class="w-8 h-8" fill="currentColor" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z"></path>
</svg>
</div>
<h1 class="text-xl font-bold uppercase tracking-tight">Ridaura</h1>
</div>
<p class="text-gray-400 text-sm leading-relaxed mb-6">
                        Creando experiencias de lujo inolvidables en los paisajes más emblemáticos de la Costa Brava desde 1998.
                    </p>
<div class="flex gap-4">
<a class="w-10 h-10 rounded-full border border-gray-700 flex items-center justify-center hover:bg-primary hover:border-primary transition-all" href="#">
<span class="material-symbols-outlined text-xl">language</span>
</a>
<a class="w-10 h-10 rounded-full border border-gray-700 flex items-center justify-center hover:bg-primary hover:border-primary transition-all" href="#">
<span class="material-symbols-outlined text-xl">share</span>
</a>
</div>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-accent-gold">Destinos</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-white transition-colors" href="#">Ridaura Cala S'Alguer</a></li>
<li><a class="hover:text-white transition-colors" href="#">Ridaura Cap de Creus</a></li>
<li><a class="hover:text-white transition-colors" href="#">Próximas Aperturas</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-accent-gold">Experiencias</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-white transition-colors" href="#">Alta Cocina</a></li>
<li><a class="hover:text-white transition-colors" href="#">Spa &amp; Wellness</a></li>
<li><a class="hover:text-white transition-colors" href="#">Eventos Privados</a></li>
<li><a class="hover:text-white transition-colors" href="#">Bodas</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-accent-gold">Mantente Informado</h5>
<p class="text-sm text-gray-400 mb-4">Suscríbete a nuestra newsletter para recibir ofertas exclusivas.</p>
<div class="flex">
<input class="bg-gray-800 border-0 rounded-l-lg px-4 py-3 w-full focus:ring-1 focus:ring-primary text-sm" placeholder="Tu correo electrónico" type="email"/>
<button class="bg-primary px-4 rounded-r-lg hover:bg-primary/90 transition-colors">
<span class="material-symbols-outlined">send</span>
</button>
</div>
</div>
</div>
<div class="pt-10 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-gray-500 uppercase tracking-widest">
<p>© 2024 Ridaura Beach Resorts. Todos los derechos reservados.</p>
<div class="flex gap-8">
<a class="hover:text-white transition-colors" href="#">Política de Privacidad</a>
<a class="hover:text-white transition-colors" href="#">Términos de Servicio</a>
</div>
</div>
</div>
</footer>
<div class="fixed bottom-8 right-8 z-[100] flex flex-col items-end">
<input class="hidden" id="chat-toggle" type="checkbox"/>
<div class="hidden flex-col w-[380px] bg-white rounded-xl shadow-2xl border border-navy-luxury/10 overflow-hidden mb-4 animate-in fade-in slide-in-from-bottom-4 duration-300" id="chat-window">
<div class="bg-navy-luxury p-5 flex items-center justify-between">
<div class="flex items-center gap-3">
<div class="w-8 h-8 rounded-full bg-accent-gold flex items-center justify-center">
<span class="material-symbols-outlined text-navy-luxury text-sm">smart_toy</span>
</div>
<span class="font-display font-bold text-white tracking-wide">Asistente Ridaura</span>
</div>
<label class="cursor-pointer text-white/70 hover:text-white transition-colors" for="chat-toggle">
<span class="material-symbols-outlined">close</span>
</label>
</div>
<div class="p-6 space-y-4 max-h-[400px] overflow-y-auto bg-gray-50/30">
<div class="flex items-start gap-3">
<div class="w-7 h-7 rounded-full bg-navy-luxury/5 flex items-center justify-center mt-1 border border-navy-luxury/10">
<span class="material-symbols-outlined text-navy-luxury text-xs">concierge</span>
</div>
<div class="bg-white border border-gray-100 p-4 rounded-2xl rounded-tl-none shadow-sm max-w-[85%]">
<p class="text-sm text-gray-700 leading-relaxed font-light">¡Hola! ¿En qué podemos ayudarle hoy?</p>
</div>
</div>
<div class="flex flex-col gap-2 pt-2">
<p class="text-[10px] font-bold uppercase tracking-widest text-gray-400 mb-1">Consultas frecuentes</p>
<button class="text-left px-4 py-2.5 bg-white border border-gray-200 rounded-lg text-xs font-semibold text-navy-luxury hover:border-accent-gold hover:bg-accent-gold/5 transition-all flex items-center justify-between group">
                        ¿Cómo llegar?
                        <span class="material-symbols-outlined text-[16px] text-accent-gold opacity-0 group-hover:opacity-100 transition-opacity">chevron_right</span>
</button>
<button class="text-left px-4 py-2.5 bg-white border border-gray-200 rounded-lg text-xs font-semibold text-navy-luxury hover:border-accent-gold hover:bg-accent-gold/5 transition-all flex items-center justify-between group">
                        Horarios del Spa
                        <span class="material-symbols-outlined text-[16px] text-accent-gold opacity-0 group-hover:opacity-100 transition-opacity">chevron_right</span>
</button>
<button class="text-left px-4 py-2.5 bg-white border border-gray-200 rounded-lg text-xs font-semibold text-navy-luxury hover:border-accent-gold hover:bg-accent-gold/5 transition-all flex items-center justify-between group">
                        Política de cancelación
                        <span class="material-symbols-outlined text-[16px] text-accent-gold opacity-0 group-hover:opacity-100 transition-opacity">chevron_right</span>
</button>
<button class="text-left px-4 py-2.5 bg-white border border-gray-200 rounded-lg text-xs font-semibold text-navy-luxury hover:border-accent-gold hover:bg-accent-gold/5 transition-all flex items-center justify-between group">
                        Restaurantes
                        <span class="material-symbols-outlined text-[16px] text-accent-gold opacity-0 group-hover:opacity-100 transition-opacity">chevron_right</span>
</button>
</div>
</div>
<div class="p-4 border-t border-gray-100 flex gap-2">
<input class="w-full bg-gray-50 border-0 rounded-lg px-4 py-2 text-sm focus:ring-1 focus:ring-accent-gold placeholder:text-gray-400 placeholder:font-light" placeholder="Escriba su mensaje..." type="text"/>
<button class="w-10 h-10 bg-navy-luxury text-white rounded-lg flex items-center justify-center shrink-0 hover:bg-primary transition-colors">
<span class="material-symbols-outlined">send</span>
</button>
</div>
</div>
<label class="cursor-pointer w-16 h-16 bg-navy-luxury rounded-full shadow-2xl flex items-center justify-center transition-transform hover:scale-105 active:scale-95 border border-white/10" for="chat-toggle">
<span class="material-symbols-outlined text-accent-gold text-3xl font-light">chat_bubble</span>
</label>
</div>

</body></html>ng code.html…]()

[code.html](https://g<!DOCTYPE html>
<html class<!DOCTYPE html>
<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Detalle de Actividades Costa Brava | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif:ital,wght@0,400;0,700;1,400&amp;family=Noto+Sans:wght@400;500;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#143db8",
                        "accent-gold": "#C5A059",
                        "background-light": "#f6f6f8",
                        "background-dark": "#111521",
                        "navy-luxury": "#0a1931"
                    },
                    fontFamily: {
                        "display": ["Noto Serif", "serif"],
                        "sans": ["Noto Sans", "sans-serif"]
                    },
                    borderRadius: {
                        "DEFAULT": "0.25rem",
                        "lg": "0.5rem",
                        "xl": "0.75rem",
                        "full": "9999px"
                    },
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        @layer base {
            body {
                @apply font-sans;
            }
            h1, h2, h3, .font-serif {
                @apply font-display;
            }
        }
        .luxury-card:hover .gold-overlay {
            opacity: 1;
        }
        .luxury-card:hover img {
            transform: scale(1.05);
        }
        .activity-anchor {
            scroll-margin-top: 100px;
        }
        .chatbot-container:hover .chat-window {
            opacity: 1;
            transform: translateY(0);
            pointer-events: auto;
        }
        .chat-window {
            opacity: 0;
            transform: translateY(20px);
            pointer-events: none;
            transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#111318] dark:text-white antialiased">
<div class="relative flex min-h-screen flex-col overflow-x-hidden">
<header class="sticky top-0 z-50 w-full border-b border-solid border-[#f0f1f4] dark:border-slate-800 bg-white/90 dark:bg-background-dark/90 backdrop-blur-md px-4 md:px-10 py-3">
<div class="max-w-7xl mx-auto flex items-center justify-between">
<div class="flex items-center gap-4">
<div class="text-primary size-8">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h2 class="text-[#111318] dark:text-white text-xl font-bold tracking-tight">Ridaura</h2>
</div>
<nav class="hidden lg:flex flex-1 justify-center gap-10">
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Habitaciones</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Spa</a>
<a class="text-sm font-medium text-primary border-b-2 border-primary" href="#">Experiencias</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Ubicación</a>
</nav>
<div class="flex items-center gap-4">
<button class="bg-primary hover:bg-primary/90 text-white text-sm font-bold h-10 px-6 rounded-lg transition-all">
                        Reservar
                    </button>
<button class="lg:hidden text-2xl material-symbols-outlined">menu</button>
</div>
</div>
</header>
<main class="flex-1">
<section class="relative h-[60vh] w-full overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-1000" style="background-image: linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.6)), url('https://lh3.googleusercontent.com/aida-public/AB6AXuDGAlrwwWQgm9mFvYgyH59FuW4VgnX2dwko-MfaWx5i6-5rQXwf15TY3kB7RdOitWCVu015iF45z4shzXBKTn0g_ix3iiCYynXnDBqpbMiP94L2roftG-YQIKvdOylmimdANmWpgvhGGJpPvHTzcbTgr96hfkwnQnOro1czX6YSN_90ZjX4BWjwYFil4F3JenCvPeZv0paApkd0ct2e-jfSLlp9KQ9XSio4z8w1y22XiZ0fpNBpYAc3o2msdUDisC9tTM_D2R1a8Jad');">
</div>
<div class="relative h-full flex flex-col items-center justify-center text-center px-4">
<span class="text-white/80 uppercase tracking-[0.4em] text-xs mb-4 font-sans font-bold">Inspiración Mediterránea</span>
<h1 class="text-white text-5xl md:text-7xl font-display font-black leading-tight max-w-4xl">
                        Detalle de Actividades
                    </h1>
<p class="text-white/90 text-lg md:text-xl mt-6 max-w-2xl font-light italic">
                        Descubra los secretos de la Costa Brava a través de nuestra selección exclusiva de experiencias.
                    </p>
</div>
</section>
<section class="max-w-7xl mx-auto py-20 px-4">
<div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
<div class="max-w-xl">
<h2 class="text-3xl md:text-4xl font-display font-bold text-primary dark:text-white mb-4">Experiencias Curadas para Usted</h2>
<p class="text-gray-600 dark:text-gray-400">Seleccione una categoría para explorar los detalles minuciosos de cada itinerario exclusivo.</p>
</div>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
<a class="luxury-card group relative overflow-hidden rounded-xl aspect-[3/4] cursor-pointer shadow-lg block transition-all hover:-translate-y-2" href="#detalles-camin-ronda">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-500 group-hover:scale-110" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuC1NvornxjBGa2e9ko8CalAHyhUwvSclskGNLZkoSG6oluL-uXr8RUGyFIoL-JRLHp6q56MApaH48Aosm3JFmw9MSISjvGK1LSnHMOTikB7wkPVyI4FbzxxNcEz-HDknqqEg1eDn56g30VKx0eTPHkbtpprCV_cMqyuVnfUkj9cTjB5q2ZIsH4icOp-x8EUUcUPGgHOvjaWmEiocKmWR40Sd9hZTl68GNtvNS2KSUXKbobQu9UFutRnzkJQuYszDXNbsCNxwOd2SWB0');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-navy-luxury/90 via-navy-luxury/20 to-transparent"></div>
<div class="gold-overlay absolute inset-0 border-[6px] border-accent-gold/40 opacity-0 transition-opacity duration-300 pointer-events-none"></div>
<div class="absolute bottom-0 left-0 p-6">
<span class="text-accent-gold text-xs font-bold uppercase tracking-widest">Aventura</span>
<h3 class="text-white text-xl font-display font-bold mt-1">Camí de Ronda</h3>
<div class="flex items-center gap-2 mt-4 text-white/80 text-xs font-bold uppercase tracking-tighter">
<span>Explorar ruta</span>
<span class="material-symbols-outlined text-sm">keyboard_double_arrow_down</span>
</div>
</div>
</a>
<a class="luxury-card group relative overflow-hidden rounded-xl aspect-[3/4] cursor-pointer shadow-lg block transition-all hover:-translate-y-2" href="#featured-culture">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-500 group-hover:scale-110" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBaT-jn1z3j9ieDzKEWHxDIFGRrxyDndn7hk7T32cnwEqPQEEeEbiuH3ABqcf8qRazHbl9H7wrXtoAkLE9XLoqE-r3CzJ-GsZJ4WDOs9Ovum6uh_fiIDtPKubydiTmIgDw55NjwKDliMWlXAtx2ia8dgR2RQaOT_gbWZNWTMYN-uYm_z1Eq30KrIC3lEIdn9ChiM-qkaH5wmVbbjcd93RFAXQTy83aMSnibRUfnkZQw71x63zmHIpixggGzy55GGL-2uwUSi5Z5LNJ6');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-navy-luxury/90 via-navy-luxury/20 to-transparent"></div>
<div class="gold-overlay absolute inset-0 border-[6px] border-accent-gold/40 opacity-0 transition-opacity duration-300 pointer-events-none"></div>
<div class="absolute bottom-0 left-0 p-6">
<span class="text-accent-gold text-xs font-bold uppercase tracking-widest">Historia</span>
<h3 class="text-white text-xl font-display font-bold mt-1">Cultura y Museos</h3>
<div class="flex items-center gap-2 mt-4 text-white/80 text-xs font-bold uppercase tracking-tighter">
<span>Ver museos</span>
<span class="material-symbols-outlined text-sm">keyboard_double_arrow_down</span>
</div>
</div>
</a>
<a class="luxury-card group relative overflow-hidden rounded-xl aspect-[3/4] cursor-pointer shadow-lg block transition-all hover:-translate-y-2" href="#gastronomia-luxury">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-500 group-hover:scale-110" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDCEk-YHTp51F0GnC08YkU3G97svaydVGhDpz96RBn7uKQk3Xh2R_86WDkT2L3iXutUQfK1e5uwnxihuk1Yfma8WJkx88RUthUTT6q25_RU84xDnXUv8IoalytTah_verE2egCsCficCI7Fbvm4bopKBbPDqGHArTwU0LYK7QO5H5E_QVU9xCASd78Q3Dq8yya3Uwivka6HL6q3_H_EyuZeMGB3yVmHtLZgobLudN6h7igYWng9z7aMfroctCTBM95A7cWdPzJA_lkX');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-navy-luxury/90 via-navy-luxury/20 to-transparent"></div>
<div class="gold-overlay absolute inset-0 border-[6px] border-accent-gold/40 opacity-0 transition-opacity duration-300 pointer-events-none"></div>
<div class="absolute bottom-0 left-0 p-6">
<span class="text-accent-gold text-xs font-bold uppercase tracking-widest">Sabor</span>
<h3 class="text-white text-xl font-display font-bold mt-1">Alta Gastronomía</h3>
<div class="flex items-center gap-2 mt-4 text-white/80 text-xs font-bold uppercase tracking-tighter">
<span>Menús degustación</span>
<span class="material-symbols-outlined text-sm">keyboard_double_arrow_down</span>
</div>
</div>
</a>
<a class="luxury-card group relative overflow-hidden rounded-xl aspect-[3/4] cursor-pointer shadow-lg block transition-all hover:-translate-y-2" href="#navegacion-privada">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-500 group-hover:scale-110" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuAFSp2xIPkC--RGt_EGDCYSXtG0QJK3PfGXwVxTUfVAcNyK42e-FqZt0mMdi5ea4kOoYtZG6CpVSv7A6b0gt_1mTgohhiT_9vMy0W_zqMv13VWRIHgS1Q9l6r7USra1hEztFtSb8HnuEo-nWFH5dfCsHBUwZvjE17tOGx6B_czild56vtNlFIHraSvEvwhJb-UIauzti0trvoopZfmPQIHYmFyozDbU-UOfqgmxTVcBBklKIundvJVkNMnY9pZotJThV3qzgznO2cw3');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-navy-luxury/90 via-navy-luxury/20 to-transparent"></div>
<div class="gold-overlay absolute inset-0 border-[6px] border-accent-gold/40 opacity-0 transition-opacity duration-300 pointer-events-none"></div>
<div class="absolute bottom-0 left-0 p-6">
<span class="text-accent-gold text-xs font-bold uppercase tracking-widest">Exclusivo</span>
<h3 class="text-white text-xl font-display font-bold mt-1">Navegación Privada</h3>
<div class="flex items-center gap-2 mt-4 text-white/80 text-xs font-bold uppercase tracking-tighter">
<span>Ver embarcaciones</span>
<span class="material-symbols-outlined text-sm">keyboard_double_arrow_down</span>
</div>
</div>
</a>
</div>
<div class="activity-anchor pt-12 border-t border-gray-100 dark:border-slate-800" id="detalles-camin-ronda">
<div class="flex flex-col lg:flex-row gap-12">
<div class="lg:w-7/12 space-y-8">
<div>
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase block mb-2">EXPERIENCIA DESTACADA</span>
<h2 class="text-4xl md:text-5xl font-display font-bold text-navy-luxury dark:text-white leading-tight">Rutas por el Camí de Ronda</h2>
<p class="text-lg text-gray-600 dark:text-gray-400 mt-6 leading-relaxed font-light">
                                    El Camí de Ronda es mucho más que un sendero; es la arteria que recorre el alma de la Costa Brava. Históricamente utilizado para la vigilancia del contrabando y el rescate de náufragos, hoy se presenta como una de las rutas de senderismo litoral más espectaculares del mundo.
                                </p>
<p class="text-lg text-gray-600 dark:text-gray-400 mt-4 leading-relaxed font-light">
                                    Desde el Ridaura Beach Resort, ofrecemos acceso directo a tramos exclusivos que serpentean entre pinos centenarios, calas de aguas turquesas inaccesibles por carretera y miradores naturales que cortan la respiración. Nuestra ruta recomendada le llevará desde S'Agaró hasta Platja d'Aro, un paseo por la arquitectura modernista y la naturaleza más pura.
                                </p>
</div>
<div class="grid grid-cols-1 sm:grid-cols-3 gap-6 py-8 border-y border-gray-100 dark:border-slate-800">
<div class="flex flex-col">
<span class="text-xs uppercase tracking-widest text-accent-gold font-bold mb-1">Dificultad</span>
<div class="flex items-center gap-1 text-navy-luxury dark:text-white">
<span class="material-symbols-outlined text-sm">signal_cellular_alt</span>
<span class="font-bold">Moderada / Baja</span>
</div>
</div>
<div class="flex flex-col">
<span class="text-xs uppercase tracking-widest text-accent-gold font-bold mb-1">Duración</span>
<div class="flex items-center gap-1 text-navy-luxury dark:text-white">
<span class="material-symbols-outlined text-sm">schedule</span>
<span class="font-bold">3 - 4 Horas</span>
</div>
</div>
<div class="flex flex-col">
<span class="text-xs uppercase tracking-widest text-accent-gold font-bold mb-1">Mejor época</span>
<div class="flex items-center gap-1 text-navy-luxury dark:text-white">
<span class="material-symbols-outlined text-sm">calendar_month</span>
<span class="font-bold">Todo el año</span>
</div>
</div>
</div>
<div>
<h4 class="text-xl font-display font-bold text-navy-luxury dark:text-white mb-4">Qué incluye la experiencia:</h4>
<ul class="space-y-3 text-gray-600 dark:text-gray-400">
<li class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary text-xl">check_circle</span>
<span>Guía local experto en historia y flora mediterránea.</span>
</li>
<li class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary text-xl">check_circle</span>
<span>Cesta de picnic gourmet con productos locales y cava.</span>
</li>
<li class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary text-xl">check_circle</span>
<span>Transporte de regreso al hotel desde el punto final de la ruta.</span>
</li>
</ul>
</div>
<div class="pt-6">
<button class="bg-primary text-white font-bold py-4 px-10 rounded-lg hover:bg-navy-luxury transition-all flex items-center gap-3 shadow-lg shadow-primary/20">
<span class="material-symbols-outlined">concierge</span>
<span>Reservar Actividad</span>
</button>
</div>
</div>
<div class="lg:w-5/12 space-y-6">
<div class="relative rounded-2xl overflow-hidden shadow-2xl h-[400px]">
<img alt="Acantilados Camí de Ronda" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuC1NvornxjBGa2e9ko8CalAHyhUwvSclskGNLZkoSG6oluL-uXr8RUGyFIoL-JRLHp6q56MApaH48Aosm3JFmw9MSISjvGK1LSnHMOTikB7wkPVyI4FbzxxNcEz-HDknqqEg1eDn56g30VKx0eTPHkbtpprCV_cMqyuVnfUkj9cTjB5q2ZIsH4icOp-x8EUUcUPGgHOvjaWmEiocKmWR40Sd9hZTl68GNtvNS2KSUXKbobQu9UFutRnzkJQuYszDXNbsCNxwOd2SWB0"/>
<div class="absolute inset-0 bg-gradient-to-t from-black/40 to-transparent"></div>
</div>
<div class="grid grid-cols-2 gap-4">
<div class="h-40 rounded-xl overflow-hidden shadow-lg group">
<img alt="Cala cristalina" class="w-full h-full object-cover transition-transform group-hover:scale-110" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDGAlrwwWQgm9mFvYgyH59FuW4VgnX2dwko-MfaWx5i6-5rQXwf15TY3kB7RdOitWCVu015iF45z4shzXBKTn0g_ix3iiCYynXnDBqpbMiP94L2roftG-YQIKvdOylmimdANmWpgvhGGJpPvHTzcbTgr96hfkwnQnOro1czX6YSN_90ZjX4BWjwYFil4F3JenCvPeZv0paApkd0ct2e-jfSLlp9KQ9XSio4z8w1y22XiZ0fpNBpYAc3o2msdUDisC9tTM_D2R1a8Jad"/>
</div>
<div class="h-40 rounded-xl overflow-hidden shadow-lg group">
<img alt="Mirador costero" class="w-full h-full object-cover transition-transform group-hover:scale-110" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAFSp2xIPkC--RGt_EGDCYSXtG0QJK3PfGXwVxTUfVAcNyK42e-FqZt0mMdi5ea4kOoYtZG6CpVSv7A6b0gt_1mTgohhiT_9vMy0W_zqMv13VWRIHgS1Q9l6r7USra1hEztFtSb8HnuEo-nWFH5dfCsHBUwZvjE17tOGx6B_czild56vtNlFIHraSvEvwhJb-UIauzti0trvoopZfmPQIHYmFyozDbU-UOfqgmxTVcBBklKIundvJVkNMnY9pZotJThV3qzgznO2cw3"/>
</div>
</div>
<div class="bg-navy-luxury p-8 rounded-2xl text-white">
<h4 class="font-display font-bold text-xl mb-4 text-accent-gold">Consejo del Conserje</h4>
<p class="italic text-white/80 font-light leading-relaxed">
                                    "Recomiendo iniciar la caminata al amanecer. La luz sobre los acantilados de granito rosado es inigualable y podrán disfrutar de la cala Sa Conca antes de que llegue el resto de visitantes."
                                </p>
</div>
</div>
</div>
</div>
</section>
<section class="bg-white dark:bg-slate-900 py-24 activity-anchor" id="featured-culture">
<div class="max-w-7xl mx-auto px-4">
<div class="flex flex-col lg:flex-row items-center gap-16">
<div class="w-full lg:w-1/2">
<div class="relative group">
<div class="absolute -top-4 -left-4 w-full h-full border-2 border-accent-gold/30 rounded-lg"></div>
<img alt="Museo Dalí en Figueres" class="relative z-10 w-full h-[600px] object-cover rounded-lg shadow-2xl" src="https://lh3.googleusercontent.com/aida-public/AB6AXuA7qA-PKJgcm9uqH2h8b2qygQ9-KIrWDVwJdKyAiLo2v4hWltuRpjtS074HJ35lUgres9VVC7irHCgkKUIosTH-4v0D4n2Hos0Zo59FKR5Q1O8Ucv3HWXX0YPyHhv-S-uV8JbjLTssUQDN1bPtd6KHgKGLyMI1Ag2WJY51-fySHsFQ2Y0v88dGu4I4drcw9xLJPPUrxUXtDCL7y9iZub3sR3AtLlBWZOiUXpmFoYDR_wdePPRHVKpDSPUQp3At13Cy3HEa6d3rRFBgn"/>
</div>
</div>
<div class="w-full lg:w-1/2 space-y-8">
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase">LEGADO SURREALISTA</span>
<h2 class="text-4xl md:text-5xl font-display font-bold text-navy-luxury dark:text-white leading-tight">Cultura y Museos: El Universo de Dalí</h2>
<p class="text-gray-600 dark:text-gray-400 text-lg leading-relaxed font-light">
                                Sumérjase en el universo surrealista visitando el Triángulo Daliniano. Desde el imponente Teatro-Museo de Figueres, concebido por el propio artista como un objeto surrealista gigante, hasta su casa-taller en Portlligat, donde el tiempo parece haberse detenido.
                            </p>
<p class="text-gray-600 dark:text-gray-400 text-lg font-light italic">
                                Organizamos accesos preferentes y guías especializados en historia del arte para una inmersión profunda y sin esperas.
                            </p>
<div class="pt-4 flex flex-col sm:flex-row gap-4">
<button class="bg-primary text-white font-bold py-4 px-8 rounded-lg hover:bg-navy-luxury transition-all flex items-center justify-center gap-2">
<span class="material-symbols-outlined">concierge</span>
<span>Reservar Actividad</span>
</button>
<button class="border border-primary text-primary font-bold py-4 px-8 rounded-lg hover:bg-primary/5 transition-all">
                                    Ver Itinerario Cultural
                                </button>
</div>
</div>
</div>
</div>
</section>
<section class="py-24 px-4 max-w-7xl mx-auto activity-anchor" id="navegacion-privada">
<div class="flex flex-col lg:flex-row-reverse gap-16 items-center">
<div class="lg:w-1/2">
<div class="rounded-2xl overflow-hidden shadow-2xl">
<img alt="Navegación Privada" class="w-full h-[500px] object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAFSp2xIPkC--RGt_EGDCYSXtG0QJK3PfGXwVxTUfVAcNyK42e-FqZt0mMdi5ea4kOoYtZG6CpVSv7A6b0gt_1mTgohhiT_9vMy0W_zqMv13VWRIHgS1Q9l6r7USra1hEztFtSb8HnuEo-nWFH5dfCsHBUwZvjE17tOGx6B_czild56vtNlFIHraSvEvwhJb-UIauzti0trvoopZfmPQIHYmFyozDbU-UOfqgmxTVcBBklKIundvJVkNMnY9pZotJThV3qzgznO2cw3"/>
</div>
</div>
<div class="lg:w-1/2 space-y-6">
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase">ALTA MAR</span>
<h2 class="text-4xl md:text-5xl font-display font-bold text-navy-luxury dark:text-white leading-tight">Navegación Privada por Calas Recónditas</h2>
<p class="text-gray-600 dark:text-gray-400 text-lg leading-relaxed font-light">
                            Descubra la Costa Brava desde su mejor ángulo: el mar. Ponemos a su disposición una flota de yates y veleros clásicos con tripulación experta para explorar los rincones que solo son accesibles desde el agua.
                        </p>
<div class="bg-background-light dark:bg-slate-800 p-6 rounded-xl border-l-4 border-accent-gold">
<p class="text-navy-luxury dark:text-white font-medium italic">"Ideal para parejas que buscan intimidad o familias que desean un día de snorkel y relax total en las Islas Medes."</p>
</div>
<div class="pt-4">
<button class="bg-primary text-white font-bold py-4 px-10 rounded-lg hover:bg-navy-luxury transition-all flex items-center gap-3">
<span class="material-symbols-outlined">concierge</span>
<span>Reservar Actividad</span>
</button>
</div>
</div>
</div>
</section>
<section class="bg-navy-luxury py-24 text-white text-center">
<div class="max-w-4xl mx-auto px-4">
<span class="material-symbols-outlined text-6xl mb-6 text-accent-gold">concierge</span>
<h2 class="text-4xl md:text-5xl font-display font-bold mb-6">¿Busca una experiencia a medida?</h2>
<p class="text-white/70 text-lg mb-10 max-w-2xl mx-auto font-light leading-relaxed">Nuestro equipo de Guest Experience está especializado en diseñar itinerarios únicos basados en sus preferencias personales. Permítanos hacer realidad sus deseos.</p>
<div class="flex flex-col sm:flex-row gap-4 justify-center">
<button class="bg-accent-gold hover:bg-white hover:text-navy-luxury transition-all text-white font-bold py-5 px-12 rounded-lg text-lg">
                            Contactar con Conserjería
                        </button>
<button class="bg-white/10 hover:bg-white/20 transition-all text-white font-bold py-5 px-12 rounded-lg text-lg">
                            Descargar Dossier de Actividades
                        </button>
</div>
</div>
</section>
</main>
<div class="fixed bottom-8 right-8 z-[60] chatbot-container flex flex-col items-end">
<div class="chat-window mb-6 w-80 md:w-96 bg-white dark:bg-navy-luxury rounded-2xl shadow-2xl border border-gray-100 dark:border-slate-800 overflow-hidden">
<div class="bg-navy-luxury dark:bg-slate-900 p-6 flex items-center gap-4">
<div class="size-10 rounded-full bg-accent-gold/20 flex items-center justify-center text-accent-gold">
<span class="material-symbols-outlined">smart_toy</span>
</div>
<div>
<h4 class="text-white font-display font-bold text-sm">Asistente Premium</h4>
<p class="text-white/60 text-[10px] uppercase tracking-widest font-bold">En línea • Conserjería Digital</p>
</div>
</div>
<div class="p-6 h-64 overflow-y-auto bg-slate-50 dark:bg-background-dark/30 space-y-4">
<div class="flex gap-3">
<div class="size-8 rounded-full bg-navy-luxury dark:bg-accent-gold flex-shrink-0 flex items-center justify-center">
<span class="material-symbols-outlined text-white text-sm">auto_awesome</span>
</div>
<div class="bg-white dark:bg-slate-800 p-3 rounded-2xl rounded-tl-none shadow-sm">
<p class="text-sm text-gray-700 dark:text-gray-300">Bienvenido, Sr./Sra. ¿En qué puedo asistirle hoy con sus actividades en la Costa Brava?</p>
</div>
</div>
</div>
<div class="p-4 border-t border-gray-100 dark:border-slate-800 bg-white dark:bg-navy-luxury">
<div class="flex flex-wrap gap-2 mb-4">
<button class="text-xs py-2 px-4 rounded-full border border-accent-gold/30 hover:bg-accent-gold/10 text-accent-gold transition-all">Sugerencias personalizadas</button>
<button class="text-xs py-2 px-4 rounded-full border border-accent-gold/30 hover:bg-accent-gold/10 text-accent-gold transition-all">¿Cómo reservar una excursión?</button>
</div>
<div class="relative">
<input class="w-full bg-background-light dark:bg-slate-800 border-none rounded-xl py-3 px-4 text-sm focus:ring-1 focus:ring-accent-gold pr-12" placeholder="Escriba su mensaje..." type="text"/>
<button class="absolute right-3 top-1/2 -translate-y-1/2 text-primary">
<span class="material-symbols-outlined">send</span>
</button>
</div>
</div>
</div>
<button class="group relative flex items-center justify-center size-16 bg-navy-luxury hover:bg-primary transition-all rounded-full shadow-2xl overflow-hidden ring-4 ring-white/10">
<span class="material-symbols-outlined text-accent-gold text-3xl group-hover:scale-110 transition-transform">assistant</span>
<div class="absolute inset-0 bg-accent-gold/5 opacity-0 group-hover:opacity-100 transition-opacity"></div>
</button>
</div>
<footer class="bg-white dark:bg-background-dark border-t border-gray-100 dark:border-gray-800 py-16 px-4 md:px-10">
<div class="max-w-7xl mx-auto">
<div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
<div class="col-span-1 md:col-span-1">
<div class="flex items-center gap-3 mb-6">
<div class="text-primary size-8">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<span class="font-display font-bold text-xl tracking-tight">Ridaura</span>
</div>
<p class="text-gray-500 dark:text-gray-400 text-sm leading-relaxed">Un refugio de lujo frente al mar donde la elegancia y la naturaleza convergen para crear recuerdos inolvidables.</p>
</div>
<div>
<h5 class="font-display font-bold text-navy-luxury dark:text-white mb-6">Explorar</h5>
<ul class="space-y-4 text-sm text-gray-500 dark:text-gray-400">
<li><a class="hover:text-primary transition-colors" href="#">Habitaciones &amp; Suites</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Restaurante Arrels</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Bienestar &amp; Spa</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Eventos Privados</a></li>
</ul>
</div>
<div>
<h5 class="font-display font-bold text-navy-luxury dark:text-white mb-6">Experiencias</h5>
<ul class="space-y-4 text-sm text-gray-500 dark:text-gray-400">
<li><a class="hover:text-primary transition-colors" href="#">Rutas de Senderismo</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Tours de Vino</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Deportes Náuticos</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Golf &amp; Leisure</a></li>
</ul>
</div>
<div>
<h5 class="font-display font-bold text-navy-luxury dark:text-white mb-6">Contacto</h5>
<ul class="space-y-4 text-sm text-gray-500 dark:text-gray-400">
<li class="flex items-center gap-2"><span class="material-symbols-outlined text-sm">location_on</span> Costa Brava, Girona, España</li>
<li class="flex items-center gap-2"><span class="material-symbols-outlined text-sm">call</span> +34 972 000 000</li>
<li class="flex items-center gap-2"><span class="material-symbols-outlined text-sm">mail</span> reservations@ridauraresort.com</li>
</ul>
</div>
</div>
<div class="pt-8 border-t border-gray-100 dark:border-gray-800 flex flex-col md:flex-row justify-between items-center gap-6">
<p class="text-xs text-gray-400">© 2024 Ridaura Beach Resort. Todos los derechos reservados.</p>
<div class="flex gap-6 text-xs text-gray-400">
<a class="hover:text-primary" href="#">Aviso Legal</a>
<a class="hover:text-primary" href="#">Privacidad</a>
<a class="hover:text-primary" href="#">Cookies</a>
</div>
<div class="flex gap-4">
<span class="material-symbols-outlined cursor-pointer hover:text-primary text-gray-400">camera_alt</span>
<span class="material-symbols-outlined cursor-pointer hover:text-primary text-gray-400">share</span>
<span class="material-symbols-outlined cursor-pointer hover:text-primary text-gray-400">language</span>
</div>
</div>
</div>
</footer>
</div>

</body></html>[code.html](https://github.com/user-attachments/files/25154392/code.html)
=<!DOCTYPE html>
<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="widt<!DOCTYPE html>

<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Packs de Estancia y Bienestar Exclusive | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@200;300;400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#0f49bd",
                        "background-light": "#fbfbfd",
                        "background-dark": "#101622",
                    },
                    fontFamily: {
                        "display": ["Manrope", "sans-serif"]
                    },
                    borderRadius: {"DEFAULT": "0.5rem", "lg": "1rem", "xl": "1.5rem", "full": "9999px"},
                },
            },
        }
    </script>
<style>
        body { font-family: 'Manrope', sans-serif; }
        .experience-card:nth-child(even) { flex-direction: row-reverse; }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#111318] dark:text-white transition-colors duration-300">
<div class="relative flex min-h-screen flex-col overflow-x-hidden">
<!-- Navigation Bar -->
<header class="sticky top-0 z-50 flex items-center justify-between border-b border-[#f0f2f4] dark:border-[#2a303c] bg-white/80 dark:bg-background-dark/80 backdrop-blur-md px-6 md:px-20 py-4">
<div class="flex items-center gap-3">
<div class="text-primary size-8">
<svg fill="none" viewbox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h2 class="text-lg font-extrabold tracking-tight">Ridaura Beach Resort</h2>
</div>
<nav class="hidden lg:flex items-center gap-10">
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Suites</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Wellness</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-semibold hover:text-primary transition-colors" href="#">Entorno</a>
<button class="bg-primary hover:bg-primary/90 text-white px-6 py-2.5 rounded-xl text-sm font-bold transition-all shadow-lg shadow-primary/20">
                    Reservar Ahora
                </button>
</nav>
<div class="lg:hidden">
<span class="material-symbols-outlined text-3xl">menu</span>
</div>
</header>
<!-- Hero Section -->
<section class="relative h-[70vh] w-full flex items-center justify-center text-center px-4 overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-1000 scale-105" data-alt="Costa Brava coastal sunrise view from a luxury balcony" style='background-image: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.5)), url("https://lh3.googleusercontent.com/aida-public/AB6AXuCeLKdnPI-0TO24cMDih8rft9qspY5TvPx-hPqPrM_RcpS-DasLOW6iKnUxhi3bIbcGxvyS9LU10Yrz8y60TTgyrb8swmgfM7SvmF6bpY-RtfaThtumWmCzYiIcF-5ph-vIUJi4GEjwP5-Mqc8Curd2HZk_gPCH0uo5aTJLkOt3wDm1Irp2ZDhuOgQOCRVu2meJHvkTSftj9yLvOmmMSwvXQVJCwNayBDpBEgals3Bjc_Dx2x012Yd0BaYWQlerAWGkM4jBMbmFg2r9");'>
</div>
<div class="relative z-10 max-w-4xl space-y-6">
<h1 class="text-white text-5xl md:text-7xl font-black leading-tight tracking-tight px-4">
                    Packs de Estancia y <br/><span class="text-primary-light">Bienestar Exclusive</span>
</h1>
<p class="text-white/90 text-lg md:text-xl font-medium max-w-2xl mx-auto px-4 leading-relaxed">
                    Sumerja sus sentidos en la serenidad de la Costa Brava con nuestras experiencias de lujo personalizadas.
                </p>
<div class="pt-8">
<button class="bg-white text-primary hover:bg-primary hover:text-white px-10 py-4 rounded-full text-base font-bold transition-all transform hover:scale-105 shadow-2xl">
                        Explorar la Colección
                    </button>
</div>
</div>
</section>
<!-- Introduction -->
<div class="max-w-7xl mx-auto px-6 pt-24 pb-12 text-center">
<h2 class="text-3xl md:text-4xl font-bold tracking-tight mb-4">Nuestras Experiencias de Bienestar</h2>
<div class="h-1 w-20 bg-primary mx-auto rounded-full"></div>
<p class="mt-6 text-slate-500 dark:text-slate-400 max-w-2xl mx-auto text-lg">
                Diseñados para aquellos que buscan un equilibrio perfecto entre relajación profunda y la excelencia de la hospitalidad mediterránea.
            </p>
</div>
<!-- Experience 1: Escapada Zen Mediterránea -->
<section class="max-w-7xl mx-auto px-6 py-16">
<div class="experience-card flex flex-col lg:flex-row items-stretch gap-12 bg-white dark:bg-[#1a2131] rounded-3xl overflow-hidden shadow-sm border border-slate-100 dark:border-slate-800">
<div class="lg:w-1/2 aspect-[4/3] lg:aspect-auto relative overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center hover:scale-110 transition-transform duration-700" data-alt="Close up of essential oils and massage stones near water" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuBRSIWgx8lYvMdNpVVBVT4BFWm9d21Ij2TwcB6KBrm0f8DuxAvvKxqpMHuuauS0u6tv9O6z-CmsFaVN03L3m8LwCZeuaypYB3ryEzVwvUE-z58YZR5rsYr3MUD0llg9kTcXvTB0J8ID0l6qiF45tCnCaU1or7trV9MPxrs73_aVApM5SX_3qWkZAdenEtlZSb5i6CDyWbgAtBuwQ-snPbepqMbbXDZHNozMRTvZmP_aSrs37qk7LF1WCCT35L_gXV4IMDww6Y1BEXnA");'></div>
</div>
<div class="lg:w-1/2 p-8 lg:p-16 flex flex-col justify-center">
<div class="flex gap-2 mb-6">
<span class="px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-bold uppercase tracking-widest">Equilibrio</span>
</div>
<h3 class="text-3xl font-bold mb-6">Escapada Zen Mediterránea</h3>
<p class="text-slate-600 dark:text-slate-300 text-lg mb-8 leading-relaxed">
                        Un refugio de paz diseñado para armonizar cuerpo y mente a través de los elementos curativos del mar.
                    </p>
<ul class="space-y-4 mb-10">
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">hotel_class</span>
                            Alojamiento en Suite Superior con vistas al Mediterráneo
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">spa</span>
                            Ritual de Baños de Sal de 90 minutos y masaje craneal
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">self_improvement</span>
                            Clase privada de Yoga al amanecer en el deck frente al mar
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">restaurant</span>
                            Desayuno buffet artesanal con productos locales del Empordà
                        </li>
</ul>
<button class="bg-primary text-white px-8 py-4 rounded-xl font-bold hover:shadow-xl hover:shadow-primary/30 transition-all w-fit">
                        Reservar Experiencia
                    </button>
</div>
</div>
</section>
<!-- Experience 2: Renacimiento Total (Alternating) -->
<section class="max-w-7xl mx-auto px-6 py-16">
<div class="experience-card flex flex-col lg:flex-row-reverse items-stretch gap-12 bg-white dark:bg-[#1a2131] rounded-3xl overflow-hidden shadow-sm border border-slate-100 dark:border-slate-800">
<div class="lg:w-1/2 aspect-[4/3] lg:aspect-auto relative overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center hover:scale-110 transition-transform duration-700" data-alt="Luxury hydrotherapy pool with steam and elegant architecture" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuCyQ-Q-YYPtCypjL3RQLzjMwxnxtyeee52MxvCapK8KEfNIhuUK0zBZh95RJ_Ddaw8B7KIxlU5RfcsU5ttQmq4flT6aMQNZMjxDzj2SGxKBfMQ7UALyNZIDgfEjIWk4AHdw3gX4XlLqjymR-fYz9clKhfMwZBqIzHkjklIOH4yGvyu4mMyfNboJ0JkwjayFNUlk8AA9So5bgNft2qUpEHpByLThUqWP5sGIymHBRCWpz5qTLNjDtUyTgOv0q86Frzetj2waTB4AmQuw");'></div>
</div>
<div class="lg:w-1/2 p-8 lg:p-16 flex flex-col justify-center">
<div class="flex gap-2 mb-6">
<span class="px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-bold uppercase tracking-widest">Vitalidad</span>
</div>
<h3 class="text-3xl font-bold mb-6">Renacimiento Total en la Costa Brava</h3>
<p class="text-slate-600 dark:text-slate-300 text-lg mb-8 leading-relaxed">
                        Rejuvenezca con nuestro programa detox integral y circuitos termales avanzados en un entorno inigualable.
                    </p>
<ul class="space-y-4 mb-10">
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">fitness_center</span>
                            Programa Wellness personalizado por nuestros terapeutas
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">pool</span>
                            Acceso ilimitado al Circuito de Aguas Termales Exclusive
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">restaurant_menu</span>
                            Cena degustación Detox con productos KM0 del Empordà
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">clean_hands</span>
                            Tratamiento facial hidratante con algas marinas naturales
                        </li>
</ul>
<button class="bg-primary text-white px-8 py-4 rounded-xl font-bold hover:shadow-xl hover:shadow-primary/30 transition-all w-fit">
                        Reservar Experiencia
                    </button>
</div>
</div>
</section>
<!-- Experience 3: Romance & Spa -->
<section class="max-w-7xl mx-auto px-6 py-16">
<div class="experience-card flex flex-col lg:flex-row items-stretch gap-12 bg-white dark:bg-[#1a2131] rounded-3xl overflow-hidden shadow-sm border border-slate-100 dark:border-slate-800">
<div class="lg:w-1/2 aspect-[4/3] lg:aspect-auto relative overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center hover:scale-110 transition-transform duration-700" data-alt="A couple relaxing in a hot tub with champagne under moonlight" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuAQHeAAH4a2vxvgU9R6e8T5F9z9z_UXvh-5r1VEItlOH-MlGdOPOuKXBtmq4R1B__RvDnXSaHbK13qh7pP-t_k0fUSJCAPRM0j2afx7SnkAXD2P7YjmRd_C31WrEOriOvTkQnypN6gtvj0f7aC-8VeqqkrxgJqn4ABbYvAgPldjGh2xQT-FbqyIUrpmdBCjh8x3z9RGYrScuRe2g_diEKRMa7pT19MGXIx94dakQutp5KYEVcQ2ato8Upcc6fH2OBHiKDhbn8vxbKEZ");'></div>
</div>
<div class="lg:w-1/2 p-8 lg:p-16 flex flex-col justify-center">
<div class="flex gap-2 mb-6">
<span class="px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-bold uppercase tracking-widest">Conexión</span>
</div>
<h3 class="text-3xl font-bold mb-6">Romance &amp; Spa bajo las Estrellas</h3>
<p class="text-slate-600 dark:text-slate-300 text-lg mb-8 leading-relaxed">
                        Una experiencia sensorial nocturna diseñada exclusivamente para parejas que buscan intimidad y lujo.
                    </p>
<ul class="space-y-4 mb-10">
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">bed</span>
                            Suite Grand Luxury con decoración romántica y champagne
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">nightlight</span>
                            Acceso privado al Spa después de las 22:00h (60 min)
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">celebration</span>
                            Cena privada en la terraza de su suite servida por chef personal
                        </li>
<li class="flex items-center gap-3 text-sm font-medium">
<span class="material-symbols-outlined text-primary text-xl">volunteer_activism</span>
                            Masaje en pareja con aceites calientes de esencia mediterránea
                        </li>
</ul>
<button class="bg-primary text-white px-8 py-4 rounded-xl font-bold hover:shadow-xl hover:shadow-primary/30 transition-all w-fit">
                        Reservar Experiencia
                    </button>
</div>
</div>
</section>
<!-- CTA Section -->
<section class="bg-primary/5 dark:bg-primary/10 py-24 mt-12">
<div class="max-w-4xl mx-auto px-6 text-center">
<h2 class="text-3xl font-bold mb-6">¿Desea una experiencia a medida?</h2>
<p class="text-slate-600 dark:text-slate-400 text-lg mb-10">
                    Nuestro equipo de Wellness Concierge está a su disposición para personalizar su estancia según sus necesidades específicas de salud y descanso.
                </p>
<div class="flex flex-col sm:flex-row gap-4 justify-center">
<button class="flex items-center justify-center gap-2 bg-primary text-white px-8 py-4 rounded-xl font-bold transition-all hover:bg-primary/90">
<span class="material-symbols-outlined">call</span>
                        Contactar con Concierge
                    </button>
<button class="flex items-center justify-center gap-2 border-2 border-primary text-primary px-8 py-4 rounded-xl font-bold transition-all hover:bg-primary/5">
<span class="material-symbols-outlined">mail</span>
                        Solicitar Presupuesto
                    </button>
</div>
</div>
</section>
<!-- Footer -->
<footer class="bg-white dark:bg-background-dark border-t border-slate-100 dark:border-slate-800 py-16 px-6">
<div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
<div class="col-span-1 md:col-span-2 space-y-6">
<div class="flex items-center gap-3">
<div class="text-primary size-8">
<svg fill="none" viewbox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h2 class="text-xl font-extrabold tracking-tight">Ridaura Beach Resort</h2>
</div>
<p class="text-slate-500 max-w-sm">
                        La excelencia del bienestar en el corazón de la Costa Brava. Una fusión de lujo mediterráneo y salud integral.
                    </p>
</div>
<div>
<h4 class="font-bold mb-6">Navegación</h4>
<ul class="space-y-4 text-slate-500 text-sm">
<li><a class="hover:text-primary transition-colors" href="#">Habitaciones &amp; Suites</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Wellness &amp; Spa</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Gastronomía</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Eventos</a></li>
</ul>
</div>
<div>
<h4 class="font-bold mb-6">Contacto</h4>
<ul class="space-y-4 text-slate-500 text-sm">
<li class="flex items-start gap-2">
<span class="material-symbols-outlined text-sm pt-1">location_on</span>
                            Passeig del Mar, s/n<br/>S'Agaró, Costa Brava
                        </li>
<li class="flex items-center gap-2">
<span class="material-symbols-outlined text-sm">call</span>
                            +34 972 000 000
                        </li>
</ul>
</div>
</div>
<div class="max-w-7xl mx-auto mt-16 pt-8 border-t border-slate-100 dark:border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-400 text-xs uppercase tracking-widest font-semibold">
<p>© 2024 Ridaura Beach Resort. Todos los derechos reservados.</p>
<div class="flex gap-8">
<a class="hover:text-primary transition-colors" href="#">Privacidad</a>
<a class="hover:text-primary transition-colors" href="#">Cookies</a>
<a class="hover:text-primary transition-colors" href="#">Términos</a>
</div>
</div>
</footer>
</div>
</body></html>[code.html](https://github.com/user-attachments/files/25154391/code.html)
h=device-width, initial-scale=1.0" name="viewport"/>
<title>Experiencias y Bienestar | Ridaura Beach Resort Costa Brava</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#b08d57",
                        "background-light": "#fdfbf7",
                        "background-dark": "#101822",
                    },
                    fontFamily: {
                        "display": ["Plus Jakarta Sans"]
                    },
                    borderRadius: {"DEFAULT": "0.25rem", "lg": "0.5rem", "xl": "0.75rem", "full": "9999px"},
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        body { font-family: 'Plus Jakarta Sans', sans-serif; }
        .gradient-golden {
            background: linear-gradient(180deg, rgba(253, 251, 247, 1) 0%, rgba(176, 141, 87, 0.08) 100%);
        }
        .dark .gradient-golden {
            background: linear-gradient(180deg, #101822 0%, #1c140a 100%);
        }
        .hero-overlay {
            background: linear-gradient(to bottom, rgba(0,0,0,0.1) 0%, rgba(0,0,0,0.5) 100%);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#1c1917] dark:text-gray-100 transition-colors duration-300">
<button class="fixed bottom-8 right-8 z-50 flex items-center gap-2 bg-primary text-white px-6 py-4 rounded-full shadow-2xl hover:scale-105 transition-transform">
<span class="material-symbols-outlined">contact_support</span>
<span class="font-bold text-sm tracking-wide uppercase">Solicitar Información</span>
</button>
<div class="relative flex min-h-screen flex-col">
<header class="sticky top-0 z-40 w-full border-b border-solid border-[#e7e5e4] dark:border-gray-800 bg-white/90 dark:bg-background-dark/80 backdrop-blur-md px-10 py-3">
<div class="max-w-[1200px] mx-auto flex items-center justify-between">
<div class="flex items-center gap-4 text-[#1c1917] dark:text-white">
<div class="size-6 text-primary">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<g clip-path="url(#clip0_6_319)">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</g>
<defs><clipPath id="clip0_6_319"><rect fill="white" height="48" width="48"></rect></clipPath></defs>
</svg>
</div>
<h2 class="text-lg font-bold leading-tight tracking-widest uppercase">Ridaura</h2>
</div>
<div class="flex flex-1 justify-end gap-10">
<nav class="hidden md:flex items-center gap-9">
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Habitaciones</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-bold text-primary border-b-2 border-primary" href="#">Bienestar</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Experiencias</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Ubicaciones</a>
</nav>
<button class="bg-primary hover:opacity-90 text-white text-sm font-bold px-6 py-2.5 rounded-lg transition-all">
                    Reservar
                </button>
</div>
</div>
</header>
<section class="relative h-[70vh] w-full overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuA2CK_q3EYZ8z0_hKFsHZXCuhGivzg4-r144SwE9LnsGu1BrNPQrw76G0Ya0LDwvNWFQDT-FK8huFeDUYeXMtC9QZzuCSs3abjr2DsqBp6HLH5bQw0hQj4t9JguC18e_o-AJK9z13GdwE_q962dZlAthsmlICtz6X7lLXaasiSJlFZJN7j_J7bjkBOKqRnWXYtkFz7K6Z9KI9l8Ke22cSDRKpgTNno4Kf-xZQ2W72a3uy_7TGHBtqJDYT56cTKbGmztdRQjrOVEpI5P');">
<div class="absolute inset-0 hero-overlay"></div>
</div>
<div class="relative flex h-full flex-col items-center justify-center text-center px-4">
<span class="text-white/80 uppercase tracking-[0.4em] text-sm mb-4">Costa Brava Luxury</span>
<h1 class="text-white text-5xl md:text-8xl font-extrabold tracking-tight mb-6">
                Experiencias Elevadas
            </h1>
<p class="text-white/90 text-lg md:text-2xl font-light max-w-3xl leading-relaxed">
                Descubra un santuario donde el ritmo del Mediterráneo se funde con el bienestar absoluto bajo la luz dorada de Cataluña.
            </p>
</div>
</section>
<div class="flex justify-center -mt-8 relative z-10 px-4">
<div class="bg-white dark:bg-background-dark p-1.5 rounded-xl shadow-xl flex gap-1 border border-stone-100 dark:border-gray-800">
<button class="px-8 py-3 rounded-lg bg-primary text-white font-bold text-sm">
                S'Agaró Luxury
            </button>
<button class="px-8 py-3 rounded-lg text-stone-500 hover:bg-stone-50 dark:hover:bg-gray-800 font-semibold text-sm transition-colors">
                Begur Exclusive
            </button>
</div>
</div>
<main class="flex-1 py-24 overflow-hidden">
<section class="max-w-[1200px] mx-auto px-4 mb-32">
<div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
<div class="order-2 lg:order-1 flex flex-col gap-6">
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase">Naturaleza y Deporte</span>
<h2 class="text-4xl md:text-5xl font-bold leading-tight dark:text-white">Rutas por el Camí de Ronda</h2>
<p class="text-stone-600 dark:text-gray-400 text-lg leading-relaxed">
                        Explore los senderos más emblemáticos de la costa catalana. Recorra los acantilados que conectan calas escondidas, pinos centenarios y aguas turquesas en una travesía guiada que captura la esencia más pura de la Costa Brava.
                    </p>
<div class="flex flex-col gap-4 mt-4">
<div class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary">explore</span>
<div>
<h4 class="font-bold dark:text-gray-200">Guía Especialista</h4>
<p class="text-sm text-stone-500">Historia y geología local durante el recorrido.</p>
</div>
</div>
<div class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary">landscape</span>
<div>
<h4 class="font-bold dark:text-gray-200">Vistas Panorámicas</h4>
<p class="text-sm text-stone-500">Acceso exclusivo a miradores reservados.</p>
</div>
</div>
</div>
<button class="mt-4 flex items-center gap-2 text-primary font-bold group">
                        Ver Itinerarios <span class="material-symbols-outlined group-hover:translate-x-1 transition-transform">arrow_forward</span>
</button>
</div>
<div class="order-1 lg:order-2">
<div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-[4/5]">
<div class="absolute inset-0 bg-primary/5 mix-blend-overlay"></div>
<img alt="Camí de Ronda" class="w-full h-full object-cover transform hover:scale-105 transition-duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCFxQPYw6VtcwIZ4s5U4lzAv6qjGDxIxO-q0wvtylUtVVaDuRp4p67PQSO1i3g-Y2WUztZhmkC2ES50CJMwq0_bwl6gfLJ3Cf6Sf_i_RIFvcxPvLujrLbFmFu3YBqLPssC4a1fHTeLR_wUjwqzaqssmTgcd0s5fVBdRwatmxK5kcXEEz10QDYh5iSVEV7b4DFVo0stnQBHRUWqiAuctJOl6FV0cYctVxsxSVcduNagvA8LUe-fz_RjM6uZ5SL3cN6Q7coSYgyjai4qo"/>
</div>
</div>
</div>
</section>
<div class="gradient-golden py-20">
<section class="max-w-[1200px] mx-auto px-4 mb-32">
<div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
<div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-[4/5]">
<img alt="Cena frente a las Islas Medes" class="w-full h-full object-cover transform hover:scale-105 transition-duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCIPXve6FLkRVW8lMrbc3bI-L3WOhbz8IaQN6q0mU9H6ttZRxHmDVBzinbGyaz3oWmNVXbM6qmXk1oUL5F7NgLpxtprJrYLrdQWPEWaFrVG9GlU1lzSoJkuK9JM-tL2psgeTJ2xTmlaxjT1HGFuIioQUaN3sZqXe0At6qLdK56vFRqpOKA3kjCQTCVpiYNA1ck1CArvMj429uVrrFjGhZoRwUfoQFMY3v2kzzhIyY8KgoKbv-eJiMHZno157c_md_GfOKmdaxOIYtEZ"/>
<div class="absolute bottom-6 left-6 bg-white/95 dark:bg-background-dark/95 p-6 rounded-lg backdrop-blur border border-primary/20 shadow-xl">
<p class="text-xs font-bold uppercase tracking-wider text-primary">Velada Exclusiva</p>
<p class="text-sm dark:text-white font-medium">Atardecer frente a las Medes</p>
</div>
</div>
<div class="flex flex-col gap-6">
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase">Arte Culinario</span>
<h2 class="text-4xl md:text-5xl font-bold leading-tight dark:text-white">Cenas frente a las Islas Medes</h2>
<p class="text-stone-600 dark:text-gray-400 text-lg leading-relaxed">
                            Disfrute de una cena privada bajo la luz dorada del atardecer. Con la silueta de la reserva marina de las Islas Medes en el horizonte, deguste un menú degustación diseñado por nuestro chef ejecutivo con el mejor producto de la lonja local.
                        </p>
<ul class="space-y-4 mt-2">
<li class="flex items-center gap-3 text-stone-700 dark:text-gray-300">
<span class="size-2 rounded-full bg-primary/40"></span> Marisco fresco de la lonja de Palamós
                            </li>
<li class="flex items-center gap-3 text-stone-700 dark:text-gray-300">
<span class="size-2 rounded-full bg-primary/40"></span> Selección personalizada de sumiller
                            </li>
<li class="flex items-center gap-3 text-stone-700 dark:text-gray-300">
<span class="size-2 rounded-full bg-primary/40"></span> Servicio de mayordomo privado
                            </li>
</ul>
<button class="mt-4 flex items-center gap-2 text-primary font-bold group">
                            Reservar Velada <span class="material-symbols-outlined group-hover:translate-x-1 transition-transform">arrow_forward</span>
</button>
</div>
</div>
</section>
</div>
<section class="max-w-[1200px] mx-auto px-4">
<div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
<div class="flex flex-col gap-6">
<span class="text-primary font-bold tracking-[0.2em] text-xs uppercase">Aventura en el Mar</span>
<h2 class="text-4xl md:text-5xl font-bold leading-tight dark:text-white">Navegación Privada por la Costa</h2>
<p class="text-stone-600 dark:text-gray-400 text-lg leading-relaxed">
                        Trace su propio rumbo a través de las aguas zafiro. Ya sea buscando calas vírgenes para nadar o un glamuroso crucero al atardecer, nuestra flota de yates de lujo ofrece una experiencia marítima inigualable.
                    </p>
<div class="grid grid-cols-2 gap-4 mt-6">
<div class="p-6 bg-white dark:bg-gray-800 rounded-xl shadow-sm border border-stone-100 dark:border-gray-700">
<span class="material-symbols-outlined text-primary text-3xl mb-2">directions_boat</span>
<h4 class="font-bold mb-1 dark:text-white">Alquiler de Día</h4>
<p class="text-xs text-stone-500">Tour costero y snorkel</p>
</div>
<div class="p-6 bg-white dark:bg-gray-800 rounded-xl shadow-sm border border-stone-100 dark:border-gray-700">
<span class="material-symbols-outlined text-primary text-3xl mb-2">sailing</span>
<h4 class="font-bold mb-1 dark:text-white">Crucero de Lujo</h4>
<p class="text-xs text-stone-500">Champagne y aperitivos</p>
</div>
</div>
</div>
<div class="relative">
<div class="rounded-2xl overflow-hidden shadow-2xl aspect-[4/5]">
<img alt="Yate de lujo" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDU7G5ywiVpXxjjW4Z1Ir127tMUrfjlu0mkk9crOs_JjOVUAV1vtRCQfpY-DgDLoNG_BxbGN6zib02lTdX-dlxSjtl2zojKEbf_-L9C9Qp7LpKe12G3894bMyerbKZFGH7o3aR_kkytvx8r5TJHYYVaPuP3OgkI8PcK42l1ha5hynziDwsYlYYWd8miygoHjCvoYpJ2MDeso1_Y_bM8ae9acsZeQrz029_nLfTZV_hJBZcbk-74Ud_kql3c-KkG44DwpxmjhO6edd6g"/>
</div>
<div class="absolute -bottom-6 -right-6 w-48 h-48 rounded-2xl overflow-hidden border-8 border-white dark:border-background-dark shadow-xl hidden xl:block">
<img alt="Relax en el mar" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDnPc5vtRGuX_Toe9m58ZGUua6lqjSn4TBKuO62CCFNi2bZEobKi0YNbyQgVMxWcWXT1zpGX1zir-mJA-FYp10RhLGtZPX3PNkgSC4r3PoNqy1xl2irrx7NZh7UttWCIiGYGeKxBf1Xm89fOkStN4_soR-VVRL-4MYsnI30aZFaGsPSz9geMqDiiLZ13hXG5A67ZktLek6O19vj4Ib4jLB-btRh4IerqYS1bUE15GMwRAfbl-0wJK-byl6xp6WyY7Z7nwe8yzFmBdOD"/>
</div>
</div>
</div>
</section>
</main>
<section class="bg-[#f8f7f5] dark:bg-gray-900/50 py-24 px-4">
<div class="max-w-[1200px] mx-auto">
<div class="text-center mb-16">
<h3 class="text-3xl font-bold mb-4 dark:text-white">Más por Descubrir</h3>
<p class="text-stone-500 max-w-xl mx-auto">Enriquezca su estancia con nuestra selección curada de actividades diarias y cultura local.</p>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
<div class="group bg-white dark:bg-background-dark rounded-xl p-4 shadow-sm hover:shadow-md transition-all">
<div class="aspect-square rounded-lg overflow-hidden mb-4">
<img alt="Cata de vinos" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDjwx4osluqa0yxrM5b2xuUsZjgd8pIU-RXk7uukpQ0AUt9EzOEPWzyyV_aICuyFjeJot4OQRo_qSk8e8JzFW7pU4_PpsI-m6lklJ9NkPQ6m1Jx6aKJ5kdem8tcpy0AcVSJ756SYfMAd9cnQlUf5wJvE8mDILGZqVYe_3ROiWVNPhbOybsGCX4E6S117A7V7FfTbfPtE3oX58j-gZf-ZRuu9Lb3iK5YzWVm64Pn69DIApz7C_kq5cSrtTQM2-CLUleYRep5aLMkq_QZ"/>
</div>
<h4 class="font-bold text-lg dark:text-white">Cata de Vinos del Empordà</h4>
<p class="text-sm text-stone-500">Degustación de DO Empordà con sumiller</p>
</div>
<div class="group bg-white dark:bg-background-dark rounded-xl p-4 shadow-sm hover:shadow-md transition-all">
<div class="aspect-square rounded-lg overflow-hidden mb-4">
<img alt="Padel" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDApSaO2Q_VAnGdsDbL_YbK26Ks2I7dNRbaywz6qQ6FV5wkroUzQDdXGIx5RnJMwCTbItHmqQOdg9U1-SkYr6X2BKnBYKZS28vEexmvfqtUDIWFCeGTT_2Feh0Q5qpLI0YJaqaE80B4qQTkxeTrYwViBB4EgqcgmonqCXjFqdduvKrdJ_khl0u693igymOqMg4hoxRra3TV2prXKtglzRZwlQFNDeNo4h2xZYSR48iN2-7gXzhwtRT6rXekVycJt4kUqoAkFQgn8jAw"/>
</div>
<h4 class="font-bold text-lg dark:text-white">Pádel &amp; Tenis</h4>
<p class="text-sm text-stone-500">Pistas profesionales junto al mar</p>
</div>
<div class="group bg-white dark:bg-background-dark rounded-xl p-4 shadow-sm hover:shadow-md transition-all">
<div class="aspect-square rounded-lg overflow-hidden mb-4">
<img alt="Club de playa" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDDc0DcPV1vkK3SVYYIvejP0wO_BE7p5c7QMbgMrWuR54rmhtYDMQ2xkriGpWVDPAzPfkC_RLCGrkXvv9ARhYaAnUB3xaP9qjT-nv1WVWHoNfzGBrAbhPUGVk42YKy5NMHBac5kHeYmcSomPysUPY1gjS4_J7G4DJA0s8ix8ch-lKNm5XfZyJYjnQcqhxe3fjrnHrQAssFPDbjLqQxOrGDlPBtKmti61EQrKYFgdly5Cq0rOai0tbYJIC3Zbt2PFc9xvPQ3AHOffjjN"/>
</div>
<h4 class="font-bold text-lg dark:text-white">Beach Club</h4>
<p class="text-sm text-stone-500">Acceso exclusivo para huéspedes</p>
</div>
<div class="group bg-white dark:bg-background-dark rounded-xl p-4 shadow-sm hover:shadow-md transition-all">
<div class="aspect-square rounded-lg overflow-hidden mb-4">
<img alt="Gastronomía local" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" src="https://lh3.googleusercontent.com/aida-public/AB6AXuD4Sxng8LB0ZfJtC1VKHkCG8nTFPE08S2xsfdXqysFt_BSfKKiVfwbc9BSZCCNTvShXkVtPVbIHp99pilAt0C95Bf1TnowljA3sCX49VIJYi6eQpB0aOPtqhWg32oU1HYedPVK2nPxQFaRfucf6pjGRmfz623V4jsuPFOci-_dMmKOVj8uY-h61T0RXGs7_fKPWbD5JMWP00IED5wM8l_vWWxYpC3hmdyW12JRzB1YqplkUFmsmTwn94-e8Qw08TYxWkJyAj5CGJiD8"/>
</div>
<h4 class="font-bold text-lg dark:text-white">Gastronomía KM0</h4>
<p class="text-sm text-stone-500">Talleres de cocina mediterránea</p>
</div>
</div>
</div>
</section>
<footer class="bg-background-dark text-white py-20 px-10 border-t border-gray-800">
<div class="max-w-[1200px] mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
<div class="flex flex-col gap-6">
<div class="flex items-center gap-2">
<div class="size-6 text-primary">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h2 class="text-xl font-bold uppercase tracking-widest">Ridaura</h2>
</div>
<p class="text-gray-400 text-sm">Creando recuerdos atemporales en los rincones más bellos de la costa catalana.</p>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-primary">Explorar</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-primary transition-colors" href="#">Nuestra Historia</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Ubicaciones</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Carreras Profesionales</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Sostenibilidad</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-primary">Contacto</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-primary transition-colors" href="#">Instagram</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Atención al Cliente</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Newsletter</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-primary">Reservas</h5>
<p class="text-sm text-gray-400 mb-4">¿Preguntas sobre su estancia?</p>
<a class="text-primary font-bold hover:underline" href="mailto:hola@ridaura.com">hola@ridaura.com</a>
</div>
</div>
<div class="max-w-[1200px] mx-auto mt-20 pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between text-xs text-gray-500 gap-4">
<p>© 2024 Ridaura Beach Resort Costa Brava. Todos los derechos reservados.</p>
<div class="flex gap-8">
<a class="hover:text-white transition-colors" href="#">Política de Privacidad</a>
<a class="hover:text-white transition-colors" href="#">Términos de Servicio</a>
</div>
</div>
</footer>
</div>

</body></html>[code.html](https://github.com/user-attachments/files/25154390/code.html)
"light" lang="es"><head>
<meta char<!DOCTYPE html>
<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Ático Royal Panoramic | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "navy-luxury": "#0a192f",
                        "sand": "#d4c5b1",
                        "sand-light": "#f4f1ed",
                        "primary": "#1162d4",
                        "gold-accent": "#c5a059",
                    },
                    fontFamily: {
                        "display": ["Plus Jakarta Sans", "sans-serif"],
                        "serif": ["Cormorant Garamond", "serif"]
                    },
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        @layer base {
            body {
                font-family: "Plus Jakarta Sans", sans-serif;
                @apply bg-white text-navy-luxury;
            }
            .font-editorial {
                font-family: "Cormorant Garamond", serif;
            }
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 300, 'GRAD' 0, 'opsz' 24;
        }
        .carousel-overlay {
            background: linear-gradient(to bottom, rgba(10, 25, 47, 0.4) 0%, rgba(10, 25, 47, 0) 30%, rgba(10, 25, 47, 0) 70%, rgba(10, 25, 47, 0.6) 100%);
        }
        .pinterest-item {
            break-inside: avoid;
            margin-bottom: 1.5rem;
        }
        .glass-widget {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }
    </style>
</head>
<body class="min-h-screen">
<header class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 bg-white/10 backdrop-blur-sm border-b border-white/10 hover:bg-white/90 group">
<div class="max-w-[1440px] mx-auto flex items-center justify-between px-6 lg:px-12 py-5">
<div class="flex items-center gap-3">
<div class="text-white group-hover:text-navy-luxury transition-colors size-8">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h1 class="text-white group-hover:text-navy-luxury transition-colors text-xl font-bold tracking-tight">Ridaura</h1>
</div>
<nav class="hidden md:flex items-center gap-10">
<a class="text-xs uppercase tracking-[0.2em] font-bold text-white group-hover:text-navy-luxury hover:text-gold-accent transition-colors" href="#">Resort</a>
<a class="text-xs uppercase tracking-[0.2em] font-bold text-white group-hover:text-navy-luxury hover:text-gold-accent transition-colors border-b border-white group-hover:border-navy-luxury pb-1" href="#">Habitaciones</a>
<a class="text-xs uppercase tracking-[0.2em] font-bold text-white group-hover:text-navy-luxury hover:text-gold-accent transition-colors" href="#">Experiencias</a>
<a class="text-xs uppercase tracking-[0.2em] font-bold text-white group-hover:text-navy-luxury hover:text-gold-accent transition-colors" href="#">Spa</a>
</nav>
<div class="flex items-center gap-6">
<button class="text-white group-hover:text-navy-luxury"><span class="material-symbols-outlined">search</span></button>
<button class="bg-white text-navy-luxury text-[10px] uppercase tracking-widest font-bold px-6 py-3 rounded-sm transition-all hover:bg-sand hover:text-white">Reservar</button>
</div>
</div>
</header>
<section class="relative h-screen w-full overflow-hidden bg-navy-luxury">
<div class="absolute inset-0 bg-cover bg-center scale-105" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCVa7tYkavFqxRxQswbMNfZYl_px6itnXfE6Qr66bSwOvvuiKDKzxZVxaEAXVrH2K2gHAPwbS6KmVUnojL-HeLFqFAoB3Zluk0moio1ZWQoOklmk-BacUxAZFDyp_GyrzJJ21Fftvlx-Fy7NRENAZKZoI90gYuWu6DtgCcCjJOAwN8vMLnra12d8TFLUojirG3SdYSmf9mMP5OAWsA4dHeLusK13XE4mM4zMBkqTRy0lKd2pbWmZh6I3_zslgdjBqiN2EnV44DgDnS3');"></div>
<div class="absolute inset-0 carousel-overlay"></div>
<div class="absolute inset-0 flex flex-col items-center justify-end pb-20 px-6 text-center">
<span class="text-white/80 text-xs uppercase tracking-[0.4em] mb-4">The Royal Collection</span>
<h2 class="text-white font-editorial text-5xl md:text-7xl lg:text-8xl font-light mb-6">Ático Royal Panoramic</h2>
<div class="flex gap-4">
<div class="w-12 h-[1px] bg-white/30 self-center"></div>
<p class="text-white/90 italic font-serif text-xl md:text-2xl">Donde el horizonte mediterráneo se rinde ante sus pies</p>
<div class="w-12 h-[1px] bg-white/30 self-center"></div>
</div>
</div>
<div class="absolute bottom-10 left-12 flex items-center gap-6">
<button class="text-white/50 hover:text-white transition-colors flex items-center gap-2">
<span class="material-symbols-outlined text-xl">west</span>
</button>
<div class="flex gap-2">
<span class="w-8 h-[2px] bg-white"></span>
<span class="w-8 h-[2px] bg-white/30"></span>
<span class="w-8 h-[2px] bg-white/30"></span>
</div>
<button class="text-white/50 hover:text-white transition-colors flex items-center gap-2">
<span class="material-symbols-outlined text-xl">east</span>
</button>
</div>
<div class="absolute bottom-10 right-12 text-white/50 text-[10px] uppercase tracking-widest font-bold">
        01 / 04
    </div>
</section>
<main class="max-w-[1440px] mx-auto px-6 lg:px-12 py-24">
<div class="grid grid-cols-1 lg:grid-cols-12 gap-16">
<div class="lg:col-span-8 space-y-24">
<article class="max-w-2xl">
<h3 class="text-sand text-xs uppercase tracking-[0.3em] font-bold mb-8">Arquitectura &amp; Diseño</h3>
<div class="font-editorial text-navy-luxury text-3xl md:text-4xl leading-snug space-y-8">
<p>
                        Situado en la cúspide de nuestro resort, el <span class="italic">Ático Royal Panoramic</span> ha sido concebido como un diálogo abierto entre la sobriedad contemporánea y la exuberancia del paisaje de la Costa Brava.
                    </p>
<p class="text-lg md:text-xl font-sans leading-relaxed text-slate-500 font-light">
                        Cada ángulo de esta estancia de 180m² ha sido diseñado para enmarcar el azul infinito. Los materiales nobles, como el mármol de Carrara y la madera de roble decapada, se fusionan con textiles de lino orgánico para crear una atmósfera de calma absoluta, donde la arquitectura desaparece para ceder el protagonismo a la luz del Mediterráneo.
                    </p>
</div>
<div class="mt-12 flex flex-wrap gap-10">
<div class="flex flex-col gap-1">
<span class="text-[10px] uppercase tracking-widest text-sand font-bold">Superficie</span>
<span class="text-lg font-medium">180 m² Habitables</span>
</div>
<div class="flex flex-col gap-1">
<span class="text-[10px] uppercase tracking-widest text-sand font-bold">Capacidad</span>
<span class="text-lg font-medium">Hasta 4 Huéspedes</span>
</div>
<div class="flex flex-col gap-1">
<span class="text-[10px] uppercase tracking-widest text-sand font-bold">Ubicación</span>
<span class="text-lg font-medium">Planta Superior, Ala Norte</span>
</div>
</div>
</article>
<section>
<h3 class="text-sand text-xs uppercase tracking-[0.3em] font-bold mb-12">Detalles que Definen la Estancia</h3>
<div class="columns-1 md:columns-2 gap-6 space-y-6">
<div class="pinterest-item group overflow-hidden bg-sand-light rounded-sm">
<img alt="Sábanas de hilo" class="w-full h-auto grayscale-[0.2] group-hover:scale-105 transition-transform duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDQrJKY02LO56bANWjSjihjiY9wylkBGeNJWsJosne1Uy6OB-fVSM0Jt2zhqhMWcg7260yYLEwT-6E8gbqH8o3ZfFK85APaucUjVczEt0wuHCgUAH62HhjD1sZXE8C-Cb1hAaorAo-pfGCNEucVzPtLX6OWEktuvWwJ3akE5msEboW4hBjCLNmCVfB7zgH0iFVR1b01EheVCIFLHb0mL9R-FjXsv0ua-HXO5zNJEXSjNXHDbSsM3eIh7bnTQ56RDBnpBwktxNlYSk_n"/>
<div class="p-6">
<h4 class="font-editorial text-2xl italic mb-2">Sábanas de Hilo Egipcio</h4>
<p class="text-xs text-slate-500 font-light leading-relaxed">Tejidos artesanales de 1000 hilos para un descanso incomparable bajo la brisa marina.</p>
</div>
</div>
<div class="pinterest-item group overflow-hidden bg-sand-light rounded-sm">
<img alt="Baño de mármol" class="w-full h-auto grayscale-[0.2] group-hover:scale-105 transition-transform duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCDdlrpevDdX37XqZ_k34jMqwQZ7KPC6_AcCXyzcgKAvZvwRI3Lt5H_CMlQ4TCmxE2UCMM2VeOaVvOkrZZjXASSeZiUIBveljM6jgeNbUc7i3Oe6qSxXxjUFxV0H1AdWfHZyZrYDMf4DXVItSkf3BcmpISrgSeip0txMUgNb3mGLehuB8Rj7pXw7sVOuhstXCOqMM7L_Mhs0xQBPl9EaX-EB9Na2p32gVTDvCTUOWr-CC2a7ePNWZICd29SBDTPHoWx2W6CWQTF_SM9"/>
<div class="p-6">
<h4 class="font-editorial text-2xl italic mb-2">Baño con Vistas al Horizonte</h4>
<p class="text-xs text-slate-500 font-light leading-relaxed">Mármol de veta profunda y bañera exenta orientada al atardecer de la Costa Brava.</p>
</div>
</div>
<div class="pinterest-item group overflow-hidden bg-sand-light rounded-sm">
<img alt="Terraza anochecer" class="w-full h-auto grayscale-[0.2] group-hover:scale-105 transition-transform duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBS1k9sphg3bbYWHm7SnTp9N-emy8WikOx9ABWN9Apm98bRswOqlU1qquEvFaGEUxU6PrFd9FbepDCrVcyL3rCyltp6swSyWoT1fGKgmwjmUTATZJeqrkikcYIMMX6kGufkHusfe1dyILFpNYogwXTshzpm4RPh5-7aaHIUuACv420hUpsZ4OVFTaLSiQpvmqwoQYGb9qygZDeWNWtEGpDMlu6R3qskXgcJQnLSg8goEDeHtmNMt9zmrw8GS2k3yYrH3ywq-OhSB0DI"/>
<div class="p-6">
<h4 class="font-editorial text-2xl italic mb-2">Terraza Infinita al Anochecer</h4>
<p class="text-xs text-slate-500 font-light leading-relaxed">60m² de privacidad absoluta con zona lounge y chimenea exterior de bioetanol.</p>
</div>
</div>
<div class="pinterest-item group overflow-hidden bg-sand-light rounded-sm">
<img alt="Servicio bienvenida" class="w-full h-auto grayscale-[0.2] group-hover:scale-105 transition-transform duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAu56lsgZuW_55CD-ahOOO-IYeECPIJCVgL9K-QyzHQ5VoMRVcXpFw5Qo4IQkT30jDEUsfbiRP9OBDUU_jh0Lx-c6ud2ygjUQBqN2TE8NaGD2uGU_8Vv6Q3Lyozy9jQrpjaroyMPqJSPy91AdgrUSUErjOPR4gkhQHrGX9nnxUEQI11adTzMwfPkwQk4B4tgTdpTfJtRnTuhD8oiCb3AkqUg3qcGCdWoQhr4NrWQN5FQNIjX42kJo5Q_sU7LfpqM92u2KWxyxCPjO3u"/>
<div class="p-6">
<h4 class="font-editorial text-2xl italic mb-2">Ritual de Bienvenida</h4>
<p class="text-xs text-slate-500 font-light leading-relaxed">Champán de añada y selección de delicias locales de nuestro chef para su llegada.</p>
</div>
</div>
</div>
</section>
<section class="bg-sand-light/50 p-12 rounded-sm border border-sand/10">
<h3 class="text-navy-luxury text-sm uppercase tracking-widest font-bold mb-10 border-b border-sand/20 pb-4">Experiencias Incluidas</h3>
<div class="grid grid-cols-1 md:grid-cols-2 gap-y-10 gap-x-12">
<div class="flex gap-5">
<span class="material-symbols-outlined text-gold-accent text-3xl">bed</span>
<div>
<h5 class="font-bold text-sm mb-1">Menú de Almohadas de Seda</h5>
<p class="text-xs text-slate-500 leading-relaxed">Personalización absoluta de su descanso con fibras naturales y aromaterapia.</p>
</div>
</div>
<div class="flex gap-5">
<span class="material-symbols-outlined text-gold-accent text-3xl">spa</span>
<div>
<h5 class="font-bold text-sm mb-1">Amenities Natura Bissé</h5>
<p class="text-xs text-slate-500 leading-relaxed">Cuidado corporal de alta gama con esencia mediterránea en formato exclusivo.</p>
</div>
</div>
<div class="flex gap-5">
<span class="material-symbols-outlined text-gold-accent text-3xl">hot_tub</span>
<div>
<h5 class="font-bold text-sm mb-1">Circuito Termal Ilimitado</h5>
<p class="text-xs text-slate-500 leading-relaxed">Acceso preferente y sin restricciones a nuestro santuario de bienestar Spa Ridaura.</p>
</div>
</div>
<div class="flex gap-5">
<span class="material-symbols-outlined text-gold-accent text-3xl">concierge</span>
<div>
<h5 class="font-bold text-sm mb-1">Concierge VIP 24/7</h5>
<p class="text-xs text-slate-500 leading-relaxed">Un asistente personal dedicado para orquestar cada detalle de su estancia.</p>
</div>
</div>
</div>
</section>
</div>
<aside class="lg:col-span-4 relative">
<div class="sticky top-32 glass-widget border border-sand/30 p-8 shadow-2xl shadow-navy-luxury/5 rounded-sm">
<div class="mb-8">
<span class="text-sand text-[10px] uppercase tracking-widest font-bold">Precio desde</span>
<div class="flex items-baseline gap-2 mt-1">
<span class="text-4xl font-editorial text-navy-luxury">1.850€</span>
<span class="text-slate-400 text-sm">/ noche</span>
</div>
</div>
<div class="space-y-6">
<div class="border-b border-sand/20 pb-4">
<label class="block text-[10px] uppercase tracking-widest text-slate-400 font-bold mb-2">Fechas de Estancia</label>
<button class="w-full flex justify-between items-center text-sm font-medium">
                            12 Oct - 19 Oct, 2024
                            <span class="material-symbols-outlined text-sand">calendar_month</span>
</button>
</div>
<div class="border-b border-sand/20 pb-4">
<label class="block text-[10px] uppercase tracking-widest text-slate-400 font-bold mb-2">Huéspedes</label>
<button class="w-full flex justify-between items-center text-sm font-medium">
                            2 Adultos, 0 Niños
                            <span class="material-symbols-outlined text-sand">group</span>
</button>
</div>
<div class="py-4 space-y-2">
<div class="flex justify-between text-xs font-medium">
<span class="text-slate-500 italic">Estancia (7 noches)</span>
<span>12.950,00€</span>
</div>
<div class="flex justify-between text-xs font-medium">
<span class="text-slate-500 italic">Servicios Premium</span>
<span class="text-gold-accent">Incluidos</span>
</div>
<div class="flex justify-between text-xs font-medium">
<span class="text-slate-500 italic">Tasas e impuestos</span>
<span>906,50€</span>
</div>
</div>
<div class="pt-4 border-t border-sand/20 flex justify-between items-center">
<span class="font-bold text-navy-luxury">Total</span>
<span class="text-2xl font-editorial font-bold text-navy-luxury">13.856,50€</span>
</div>
<button class="w-full bg-navy-luxury text-white py-5 rounded-sm font-bold uppercase tracking-widest text-[11px] transition-all hover:bg-sand hover:text-navy-luxury shadow-lg">
                        Confirmar Reserva
                    </button>
<p class="text-[10px] text-center text-slate-400 uppercase tracking-tighter">
                        Garantía de Mejor Precio &amp; Cancelación Flexible
                    </p>
</div>
</div>
<div class="mt-8 p-6 bg-sand-light/30 rounded-sm border border-sand/10 text-center">
<span class="material-symbols-outlined text-sand mb-2">stars</span>
<p class="text-xs font-medium italic">¿Busca algo aún más especial?</p>
<button class="mt-2 text-[10px] uppercase tracking-widest font-bold border-b border-navy-luxury">Contactar con Eventos VIP</button>
</div>
</aside>
</div>
</main>
<footer class="bg-navy-luxury text-white/50 pt-24 pb-12 px-6 lg:px-12 border-t border-white/5">
<div class="max-w-[1440px] mx-auto grid grid-cols-1 md:grid-cols-4 gap-12 mb-20">
<div class="col-span-1 md:col-span-1">
<div class="flex items-center gap-3 mb-8 text-white">
<div class="size-6">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h4 class="text-xl font-bold tracking-tight">Ridaura</h4>
</div>
<p class="text-xs leading-relaxed max-w-xs italic">
                La esencia del Mediterráneo capturada en una experiencia de hospitalidad sin precedentes en el corazón de la Costa Brava.
            </p>
</div>
<div>
<h5 class="text-white text-[10px] uppercase tracking-widest font-bold mb-6">El Resort</h5>
<ul class="text-xs space-y-4 font-medium">
<li><a class="hover:text-gold-accent transition-colors" href="#">Gastronomía</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Wellness &amp; Spa</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Yates Privados</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Localización</a></li>
</ul>
</div>
<div>
<h5 class="text-white text-[10px] uppercase tracking-widest font-bold mb-6">Información</h5>
<ul class="text-xs space-y-4 font-medium">
<li><a class="hover:text-gold-accent transition-colors" href="#">Reseñas de Huéspedes</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Sala de Prensa</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Carrera Profesional</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Sostenibilidad</a></li>
</ul>
</div>
<div>
<h5 class="text-white text-[10px] uppercase tracking-widest font-bold mb-6">Contacto</h5>
<p class="text-xs mb-4">Cala S'Alguer, S/N<br/>Palamos, Costa Brava</p>
<p class="text-xs font-bold text-gold-accent">+34 972 000 000</p>
<div class="flex gap-4 mt-8">
<div class="size-8 rounded-full border border-white/10 flex items-center justify-center hover:bg-white/10 cursor-pointer">
<span class="material-symbols-outlined text-sm">share</span>
</div>
</div>
</div>
</div>
<div class="max-w-[1440px] mx-auto flex flex-col md:flex-row justify-between items-center gap-6 text-[10px] uppercase tracking-widest font-bold">
<p>© 2024 Ridaura Luxury Hotels Group</p>
<div class="flex gap-8">
<a class="hover:text-white transition-colors" href="#">Privacidad</a>
<a class="hover:text-white transition-colors" href="#">Cookies</a>
<a class="hover:text-white transition-colors" href="#">Términos</a>
</div>
</div>
</footer>
<div class="fixed bottom-8 right-8 z-[100] flex flex-col items-end">
<button class="bg-navy-luxury text-gold-accent size-16 rounded-full shadow-2xl flex items-center justify-center border-2 border-gold-accent hover:scale-105 transition-all active:scale-95 group relative">
<span class="material-symbols-outlined text-3xl">support_agent</span>
<span class="absolute -top-1 -right-1 flex h-5 w-5">
<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-gold-accent opacity-75"></span>
<span class="relative inline-flex rounded-full h-5 w-5 bg-gold-accent items-center justify-center text-[10px] text-navy-luxury font-bold">1</span>
</span>
</button>
</div>

</body></html>[code.html](https://github.com/user-attachments/files/25154389/code.html)
set="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Galería de Estancias de Ultra Lujo | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@200;300;400;500;600;700&amp;family=Playfair+Display:ital,wght@0,400;0,700;1,400&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#1162d4",
                        "navy-luxury": "#0a192f",
                        "gold-accent": "#c5a059",
                        "background-light": "#fdfdfd",
                        "background-dark": "#0a0f16",
                    },
                    fontFamily: {
                        "sans": ["Plus Jakarta Sans", "sans-serif"],
                        "serif": ["Playfair Display", "serif"]
                    },
                    borderRadius: {"DEFAULT": "0.125rem", "lg": "0.25rem", "xl": "0.5rem", "full": "9999px"},
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        @layer base {
            body {
                font-family: "Plus Jakarta Sans", sans-serif;
                -webkit-font-smoothing: antialiased;
            }
            h1, h2, h3 {
                font-family: "Playfair Display", serif;
            }
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 200, 'GRAD' 0, 'opsz' 24;
        }
        .room-card:hover .hover-overlay {
            opacity: 1;
        }
        .room-card:hover .room-image {
            transform: scale(1.04);
        }
        .room-card:hover .explore-btn {
            transform: translateY(0);
            opacity: 1;
        }
        .explore-btn {
            transform: translateY(10px);
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .chatbot-container:hover .chatbot-tooltip {
            opacity: 1;
            transform: translateY(0);
        }
        .gold-icon {
            color: #c5a059;
            filter: drop-shadow(0 0 1px rgba(197, 160, 89, 0.3));
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-navy-luxury dark:text-white min-h-screen relative selection:bg-gold-accent selection:text-white">
<header class="sticky top-0 z-50 bg-white/95 dark:bg-background-dark/95 backdrop-blur-xl border-b border-gold-accent/10 px-6 lg:px-20 py-5">
<div class="max-w-[1440px] mx-auto flex items-center justify-between">
<div class="flex items-center gap-4">
<div class="text-gold-accent size-10">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<div class="flex flex-col">
<h2 class="text-navy-luxury dark:text-white text-xl font-serif tracking-widest uppercase leading-none">Ridaura</h2>
<span class="text-[10px] uppercase tracking-[0.3em] text-gold-accent font-bold">Beach Resort &amp; Spa</span>
</div>
</div>
<nav class="hidden md:flex items-center gap-10">
<a class="text-xs font-bold uppercase tracking-widest hover:text-gold-accent transition-colors" href="#">Colección</a>
<a class="text-xs font-bold uppercase tracking-widest hover:text-gold-accent transition-colors" href="#">Experiencias</a>
<a class="text-xs font-bold uppercase tracking-widest hover:text-gold-accent transition-colors" href="#">Bienestar</a>
<a class="text-xs font-bold uppercase tracking-widest border-b border-gold-accent pb-1" href="#">Estancias</a>
</nav>
<div class="flex items-center gap-6">
<button class="bg-navy-luxury dark:bg-gold-accent text-white dark:text-navy-luxury text-xs font-bold tracking-widest uppercase px-6 py-3 hover:opacity-90 transition-all">Reservar</button>
</div>
</div>
</header>
<main class="max-w-[1440px] mx-auto px-6 lg:px-20 py-16">
<div class="mb-20 text-center max-w-3xl mx-auto">
<span class="text-gold-accent text-xs font-bold uppercase tracking-[0.5em] mb-4 block">Costa Brava Exclusiva</span>
<h1 class="text-navy-luxury dark:text-white text-5xl lg:text-7xl font-serif mb-6">Galería de Estancias de Ultra Lujo</h1>
<div class="h-px w-20 bg-gold-accent mx-auto mb-6"></div>
<p class="text-slate-500 dark:text-slate-400 text-lg font-light leading-relaxed italic">"Donde la inmensidad del Mediterráneo se encuentra con el confort más sofisticado, creando un santuario personal de placer infinito."</p>
</div>
<div class="grid grid-cols-1 gap-24">
<div class="room-card group relative">
<div class="grid grid-cols-1 lg:grid-cols-12 items-center gap-0 lg:gap-12">
<div class="lg:col-span-8 relative overflow-hidden aspect-[16/9] lg:aspect-auto lg:h-[650px]">
<div class="room-image w-full h-full bg-center bg-cover transition-transform duration-[2000ms] ease-out" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuDQrJKY02LO56bANWjSjihjiY9wylkBGeNJWsJosne1Uy6OB-fVSM0Jt2zhqhMWcg7260yYLEwT-6E8gbqH8o3ZfFK85APaucUjVczEt0wuHCgUAH62HhjD1sZXE8C-Cb1hAaorAo-pfGCNEucVzPtLX6OWEktuvWwJ3akE5msEboW4hBjCLNmCVfB7zgH0iFVR1b01EheVCIFLHb0mL9R-FjXsv0ua-HXO5zNJEXSjNXHDbSsM3eIh7bnTQ56RDBnpBwktxNlYSk_n");'></div>
<div class="hover-overlay absolute inset-0 bg-navy-luxury/40 opacity-0 transition-opacity duration-500 flex items-center justify-center">
<button class="explore-btn opacity-0 bg-white text-navy-luxury px-8 py-4 text-xs font-bold uppercase tracking-[0.2em] flex items-center gap-3 hover:bg-gold-accent hover:text-white transition-colors">
                            Explorar Detalles y Galería
                            <span class="material-symbols-outlined text-base">open_in_full</span>
</button>
</div>
<div class="absolute bottom-6 right-6 bg-white/10 backdrop-blur-md border border-white/20 px-4 py-2 text-white text-[10px] font-bold tracking-[0.2em] uppercase">
                        Galería de Fotos (18+)
                    </div>
<div class="absolute top-6 left-6 bg-gold-accent text-navy-luxury text-[10px] font-black uppercase tracking-[0.3em] px-4 py-2">
                        Amanecer Mediterráneo
                    </div>
</div>
<div class="lg:col-span-4 py-10 lg:py-0 px-4 lg:px-0">
<div class="space-y-8">
<div>
<span class="text-gold-accent text-[10px] font-bold uppercase tracking-[0.4em] mb-4 block">Santuario de Horizonte</span>
<h3 class="text-4xl lg:text-5xl text-navy-luxury dark:text-white leading-tight mb-4">Suite Deluxe Vistas al Mar</h3>
<div class="flex items-baseline gap-2">
<span class="text-2xl font-light text-navy-luxury dark:text-white">Desde 850€</span>
<span class="text-xs text-slate-400 uppercase tracking-widest">/ noche</span>
</div>
</div>
<p class="text-slate-500 dark:text-slate-400 font-light leading-relaxed text-sm tracking-wide">Despierte con los primeros rayos de luz sobre su balcón infinito. Una estancia diseñada para fusionarse con el azul, donde cada detalle ha sido curado para elevar sus sentidos.</p>
<div class="grid grid-cols-2 gap-6 pt-6 border-t border-gold-accent/10">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined gold-icon !text-xl">bed</span>
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Almohadas de Seda</span>
</div>
<div class="flex items-center gap-3">
<span class="material-symbols-outlined gold-icon !text-xl">spa</span>
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Natura Bissé</span>
</div>
<div class="flex items-center gap-3">
<span class="material-symbols-outlined gold-icon !text-xl">hot_tub</span>
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Circuito Termal</span>
</div>
<div class="flex items-center gap-3">
<span class="material-symbols-outlined gold-icon !text-xl">concierge</span>
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Concierge 24/7</span>
</div>
</div>
<div class="pt-4">
<button class="w-full lg:w-auto border border-navy-luxury dark:border-white px-10 py-4 text-xs font-bold uppercase tracking-[0.3em] hover:bg-navy-luxury hover:text-white dark:hover:bg-white dark:hover:text-navy-luxury transition-all">Consultar Disponibilidad</button>
</div>
</div>
</div>
</div>
</div>
<div class="room-card group relative">
<div class="grid grid-cols-1 lg:grid-cols-12 items-center gap-0 lg:gap-12">
<div class="lg:col-span-4 order-2 lg:order-1 py-10 lg:py-0 px-4 lg:px-0 lg:text-right">
<div class="space-y-8">
<div>
<span class="text-gold-accent text-[10px] font-bold uppercase tracking-[0.4em] mb-4 block">Cima de la Exclusividad</span>
<h3 class="text-4xl lg:text-5xl text-navy-luxury dark:text-white leading-tight mb-4">Ático Royal Panoramic</h3>
<div class="flex items-baseline gap-2 lg:justify-end">
<span class="text-2xl font-light text-navy-luxury dark:text-white">Desde 2.450€</span>
<span class="text-xs text-slate-400 uppercase tracking-widest">/ noche</span>
</div>
</div>
<p class="text-slate-500 dark:text-slate-400 font-light leading-relaxed text-sm tracking-wide">Majestuosidad en cada ángulo. Techos infinitos, mármol seleccionado a mano y una vista privilegiada al Cap de Creus que redefine el concepto de libertad.</p>
<div class="grid grid-cols-2 gap-6 pt-6 border-t border-gold-accent/10">
<div class="flex items-center gap-3 lg:justify-end">
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Experiencia Gourmet</span>
<span class="material-symbols-outlined gold-icon !text-xl">restaurant</span>
</div>
<div class="flex items-center gap-3 lg:justify-end">
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Acceso VIP Spa</span>
<span class="material-symbols-outlined gold-icon !text-xl">diamond</span>
</div>
<div class="flex items-center gap-3 lg:justify-end">
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Mayordomo Privado</span>
<span class="material-symbols-outlined gold-icon !text-xl">person_celebrate</span>
</div>
<div class="flex items-center gap-3 lg:justify-end">
<span class="text-[10px] font-bold uppercase tracking-widest text-navy-luxury/80 dark:text-white/80 leading-tight">Traslado Luxury</span>
<span class="material-symbols-outlined gold-icon !text-xl">directions_car</span>
</div>
</div>
<div class="pt-4">
<button class="w-full lg:w-auto bg-navy-luxury dark:bg-white text-white dark:text-navy-luxury px-10 py-4 text-xs font-bold uppercase tracking-[0.3em] hover:bg-gold-accent dark:hover:bg-gold-accent hover:text-white transition-all">Reserva Imperial</button>
</div>
</div>
</div>
<div class="lg:col-span-8 order-1 lg:order-2 relative overflow-hidden aspect-[16/9] lg:aspect-auto lg:h-[650px]">
<div class="room-image w-full h-full bg-center bg-cover transition-transform duration-[2000ms] ease-out" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuCVa7tYkavFqxRxQswbMNfZYl_px6itnXfE6Qr66bSwOvvuiKDKzxZVxaEAXVrH2K2gHAPwbS6KmVUnojL-HeLFqFAoB3Zluk0moio1ZWQoOklmk-BacUxAZFDyp_GyrzJJ21Fftvlx-Fy7NRENAZKZoI90gYuWu6DtgCcCjJOAwN8vMLnra12d8TFLUojirG3SdYSmf9mMP5OAWsA4dHeLusK13XE4mM4zMBkqTRy0lKd2pbWmZh6I3_zslgdjBqiN2EnV44DgDnS3");'></div>
<div class="hover-overlay absolute inset-0 bg-navy-luxury/40 opacity-0 transition-opacity duration-500 flex items-center justify-center">
<button class="explore-btn opacity-0 bg-white text-navy-luxury px-8 py-4 text-xs font-bold uppercase tracking-[0.2em] flex items-center gap-3 hover:bg-gold-accent hover:text-white transition-colors">
                            Explorar Detalles y Galería
                            <span class="material-symbols-outlined text-base">open_in_full</span>
</button>
</div>
<div class="absolute bottom-6 left-6 bg-white/10 backdrop-blur-md border border-white/20 px-4 py-2 text-white text-[10px] font-bold tracking-[0.2em] uppercase">
                        Galería de Fotos (25+)
                    </div>
<div class="absolute top-6 right-6 bg-navy-luxury text-gold-accent text-[10px] font-black uppercase tracking-[0.3em] px-4 py-2 border border-gold-accent/30">
                        Vistas al Cap de Creus
                    </div>
</div>
</div>
</div>
</div>
</main>
<footer class="bg-navy-luxury text-white mt-32 py-20 px-6 lg:px-20">
<div class="max-w-[1440px] mx-auto">
<div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-20">
<div class="md:col-span-2 space-y-6">
<div class="flex items-center gap-4">
<div class="text-gold-accent size-8">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<h2 class="text-2xl font-serif tracking-[0.2em] uppercase">Ridaura</h2>
</div>
<p class="text-white/50 text-sm font-light leading-relaxed max-w-sm">Elevando la hospitalidad mediterránea a una forma de arte. Costa Brava, España.</p>
</div>
<div>
<h4 class="text-gold-accent text-[10px] font-bold uppercase tracking-[0.3em] mb-6">Explorar</h4>
<ul class="space-y-4 text-xs tracking-widest font-medium text-white/70">
<li><a class="hover:text-gold-accent transition-colors" href="#">Gastronomía</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Yate Privado</a></li>
<li><a class="hover:text-gold-accent transition-colors" href="#">Bienestar</a></li>
</ul>
</div>
<div>
<h4 class="text-gold-accent text-[10px] font-bold uppercase tracking-[0.3em] mb-6">Contacto</h4>
<ul class="space-y-4 text-xs tracking-widest font-medium text-white/70">
<li>+34 972 000 000</li>
<li>concierge@ridaura.com</li>
<li>Sant Antoni de Calonge</li>
</ul>
</div>
</div>
<div class="pt-10 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-[10px] font-bold uppercase tracking-[0.2em] text-white/30">
<p>© 2024 Ridaura Luxury Hotels Group. Todos los derechos reservados.</p>
<div class="flex gap-10">
<a class="hover:text-white transition-colors" href="#">Privacidad</a>
<a class="hover:text-white transition-colors" href="#">Términos</a>
</div>
</div>
</div>
</footer>
<div class="fixed bottom-8 right-8 z-[100] chatbot-container flex flex-col items-end">
<div class="mb-4 w-80 md:w-96 bg-white dark:bg-navy-luxury border border-gold-accent/30 rounded-lg shadow-2xl overflow-hidden opacity-0 translate-y-4 pointer-events-none chatbot-tooltip transition-all duration-300">
<div class="bg-navy-luxury p-5 flex items-center justify-between border-b border-gold-accent/20">
<div class="flex items-center gap-4">
<div class="relative">
<div class="size-10 rounded-full bg-gold-accent flex items-center justify-center text-navy-luxury">
<span class="material-symbols-outlined !text-xl">support_agent</span>
</div>
<div class="absolute bottom-0 right-0 size-3 bg-green-500 border-2 border-navy-luxury rounded-full"></div>
</div>
<div>
<h3 class="text-white text-xs font-bold uppercase tracking-widest">Asistente Concierge</h3>
<p class="text-gold-accent text-[9px] uppercase font-bold tracking-[0.2em]">En línea ahora</p>
</div>
</div>
<button class="text-white/50 hover:text-white transition-colors">
<span class="material-symbols-outlined !text-lg">close</span>
</button>
</div>
<div class="p-6 bg-slate-50/50 dark:bg-navy-luxury/40">
<p class="text-[13px] text-slate-600 dark:text-slate-300 mb-6 font-light leading-relaxed">Bienvenido a Ridaura. Permítame asistirle en la planificación de su estancia perfecta.</p>
<div class="space-y-2">
<button class="w-full text-left p-4 text-[11px] font-bold uppercase tracking-widest bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between group">
                    Ver Disponibilidad VIP
                    <span class="material-symbols-outlined !text-base group-hover:translate-x-1 transition-transform">chevron_right</span>
</button>
<button class="w-full text-left p-4 text-[11px] font-bold uppercase tracking-widest bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between group">
                    Peticiones Especiales
                    <span class="material-symbols-outlined !text-base group-hover:translate-x-1 transition-transform">chevron_right</span>
</button>
</div>
<div class="mt-6 pt-4 border-t border-slate-200 dark:border-white/5 flex items-center gap-3">
<input class="flex-1 text-[11px] bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded px-4 py-3 focus:ring-0 focus:border-gold-accent outline-none" placeholder="Escriba aquí..." type="text"/>
<button class="bg-gold-accent text-navy-luxury size-10 rounded flex items-center justify-center hover:opacity-90 transition-opacity">
<span class="material-symbols-outlined !text-lg">send</span>
</button>
</div>
</div>
</div>
<button class="bg-navy-luxury text-gold-accent size-16 rounded-full shadow-2xl flex items-center justify-center border border-gold-accent/50 hover:scale-105 transition-all active:scale-95 group relative">
<span class="material-symbols-outlined !text-3xl">chat_bubble</span>
<span class="absolute -top-1 -right-1 flex h-5 w-5">
<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-gold-accent opacity-75"></span>
<span class="relative inline-flex rounded-full h-5 w-5 bg-gold-accent items-center justify-center text-[9px] text-navy-luxury font-black">1</span>
</span>
</button>
</div>

</body></html>[code.html](https://github.com/user-attachments/files/25154388/code.html)
ithub.com/user-attachments/files/25154387/code.html)<!DOCTYPE html>
<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Reserva Tu Estancia Exclusive | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#1162d4",
                        "navy-luxury": "#0a192f",
                        "gold-accent": "#c5a059",
                        "background-light": "#f6f7f8",
                        "background-dark": "#101822",
                    },
                    fontFamily: {
                        "display": ["Plus Jakarta Sans", "sans-serif"]
                    },
                    borderRadius: {"DEFAULT": "0.25rem", "lg": "0.5rem", "xl": "0.75rem", "full": "9999px"},
                },
            },
        }
    </script>
<style type="text/tailwindcss">
        @layer base {
            body {
                font-family: "Plus Jakarta Sans", sans-serif;
            }
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .chatbot-container:hover .chatbot-tooltip {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#111418] dark:text-white min-h-screen relative">
<header class="sticky top-0 z-50 bg-white/80 dark:bg-background-dark/80 backdrop-blur-md border-b border-solid border-[#f0f2f4] dark:border-white/10 px-6 lg:px-20 py-4">
<div class="max-w-[1280px] mx-auto flex items-center justify-between">
<div class="flex items-center gap-3">
<div class="text-primary size-8">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<g clip-path="url(#logo_clip)">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</g>
<defs><clipPath id="logo_clip"><rect fill="white" height="48" width="48"></rect></clipPath></defs>
</svg>
</div>
<h2 class="text-[#111418] dark:text-white text-xl font-bold leading-tight tracking-tight">Ridaura Beach Resort</h2>
</div>
<nav class="hidden md:flex items-center gap-8">
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Hoteles</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Experiencias</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Bienestar</a>
<a class="text-sm font-medium hover:text-primary transition-colors border-b-2 border-primary pb-1" href="#">Mis Reservas</a>
</nav>
<div class="flex items-center gap-4">
<button class="bg-primary text-white text-sm font-bold px-5 py-2.5 rounded-lg transition-transform active:scale-95">Contáctanos</button>
<div class="bg-center bg-no-repeat aspect-square bg-cover rounded-full size-10 border border-gray-200 dark:border-white/10" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuAu56lsgZuW_55CD-ahOOO-IYeECPIJCVgL9K-QyzHQ5VoMRVcXpFw5Qo4IQkT30jDEUsfbiRP9OBDUU_jh0Lx-c6ud2ygjUQBqN2TE8NaGD2uGU_8Vv6Q3Lyozy9jQrpjaroyMPqJSPy91AdgrUSUErjOPR4gkhQHrGX9nnxUEQI11adTzMwfPkwQk4B4tgTdpTfJtRnTuhD8oiCb3AkqUg3qcGCdWoQhr4NrWQN5FQNIjX42kJo5Q_sU7LfpqM92u2KWxyxCPjO3u");'></div>
</div>
</div>
</header>
<main class="max-w-[1280px] mx-auto px-6 lg:px-20 py-10">
<div class="mb-10 text-center lg:text-left">
<h1 class="text-[#111418] dark:text-white text-4xl lg:text-5xl font-bold tracking-tight mb-2">Reserva Tu Santuario</h1>
<p class="text-slate-500 dark:text-slate-400 text-lg">Disfruta de una experiencia costera exclusiva diseñada para la relajación absoluta en la Costa Brava.</p>
</div>
<section class="bg-white dark:bg-background-dark/50 border border-gray-200 dark:border-white/10 shadow-xl shadow-gray-200/50 dark:shadow-none rounded-2xl p-4 mb-12">
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 items-end">
<div class="space-y-2">
<label class="text-xs font-bold uppercase tracking-wider text-slate-400 px-1">Ubicación</label>
<div class="relative">
<span class="material-symbols-outlined absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">location_on</span>
<select class="w-full pl-10 bg-slate-50 dark:bg-white/5 border-none rounded-lg focus:ring-2 focus:ring-primary text-sm py-3 cursor-pointer">
<option>Cala S'Alguer</option>
<option>Cap de Creus</option>
</select>
</div>
</div>
<div class="space-y-2">
<label class="text-xs font-bold uppercase tracking-wider text-slate-400 px-1">Entrada / Salida</label>
<div class="relative">
<span class="material-symbols-outlined absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">calendar_today</span>
<input class="w-full pl-10 bg-slate-50 dark:bg-white/5 border-none rounded-lg focus:ring-2 focus:ring-primary text-sm py-3" placeholder="Seleccionar fechas" type="text" value="12 Oct - 19 Oct, 2024"/>
</div>
</div>
<div class="space-y-2">
<label class="text-xs font-bold uppercase tracking-wider text-slate-400 px-1">Huéspedes</label>
<div class="relative">
<span class="material-symbols-outlined absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">group</span>
<select class="w-full pl-10 bg-slate-50 dark:bg-white/5 border-none rounded-lg focus:ring-2 focus:ring-primary text-sm py-3 cursor-pointer">
<option>2 Adultos, 0 Niños</option>
<option>1 Adulto</option>
<option>2 Adultos, 1 Niño</option>
<option>2 Adultos, 2 Niños</option>
</select>
</div>
</div>
<button class="w-full bg-primary hover:bg-primary/90 text-white font-bold py-3.5 rounded-lg transition-all flex items-center justify-center gap-2">
<span class="material-symbols-outlined">search</span>
                Actualizar Búsqueda
            </button>
</div>
</section>
<div class="flex flex-col lg:flex-row gap-10">
<div class="flex-1 space-y-8">
<div class="flex items-center justify-between border-b border-gray-200 dark:border-white/10 pb-4">
<div class="flex gap-6 overflow-x-auto pb-2 scrollbar-hide">
<button class="text-sm font-bold border-b-2 border-primary pb-2 whitespace-nowrap">Todas las Habitaciones</button>
<button class="text-sm font-medium text-slate-500 hover:text-primary pb-2 whitespace-nowrap">Suites</button>
<button class="text-sm font-medium text-slate-500 hover:text-primary pb-2 whitespace-nowrap">Villas</button>
<button class="text-sm font-medium text-slate-500 hover:text-primary pb-2 whitespace-nowrap">Vistas al Mar</button>
</div>
<button class="flex items-center gap-2 text-sm font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-base">tune</span>
                    Filtros
                </button>
</div>
<div class="grid grid-cols-1 gap-6">
<div class="group bg-white dark:bg-white/5 border border-gray-100 dark:border-white/5 rounded-2xl overflow-hidden flex flex-col md:flex-row transition-all hover:shadow-xl hover:shadow-gray-200/40 dark:hover:shadow-none">
<div class="md:w-72 lg:w-80 h-64 md:h-auto relative overflow-hidden">
<div class="w-full h-full bg-center bg-cover transition-transform duration-500 group-hover:scale-105" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuDQrJKY02LO56bANWjSjihjiY9wylkBGeNJWsJosne1Uy6OB-fVSM0Jt2zhqhMWcg7260yYLEwT-6E8gbqH8o3ZfFK85APaucUjVczEt0wuHCgUAH62HhjD1sZXE8C-Cb1hAaorAo-pfGCNEucVzPtLX6OWEktuvWwJ3akE5msEboW4hBjCLNmCVfB7zgH0iFVR1b01EheVCIFLHb0mL9R-FjXsv0ua-HXO5zNJEXSjNXHDbSsM3eIh7bnTQ56RDBnpBwktxNlYSk_n");'></div>
<div class="absolute top-4 left-4 bg-white/90 backdrop-blur text-primary text-[10px] font-bold uppercase tracking-widest px-2 py-1 rounded">Popular</div>
</div>
<div class="flex-1 p-6 lg:p-8 flex flex-col">
<div class="flex justify-between items-start mb-2">
<h3 class="text-xl font-bold">Suite Deluxe Vistas al Mediterráneo</h3>
<div class="text-right">
<span class="text-2xl font-bold text-primary">450€</span>
<span class="text-sm text-slate-400 block">/ noche</span>
</div>
</div>
<p class="text-slate-500 dark:text-slate-400 text-sm mb-6 leading-relaxed">Disfrute de impresionantes vistas panorámicas al Mediterráneo desde su terraza privada. El diseño integra materiales locales como piedra de la Costa Brava y maderas nobles, con una selección de productos artesanales y una cama King-size a medida.</p>
<div class="flex flex-wrap gap-4 mb-8">
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">bed</span>
                                Cama King
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">waves</span>
                                Vistas al Mar
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">balcony</span>
                                Balcón Privado
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">wifi</span>
                                WiFi Alta Velocidad
                            </div>
</div>
<div class="mt-auto flex items-center justify-between">
<span class="text-green-600 dark:text-green-400 text-xs font-bold flex items-center gap-1">
<span class="material-symbols-outlined text-sm">check_circle</span>
                                Cancelación gratuita antes del 10 oct.
                            </span>
<button class="bg-primary text-white font-bold py-2.5 px-8 rounded-lg transition-all hover:bg-primary/90 shadow-lg shadow-primary/20">Reservar Ahora</button>
</div>
</div>
</div>
<div class="group bg-white dark:bg-white/5 border border-gray-100 dark:border-white/5 rounded-2xl overflow-hidden flex flex-col md:flex-row transition-all hover:shadow-xl hover:shadow-gray-200/40 dark:hover:shadow-none">
<div class="md:w-72 lg:w-80 h-64 md:h-auto relative overflow-hidden">
<div class="w-full h-full bg-center bg-cover transition-transform duration-500 group-hover:scale-105" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuBS1k9sphg3bbYWHm7SnTp9N-emy8WikOx9ABWN9Apm98bRswOqlU1qquEvFaGEUxU6PrFd9FbepDCrVcyL3rCyltp6swSyWoT1fGKgmwjmUTATZJeqrkikcYIMMX6kGufkHusfe1dyILFpNYogwXTshzpm4RPh5-7aaHIUuACv420hUpsZ4OVFTaLSiQpvmqwoQYGb9qygZDeWNWtEGpDMlu6R3qskXgcJQnLSg8goEDeHtmNMt9zmrw8GS2k3yYrH3ywq-OhSB0DI");'></div>
<div class="absolute top-4 left-4 bg-primary text-white text-[10px] font-bold uppercase tracking-widest px-2 py-1 rounded">Exclusiva</div>
</div>
<div class="flex-1 p-6 lg:p-8 flex flex-col">
<div class="flex justify-between items-start mb-2">
<h3 class="text-xl font-bold">Villa Presidencial</h3>
<div class="text-right">
<span class="text-2xl font-bold text-primary">1.200€</span>
<span class="text-sm text-slate-400 block">/ noche</span>
</div>
</div>
<p class="text-slate-500 dark:text-slate-400 text-sm mb-6 leading-relaxed">Nuestro alojamiento más prestigioso. Un santuario privado construido con cerámica regional y piedra tallada, con vistas infinitas al Mediterráneo, piscina propia y servicio de mayordomo 24/7.</p>
<div class="flex flex-wrap gap-4 mb-8">
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">pool</span>
                                Piscina Privada
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">concierge</span>
                                Servicio Mayordomo
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">meeting_room</span>
                                3 Dormitorios
                            </div>
<div class="flex items-center gap-1.5 text-xs font-medium text-slate-600 dark:text-slate-300">
<span class="material-symbols-outlined text-lg text-primary">kitchen</span>
                                Cocina Gourmet
                            </div>
</div>
<div class="mt-auto flex items-center justify-between">
<span class="text-green-600 dark:text-green-400 text-xs font-bold flex items-center gap-1">
<span class="material-symbols-outlined text-sm">check_circle</span>
                                Traslado al aeropuerto incluido
                            </span>
<button class="bg-primary text-white font-bold py-2.5 px-8 rounded-lg transition-all hover:bg-primary/90 shadow-lg shadow-primary/20">Reservar Ahora</button>
</div>
</div>
</div>
</div>
</div>
<aside class="w-full lg:w-96">
<div class="sticky top-28 space-y-6">
<div class="bg-white dark:bg-white/5 border border-gray-200 dark:border-white/10 rounded-2xl overflow-hidden shadow-sm">
<div class="bg-slate-50 dark:bg-white/5 px-6 py-4 border-b border-gray-200 dark:border-white/10">
<h2 class="text-base font-bold">Resumen de Reserva</h2>
</div>
<div class="p-6 space-y-6">
<div class="space-y-4">
<div class="flex justify-between text-sm">
<span class="text-slate-500">Hotel</span>
<span class="font-bold">Cala S'Alguer</span>
</div>
<div class="flex justify-between text-sm">
<span class="text-slate-500">Periodo</span>
<span class="font-bold">12 Oct - 19 Oct, 2024</span>
</div>
<div class="flex justify-between text-sm">
<span class="text-slate-500">Noches</span>
<span class="font-bold">7 Noches</span>
</div>
<div class="flex justify-between text-sm">
<span class="text-slate-500">Huéspedes</span>
<span class="font-bold">2 Adultos</span>
</div>
</div>
<hr class="border-gray-100 dark:border-white/5"/>
<div class="space-y-3">
<div class="flex justify-between text-sm">
<span class="text-slate-500">7 noches x 450,00€</span>
<span>3.150,00€</span>
</div>
<div class="flex justify-between text-sm text-green-600 dark:text-green-400">
<span>Descuento Miembro (10%)</span>
<span>-315,00€</span>
</div>
<div class="flex justify-between text-sm">
<span class="text-slate-500">Tasa del Resort</span>
<span>125,00€</span>
</div>
<div class="flex justify-between text-sm">
<span class="text-slate-500">Impuestos y Tasas</span>
<span>240,50€</span>
</div>
</div>
<hr class="border-gray-100 dark:border-white/5"/>
<div class="flex justify-between items-center">
<span class="text-lg font-bold">Precio Total</span>
<span class="text-2xl font-bold text-primary">3.200,50€</span>
</div>
<p class="text-[11px] text-center text-slate-400">
                            Al hacer clic en 'Proceder al Pago', aceptas nuestros Términos de Servicio y Política de Cancelación.
                        </p>
<button class="w-full bg-primary hover:bg-primary/90 text-white font-bold py-4 rounded-xl transition-all shadow-lg shadow-primary/30 flex items-center justify-center gap-2">
                            Proceder al Pago
                            <span class="material-symbols-outlined text-lg">arrow_forward</span>
</button>
</div>
</div>
<div class="grid grid-cols-3 gap-4 text-center">
<div class="p-4 bg-white dark:bg-white/5 rounded-xl border border-gray-100 dark:border-white/5">
<span class="material-symbols-outlined text-primary mb-2">security</span>
<p class="text-[10px] font-bold uppercase tracking-tighter">Pago Seguro</p>
</div>
<div class="p-4 bg-white dark:bg-white/5 rounded-xl border border-gray-100 dark:border-white/5">
<span class="material-symbols-outlined text-primary mb-2">verified</span>
<p class="text-[10px] font-bold uppercase tracking-tighter">Mejor Precio</p>
</div>
<div class="p-4 bg-white dark:bg-white/5 rounded-xl border border-gray-100 dark:border-white/5">
<span class="material-symbols-outlined text-primary mb-2">support_agent</span>
<p class="text-[10px] font-bold uppercase tracking-tighter">Soporte 24/7</p>
</div>
</div>
</div>
</aside>
</div>
</main>
<footer class="border-t border-gray-200 dark:border-white/10 mt-20 py-10 px-6 lg:px-20">
<div class="max-w-[1280px] mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
<div class="flex items-center gap-2">
<div class="text-primary size-6 opacity-60">
<svg fill="none" viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z" fill="currentColor"></path>
</svg>
</div>
<p class="text-sm font-medium text-slate-400">© 2023 Ridaura Luxury Hotels Group</p>
</div>
<div class="flex gap-8 text-sm text-slate-500">
<a class="hover:text-primary transition-colors" href="#">Política de Privacidad</a>
<a class="hover:text-primary transition-colors" href="#">Política de Cookies</a>
<a class="hover:text-primary transition-colors" href="#">Términos de Servicio</a>
</div>
</div>
</footer>
<div class="fixed bottom-8 right-8 z-[100] chatbot-container flex flex-col items-end">
<div class="mb-4 w-80 md:w-96 bg-white dark:bg-navy-luxury border border-gold-accent/30 rounded-2xl shadow-2xl overflow-hidden opacity-0 translate-y-4 pointer-events-none chatbot-tooltip transition-all duration-300">
<div class="bg-navy-luxury p-4 flex items-center justify-between border-b border-gold-accent/20">
<div class="flex items-center gap-3">
<div class="relative">
<div class="size-10 rounded-full bg-gold-accent flex items-center justify-center text-navy-luxury">
<span class="material-symbols-outlined">support_agent</span>
</div>
<div class="absolute bottom-0 right-0 size-3 bg-green-500 border-2 border-navy-luxury rounded-full"></div>
</div>
<div>
<h3 class="text-white text-sm font-bold">Asistente Concierge</h3>
<p class="text-gold-accent text-[10px] uppercase font-bold tracking-widest">Soporte en Vivo</p>
</div>
</div>
<button class="text-white/50 hover:text-white">
<span class="material-symbols-outlined text-sm">close</span>
</button>
</div>
<div class="p-5 max-h-[350px] overflow-y-auto bg-slate-50/50 dark:bg-navy-luxury/40">
<p class="text-sm text-slate-600 dark:text-slate-300 mb-4">Hola, estoy aquí para ayudarte con tu reserva en Ridaura Beach Resort. ¿Cómo puedo asistirte hoy?</p>
<div class="space-y-2">
<button class="w-full text-left p-3 text-xs font-semibold bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-lg text-navy-luxury dark:text-white hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between">
                    Ayuda con mi reserva
                    <span class="material-symbols-outlined text-base">chevron_right</span>
</button>
<button class="w-full text-left p-3 text-xs font-semibold bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-lg text-navy-luxury dark:text-white hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between">
                    Consultar disponibilidad especial
                    <span class="material-symbols-outlined text-base">chevron_right</span>
</button>
<button class="w-full text-left p-3 text-xs font-semibold bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-lg text-navy-luxury dark:text-white hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between">
                    Métodos de pago y seguridad
                    <span class="material-symbols-outlined text-base">chevron_right</span>
</button>
<button class="w-full text-left p-3 text-xs font-semibold bg-white dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-lg text-navy-luxury dark:text-white hover:border-gold-accent hover:text-gold-accent transition-all flex items-center justify-between">
                    Política de cancelación
                    <span class="material-symbols-outlined text-base">chevron_right</span>
</button>
</div>
<div class="mt-6 pt-4 border-t border-slate-200 dark:border-white/5 flex items-center gap-2">
<input class="flex-1 text-xs bg-white dark:bg-white/5 border-none rounded-full py-2 px-4 focus:ring-1 focus:ring-gold-accent" placeholder="Escribe tu mensaje..." type="text"/>
<button class="bg-gold-accent text-navy-luxury size-8 rounded-full flex items-center justify-center">
<span class="material-symbols-outlined text-sm">send</span>
</button>
</div>
</div>
</div>
<button class="bg-navy-luxury text-gold-accent size-16 rounded-full shadow-2xl flex items-center justify-center border-2 border-gold-accent hover:scale-105 transition-all active:scale-95 group relative">
<span class="material-symbols-outlined text-3xl">chat</span>
<span class="absolute -top-1 -right-1 flex h-5 w-5">
<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-gold-accent opacity-75"></span>
<span class="relative inline-flex rounded-full h-5 w-5 bg-gold-accent items-center justify-center text-[10px] text-navy-luxury font-bold">1</span>
</span>
</button>
</div>

</body></html>

<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Beach Club &amp; Infinity Pool | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,200..800;1,6..72,200..800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-<!DOCTYPE html>

<html class="light" lang="es"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Garden Bliss Suite | Ridaura Beach Resort</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,200..800;1,6..72,200..800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#1152d4",
                        "navy-deep": "#0a1e3d",
                        "sand": "#e8e2d9",
                        "background-light": "#fdfcfb",
                        "background-dark": "#101622",
                    },
                    fontFamily: {
                        "display": ["Newsreader", "serif"]
                    },
                    borderRadius: {
                        "DEFAULT": "1rem",
                        "lg": "2rem",
                        "xl": "3rem",
                        "full": "9999px"
                    },
                },
            },
        }
    </script>
<style>
        body { font-family: 'Newsreader', serif; }
        .material-symbols-outlined { font-variation-settings: 'FILL' 0, 'wght' 300, 'GRAD' 0, 'opsz' 24; }
        .glass-nav { backdrop-filter: blur(10px); background-color: rgba(255, 255, 255, 0.8); }
        .dark .glass-nav { background-color: rgba(16, 22, 34, 0.8); }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-navy-deep dark:text-gray-100 transition-colors duration-300">
<!-- Sticky Navigation -->
<nav class="fixed top-0 w-full z-50 glass-nav border-b border-navy-deep/10 dark:border-white/10">
<div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-primary text-3xl">landscape</span>
<span class="text-xl font-bold tracking-tight uppercase">Ridaura</span>
</div>
<div class="hidden md:flex items-center gap-10 text-sm font-medium uppercase tracking-widest">
<a class="hover:text-primary transition-colors" href="#">Suites</a>
<a class="hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="hover:text-primary transition-colors" href="#">Bienestar</a>
<a class="hover:text-primary transition-colors" href="#">Costa Brava</a>
</div>
<div class="flex items-center gap-4">
<button class="p-2 rounded-full hover:bg-sand/50 dark:hover:bg-white/10 transition-colors">
<span class="material-symbols-outlined">search</span>
</button>
<button class="p-2 rounded-full hover:bg-sand/50 dark:hover:bg-white/10 transition-colors">
<span class="material-symbols-outlined">language</span>
</button>
</div>
</div>
</nav>
<!-- Hero Section -->
<header class="relative h-screen w-full overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-1000 scale-105" data-alt="Jardín mediterráneo privado con olivos y lavanda al atardecer" style="background-image: linear-gradient(to bottom, rgba(0,0,0,0.3), rgba(0,0,0,0.1)), url('https://lh3.googleusercontent.com/aida-public/AB6AXuDYkTSDIMEyetC74aldlj7UkLfZXb1kW83xkzW1W8gFqY_gxmnDTMXPOk5qMPXjiUS73ownNOT5jARRIodQnI6mqr86f-9YHcYw-QcmOIEcdnwBLnmXQm_0G4yaqR5_uNt6wlzqsMH1C1GE726ret2jXqk0OJSwrmv8lpUjpq6cBjjFYOU-rzDdJtrp_i9GHOcvAo2uz_Dn6dZgKWpfajPnDxPZR5DMHyd6ffKzJOVvfvgSQW75y6Y41TfXo5G3TUG5WvxdToWO1_m2');">
</div>
<div class="absolute inset-0 flex flex-col items-center justify-center text-center px-6">
<span class="text-white uppercase tracking-[0.3em] mb-4 text-sm font-semibold opacity-90">Ridaura Experience</span>
<h1 class="text-white text-6xl md:text-8xl font-display italic mb-6">Garden Bliss</h1>
<p class="text-white max-w-xl text-lg md:text-xl font-light leading-relaxed">
                Un santuario donde la brisa marina se entrelaza con el aroma a lavanda y el silencio de la piedra antigua.
            </p>
<div class="mt-12">
<span class="material-symbols-outlined text-white text-4xl animate-bounce">expand_more</span>
</div>
</div>
</header>
<main class="max-w-7xl mx-auto px-6 py-24">
<!-- Intro Text -->
<section class="grid md:grid-cols-12 gap-12 items-center mb-32">
<div class="md:col-span-7">
<h2 class="text-4xl md:text-5xl font-display mb-8 leading-tight">Lujo sensorial en el corazón del Mediterráneo</h2>
<p class="text-lg md:text-xl text-navy-deep/70 dark:text-gray-400 leading-relaxed mb-6">
                    La suite Garden Bliss ha sido diseñada para borrar las fronteras entre el confort interior y la exuberancia exterior. Cada material ha sido escogido por su tacto y procedencia: piedra de Gerona, lino de telares locales y madera recuperada.
                </p>
<div class="flex flex-wrap gap-8 mt-10">
<div class="flex flex-col">
<span class="text-xs uppercase tracking-widest text-primary font-bold mb-1">Superficie</span>
<span class="text-xl">85 m² Interiores + 60 m² Jardín</span>
</div>
<div class="flex flex-col border-l border-sand px-8">
<span class="text-xs uppercase tracking-widest text-primary font-bold mb-1">Vistas</span>
<span class="text-xl">Jardín Privado &amp; Mar</span>
</div>
</div>
</div>
<div class="md:col-span-5">
<div class="aspect-[4/5] rounded-xl overflow-hidden shadow-2xl rotate-2">
<img class="w-full h-full object-cover" data-alt="Detalle de sábanas de lino blanco con luz de tarde" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBO5dSsC-7rzh3L1efRc24VRuzHc2U8_y0l_At9NQpH45rompJ1BNWW4Q1qk03G5Dv6yjyh4GMAy1jadksMsAPszegQb2D4qn36WIMi56_eq3-YvyBWWhG-XcmLQUaonxbiCqTc32WhmSwtawVOl1CcW1NFtEWNnNDrus2pJEtDKV5n_KRunr1Iu9DSrPq3OppswO3nzlB8TyHRweueNpWRJtz6szNSmjHtvbD7yNwKUOA4kn8hPbUxPLPF-cRs_UyGOTtKrBOuE0iY"/>
</div>
</div>
</section>
<!-- Visual Experience Gallery -->
<section class="mb-32">
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
<!-- Porche -->
<div class="md:col-span-2 group relative overflow-hidden rounded-xl h-[500px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Porche de piedra local con mobiliario de diseño mediterráneo" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBXGGtGW5E5Eb-KRGkKNp7_tOhEA2oyWTLscy20xFcS3I6vL0HiyJboRIC8VAyWQpfPVTKQ5c1h5AbnPV7GORbMq-kYcuOpUrB_3TMv35IPW_EKb7SNVBbdLX5_fhsj3DN6SGSjiMZqPJBWT4WyvFk5ddnY4PxoF-4yIluekkg4JHElEF7lrBI9UE1skM-wTi1qpIXElmI8t7uDNEYkXcyiKl1gzI4nApONjW4bMgPAWDR6UL7iupoeQlqn5VHJ2IESFtiZgNsnbSk0');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
<div class="absolute bottom-8 left-8 text-white">
<h3 class="text-2xl font-display mb-2">El Porche de Piedra</h3>
<p class="text-sm opacity-80 uppercase tracking-widest">Piedra seca y sombra natural</p>
</div>
</div>
<!-- Ducha Exterior -->
<div class="group relative overflow-hidden rounded-xl h-[500px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Ducha exterior tipo lluvia rodeada de vegetación tropical" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCiXO5X1mGAHmXbFDyYTHuRuTtVXXv6s0kqNwJjBJaCMK9s9BfOJqyG387WBombsDnXLBg0tC7joyJePJTmKEO1RoDztk99nG81xPa1_cT0aP4dBa_EDwZNnT7tJaGd4ZDA5h8bvJlEkak3_Qtj0AgF-GLgQsoC0X_rUjTlfodj-sxkYe-3r6scmrdn0PeQmC5PGUdFzTHne523rto5tG2DNRDNuBrBWkkcp9KVcYllxuubI90P8ooswng4Fz6bZ-2zpudrLPH5f8xY');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
<div class="absolute bottom-8 left-8 text-white">
<h3 class="text-2xl font-display mb-2">Ducha de Lluvia</h3>
<p class="text-sm opacity-80 uppercase tracking-widest">Entre Helechos y Luz</p>
</div>
</div>
<!-- Interior -->
<div class="group relative overflow-hidden rounded-xl h-[500px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Interior de suite minimalista con luz suave" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCR-OQqVda8HwJU2nrurHuoU2LLw1w8t3ucRzwkP1VUVU3HRYMqpIyvU1byvm078yuvtTPdgDIcA5bkMDzewuLk4iHOqJKCwIOHno5kpFG_O4gRuV-Srt3Xw2bmxjUoBlu5CH2kjA_HRC_3L2VCVx_yZshzaVp9dj_-FlcdUCnOOghHqhx2nlmY_VoFRDuyEyBg3HgyHQQUkW2tI_SQ2gyCEDALxetMUEfa2yBZ59yDJm80ZkDj4RXamBPJfsFDyN61BX5dNF4akx-L');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
<div class="absolute bottom-8 left-8 text-white">
<h3 class="text-2xl font-display mb-2">Refugio de Lino</h3>
<p class="text-sm opacity-80 uppercase tracking-widest">Suavidad y Calma</p>
</div>
</div>
<!-- Atardecer -->
<div class="md:col-span-2 group relative overflow-hidden rounded-xl h-[500px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Luz dorada de la tarde entrando por ventanales" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuD00JSuhV1YuZbsVW9ABb37xk6vUFgPT5jtGK9JalXQzqDWKzH4QNEhwSAuxK1vjGFhvlV_0n75hhXFlb3rW4bEXGt0xgFktQgr-a6gZYuahHbUXr-BE3PfryJN2DC9RGTqqktF2AkL6QDScekdzY2Kji1sjacCDAL1tQBM5_uzsMzJwN62KEvizi3Ba1yDi1aPlyfAS_NKWnyO7bQIV63axwP4MwDQFtD-MC47xZuO3l_194thOI3-aIxvGRRdq5Q1fvrsYm5_8iQi');"></div>
<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
<div class="absolute bottom-8 left-8 text-white">
<h3 class="text-2xl font-display mb-2">Hora de Oro</h3>
<p class="text-sm opacity-80 uppercase tracking-widest">El baile de las sombras</p>
</div>
</div>
</div>
</section>
<!-- Secretos de la Suite -->
<section class="bg-sand/30 dark:bg-navy-deep/20 rounded-xl p-12 mb-32 border border-sand/50 dark:border-white/5">
<div class="max-w-3xl mx-auto text-center mb-16">
<h2 class="text-4xl font-display mb-4 italic">Secretos de la Suite</h2>
<p class="text-navy-deep/60 dark:text-gray-400">Detalles invisibles que crean una estancia inolvidable.</p>
</div>
<div class="grid md:grid-cols-3 gap-12">
<div class="text-center">
<span class="material-symbols-outlined text-primary text-4xl mb-4">ac_unit</span>
<h4 class="text-xl font-display mb-3">Aroma de Autor</h4>
<p class="text-sm leading-relaxed text-navy-deep/70 dark:text-gray-400">
                        Difusión sutil de notas de azahar, higuera y pino mediterráneo, diseñada exclusivamente para Garden Bliss.
                    </p>
</div>
<div class="text-center">
<span class="material-symbols-outlined text-primary text-4xl mb-4">key</span>
<h4 class="text-xl font-display mb-3">Acceso Directo</h4>
<p class="text-sm leading-relaxed text-navy-deep/70 dark:text-gray-400">
                        Un sendero privado bordeado de cipreses le conduce directamente a una cala virgen de la Costa Brava.
                    </p>
</div>
<div class="text-center">
<span class="material-symbols-outlined text-primary text-4xl mb-4">nightlight</span>
<h4 class="text-xl font-display mb-3">Descanso de Seda</h4>
<p class="text-sm leading-relaxed text-navy-deep/70 dark:text-gray-400">
                        Carta de almohadas y sábanas de algodón egipcio de 600 hilos para un sueño reparador y profundo.
                    </p>
</div>
</div>
</section>
<!-- Amenities -->
<section class="mb-32">
<h3 class="text-center text-sm uppercase tracking-[0.3em] font-bold mb-12 opacity-50">Equipamiento &amp; Servicios</h3>
<div class="grid grid-cols-2 md:grid-cols-4 gap-8">
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">wifi</span>
<span class="text-sm font-medium">Wi-Fi de Alta Velocidad</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">coffee_maker</span>
<span class="text-sm font-medium">Cafetera Artesanal Nespresso</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">tv</span>
<span class="text-sm font-medium">Smart TV 55" Oculta</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">local_bar</span>
<span class="text-sm font-medium">Mini Bar Gourmet</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">spa</span>
<span class="text-sm font-medium">Amenities de Baño Orgánicos</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">pool</span>
<span class="text-sm font-medium">Acceso a Piscina Infinita</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">fitness_center</span>
<span class="text-sm font-medium">Gimnasio &amp; Yoga Studio</span>
</div>
<div class="flex items-center gap-4">
<span class="material-symbols-outlined text-navy-deep/40 dark:text-white/40">concierge</span>
<span class="text-sm font-medium">Servicio Concierge 24h</span>
</div>
</div>
</section>
</main>
<!-- Floating Booking Bar -->
<div class="fixed bottom-8 left-1/2 -translate-x-1/2 w-[90%] max-w-2xl z-50">
<div class="bg-white dark:bg-background-dark border border-navy-deep/10 dark:border-white/10 shadow-2xl rounded-full p-2 flex items-center justify-between pl-8">
<div class="flex flex-col">
<span class="text-[10px] uppercase tracking-widest font-bold text-navy-deep/50 dark:text-white/50">Garden Bliss</span>
<span class="text-lg font-display">Desde 450€ <span class="text-xs font-sans text-navy-deep/40 dark:text-white/40">/ noche</span></span>
</div>
<button class="bg-primary text-white px-8 py-3 rounded-full font-bold uppercase tracking-widest text-xs hover:bg-navy-deep transition-all transform active:scale-95 shadow-lg flex items-center gap-2">
<span>Reservar esta Suite</span>
<span class="material-symbols-outlined text-sm">calendar_month</span>
</button>
</div>
</div>
<!-- Footer -->
<footer class="bg-navy-deep text-white/60 py-20 px-6">
<div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-10">
<div class="flex flex-col items-center md:items-start gap-4">
<div class="flex items-center gap-2 text-white">
<span class="material-symbols-outlined text-2xl">landscape</span>
<span class="text-xl font-bold uppercase tracking-widest">Ridaura Beach Resort</span>
</div>
<p class="text-sm">Costa Brava, España. Un refugio de lujo atemporal.</p>
</div>
<div class="flex gap-8 text-sm uppercase tracking-widest font-medium">
<a class="hover:text-white transition-colors" href="#">Instagram</a>
<a class="hover:text-white transition-colors" href="#">Pinterest</a>
<a class="hover:text-white transition-colors" href="#">Contacto</a>
</div>
</div>
<div class="max-w-7xl mx-auto mt-16 pt-8 border-t border-white/10 text-center text-xs uppercase tracking-[0.2em]">
            © 2024 Ridaura Beach Resort — Todos los derechos reservados.
        </div>
</footer>
</body></html>[code.html](https://github.com/user-attachments/files/25154385/code.html)
config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#13ece5",
                        "background-light": "#f6f8f8",
                        "background-dark": "#102221",
                        "sand": "#f5f5f0",
                    },
                    fontFamily: {
                        "display": ["Newsreader", "serif"]
                    },
                    borderRadius: {
                        "DEFAULT": "0.25rem",
                        "lg": "0.5rem",
                        "xl": "0.75rem",
                        "full": "9999px"
                    },
                },
            },
        }
    </script>
<style>
        body {
            font-family: 'Newsreader', serif;
        }
        .luxury-shadow {
            box-shadow: 0 10px 30px -15px rgba(0, 0, 0, 0.1);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-[#111818] dark:text-white transition-colors duration-300">
<!-- Top Navigation Bar -->
<header class="fixed top-0 left-0 right-0 z-50 bg-white/90 dark:bg-background-dark/90 backdrop-blur-md border-b border-solid border-[#f0f4f4] dark:border-white/10 px-6 lg:px-20 py-4">
<div class="max-w-[1440px] mx-auto flex items-center justify-between">
<div class="flex items-center gap-3">
<div class="size-8 text-primary">
<svg fill="currentColor" viewbox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z"></path>
</svg>
</div>
<h2 class="text-xl font-bold tracking-tight">Ridaura</h2>
</div>
<nav class="hidden md:flex items-center gap-10">
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">El Hotel</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Habitaciones</a>
<a class="text-sm font-medium text-primary" href="#">Beach Club</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Gastronomía</a>
<a class="text-sm font-medium hover:text-primary transition-colors" href="#">Spa</a>
</nav>
<div class="flex items-center gap-6">
<button class="hidden sm:flex bg-primary text-[#111818] px-6 py-2.5 rounded-lg text-sm font-bold tracking-wide hover:opacity-90 transition-opacity">
                    RESERVAR HAMACA
                </button>
<div class="material-symbols-outlined cursor-pointer hover:text-primary">menu</div>
</div>
</div>
</header>
<!-- Cinematic Hero Section -->
<section class="relative h-screen w-full overflow-hidden">
<div class="absolute inset-0 bg-cover bg-center" data-alt="Piscina infinita de lujo al atardecer frente al mar Mediterráneo" style="background-image: linear-gradient(rgba(0,0,0,0.2), rgba(0,0,0,0.5)), url('https://lh3.googleusercontent.com/aida-public/AB6AXuDWj7sk2p5uav8yXSOe3qjUUkguWJDR7SepdEd5T0G1rraoOfPiiqaIgYa34CgOiTgdl9dxs9DgyqF6S0XUnW1GyUR-TWYOeNYDCI2U5PdNMyYH4SRawkv-MdK6buxC0tFGwHofLC5-m-DNPbiBM7zEcOCeOQpi25rKV-iQqLAjMO2w5xGR1mw_YTJ925q0To5TJV_jbulighNcDkzTs_2qcr8tPxZezP7CdXfeq-mBXSwOKGkyKxhYYVw1UUSzjRT1jqELgqn9pSmc');">
</div>
<div class="relative h-full flex flex-col items-center justify-center text-center px-4">
<h1 class="text-white text-5xl md:text-7xl font-light italic leading-tight tracking-tight mb-6 max-w-4xl">
                Donde el horizonte se funde con el azul
            </h1>
<p class="text-white text-lg md:text-xl font-light max-w-2xl opacity-90 leading-relaxed mb-10">
                Exclusividad a orillas del Mediterráneo y atmósfera de relax absoluto en nuestro Beach Club &amp; Infinity Pool.
            </p>
<button class="bg-primary text-[#111818] px-10 py-4 rounded-lg text-base font-bold tracking-widest hover:scale-105 transition-transform">
                DESCUBRIR LA EXPERIENCIA
            </button>
</div>
<div class="absolute bottom-10 left-1/2 -translate-x-1/2 animate-bounce text-white">
<span class="material-symbols-outlined text-4xl">keyboard_arrow_down</span>
</div>
</section>
<!-- Intro Text Section -->
<section class="py-24 px-6 bg-white dark:bg-background-dark">
<div class="max-w-4xl mx-auto text-center">
<span class="text-primary text-xs font-bold tracking-[0.3em] uppercase mb-4 block">El Arte del Descanso</span>
<h2 class="text-4xl md:text-5xl font-bold leading-tight mb-8">El Arte del Relax Absoluto</h2>
<p class="text-lg text-gray-600 dark:text-gray-400 leading-relaxed">
                Sumérjase en una atmósfera de calma y amplitud, donde cada detalle ha sido diseñado para su bienestar. 
                Nuestra piscina infinita es el corazón del resort, un espacio donde el tiempo se detiene y el servicio esmerado 
                eleva su estancia a una dimensión de lujo sin precedentes en la Costa Brava.
            </p>
</div>
</section>
<!-- Mosaic Gallery -->
<section class="py-12 px-6 lg:px-20 bg-sand/50 dark:bg-background-dark/50">
<div class="max-w-[1440px] mx-auto">
<div class="grid grid-cols-1 md:grid-cols-12 gap-6 h-auto md:h-[900px]">
<!-- Large Feature Image -->
<div class="md:col-span-8 group relative overflow-hidden rounded-xl h-[400px] md:h-full">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Vista aérea de la piscina infinita y hamacas de diseño" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBShGak8PkgKTGkPoIPN5xXk5mSov1UL-rH_ptxhT0un7p_KkJScBI9TCYEaao1fAbpBYTa1EOMJ9sasLdgMgxgOgFTX6Zh8uSB0u9boPVtImpymcRwxHSHxfa70vBu_Cop30Rmc3Gx--BXz42tEPqc3bfDJPm_A7rXzWHBHNF6yxm9VQUMyyEeuIiSZNn7MY4NhB6bTXbPn5nEq6nV7FmiwM1BEsbQUFsALKbalHBGkePiW44at-MRJQlNjbkN8eRP22fOEuNPZo8m');"></div>
<div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-colors"></div>
<div class="absolute bottom-8 left-8 text-white">
<p class="text-xs font-bold tracking-widest uppercase mb-2">Piscina Infinita</p>
<h3 class="text-2xl font-bold">Vistas Infinitas al Mediterráneo</h3>
</div>
</div>
<!-- Right Column Small Images -->
<div class="md:col-span-4 flex flex-col gap-6">
<div class="flex-1 group relative overflow-hidden rounded-xl h-[300px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Cóctel artesanal con frutas locales frente al mar" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuC5aTSuYQLCSYvAnhn5I6yDVPnOA-1-K0VzQjvlAo1NRA7-J2ZzE2pMXCkewBHIk9b043YQyj1GS717ROmndpUmEV7CLHeKhoc-OcMuawyzStLu3_O50hJoIx19C3Ut217qptxsIToto38s1GHpOUZhU_06gVn1U3issXLfxM8pu3XKxuYKVppl_YjiBIvz2q7LR2c6d9hI0Ip-pgGbaPuLYyWj4NsjHB1TLxUHev67Eyjm50nuHaMPPeSjzyODov44yKaT-RxnA5h7');"></div>
<div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-colors"></div>
<div class="absolute bottom-6 left-6 text-white">
<h3 class="text-xl font-bold">Mixología de Autor</h3>
</div>
</div>
<div class="flex-1 group relative overflow-hidden rounded-xl h-[300px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Camas balinesas privadas en el beach club" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuAPQW5OBV8JX9V3IO0ff_K8Z6m93lIsIQHUUn9bKLTiMK7xp0uILn72WysZdx7tvtgZF6yKkk32LzBgmWfXQMwS2Phi-Cevg5SVi3qMiv5scNQnV8FunpEgLsTn5U8wa2AbNvD37kf7NYxv0wqUpfuyxpMvlCVurUENdt-nqP4rWcqs2cF470Kn8lmgQmzZIiHQA600ah3unnslH9FM1wqMouc9hV0FM1wy4WpUP3SVf3NKHx2K2zfzdjDe7Xj-RbQXoKf9kGoX5YEF');"></div>
<div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-colors"></div>
<div class="absolute bottom-6 left-6 text-white">
<h3 class="text-xl font-bold">Camas Balinesas</h3>
</div>
</div>
</div>
<!-- Bottom Row for Detail Mosaic -->
<div class="md:col-span-12 grid grid-cols-1 md:grid-cols-3 gap-6 mt-6 md:mt-0">
<div class="group relative overflow-hidden rounded-xl h-[300px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Acceso privado a una cala de aguas cristalinas" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDp4Gjl7GerR606M6DZ5aiFb908wtKhdANhsF7gH4SujbjmeYIP-DxNZMPXmevtqNXHQ8TKbQ2fYfMOYihKsEtarz-qTAx6qsJcQWtQQhERmWVVk3x6KPUVRYeIXHukv_HwKZHeDMl5QCFj8l0goiGYgRVmGQXZNl7UhYGT__4jmAPLaMnmK7ZOaQAfQoWBr85IsES4D--BZoNAPJY5yvsvQ7poS6g0duawYa67m_Ylel00FQYHYWh209Dfre7Q0RmEXW52_J9VsJHC');"></div>
<div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-colors"></div>
<div class="absolute bottom-6 left-6 text-white">
<h3 class="text-xl font-bold">Acceso a la Cala</h3>
</div>
</div>
<div class="group relative overflow-hidden rounded-xl h-[300px]">
<div class="absolute inset-0 bg-cover bg-center transition-transform duration-700 group-hover:scale-110" data-alt="Detalle de toallas de algodón egipcio sobre hamacas" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDlRRIqm0_pV6YS5G-IL5evlvoq_6kBeeYfp1Cv34Ssz13kr4UvDt2pxfEg-IDcRADMuyhxPe7rPzWcOSwn8DfIvM7IlhozLLOH9b4aXmOq0uYchgbiIxjjXSeOCwsnVRMUAPUqHwr0bX6sj6HSX0AkQXPefqTma8wKHCu7GlmaoMlatnZNr_e_ITZgQDxHuyGlmsfaAImx3-Nq4__jJS_Od6iNfojvjnaZkvNVARV9U-BYbV_TcopReazHzFvgOgX86XR0Hmx8y-Uo');"></div>
<div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition-colors"></div>
<div class="absolute bottom-6 left-6 text-white">
<h3 class="text-xl font-bold">Algodón Egipcio</h3>
</div>
</div>
<div class="group relative overflow-hidden rounded-xl h-[300px] flex flex-col justify-center items-center bg-primary p-10 text-center text-[#111818]">
<span class="material-symbols-outlined text-5xl mb-4">temp_preferences_custom</span>
<h3 class="text-2xl font-bold mb-2">Servicio Concierge</h3>
<p class="text-sm">Atención personalizada en cada detalle de su estancia en la piscina.</p>
</div>
</div>
</div>
</div>
</section>
<!-- Services Grid -->
<section class="py-24 px-6 bg-white dark:bg-background-dark">
<div class="max-w-6xl mx-auto">
<div class="grid grid-cols-1 md:grid-cols-3 gap-16">
<div class="flex flex-col items-center text-center">
<div class="size-16 rounded-full bg-sand dark:bg-white/5 flex items-center justify-center mb-6 text-primary">
<span class="material-symbols-outlined text-3xl">restaurant</span>
</div>
<h4 class="text-xl font-bold mb-4">Servicio de Camareros</h4>
<p class="text-gray-600 dark:text-gray-400 leading-relaxed">Disfrute de nuestra carta de snacks y cócteles sin levantarse de su hamaca.</p>
</div>
<div class="flex flex-col items-center text-center">
<div class="size-16 rounded-full bg-sand dark:bg-white/5 flex items-center justify-center mb-6 text-primary">
<span class="material-symbols-outlined text-3xl">waves</span>
</div>
<h4 class="text-xl font-bold mb-4">Entorno Privado</h4>
<p class="text-gray-600 dark:text-gray-400 leading-relaxed">Acceso exclusivo para huéspedes a una cala virgen de aguas turquesas.</p>
</div>
<div class="flex flex-col items-center text-center">
<div class="size-16 rounded-full bg-sand dark:bg-white/5 flex items-center justify-center mb-6 text-primary">
<span class="material-symbols-outlined text-3xl">king_bed</span>
</div>
<h4 class="text-xl font-bold mb-4">Confort Premium</h4>
<p class="text-gray-600 dark:text-gray-400 leading-relaxed">Equipamiento de alta gama, desde sombrillas de diseño hasta toallas de hilo.</p>
</div>
</div>
</div>
</section>
<!-- Experience Packages -->
<section class="py-24 px-6 bg-sand dark:bg-background-dark/30">
<div class="max-w-7xl mx-auto">
<div class="flex justify-between items-end mb-12">
<div>
<span class="text-primary text-xs font-bold tracking-[0.3em] uppercase mb-4 block">Experiencias</span>
<h2 class="text-4xl font-bold">Planes de Día</h2>
</div>
<a class="text-primary font-bold border-b-2 border-primary/30 pb-1 hover:border-primary transition-all" href="#">Ver todos los paquetes</a>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
<!-- Package Card 1 -->
<div class="bg-white dark:bg-background-dark luxury-shadow rounded-xl overflow-hidden flex flex-col">
<div class="h-64 bg-cover bg-center" data-alt="Sesión de yoga frente al mar" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuB_Jq3Z4ZnnhGg_WVrVHCQRbkUdZ-JNDTUvHkuBRiqAhWtv-z6T2piKY4aoLOOB7m64oGPoGG-ZwcMJqLSVTmJrZ1Eu3xrKhHUTHtlFI5smNmhLwaLj3s3xpSdZse4lq-oInWXceHnPO9gsQ-60121PKsWeoKJhJWuNNtLtzVFn0LLAT0sgeHJIDdZ7SCTejG_L1lDmiOAoBvdyhrRts4Mkc5lxI5wmPJEVMA-KbDa9bIqEwMJnOJfrBx2JRJ2dCKRsPVbjpDWM-vVE')"></div>
<div class="p-8 flex flex-col flex-1">
<h3 class="text-2xl font-bold mb-3">Día de Serenidad</h3>
<p class="text-gray-600 dark:text-gray-400 mb-6 text-sm flex-1">Incluye hamaca VIP, kit de bienvenida orgánica, zumo detox y acceso ilimitado al circuito de aguas.</p>
<div class="flex items-center justify-between mt-auto">
<span class="text-xl font-bold">120€</span>
<button class="bg-primary/20 text-[#111818] dark:text-white px-6 py-2 rounded font-bold text-sm hover:bg-primary transition-colors">RESERVAR</button>
</div>
</div>
</div>
<!-- Package Card 2 -->
<div class="bg-white dark:bg-background-dark luxury-shadow rounded-xl overflow-hidden flex flex-col border-2 border-primary/30 scale-105 relative z-10">
<div class="absolute top-4 right-4 bg-primary text-[#111818] text-[10px] font-bold px-3 py-1 rounded-full uppercase tracking-tighter">Más Popular</div>
<div class="h-64 bg-cover bg-center" data-alt="Cama balinesa con vistas al horizonte" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuC3Swt6_LoTTxXEkOoZKolN0beXuaFQjaLEK_d-2WSSubWaQgVM9zyOb_mvbzF30oLhhZiv2wn3RUKpZcQswIEGya9DmhKkyvcgOg-1nuR6xmrjXNBpynmOxVj_qRTj4daaqLVEIHuHJrCrLR33qWYJL-aXZBtM6M2NWsmtxSfGljMIun4d5gVRT4Yjod2p0VDHs8bXUp97rLOIWvsqcCcTMAcqixnOGSJtg36TsEnewZutgUb120WonL_LzMFgbEZDkdzXn_XgS_Sf')"></div>
<div class="p-8 flex flex-col flex-1">
<h3 class="text-2xl font-bold mb-3">Experiencia Balinesa</h3>
<p class="text-gray-600 dark:text-gray-400 mb-6 text-sm flex-1">Cama balinesa privada para dos, botella de Champagne Laurent-Perrier y selección de frutas de temporada.</p>
<div class="flex items-center justify-between mt-auto">
<span class="text-xl font-bold">350€</span>
<button class="bg-primary text-[#111818] px-6 py-2 rounded font-bold text-sm hover:opacity-90 transition-colors">RESERVAR</button>
</div>
</div>
</div>
<!-- Package Card 3 -->
<div class="bg-white dark:bg-background-dark luxury-shadow rounded-xl overflow-hidden flex flex-col">
<div class="h-64 bg-cover bg-center" data-alt="Cena romántica al atardecer junto a la piscina" style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuC9x4YBgRg2UD7ctQWOniil8FEe0v0nL55ydN2RvNlEtPQLDdOg4Sq6HDhFXq3clwFvBxO3JOjxx25s1YvR2Uzhs71I2kuplz4TiTzZzLysCE2W_Lx7Q5lzdX-gycC5u4bhlWb0dSbi4K8qZFAyg2afJt6NkVs_pLLm3eyDkNRZyDOIdCVcgSiEOm6DZjgLGa8bgJkVO8GWhkPxc2HYqn-qBrGXK0Gi4nuPba8JyCZiTC2VYExj4GMJpPgJelv-EwXYxC84q5X4A9H_')"></div>
<div class="p-8 flex flex-col flex-1">
<h3 class="text-2xl font-bold mb-3">Atardecer VIP</h3>
<p class="text-gray-600 dark:text-gray-400 mb-6 text-sm flex-1">Acceso a partir de las 18h, tres cócteles de autor y música chill-out en directo frente al mar.</p>
<div class="flex items-center justify-between mt-auto">
<span class="text-xl font-bold">85€</span>
<button class="bg-primary/20 text-[#111818] dark:text-white px-6 py-2 rounded font-bold text-sm hover:bg-primary transition-colors">RESERVAR</button>
</div>
</div>
</div>
</div>
</div>
</section>
<!-- Footer -->
<footer class="bg-background-dark text-white py-20 px-6 border-t border-white/5">
<div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
<div class="md:col-span-1">
<div class="flex items-center gap-3 mb-6">
<div class="size-6 text-primary">
<svg fill="currentColor" viewbox="0 0 48 48" xmlns="http://www.w3.org/2000/svg">
<path d="M8.57829 8.57829C5.52816 11.6284 3.451 15.5145 2.60947 19.7452C1.76794 23.9758 2.19984 28.361 3.85056 32.3462C5.50128 36.3314 8.29667 39.7376 11.8832 42.134C15.4698 44.5305 19.6865 45.8096 24 45.8096C28.3135 45.8096 32.5302 44.5305 36.1168 42.134C39.7033 39.7375 42.4987 36.3314 44.1494 32.3462C45.8002 28.361 46.2321 23.9758 45.3905 19.7452C44.549 15.5145 42.4718 11.6284 39.4217 8.57829L24 24L8.57829 8.57829Z"></path>
</svg>
</div>
<h2 class="text-xl font-bold tracking-tight">Ridaura Beach Resort</h2>
</div>
<p class="text-sm text-gray-400 leading-relaxed mb-6">
                    Costa Brava, España.<br/>
                    Un refugio de lujo donde el mar y el cielo se encuentran.
                </p>
<div class="flex gap-4">
<a class="size-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-primary hover:text-background-dark transition-all" href="#">
<span class="material-symbols-outlined text-sm">public</span>
</a>
<a class="size-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-primary hover:text-background-dark transition-all" href="#">
<span class="material-symbols-outlined text-sm">photo_camera</span>
</a>
<a class="size-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-primary hover:text-background-dark transition-all" href="#">
<span class="material-symbols-outlined text-sm">video_library</span>
</a>
</div>
</div>
<div>
<h5 class="font-bold mb-6 text-primary uppercase tracking-widest text-xs">Explorar</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-white transition-colors" href="#">Suites &amp; Villas</a></li>
<li><a class="hover:text-white transition-colors" href="#">Gastronomía</a></li>
<li><a class="hover:text-white transition-colors" href="#">Bienestar &amp; Spa</a></li>
<li><a class="hover:text-white transition-colors" href="#">Bodas &amp; Eventos</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 text-primary uppercase tracking-widest text-xs">Información</h5>
<ul class="space-y-4 text-sm text-gray-400">
<li><a class="hover:text-white transition-colors" href="#">Cómo llegar</a></li>
<li><a class="hover:text-white transition-colors" href="#">Sostenibilidad</a></li>
<li><a class="hover:text-white transition-colors" href="#">Carreras</a></li>
<li><a class="hover:text-white transition-colors" href="#">Contacto</a></li>
</ul>
</div>
<div>
<h5 class="font-bold mb-6 text-primary uppercase tracking-widest text-xs">Newsletter</h5>
<p class="text-xs text-gray-500 mb-4">Suscríbase para recibir ofertas exclusivas y novedades.</p>
<div class="relative">
<input class="w-full bg-white/5 border border-white/10 rounded px-4 py-3 text-sm focus:outline-none focus:border-primary" placeholder="Su email" type="email"/>
<button class="absolute right-2 top-1/2 -translate-y-1/2 text-primary">
<span class="material-symbols-outlined">arrow_forward</span>
</button>
</div>
</div>
</div>
<div class="max-w-7xl mx-auto border-t border-white/5 mt-16 pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-[10px] text-gray-500 uppercase tracking-widest">
<p>© 2024 Ridaura Beach Resort. Todos los derechos reservados.</p>
<div class="flex gap-8">
<a class="hover:text-white" href="#">Privacidad</a>
<a class="hover:text-white" href="#">Cookies</a>
<a class="hover:text-white" href="#">Aviso Legal</a>
</div>
</div>
</footer>
</body></html>
