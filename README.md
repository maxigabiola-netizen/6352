<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Golden Fortune Casino</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Poppins:wght@400;600&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #0a0a0a;
            color: #f0f0f0;
        }
        
        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }
        
        .gold-gradient {
            background: linear-gradient(90deg, #d4af37 0%, #f9d423 50%, #d4af37 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(212, 175, 55, 0.3);
        }
        
        .btn-gold {
            background: linear-gradient(90deg, #d4af37 0%, #f9d423 100%);
        }
        
        .btn-gold:hover {
            background: linear-gradient(90deg, #c39e30 0%, #e8c11e 100%);
        }
    </style>
</head>
<body class="min-h-screen">
    <!-- Header -->
    <header class="bg-black/90 backdrop-blur-md sticky top-0 z-50 border-b border-gray-800">
        <nav class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center">
                <img src="https://placehold.co/50x50" alt="Logo de Golden Fortune Casino - Corona dorada sobre fondo negro" class="mr-3">
                <h1 class="text-xl font-bold gold-gradient">Golden Fortune</h1>
            </div>
            
            <div class="hidden md:flex space-x-6">
                <a href="#inicio" class="text-white hover:text-yellow-400 transition">Inicio</a>
                <a href="#juegos" class="text-white hover:text-yellow-400 transition">Juegos</a>
                <a href="#promociones" class="text-white hover:text-yellow-400 transition">Promociones</a>
                <a href="#nosotros" class="text-white hover:text-yellow-400 transition">Sobre Nosotros</a>
            </div>
            
            <div>
                <button class="bg-transparent border border-yellow-500 text-yellow-500 px-4 py-2 rounded-md hover:bg-yellow-500 hover:text-white transition">
                    Iniciar Sesión
                </button>
                <button class="btn-gold text-black px-4 py-2 rounded-md hover:bg-yellow-600 transition ml-2">
                    Registrarse
                </button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="relative h-screen flex items-center bg-[url('https://placehold.co/1920x1080')] bg-cover bg-center">
        <div class="absolute inset-0 bg-black/60"></div>
        <div class="container mx-auto px-4 z-10">
            <div class="max-w-2xl">
                <h1 class="text-5xl md:text-7xl font-bold mb-4 gold-gradient">Golden Fortune Casino</h1>
                <p class="text-xl mb-8 text-white">El destino definitivo para la emoción del juego online. Premios extraordinarios, juegos increíbles y una experiencia inigualable.</p>
                <div class="flex space-x-4">
                    <button class="btn-gold text-black px-8 py-3 rounded-lg text-lg font-semibold hover:bg-yellow-600 transition">
                        Jugar Ahora
                    </button>
                    <button class="bg-transparent border-2 border-white text-white px-8 py-3 rounded-lg text-lg font-semibold hover:bg-white hover:text-black transition">
                        Explorar Juegos
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Games Section -->
    <section id="juegos" class="py-20 bg-gray-900">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl font-bold mb-4 gold-gradient">Nuestros Juegos</h2>
                <p class="text-gray-400 max-w-2xl mx-auto">Descubre nuestra colección de juegos premium con las mejores probabilidades y los premios más grandes.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Game 1 -->
                <div class="bg-gray-800 rounded-xl overflow-hidden transition-all duration-300 card-hover">
                    <div class="relative">
                        <img src="https://placehold.co/600x400" alt="Ruleta europea con fondo negro y números dorados, fichas de casino apiladas en la mesa" class="w-full h-48 object-cover">
                        <div class="absolute top-2 right-2 bg-yellow-500 text-black px-2 py-1 rounded text-xs font-bold">
                            NUEVO
                        </div>
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-start">
                            <h3 class="text-xl font-bold mb-2">Ruleta Europea</h3>
                            <span class="text-green-500 text-sm font-semibold flex items-center">
                                <i class="fas fa-circle text-xs mr-1"></i> En vivo
                            </span>
                        </div>
                        <p class="text-gray-400 text-sm mb-4">La clásica ruleta con un solo cero para mayores probabilidades de ganar.</p>
                        <button class="w-full btn-gold text-black py-2 rounded-lg font-medium">
                            Jugar Ahora
                        </button>
                    </div>
                </div>
                
                <!-- Game 2 -->
                <div class="bg-gray-800 rounded-xl overflow-hidden transition-all duration-300 card-hover">
                    <img src="https://placehold.co/600x400" alt="Máquina tragamonedas brillante con símbolos de frutas y siete dorados" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">777 Diamond Fruits</h3>
                        <p class="text-gray-400 text-sm mb-4">Tragaperras clásica con giros gratis y multiplicadores de hasta 10x.</p>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-yellow-500 text-sm">95.7% RTP</span>
                            <span class="text-gray-500">Max win: 5000x</span>
                        </div>
                        <button class="w-full btn-gold text-black py-2 rounded-lg font-medium">
                            Jugar Ahora
                        </button>
                    </div>
                </div>
                
                <!-- Game 3 -->
                <div class="bg-gray-800 rounded-xl overflow-hidden transition-all duration-300 card-hover">
                    <img src="https://placehold.co/600x400" alt="Mesa de blackjack con cartas y fichas dispersas bajo luz cálida" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start">
                            <h3 class="text-xl font-bold mb-2">Blackjack VIP</h3>
                            <span class="text-green-500 text-sm font-semibold flex items-center">
                                <i class="fas fa-circle text-xs mr-1"></i> En vivo
                            </span>
                        </div>
                        <p class="text-gray-400 text-sm mb-4">Variante premium con crupier en vivo y apuestas desde $1 hasta $10,000.</p>
                        <button class="w-full btn-gold text-black py-2 rounded-lg font-medium">
                            Jugar Ahora
                        </button>
                    </div>
                </div>
                
                <!-- Game 4 -->
                <div class="bg-gray-800 rounded-xl overflow-hidden transition-all duration-300 card-hover">
                    <div class="relative">
                        <img src="https://placehold.co/600x400" alt="Tablero de bingo con bolas de colores y cartones en primer plano" class="w-full h-48 object-cover">
                        <div class="absolute top-2 right-2 bg-red-500 text-white px-2 py-1 rounded text-xs font-bold">
                            POPULAR
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Bingo Fortune</h3>
                        <p class="text-gray-400 text-sm mb-4">Juega al bingo con otros jugadores y oportunidades de ganar premios acumulados.</p>
                        <div class="flex justify-between items-center mb-4">
                            <span class="text-yellow-500 text-sm">94.3% RTP</span>
                            <span class="text-gray-500">Jackpot: $250,000</span>
                        </div>
                        <button class="w-full btn-gold text-black py-2 rounded-lg font-medium">
                            Jugar Ahora
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <button class="bg-transparent border border-yellow-500 text-yellow-500 px-8 py-3 rounded-lg text-lg font-semibold hover:bg-yellow-500 hover:text-white transition">
                    Ver Todos los Juegos
                </button>
            </div>
        </div>
    </section>

    <!-- Promotions Section -->
    <section id="promociones" class="py-20 bg-black">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl font-bold mb-4 gold-gradient">Promociones Exclusivas</h2>
                <p class="text-gray-400 max-w-2xl mx-auto">Beneficios especiales para nuestros jugadores más valiosos.</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Promotion 1 -->
                <div class="relative bg-gradient-to-br from-yellow-600 to-yellow-800 rounded-xl overflow-hidden">
                    <div class="p-8 text-white">
                        <div class="absolute top-4 right-4 bg-black/30 px-3 py-1 rounded-lg text-sm font-bold">
                            NUEVO
                        </div>
                        <h3 class="text-2xl font-bold mb-4">Bono de Bienvenida</h3>
                        <p class="mb-6">Obtén hasta $1000 en bonos + 100 giros gratis en tu primer depósito.</p>
                        <div class="bg-black/30 p-4 rounded-lg mb-6">
                            <p class="text-yellow-400 font-bold text-lg">100% hasta $1000</p>
                            <p class="text-sm">Código: GOLDEN100</p>
                        </div>
                        <button class="w-full bg-black text-white py-3 rounded-lg font-bold hover:bg-gray-900 transition">
                            Reclamar Oferta
                        </button>
                    </div>
                </div>
                
                <!-- Promotion 2 -->
                <div class="relative bg-gradient-to-br from-gray-800 to-gray-900 rounded-xl overflow-hidden border border-gray-700">
                    <div class="p-8 text-white">
                        <h3 class="text-2xl font-bold mb-4">Cashback Semanal</h3>
                        <p class="mb-6">Recibe hasta el 15% de cashback en tus pérdidas cada semana.</p>
                        <div class="bg-gray-900/50 p-4 rounded-lg mb-6">
                            <p class="text-yellow-400 font-bold text-lg">Hasta 15% Cashback</p>
                            <p class="text-sm">Automático cada lunes</p>
                        </div>
                        <button class="w-full btn-gold text-black py-3 rounded-lg font-bold hover:bg-yellow-600 transition">
                            Más Información
                        </button>
                    </div>
                </div>
                
                <!-- Promotion 3 -->
                <div class="relative bg-gradient-to-br from-purple-700 to-purple-900 rounded-xl overflow-hidden">
                    <div class="p-8 text-white">
                        <h3 class="text-2xl font-bold mb-4">Torneo VIP</h3>
                        <p class="mb-6">Compite por el premio mayor de $50,000 en nuestro torneo mensual.</p>
                        <div class="bg-black/30 p-4 rounded-lg mb-6">
                            <p class="text-yellow-400 font-bold text-lg">$50,000 en Premios</p>
                            <p class="text-sm">Temporada 15 en curso</p>
                        </div>
                        <button class="w-full bg-purple-500 text-white py-3 rounded-lg font-bold hover:bg-purple-600 transition">
                            Unirse Ahora
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="py-20 bg-gray-900">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl font-bold mb-4 gold-gradient">¿Por qué elegirnos?</h2>
                <p class="text-gray-400 max-w-2xl mx-auto">Golden Fortune ofrece una experiencia de juego premium con las mejores características del mercado.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Feature 1 -->
                <div class="text-center p-6 bg-gray-800 rounded-xl">
                    <div class="bg-yellow-500/20 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-lock text-yellow-500 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2">Seguridad Garantizada</h3>
                    <p class="text-gray-400">Protegemos tus datos y transacciones con cifrado bancario de 256-bit.</p>
                </div>
                
                <!-- Feature 2 -->
                <div class="text-center p-6 bg-gray-800 rounded-xl">
                    <div class="bg-yellow-500/20 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-bolt text-yellow-500 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-2">Retiros Rápidos</h3>
                    <p class="text-gray-400">Pagos procesados en menos de 2 horas para métodos seleccionados.</p>
                </div>
                
                <!-- Feature 3 -->
                <div class="text-center p-6 bg-gray-800 rounded-xl">
                    <div class="bg-yellow-500/20 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-headse
