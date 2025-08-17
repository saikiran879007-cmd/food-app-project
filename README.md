<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FoodieExpress - Food, Medicine & Gifts Delivery India</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: {
                            50: '#f3f4ff',
                            100: '#e8e5ff',
                            500: '#8b5cf6',
                            600: '#7c3aed',
                            700: '#6d28d9'
                        }
                    },
                    fontFamily: {
                        'inter': ['Inter', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { 
            font-family: 'Inter', sans-serif; 
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
        }
        
        /* Enhanced Card Animations */
        .card-hover { 
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); 
            transform: translateZ(0);
        }
        .card-hover:hover { 
            transform: translateY(-8px) scale(1.02); 
            box-shadow: 0 20px 40px rgba(0,0,0,0.15), 0 0 0 1px rgba(255,255,255,0.1);
        }
        .card-hover:active { transform: translateY(-4px) scale(1.01); }
        
        /* Premium Gradients */
        .gradient-bg { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
        .food-gradient { background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #ffecd2 100%); }
        .medicine-gradient { background: linear-gradient(135deg, #a8edea 0%, #fed6e3 50%, #d299c2 100%); }
        .gift-gradient { background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 50%, #ff8a80 100%); }
        
        /* Glass Morphism Effects */
        .glass-card {
            background: rgba(255, 255, 255, 0.25);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.18);
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
        }
        
        /* Neumorphism Effects */
        .neuro-card {
            background: #f0f0f3;
            box-shadow: 20px 20px 60px #bebebe, -20px -20px 60px #ffffff;
            border-radius: 20px;
        }
        
        /* Enhanced Animations */
        .page { 
            display: none; 
            animation: fadeIn 0.5s ease-in-out;
        }
        .page.active { 
            display: block; 
            animation: slideInUp 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        @keyframes slideInUp {
            from { 
                opacity: 0; 
                transform: translateY(30px); 
            }
            to { 
                opacity: 1; 
                transform: translateY(0); 
            }
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        @keyframes bounce {
            0%, 20%, 53%, 80%, 100% { transform: translateY(0); }
            40%, 43% { transform: translateY(-10px); }
            70% { transform: translateY(-5px); }
            90% { transform: translateY(-2px); }
        }
        
        /* Premium Button Styles */
        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            box-shadow: 0 4px 15px 0 rgba(116, 75, 162, 0.75);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px 0 rgba(116, 75, 162, 0.5);
        }
        
        .btn-primary:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }
        
        .btn-primary:hover:before {
            left: 100%;
        }
        
        /* Enhanced Navigation */
        .bottom-nav-item { 
            transition: all 0.3s ease;
            position: relative;
        }
        .bottom-nav-item.active { 
            color: #8b5cf6; 
            transform: translateY(-2px);
        }
        .bottom-nav-item.active:after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 50%;
            transform: translateX(-50%);
            width: 4px;
            height: 4px;
            background: #8b5cf6;
            border-radius: 50%;
        }
        
        /* Loading Animations */
        .skeleton { 
            background: linear-gradient(90deg, #f3f4f6 25%, #e5e7eb 50%, #f3f4f6 75%); 
            background-size: 200% 100%; 
            animation: loading 1.5s infinite; 
        }
        @keyframes loading { 
            0% { background-position: 200% 0; } 
            100% { background-position: -200% 0; } 
        }
        
        /* Real-time Tracking Animations */
        .tracking-dot {
            width: 12px;
            height: 12px;
            background: #10b981;
            border-radius: 50%;
            animation: pulse 2s infinite;
            box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
        }
        
        .delivery-vehicle {
            animation: bounce 2s infinite;
        }
        
        .progress-bar {
            background: linear-gradient(90deg, #10b981, #34d399);
            animation: progressFill 3s ease-in-out;
        }
        
        @keyframes progressFill {
            from { width: 0%; }
            to { width: 100%; }
        }
        
        /* Enhanced Search */
        .search-container {
            position: relative;
            overflow: hidden;
        }
        
        .search-container:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, rgba(255,255,255,0.1), rgba(255,255,255,0.3));
            pointer-events: none;
        }
        
        /* Premium Shadows */
        .shadow-premium {
            box-shadow: 
                0 2px 4px rgba(0,0,0,0.02),
                0 4px 8px rgba(0,0,0,0.04),
                0 8px 16px rgba(0,0,0,0.06),
                0 16px 32px rgba(0,0,0,0.08);
        }
        
        /* Floating Action Button */
        .fab {
            position: fixed;
            bottom: 100px;
            right: 20px;
            width: 56px;
            height: 56px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            cursor: pointer;
            transition: all 0.3s ease;
            z-index: 1000;
        }
        
        .fab:hover {
            transform: scale(1.1);
            box-shadow: 0 12px 30px rgba(0,0,0,0.4);
        }
        
        /* Status Indicators */
        .status-online { 
            background: linear-gradient(135deg, #10b981, #34d399);
            animation: pulse 2s infinite;
        }
        .status-preparing { 
            background: linear-gradient(135deg, #f59e0b, #fbbf24);
            animation: pulse 2s infinite;
        }
        .status-delivery { 
            background: linear-gradient(135deg, #3b82f6, #60a5fa);
            animation: bounce 1s infinite;
        }
        
        /* Interactive Elements */
        .interactive:hover {
            cursor: pointer;
            transform: scale(1.02);
        }
        
        /* Responsive Enhancements */
        @media (max-width: 640px) {
            .card-hover:hover {
                transform: translateY(-4px) scale(1.01);
            }
        }
        
        /* Dark Mode Support */
        @media (prefers-color-scheme: dark) {
            body {
                background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            }
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Mobile App Container -->
    <div class="max-w-sm mx-auto bg-white min-h-screen relative">
        
        <!-- Home Page -->
        <div id="home" class="page active">
            <!-- Header -->
            <div class="bg-gradient-to-br from-purple-600 via-purple-700 to-indigo-800 text-white p-4 pb-6 shadow-premium">
                <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center space-x-3">
                        <button onclick="toggleCustomerSlider()" class="w-12 h-12 glass-card rounded-full flex items-center justify-center interactive hover:scale-110 transition-all duration-300">
                            <span class="text-xl">☰</span>
                        </button>
                        <div>
                            <p class="text-sm opacity-90 font-medium">Deliver to</p>
                            <div class="flex items-center space-x-2">
                                <span class="font-bold text-lg">Koramangala, Bangalore</span>
                                <div class="w-2 h-2 bg-green-400 rounded-full animate-pulse"></div>
                            </div>
                        </div>
                    </div>
                    <div class="flex items-center space-x-3">
                        <div class="relative">
                            <div class="w-12 h-12 glass-card rounded-full flex items-center justify-center interactive hover:scale-110 transition-all duration-300">
                                <span class="text-xl">🔔</span>
                            </div>
                            <div class="absolute -top-1 -right-1 w-6 h-6 bg-gradient-to-r from-yellow-400 to-orange-500 rounded-full flex items-center justify-center shadow-lg animate-bounce">
                                <span class="text-xs text-black font-bold">3</span>
                            </div>
                        </div>
                        <div class="w-12 h-12 glass-card rounded-full flex items-center justify-center interactive hover:scale-110 transition-all duration-300">
                            <span class="text-xl animate-pulse">❤️</span>
                        </div>
                    </div>
                </div>

                <!-- Search Bar -->
                <div class="relative search-container">
                    <input type="text" id="search-input" placeholder="Search for restaurants, cuisines, dishes..." 
                           class="w-full bg-white/95 backdrop-blur-sm text-gray-800 placeholder-gray-500 px-4 py-4 pl-14 rounded-2xl focus:outline-none focus:ring-4 focus:ring-white/30 shadow-premium transition-all duration-300"
                           oninput="handleSearch(this.value)" onkeypress="handleSearchKeypress(event)">
                    <div class="absolute left-4 top-1/2 transform -translate-y-1/2">
                        <div class="w-8 h-8 bg-gradient-to-r from-purple-500 to-indigo-600 rounded-full flex items-center justify-center">
                            <span class="text-white text-sm">🔍</span>
                        </div>
                    </div>
                    <div class="absolute right-4 top-1/2 transform -translate-y-1/2">
                        <div class="w-8 h-8 bg-gradient-to-r from-green-400 to-blue-500 rounded-full flex items-center justify-center">
                            <span class="text-white text-sm">🎤</span>
                        </div>
                    </div>
                    <!-- Search Results Dropdown -->
                    <div id="search-results" class="absolute top-full left-0 right-0 bg-white/95 backdrop-blur-lg rounded-2xl shadow-premium mt-2 max-h-80 overflow-y-auto z-50 hidden border border-white/20">
                        <!-- Results will be populated by JavaScript -->
                    </div>
                </div>
            </div>

            <!-- Categories Horizontal Scroll -->
            <div class="bg-white/80 backdrop-blur-sm px-4 py-6 border-b border-gray-100/50">
                <div class="flex space-x-6 overflow-x-auto pb-2">
                    <div onclick="showPage('food')" class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-orange-400 via-red-500 to-pink-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-bounce">🍕</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-orange-600 transition-colors">Food</p>
                        <p class="text-xs text-gray-500">2,847 restaurants</p>
                    </div>
                    <div onclick="showPage('medicine')" class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-blue-400 via-green-500 to-teal-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-pulse">💊</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-blue-600 transition-colors">Medicine</p>
                        <p class="text-xs text-gray-500">156 pharmacies</p>
                    </div>
                    <div onclick="showPage('gifts')" class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-purple-400 via-pink-500 to-rose-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-bounce">🎁</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-purple-600 transition-colors">Gifts</p>
                        <p class="text-xs text-gray-500">89 gift shops</p>
                    </div>
                    <div class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-green-400 via-emerald-500 to-teal-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-pulse">🥗</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-green-600 transition-colors">Healthy</p>
                        <p class="text-xs text-gray-500">234 options</p>
                    </div>
                    <div class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-yellow-400 via-orange-500 to-red-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-bounce">☕</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-yellow-600 transition-colors">Drinks</p>
                        <p class="text-xs text-gray-500">567 beverages</p>
                    </div>
                    <div class="flex-shrink-0 text-center cursor-pointer group">
                        <div class="w-20 h-20 bg-gradient-to-br from-pink-400 via-rose-500 to-red-600 rounded-3xl mx-auto mb-3 flex items-center justify-center shadow-premium group-hover:scale-110 transition-all duration-300 relative overflow-hidden">
                            <div class="absolute inset-0 bg-white/20 rounded-3xl"></div>
                            <span class="text-3xl relative z-10 group-hover:animate-pulse">🍰</span>
                        </div>
                        <p class="text-sm font-bold text-gray-800 group-hover:text-pink-600 transition-colors">Desserts</p>
                        <p class="text-xs text-gray-500">345 sweets</p>
                    </div>
                </div>
            </div>

            <!-- Offers Banner - Swiggy Style -->
            <div class="px-4 py-4">
                <div class="flex space-x-3 overflow-x-auto pb-2">
                    <div class="bg-gradient-to-r from-orange-500 to-red-500 rounded-xl p-4 text-white flex-shrink-0 w-80">
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="font-bold text-lg">🎉 50% OFF</p>
                                <p class="text-sm opacity-90">Up to ₹200 • Use code SAVE50</p>
                                <p class="text-xs opacity-75 mt-1">Valid on orders above ₹500</p>
                            </div>
                            <div class="text-4xl">🍔</div>
                        </div>
                    </div>
                    
                    <div class="bg-gradient-to-r from-green-500 to-blue-500 rounded-xl p-4 text-white flex-shrink-0 w-80">
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="font-bold text-lg">🚚 FREE DELIVERY</p>
                                <p class="text-sm opacity-90">No minimum order • Use code FREESHIP</p>
                                <p class="text-xs opacity-75 mt-1">Valid for limited time</p>
                            </div>
                            <div class="text-4xl">🍕</div>
                        </div>
                    </div>
                    
                    <div class="bg-gradient-to-r from-purple-500 to-pink-500 rounded-xl p-4 text-white flex-shrink-0 w-80">
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="font-bold text-lg">⚡ FLASH SALE</p>
                                <p class="text-sm opacity-90">30% off on selected items</p>
                                <p class="text-xs opacity-75 mt-1">Ends in 2 hours</p>
                            </div>
                            <div class="text-4xl">🌮</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Featured Items Horizontal Scroll -->
            <div class="px-4 mb-4">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-lg font-bold text-gray-800">What's on your mind?</h2>
                </div>
                <div class="flex space-x-3 overflow-x-auto pb-2">
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-red-400 to-orange-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🍕</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Pizza</p>
                    </div>
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-green-400 to-blue-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🍔</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Burgers</p>
                    </div>
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-yellow-400 to-red-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🌮</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Mexican</p>
                    </div>
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-purple-400 to-pink-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🍜</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Asian</p>
                    </div>
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-blue-400 to-purple-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🍝</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Italian</p>
                    </div>
                    <div class="flex-shrink-0 w-24 text-center cursor-pointer">
                        <div class="w-20 h-20 bg-gradient-to-br from-green-400 to-yellow-500 rounded-xl mx-auto mb-2 flex items-center justify-center">
                            <span class="text-3xl">🥗</span>
                        </div>
                        <p class="text-xs font-medium text-gray-800">Salads</p>
                    </div>
                </div>
            </div>

            <!-- Top Restaurants -->
            <div class="px-4 mb-6">
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-lg font-bold text-gray-800">Top restaurants</h2>
                    <button class="text-red-500 font-medium text-sm">See all</button>
                </div>
                
                <div class="space-y-4">
                    <div onclick="showPage('restaurant')" class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400&h=300&fit=crop&crop=center" alt="Pizza" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-green-600">
                                20% OFF
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                25-30 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Mario's Pizza Palace</h3>
                                    <p class="text-sm text-gray-600">Italian, Pizza, Pasta</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.8 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹300 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?w=400&h=300&fit=crop&crop=center" alt="Biryani" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-red-600">
                                BESTSELLER
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                20-25 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Biryani House</h3>
                                    <p class="text-sm text-gray-600">North Indian, Biryani, Kebabs</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.6 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹240 for two</span>
                                <span class="text-sm text-orange-600 font-medium">₹59 delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=400&h=300&fit=crop&crop=center" alt="Dosa" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-green-600">
                                NEW
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                15-20 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Dosa Corner</h3>
                                    <p class="text-sm text-gray-600">South Indian, Dosa, Idli</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.5 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹180 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1596797038530-2c107229654b?w=400&h=300&fit=crop&crop=center" alt="Thali" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-blue-600">
                                PROMOTED
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                30-35 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Thali Express</h3>
                                    <p class="text-sm text-gray-600">Gujarati, Thali, Vegetarian</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.7 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹320 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <!-- Additional Restaurants -->
                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=400&h=300&fit=crop&crop=center" alt="Indian Food" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-orange-600">
                                30% OFF
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                35-40 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Spice Garden</h3>
                                    <p class="text-sm text-gray-600">North Indian, Curry, Biryani</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.4 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹380 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=400&h=300&fit=crop&crop=center" alt="Paneer" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-purple-600">
                                PREMIUM
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                45-50 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Paneer Palace</h3>
                                    <p class="text-sm text-gray-600">Punjabi, Paneer, Tandoor</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.9 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹650 for two</span>
                                <span class="text-sm text-orange-600 font-medium">₹89 delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?w=400&h=300&fit=crop&crop=center" alt="Chaat" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-green-600">
                                STREET FOOD
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                15-20 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Chaat Bazaar</h3>
                                    <p class="text-sm text-gray-600">Street Food, Chaat, Snacks</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.3 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹250 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=400&h=300&fit=crop&crop=center" alt="Mithai" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-pink-600">
                                SWEET DEAL
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                25-30 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Mithai Junction</h3>
                                    <p class="text-sm text-gray-600">Sweets, Mithai, Desserts</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.6 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">₹290 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=400&h=300&fit=crop&crop=center" alt="Mediterranean" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-blue-600">
                                TRENDING
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                30-35 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Mediterranean Delight</h3>
                                    <p class="text-sm text-gray-600">Mediterranean, Greek, Kebabs</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.5 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$22 for two</span>
                                <span class="text-sm text-orange-600 font-medium">$3.99 delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=400&h=300&fit=crop&crop=center" alt="BBQ" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-red-600">
                                HOT DEAL
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                40-45 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Smoky BBQ House</h3>
                                    <p class="text-sm text-gray-600">BBQ, Grilled, American</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.7 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$28 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <!-- Additional New Restaurants -->
                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=400&h=300&fit=crop&crop=center" alt="Pasta" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-blue-600">
                                CHEF'S SPECIAL
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                25-30 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Bella Italia</h3>
                                    <p class="text-sm text-gray-600">Italian, Pasta, Wine</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.8 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$24 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=400&h=300&fit=crop&crop=center" alt="Thai Food" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-orange-600">
                                SPICY SPECIAL
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                35-40 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Thai Garden</h3>
                                    <p class="text-sm text-gray-600">Thai, Asian, Curry</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.6 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$19 for two</span>
                                <span class="text-sm text-orange-600 font-medium">$2.99 delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=400&h=300&fit=crop&crop=center" alt="Salad Bowl" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-green-600">
                                SUPER HEALTHY
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                15-20 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Green Bowl Co.</h3>
                                    <p class="text-sm text-gray-600">Healthy, Bowls, Smoothies</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.5 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$16 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?w=400&h=300&fit=crop&crop=center" alt="Donuts" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-pink-600">
                                FRESH BAKED
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                20-25 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Donut Delight</h3>
                                    <p class="text-sm text-gray-600">Donuts, Coffee, Pastries</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.4 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$12 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1606787366850-de6330128bfc?w=400&h=300&fit=crop&crop=center" alt="Chicken Wings" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-red-600">
                                GAME DAY SPECIAL
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                30-35 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Wing Stop Express</h3>
                                    <p class="text-sm text-gray-600">Wings, Sports Bar, American</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.3 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$22 for two</span>
                                <span class="text-sm text-orange-600 font-medium">$3.99 delivery</span>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white rounded-xl overflow-hidden card-hover cursor-pointer shadow-sm">
                        <div class="relative">
                            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae?w=400&h=300&fit=crop&crop=center" alt="Sandwich" class="h-40 w-full object-cover">
                            <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-yellow-600">
                                LUNCH COMBO
                            </div>
                            <div class="absolute top-3 right-3 bg-black/20 backdrop-blur rounded-full p-2">
                                <span class="text-white text-lg">❤️</span>
                            </div>
                            <div class="absolute bottom-3 right-3 bg-white px-2 py-1 rounded-full text-xs font-medium">
                                12-18 min
                            </div>
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Subway Fresh</h3>
                                    <p class="text-sm text-gray-600">Sandwiches, Subs, Healthy</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold flex items-center">
                                    4.2 ⭐
                                </div>
                            </div>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">$14 for two</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Medicine & Gifts Quick Access -->
            <div class="px-4 mb-6">
                <h2 class="text-lg font-bold text-gray-800 mb-4">More services</h2>
                <div class="grid grid-cols-2 gap-4">
                    <div onclick="showPage('medicine')" class="bg-gradient-to-br from-blue-50 to-green-50 rounded-xl p-4 card-hover cursor-pointer border border-blue-100">
                        <div class="w-12 h-12 bg-blue-500 rounded-xl mb-3 flex items-center justify-center">
                            <span class="text-white text-xl">💊</span>
                        </div>
                        <h3 class="font-bold text-gray-800 mb-1">Medicine</h3>
                        <p class="text-xs text-gray-600 mb-2">24/7 pharmacy delivery</p>
                        <p class="text-xs text-blue-600 font-medium">156 stores available</p>
                    </div>
                    <div onclick="showPage('gifts')" class="bg-gradient-to-br from-pink-50 to-purple-50 rounded-xl p-4 card-hover cursor-pointer border border-pink-100">
                        <div class="w-12 h-12 bg-pink-500 rounded-xl mb-3 flex items-center justify-center">
                            <span class="text-white text-xl">🎁</span>
                        </div>
                        <h3 class="font-bold text-gray-800 mb-1">Gifts</h3>
                        <p class="text-xs text-gray-600 mb-2">Flowers, cakes & more</p>
                        <p class="text-xs text-pink-600 font-medium">89 gift shops</p>
                    </div>
                </div>
            </div>

            <!-- Bottom Padding -->
            <div class="pb-20"></div>
        </div>

        <!-- Customer Details Slider -->
        <div id="customerSlider" class="fixed inset-0 bg-black/50 z-50 hidden">
            <div class="bg-white w-80 h-full transform -translate-x-full transition-transform duration-300 overflow-y-auto" id="sliderContent">
                <div class="p-6">
                    <!-- Profile Header -->
                    <div class="flex items-center justify-between mb-6">
                        <h2 class="text-xl font-bold text-gray-800">Account</h2>
                        <button onclick="toggleCustomerSlider()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                            <span class="text-lg">✕</span>
                        </button>
                    </div>

                    <!-- User Info -->
                    <div class="bg-gradient-to-r from-purple-600 to-blue-500 rounded-xl p-4 text-white mb-6">
                        <div class="flex items-center space-x-3">
                            <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center">
                                <span class="text-2xl">👤</span>
                            </div>
                            <div>
                                <h3 class="font-bold text-lg">Priya Sharma</h3>
                                <p class="text-sm opacity-90">+91 98765 43210</p>
                                <p class="text-xs opacity-75">priya.sharma@gmail.com</p>
                            </div>
                        </div>
                        <div class="mt-3 bg-white/20 rounded-lg p-2">
                            <p class="text-xs opacity-90">Gold Member</p>
                            <p class="text-sm font-medium">2,847 points earned</p>
                        </div>
                    </div>

                    <!-- Menu Items -->
                    <div class="space-y-1">
                        <div onclick="showPage('orders')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">📋</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Your Orders</p>
                                <p class="text-xs text-gray-500">Track & reorder</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>

                        <div onclick="showSliderPage('favorites')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-red-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">❤️</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Favorites</p>
                                <p class="text-xs text-gray-500">Your saved items</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>

                        <div onclick="showSliderPage('addresses')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-green-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">📍</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Addresses</p>
                                <p class="text-xs text-gray-500">Manage delivery locations</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>

                        <div onclick="showSliderPage('offers')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-yellow-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">🎁</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Offers & Coupons</p>
                                <p class="text-xs text-gray-500">Save more on orders</p>
                            </div>
                            <div class="bg-red-500 text-white px-2 py-1 rounded-full text-xs font-medium">3</div>
                        </div>

                        <div onclick="showSliderPage('payments')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">💳</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Payment Methods</p>
                                <p class="text-xs text-gray-500">Cards & wallets</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>

                        <div onclick="showSliderPage('settings')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-orange-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">⚙️</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Settings</p>
                                <p class="text-xs text-gray-500">Notifications & privacy</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>

                        <div onclick="showSliderPage('help')" class="flex items-center space-x-4 p-3 rounded-lg hover:bg-gray-50 cursor-pointer">
                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                <span class="text-lg">❓</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Help & Support</p>
                                <p class="text-xs text-gray-500">FAQs & contact us</p>
                            </div>
                            <span class="text-gray-400">→</span>
                        </div>
                    </div>

                    <!-- Logout -->
                    <div class="mt-8 pt-6 border-t border-gray-200">
                        <button class="flex items-center space-x-3 text-red-600 font-medium">
                            <span class="text-lg">🚪</span>
                            <span>Logout</span>
                        </button>
                    </div>
                </div>

                <!-- Slider Sub-pages -->
                <div id="sliderPages" class="hidden">
                    <!-- Favorites Page -->
                    <div id="favorites-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Favorites</h2>
                                <div class="bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-medium">8 saved</div>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=60&h=60&fit=crop&crop=center" alt="Pizza" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Mario's Pizza Palace</h3>
                                            <p class="text-sm text-gray-600">Italian • Pizza • 25-30 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.8</span>
                                                <span class="text-xs text-gray-500">Last ordered: 2 days ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=60&h=60&fit=crop&crop=center" alt="Burger" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Burger Junction</h3>
                                            <p class="text-sm text-gray-600">American • Burgers • 20-25 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.6</span>
                                                <span class="text-xs text-gray-500">Last ordered: 1 week ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=60&h=60&fit=crop&crop=center" alt="Tacos" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Taco Fiesta</h3>
                                            <p class="text-sm text-gray-600">Mexican • Tacos • 15-20 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.5</span>
                                                <span class="text-xs text-gray-500">Last ordered: 3 days ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>

                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=60&h=60&fit=crop&crop=center" alt="Sushi" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Tokyo Sushi Bar</h3>
                                            <p class="text-sm text-gray-600">Japanese • Sushi • 45-50 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.9</span>
                                                <span class="text-xs text-gray-500">Last ordered: 5 days ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>

                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=60&h=60&fit=crop&crop=center" alt="Indian" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Spice Garden</h3>
                                            <p class="text-sm text-gray-600">Indian • Curry • 35-40 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.4</span>
                                                <span class="text-xs text-gray-500">Last ordered: 1 week ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>

                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1551782450-a2132b4ba21d?w=60&h=60&fit=crop&crop=center" alt="Healthy" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Fresh & Fit</h3>
                                            <p class="text-sm text-gray-600">Healthy • Salads • 15-20 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.3</span>
                                                <span class="text-xs text-gray-500">Last ordered: 4 days ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>

                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?w=60&h=60&fit=crop&crop=center" alt="Dessert" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Sweet Dreams Bakery</h3>
                                            <p class="text-sm text-gray-600">Desserts • Cakes • 25-30 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.6</span>
                                                <span class="text-xs text-gray-500">Last ordered: 6 days ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>

                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <img src="https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=60&h=60&fit=crop&crop=center" alt="Thai" class="w-12 h-12 rounded-lg object-cover">
                                        <div class="flex-1">
                                            <h3 class="font-semibold text-gray-800">Thai Garden</h3>
                                            <p class="text-sm text-gray-600">Thai • Asian • 35-40 min</p>
                                            <div class="flex items-center space-x-2 mt-1">
                                                <span class="text-xs text-green-600">⭐ 4.6</span>
                                                <span class="text-xs text-gray-500">Last ordered: 2 weeks ago</span>
                                            </div>
                                        </div>
                                        <button class="text-red-500 text-xl">❤️</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Addresses Page -->
                    <div id="addresses-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Addresses</h2>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-white rounded-xl p-4 shadow-sm border border-purple-200">
                                    <div class="flex items-start justify-between">
                                        <div class="flex items-start space-x-3">
                                            <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center">
                                                <span class="text-lg">🏠</span>
                                            </div>
                                            <div>
                                                <h3 class="font-semibold text-gray-800">Home</h3>
                                                <p class="text-sm text-gray-600">123 HSR Layout, 2nd Sector</p>
                                                <p class="text-sm text-gray-600">Bangalore, Karnataka 560102</p>
                                                <p class="text-xs text-purple-600 mt-1">Default address</p>
                                            </div>
                                        </div>
                                        <button class="text-gray-400">⋮</button>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-start justify-between">
                                        <div class="flex items-start space-x-3">
                                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                                <span class="text-lg">🏢</span>
                                            </div>
                                            <div>
                                                <h3 class="font-semibold text-gray-800">Work</h3>
                                                <p class="text-sm text-gray-600">456 Electronic City, Phase 1</p>
                                                <p class="text-sm text-gray-600">Bangalore, Karnataka 560100</p>
                                            </div>
                                        </div>
                                        <button class="text-gray-400">⋮</button>
                                    </div>
                                </div>
                                
                                <button class="w-full bg-purple-500 text-white py-3 rounded-xl font-medium">
                                    + Add New Address
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Offers Page -->
                    <div id="offers-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Offers & Coupons</h2>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-gradient-to-r from-red-500 to-pink-500 rounded-xl p-4 text-white">
                                    <div class="flex items-center justify-between">
                                        <div>
                                            <h3 class="font-bold text-lg">SAVE50</h3>
                                            <p class="text-sm opacity-90">50% off up to $10</p>
                                            <p class="text-xs opacity-75">Valid on orders above $25</p>
                                            <p class="text-xs opacity-75 mt-1">Expires: Dec 31, 2024</p>
                                        </div>
                                        <button class="bg-white text-red-500 px-4 py-2 rounded-lg font-medium text-sm">Use Now</button>
                                    </div>
                                </div>
                                
                                <div class="bg-gradient-to-r from-green-500 to-blue-500 rounded-xl p-4 text-white">
                                    <div class="flex items-center justify-between">
                                        <div>
                                            <h3 class="font-bold text-lg">FREESHIP</h3>
                                            <p class="text-sm opacity-90">Free delivery</p>
                                            <p class="text-xs opacity-75">No minimum order</p>
                                            <p class="text-xs opacity-75 mt-1">Expires: Jan 15, 2025</p>
                                        </div>
                                        <button class="bg-white text-green-500 px-4 py-2 rounded-lg font-medium text-sm">Use Now</button>
                                    </div>
                                </div>
                                
                                <div class="bg-gradient-to-r from-purple-500 to-indigo-500 rounded-xl p-4 text-white">
                                    <div class="flex items-center justify-between">
                                        <div>
                                            <h3 class="font-bold text-lg">NEWUSER</h3>
                                            <p class="text-sm opacity-90">60% off first order</p>
                                            <p class="text-xs opacity-75">Up to $15 discount</p>
                                            <p class="text-xs opacity-75 mt-1">For new users only</p>
                                        </div>
                                        <button class="bg-white text-purple-500 px-4 py-2 rounded-lg font-medium text-sm">Used</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Payments Page -->
                    <div id="payments-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Payment Methods</h2>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-white rounded-xl p-4 shadow-sm border border-purple-200">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-12 h-8 bg-gradient-to-r from-blue-600 to-purple-600 rounded flex items-center justify-center">
                                            <span class="text-white text-xs font-bold">VISA</span>
                                        </div>
                                        <div class="flex-1">
                                            <p class="font-semibold text-gray-800">•••• •••• •••• 4532</p>
                                            <p class="text-sm text-gray-600">Expires 12/26</p>
                                        </div>
                                        <div class="text-xs bg-purple-100 text-purple-600 px-2 py-1 rounded">Default</div>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-12 h-8 bg-gradient-to-r from-red-600 to-orange-600 rounded flex items-center justify-center">
                                            <span class="text-white text-xs font-bold">MC</span>
                                        </div>
                                        <div class="flex-1">
                                            <p class="font-semibold text-gray-800">•••• •••• •••• 8901</p>
                                            <p class="text-sm text-gray-600">Expires 08/27</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm border">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-12 h-8 bg-gradient-to-r from-green-600 to-blue-600 rounded flex items-center justify-center">
                                            <span class="text-white text-xs font-bold">💰</span>
                                        </div>
                                        <div class="flex-1">
                                            <p class="font-semibold text-gray-800">QuickPay Wallet</p>
                                            <p class="text-sm text-gray-600">Balance: $47.50</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <button class="w-full bg-purple-500 text-white py-3 rounded-xl font-medium">
                                    + Add Payment Method
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Settings Page -->
                    <div id="settings-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Settings</h2>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-white rounded-xl p-4 shadow-sm">
                                    <h3 class="font-semibold text-gray-800 mb-3">Notifications</h3>
                                    <div class="space-y-3">
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Order updates</span>
                                            <div class="w-12 h-6 bg-purple-500 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute right-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Promotional offers</span>
                                            <div class="w-12 h-6 bg-gray-300 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute left-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">New restaurants</span>
                                            <div class="w-12 h-6 bg-purple-500 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute right-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm">
                                    <h3 class="font-semibold text-gray-800 mb-3">Privacy</h3>
                                    <div class="space-y-3">
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Location tracking</span>
                                            <div class="w-12 h-6 bg-purple-500 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute right-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Data sharing</span>
                                            <div class="w-12 h-6 bg-gray-300 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute left-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm">
                                    <h3 class="font-semibold text-gray-800 mb-3">App Preferences</h3>
                                    <div class="space-y-3">
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Dark mode</span>
                                            <div class="w-12 h-6 bg-gray-300 rounded-full relative">
                                                <div class="w-5 h-5 bg-white rounded-full absolute left-0.5 top-0.5"></div>
                                            </div>
                                        </div>
                                        <div class="flex items-center justify-between">
                                            <span class="text-gray-700">Language</span>
                                            <span class="text-gray-500">English</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Help Page -->
                    <div id="help-slider" class="slider-page hidden">
                        <div class="p-6">
                            <div class="flex items-center space-x-4 mb-6">
                                <button onclick="hideSliderPage()" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">
                                    <span class="text-lg">←</span>
                                </button>
                                <h2 class="text-xl font-bold text-gray-800">Help & Support</h2>
                            </div>
                            
                            <div class="space-y-4">
                                <div class="bg-white rounded-xl p-4 shadow-sm">
                                    <h3 class="font-semibold text-gray-800 mb-3">Frequently Asked Questions</h3>
                                    <div class="space-y-3">
                                        <div class="border-b border-gray-100 pb-2">
                                            <p class="font-medium text-gray-800">How do I track my order?</p>
                                            <p class="text-sm text-gray-600 mt-1">Go to 'Your Orders' and click on the active order to see live tracking.</p>
                                        </div>
                                        <div class="border-b border-gray-100 pb-2">
                                            <p class="font-medium text-gray-800">How do I cancel an order?</p>
                                            <p class="text-sm text-gray-600 mt-1">You can cancel within 2 minutes of placing the order from the order details page.</p>
                                        </div>
                                        <div class="border-b border-gray-100 pb-2">
                                            <p class="font-medium text-gray-800">What are the delivery charges?</p>
                                            <p class="text-sm text-gray-600 mt-1">Delivery is free for orders above $25. Otherwise, charges vary by distance.</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="bg-white rounded-xl p-4 shadow-sm">
                                    <h3 class="font-semibold text-gray-800 mb-3">Contact Us</h3>
                                    <div class="space-y-3">
                                        <div class="flex items-center space-x-3">
                                            <div class="w-10 h-10 bg-green-100 rounded-lg flex items-center justify-center">
                                                <span class="text-lg">📞</span>
                                            </div>
                                            <div>
                                                <p class="font-medium text-gray-800">Call Support</p>
                                                <p class="text-sm text-gray-600">1800-FOODIE-EXPRESS</p>
                                            </div>
                                        </div>
                                        <div class="flex items-center space-x-3">
                                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                                <span class="text-lg">💬</span>
                                            </div>
                                            <div>
                                                <p class="font-medium text-gray-800">Live Chat</p>
                                                <p class="text-sm text-gray-600">Available 24/7</p>
                                            </div>
                                        </div>
                                        <div class="flex items-center space-x-3">
                                            <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center">
                                                <span class="text-lg">✉️</span>
                                            </div>
                                            <div>
                                                <p class="font-medium text-gray-800">Email Support</p>
                                                <p class="text-sm text-gray-600">support@foodieexpress.in</p>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Food Category Page -->
        <div id="food" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="showPage('home')" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">Food Delivery</h1>
                        <p class="text-sm text-gray-600">2,847 restaurants available</p>
                    </div>
                    <button class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">🔍</span>
                    </button>
                </div>
            </div>

            <!-- Filter Tabs -->
            <div class="bg-white px-4 py-3 border-b border-gray-100">
                <div class="flex space-x-4 overflow-x-auto">
                    <button class="bg-primary-500 text-white px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">All</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Fast Food</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Pizza</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Asian</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Healthy</button>
                </div>
            </div>

            <!-- Restaurant List -->
            <div class="p-4 space-y-4 mb-20">
                <!-- Zomato Style Card -->
                <div onclick="showPage('restaurant')" class="bg-white rounded-2xl overflow-hidden card-hover cursor-pointer shadow-sm border border-gray-100">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400&h=300&fit=crop&crop=center" alt="Pizza" class="h-40 w-full object-cover">
                        <div class="absolute top-3 left-3 bg-white px-2 py-1 rounded-full text-xs font-bold text-green-600 shadow-sm">
                            20% OFF
                        </div>
                        <div class="absolute top-3 right-3 bg-white/90 backdrop-blur rounded-full p-2 shadow-sm">
                            <span class="text-red-500 text-lg">❤️</span>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/60 to-transparent p-4">
                            <div class="flex items-center justify-between text-white">
                                <div>
                                    <h3 class="font-bold text-lg">Mario's Pizza Palace</h3>
                                    <p class="text-sm opacity-90">Italian • Pizza • Pasta</p>
                                </div>
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold">
                                    4.8 ⭐
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="p-4">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center space-x-4">
                                <span class="text-sm text-gray-500">25-30 min</span>
                                <span class="text-sm text-gray-500">₹300 for two</span>
                            </div>
                            <span class="text-sm text-green-600 font-medium">Free delivery</span>
                        </div>
                    </div>
                </div>

                <!-- Swiggy Style Card -->
                <div class="bg-white rounded-2xl overflow-hidden card-hover cursor-pointer shadow-sm">
                    <div class="flex">
                        <div class="flex-1 p-4">
                            <div class="flex items-start justify-between mb-2">
                                <div>
                                    <h3 class="font-bold text-gray-800">Biryani House</h3>
                                    <p class="text-sm text-gray-600">North Indian • Biryani • Kebabs</p>
                                    <div class="flex items-center space-x-4 mt-2">
                                        <span class="text-sm font-medium text-primary-600">⭐ 4.6 (1.8k)</span>
                                        <span class="text-sm text-gray-500">20-25 min</span>
                                    </div>
                                </div>
                            </div>
                            <div class="flex items-center justify-between mt-3">
                                <span class="text-sm text-gray-500">₹240 for two</span>
                                <div class="bg-orange-100 text-orange-800 px-2 py-1 rounded-lg text-xs font-medium">
                                    ₹59 delivery
                                </div>
                            </div>
                        </div>
                        <div class="w-32 h-32 relative">
                            <img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?w=200&h=200&fit=crop&crop=center" alt="Biryani" class="w-full h-full object-cover rounded-2xl m-2">
                            <div class="absolute top-3 right-3 bg-white/90 backdrop-blur rounded-full p-1 shadow-sm">
                                <span class="text-red-500 text-sm">❤️</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Mixed Style Card -->
                <div class="bg-white rounded-2xl overflow-hidden card-hover cursor-pointer shadow-sm">
                    <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop&crop=center" alt="Tacos" class="h-40 w-full object-cover">
                    <div class="p-4">
                        <div class="flex items-start justify-between mb-2">
                            <div>
                                <h3 class="font-bold text-gray-800">Taco Fiesta</h3>
                                <p class="text-sm text-gray-600">Mexican • Tacos • Burritos</p>
                                <div class="flex items-center space-x-2 mt-1">
                                    <span class="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-medium">NEW</span>
                                    <span class="bg-red-100 text-red-800 px-2 py-1 rounded text-xs font-medium">TRENDING</span>
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="bg-green-600 text-white px-2 py-1 rounded text-xs font-bold mb-1">
                                    4.5 ⭐
                                </div>
                                <p class="text-xs text-gray-500">1.2k reviews</p>
                            </div>
                        </div>
                        <div class="flex items-center justify-between">
                            <div class="flex items-center space-x-4">
                                <span class="text-sm text-gray-500">15-20 min</span>
                                <span class="text-sm text-gray-500">$10 for two</span>
                            </div>
                            <span class="text-sm text-green-600 font-medium">Free delivery</span>
                        </div>
                    </div>
                </div>

                <!-- Compact List Style -->
                <div class="bg-white rounded-2xl card-hover cursor-pointer shadow-sm">
                    <div class="flex items-center p-4">
                        <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=80&h=80&fit=crop&crop=center" alt="Noodles" class="w-16 h-16 rounded-xl object-cover">
                        <div class="flex-1 ml-4">
                            <div class="flex items-start justify-between">
                                <div>
                                    <h3 class="font-bold text-gray-800">Noodle House</h3>
                                    <p class="text-sm text-gray-600">Asian • Noodles • Soup</p>
                                    <div class="flex items-center space-x-3 mt-1">
                                        <span class="text-sm font-medium text-primary-600">⭐ 4.7</span>
                                        <span class="text-sm text-gray-500">30-35 min</span>
                                        <span class="text-sm text-gray-500">$18 for two</span>
                                    </div>
                                </div>
                                <div class="text-right">
                                    <span class="text-sm text-green-600 font-medium">Free delivery</span>
                                    <div class="mt-1">
                                        <span class="text-red-500 text-lg">❤️</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Additional restaurants with varied styles -->
                <div class="bg-white rounded-2xl overflow-hidden card-hover cursor-pointer shadow-sm">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=400&h=300&fit=crop&crop=center" alt="Indian Food" class="h-40 w-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent"></div>
                        <div class="absolute top-3 left-3 flex space-x-2">
                            <span class="bg-orange-500 text-white px-2 py-1 rounded-full text-xs font-bold">30% OFF</span>
                            <span class="bg-white text-orange-600 px-2 py-1 rounded-full text-xs font-bold">BESTSELLER</span>
                        </div>
                        <div class="absolute bottom-3 left-3 right-3">
                            <div class="flex items-end justify-between text-white">
                                <div>
                                    <h3 class="font-bold text-lg">Spice Garden</h3>
                                    <p class="text-sm opacity-90">Indian • Curry • Biryani</p>
                                </div>
                                <div class="bg-green-600 px-2 py-1 rounded text-xs font-bold">
                                    4.4 ⭐
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="p-4">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center space-x-4">
                                <span class="text-sm text-gray-500">35-40 min</span>
                                <span class="text-sm text-gray-500">$20 for two</span>
                            </div>
                            <span class="text-sm text-green-600 font-medium">Free delivery</span>
                        </div>
                    </div>
                </div>

                <!-- Premium Restaurant Card -->
                <div class="bg-gradient-to-r from-purple-50 to-pink-50 rounded-2xl overflow-hidden card-hover cursor-pointer shadow-sm border border-purple-200">
                    <div class="flex">
                        <div class="flex-1 p-4">
                            <div class="flex items-center space-x-2 mb-2">
                                <span class="bg-purple-600 text-white px-2 py-1 rounded-full text-xs font-bold">PREMIUM</span>
                                <span class="bg-yellow-400 text-black px-2 py-1 rounded-full text-xs font-bold">⭐ GOLD</span>
                            </div>
                            <h3 class="font-bold text-gray-800">Tokyo Sushi Bar</h3>
                            <p class="text-sm text-gray-600">Japanese • Sushi • Ramen</p>
                            <div class="flex items-center space-x-4 mt-2">
                                <span class="text-sm font-medium text-purple-600">⭐ 4.9 (2.5k)</span>
                                <span class="text-sm text-gray-500">45-50 min</span>
                            </div>
                            <div class="flex items-center justify-between mt-3">
                                <span class="text-sm text-gray-500">$35 for two</span>
                                <span class="text-sm text-orange-600 font-medium">$4.99 delivery</span>
                            </div>
                        </div>
                        <div class="w-32 h-32 relative">
                            <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=200&h=200&fit=crop&crop=center" alt="Sushi" class="w-full h-full object-cover rounded-2xl m-2">
                            <div class="absolute top-3 right-3 bg-white/90 backdrop-blur rounded-full p-1 shadow-sm">
                                <span class="text-red-500 text-sm">❤️</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Restaurant Detail Page -->
        <div id="restaurant" class="page">
            <!-- Header with Image -->
            <div class="relative">
                <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=600&h=400&fit=crop&crop=center" alt="Pizza Restaurant" class="h-48 w-full object-cover">
                <button onclick="showPage('food')" class="absolute top-4 left-4 w-10 h-10 bg-black/20 backdrop-blur rounded-full flex items-center justify-center text-white">
                    <span class="text-lg">←</span>
                </button>
                <button class="absolute top-4 right-4 w-10 h-10 bg-black/20 backdrop-blur rounded-full flex items-center justify-center text-white">
                    <span class="text-lg">❤️</span>
                </button>
            </div>

            <!-- Restaurant Info -->
            <div class="bg-white p-4 border-b border-gray-100">
                <div class="flex items-start justify-between mb-3">
                    <div>
                        <h1 class="text-2xl font-bold text-gray-800">Mario's Pizza Palace</h1>
                        <p class="text-gray-600">Italian • Pizza • Pasta</p>
                    </div>
                    <div class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm font-medium">
                        Open
                    </div>
                </div>
                
                <div class="flex items-center space-x-6 mb-4">
                    <div class="flex items-center space-x-1">
                        <span class="text-primary-600">⭐</span>
                        <span class="font-semibold">4.8</span>
                        <span class="text-gray-500 text-sm">(2,100+ ratings)</span>
                    </div>
                    <div class="flex items-center space-x-1">
                        <span class="text-gray-600">🕒</span>
                        <span class="text-sm text-gray-600">25-30 min</span>
                    </div>
                    <div class="flex items-center space-x-1">
                        <span class="text-green-600">🚚</span>
                        <span class="text-sm text-green-600">Free delivery</span>
                    </div>
                </div>

                <div class="bg-yellow-50 border border-yellow-200 rounded-lg p-3">
                    <p class="text-sm text-yellow-800">
                        <span class="font-medium">🎉 Special Offer:</span> Get 20% off on orders above $30. Use code PIZZA20
                    </p>
                </div>
            </div>

            <!-- Menu Categories -->
            <div class="bg-white px-4 py-3 border-b border-gray-100">
                <div class="flex space-x-4 overflow-x-auto">
                    <button class="bg-primary-500 text-white px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Popular</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Pizza</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Pasta</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Salads</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium whitespace-nowrap">Drinks</button>
                </div>
            </div>

            <!-- Menu Items -->
            <div class="p-4 space-y-4 mb-20">
                <h2 class="text-lg font-bold text-gray-800">Popular Items</h2>
                
                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=80&h=80&fit=crop&crop=center" alt="Margherita Pizza" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Margherita Pizza</h3>
                                <div class="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-medium">BESTSELLER</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Fresh tomatoes, mozzarella, basil, olive oil</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹339</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.8 (234)</span>
                                </div>
                                <button onclick="addToCart('Margherita Pizza', 339)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=80&h=80&fit=crop&crop=center" alt="Pepperoni Pizza" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Pepperoni Pizza</h3>
                                <div class="bg-red-100 text-red-800 px-2 py-1 rounded text-xs font-medium">SPICY</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Pepperoni, mozzarella, tomato sauce, oregano</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹399</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.7 (189)</span>
                                </div>
                                <button onclick="addToCart('Pepperoni Pizza', 399)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1621996346565-e3dbc353d2e5?w=80&h=80&fit=crop&crop=center" alt="Supreme Pizza" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Supreme Pizza</h3>
                                <div class="bg-purple-100 text-purple-800 px-2 py-1 rounded text-xs font-medium">PREMIUM</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Pepperoni, sausage, bell peppers, onions, mushrooms</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹499</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.9 (156)</span>
                                </div>
                                <button onclick="addToCart('Supreme Pizza', 499)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=80&h=80&fit=crop&crop=center" alt="Spaghetti Carbonara" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Spaghetti Carbonara</h3>
                                <div class="bg-yellow-100 text-yellow-800 px-2 py-1 rounded text-xs font-medium">CHEF'S CHOICE</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Creamy pasta with bacon, eggs, and parmesan</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹299</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.6 (98)</span>
                                </div>
                                <button onclick="addToCart('Spaghetti Carbonara', 299)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1572441713132-51c75654db73?w=80&h=80&fit=crop&crop=center" alt="Fettuccine Alfredo" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Fettuccine Alfredo</h3>
                                <div class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs font-medium">CREAMY</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Rich alfredo sauce with fettuccine pasta</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹279</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.5 (87)</span>
                                </div>
                                <button onclick="addToCart('Fettuccine Alfredo', 279)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=80&h=80&fit=crop&crop=center" alt="Caesar Salad" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Caesar Salad</h3>
                                <div class="bg-green-100 text-green-800 px-2 py-1 rounded text-xs font-medium">HEALTHY</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Romaine lettuce, croutons, parmesan, caesar dressing</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹259</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.4 (76)</span>
                                </div>
                                <button onclick="addToCart('Caesar Salad', 259)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=80&h=80&fit=crop&crop=center" alt="Garlic Bread" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Garlic Bread</h3>
                                <div class="bg-orange-100 text-orange-800 px-2 py-1 rounded text-xs font-medium">SIDE</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Toasted bread with garlic butter and herbs</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹139</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.7 (145)</span>
                                </div>
                                <button onclick="addToCart('Garlic Bread', 139)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?w=80&h=80&fit=crop&crop=center" alt="Tiramisu" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Tiramisu</h3>
                                <div class="bg-pink-100 text-pink-800 px-2 py-1 rounded text-xs font-medium">DESSERT</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Classic Italian dessert with coffee and mascarpone</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹179</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.8 (92)</span>
                                </div>
                                <button onclick="addToCart('Tiramisu', 179)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <img src="https://images.unsplash.com/photo-1544145945-f90425340c7e?w=80&h=80&fit=crop&crop=center" alt="Coca Cola" class="w-20 h-20 rounded-xl object-cover">
                        <div class="flex-1">
                            <div class="flex items-start justify-between mb-1">
                                <h3 class="font-semibold text-gray-800">Coca Cola</h3>
                                <div class="bg-red-100 text-red-800 px-2 py-1 rounded text-xs font-medium">DRINK</div>
                            </div>
                            <p class="text-sm text-gray-600 mb-2">Chilled classic cola drink (330ml)</p>
                            <div class="flex items-center justify-between">
                                <div>
                                    <span class="font-bold text-lg text-gray-800">₹59</span>
                                    <span class="text-sm text-gray-500 ml-2">⭐ 4.3 (67)</span>
                                </div>
                                <button onclick="addToCart('Coca Cola', 59)" class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Add</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Medicine Category Page -->
        <div id="medicine" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="showPage('home')" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">Medicine Delivery</h1>
                        <p class="text-sm text-gray-600">156 pharmacies available</p>
                    </div>
                    <button class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">🔍</span>
                    </button>
                </div>
            </div>

            <!-- Upload Prescription Banner -->
            <div class="p-4">
                <div class="bg-blue-50 border border-blue-200 rounded-2xl p-4 mb-4">
                    <div class="flex items-center space-x-3">
                        <div class="w-12 h-12 bg-blue-500 rounded-xl flex items-center justify-center">
                            <span class="text-white text-xl">📋</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-blue-900">Upload Prescription</h3>
                            <p class="text-sm text-blue-700">Get medicines delivered with valid prescription</p>
                        </div>
                        <button class="bg-blue-500 text-white px-4 py-2 rounded-lg text-sm font-medium">Upload</button>
                    </div>
                </div>
            </div>

            <!-- Categories -->
            <div class="px-4 mb-4">
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-white rounded-2xl p-4 text-center card-hover shadow-sm">
                        <div class="w-16 h-16 bg-red-100 rounded-2xl mx-auto mb-3 flex items-center justify-center">
                            <span class="text-2xl">🩹</span>
                        </div>
                        <p class="font-semibold text-gray-800">First Aid</p>
                        <p class="text-xs text-gray-500">Bandages, antiseptics</p>
                    </div>
                    <div class="bg-white rounded-2xl p-4 text-center card-hover shadow-sm">
                        <div class="w-16 h-16 bg-green-100 rounded-2xl mx-auto mb-3 flex items-center justify-center">
                            <span class="text-2xl">🌿</span>
                        </div>
                        <p class="font-semibold text-gray-800">Herbal</p>
                        <p class="text-xs text-gray-500">Natural remedies</p>
                    </div>
                </div>
            </div>

            <!-- Pharmacy List -->
            <div class="p-4 space-y-4 mb-20">
                <h2 class="text-lg font-bold text-gray-800">Nearby Pharmacies</h2>
                
                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-blue-400 to-green-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">💊</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">HealthCare Plus Pharmacy</h3>
                            <p class="text-sm text-gray-600">Licensed pharmacy • 24/7 available</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.9 (1.5k)</span>
                                <span class="text-sm text-gray-500">15-20 min</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-green-400 to-blue-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">🏥</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">MediQuick Store</h3>
                            <p class="text-sm text-gray-600">General medicines • Health products</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.7 (892)</span>
                                <span class="text-sm text-gray-500">10-15 min</span>
                                <span class="text-sm text-orange-600 font-medium">$3.99 delivery</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-purple-400 to-pink-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">🌿</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">Natural Remedies</h3>
                            <p class="text-sm text-gray-600">Herbal medicines • Organic products</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.6 (654)</span>
                                <span class="text-sm text-gray-500">25-30 min</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Gifts Category Page -->
        <div id="gifts" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="showPage('home')" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">Gift Delivery</h1>
                        <p class="text-sm text-gray-600">89 gift shops available</p>
                    </div>
                    <button class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">🔍</span>
                    </button>
                </div>
            </div>

            <!-- Occasions -->
            <div class="p-4">
                <h2 class="text-lg font-bold text-gray-800 mb-4">Shop by Occasion</h2>
                <div class="grid grid-cols-2 gap-4 mb-6">
                    <div class="bg-white rounded-2xl p-4 text-center card-hover shadow-sm">
                        <div class="w-16 h-16 bg-pink-100 rounded-2xl mx-auto mb-3 flex items-center justify-center">
                            <span class="text-2xl">🎂</span>
                        </div>
                        <p class="font-semibold text-gray-800">Birthday</p>
                        <p class="text-xs text-gray-500">Cakes, flowers, gifts</p>
                    </div>
                    <div class="bg-white rounded-2xl p-4 text-center card-hover shadow-sm">
                        <div class="w-16 h-16 bg-red-100 rounded-2xl mx-auto mb-3 flex items-center justify-center">
                            <span class="text-2xl">💝</span>
                        </div>
                        <p class="font-semibold text-gray-800">Anniversary</p>
                        <p class="text-xs text-gray-500">Romantic gifts</p>
                    </div>
                </div>
            </div>

            <!-- Gift Shops -->
            <div class="p-4 space-y-4 mb-20">
                <h2 class="text-lg font-bold text-gray-800">Popular Gift Shops</h2>
                
                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-pink-400 to-purple-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">🌹</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">Bloom & Blossom</h3>
                            <p class="text-sm text-gray-600">Fresh flowers • Bouquets • Plants</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.8 (1.2k)</span>
                                <span class="text-sm text-gray-500">30-45 min</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-yellow-400 to-orange-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">🎂</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">Sweet Celebrations</h3>
                            <p class="text-sm text-gray-600">Custom cakes • Desserts • Party supplies</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.9 (856)</span>
                                <span class="text-sm text-gray-500">45-60 min</span>
                                <span class="text-sm text-orange-600 font-medium">$4.99 delivery</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm">
                    <div class="flex items-center space-x-4">
                        <div class="w-16 h-16 bg-gradient-to-br from-blue-400 to-purple-500 rounded-xl flex items-center justify-center">
                            <span class="text-2xl">🎁</span>
                        </div>
                        <div class="flex-1">
                            <h3 class="font-semibold text-gray-800">Gift Gallery</h3>
                            <p class="text-sm text-gray-600">Personalized gifts • Accessories • Jewelry</p>
                            <div class="flex items-center space-x-4 mt-1">
                                <span class="text-sm font-medium text-primary-600">⭐ 4.7 (743)</span>
                                <span class="text-sm text-gray-500">20-30 min</span>
                                <span class="text-sm text-green-600 font-medium">Free delivery</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Orders Page -->
        <div id="orders" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="showPage('home')" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">My Orders</h1>
                        <p class="text-sm text-gray-600">Track your deliveries</p>
                    </div>
                </div>
            </div>

            <!-- Order Status Tabs -->
            <div class="bg-white px-4 py-3 border-b border-gray-100">
                <div class="flex space-x-4">
                    <button class="bg-primary-500 text-white px-4 py-2 rounded-full text-sm font-medium">Active (2)</button>
                    <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-full text-sm font-medium">Past Orders</button>
                </div>
            </div>

            <!-- Active Orders -->
            <div class="p-4 space-y-4 mb-20">
                <!-- Order 1 - Out for Delivery -->
                <div onclick="showPage('tracking')" class="bg-white rounded-2xl p-4 card-hover cursor-pointer shadow-sm border-l-4 border-blue-500">
                    <div class="flex items-start justify-between mb-3">
                        <div>
                            <h3 class="font-semibold text-gray-800">Mario's Pizza Palace</h3>
                            <p class="text-sm text-gray-600">Order #MP2024001</p>
                        </div>
                        <div class="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-xs font-medium">
                            Out for delivery
                        </div>
                    </div>
                    
                    <div class="space-y-2 mb-4">
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">1x Margherita Pizza</span>
                            <span class="text-gray-800">₹339</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">1x Pepperoni Pizza</span>
                            <span class="text-gray-800">₹399</span>
                        </div>
                    </div>
                    
                    <div class="flex items-center justify-between pt-3 border-t border-gray-100">
                        <div>
                            <p class="font-semibold text-gray-800">Total: ₹797</p>
                            <p class="text-sm text-blue-600">Arriving in 15-20 minutes</p>
                        </div>
                        <div class="flex items-center space-x-2">
                            <button class="bg-gray-100 text-gray-700 px-3 py-2 rounded-lg text-sm">Call</button>
                            <button class="bg-blue-500 text-white px-3 py-2 rounded-lg text-sm">Track</button>
                        </div>
                    </div>
                </div>

                <!-- Order 2 - Being Prepared -->
                <div class="bg-white rounded-2xl p-4 card-hover shadow-sm border-l-4 border-yellow-500">
                    <div class="flex items-start justify-between mb-3">
                        <div>
                            <h3 class="font-semibold text-gray-800">HealthCare Plus Pharmacy</h3>
                            <p class="text-sm text-gray-600">Order #HC2024002</p>
                        </div>
                        <div class="bg-yellow-100 text-yellow-800 px-3 py-1 rounded-full text-xs font-medium">
                            Being prepared
                        </div>
                    </div>
                    
                    <div class="space-y-2 mb-4">
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">2x Paracetamol 500mg</span>
                            <span class="text-gray-800">₹50</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Vitamin C tablets</span>
                            <span class="text-gray-800">₹149</span>
                        </div>
                    </div>
                    
                    <div class="flex items-center justify-between pt-3 border-t border-gray-100">
                        <div>
                            <p class="font-semibold text-gray-800">Total: ₹199</p>
                            <p class="text-sm text-yellow-600">Estimated 25-30 minutes</p>
                        </div>
                        <button class="bg-yellow-500 text-white px-4 py-2 rounded-lg text-sm">View Details</button>
                    </div>
                </div>

                <!-- Past Orders Section -->
                <div class="pt-6">
                    <h2 class="text-lg font-bold text-gray-800 mb-4">Recent Orders</h2>
                    
                    <div class="bg-white rounded-2xl p-4 card-hover shadow-sm border-l-4 border-green-500">
                        <div class="flex items-start justify-between mb-3">
                            <div>
                                <h3 class="font-semibold text-gray-800">Burger Junction</h3>
                                <p class="text-sm text-gray-600">Order #BJ2024003 • Delivered yesterday</p>
                            </div>
                            <div class="bg-green-100 text-green-800 px-3 py-1 rounded-full text-xs font-medium">
                                Delivered
                            </div>
                        </div>
                        
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="font-semibold text-gray-800">Total: ₹549</p>
                                <p class="text-sm text-gray-600">2 items</p>
                            </div>
                            <div class="flex items-center space-x-2">
                                <button class="bg-gray-100 text-gray-700 px-3 py-2 rounded-lg text-sm">Rate</button>
                                <button class="bg-primary-500 text-white px-3 py-2 rounded-lg text-sm">Reorder</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Order Tracking Page -->
        <div id="tracking" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="showPage('orders')" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">Order Tracking</h1>
                        <p class="text-sm text-gray-600">Order #MP2024001</p>
                    </div>
                </div>
            </div>

            <!-- Delivery Status -->
            <div class="p-4">
                <div class="text-center mb-6">
                    <div class="w-20 h-20 bg-blue-100 rounded-full mx-auto mb-4 flex items-center justify-center">
                        <span class="text-3xl">🚗</span>
                    </div>
                    <h2 class="text-xl font-bold text-gray-800 mb-2">On the way!</h2>
                    <p class="text-blue-600 font-medium">Arriving in 15-20 minutes</p>
                </div>

                <!-- Advanced Real-time Map -->
                <div class="h-64 bg-gradient-to-br from-blue-50 via-indigo-100 to-purple-100 rounded-3xl mb-6 relative overflow-hidden shadow-premium">
                    <!-- Animated Background -->
                    <div class="absolute inset-0 bg-gradient-to-br from-blue-400/20 to-purple-500/20"></div>
                    
                    <!-- Map Grid -->
                    <div class="absolute inset-0 opacity-20">
                        <div class="grid grid-cols-8 grid-rows-6 h-full w-full">
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                            <div class="border border-gray-300"></div>
                        </div>
                    </div>
                    
                    <!-- Delivery Route -->
                    <svg class="absolute inset-0 w-full h-full" viewBox="0 0 100 100">
                        <path d="M20,80 Q40,60 60,40 T90,20" stroke="#3b82f6" stroke-width="2" fill="none" stroke-dasharray="5,5" opacity="0.7">
                            <animate attributeName="stroke-dashoffset" values="0;10" dur="1s" repeatCount="indefinite"/>
                        </path>
                    </svg>
                    
                    <!-- Restaurant Location -->
                    <div class="absolute top-4 right-6">
                        <div class="w-8 h-8 bg-gradient-to-r from-orange-400 to-red-500 rounded-full flex items-center justify-center shadow-lg">
                            <span class="text-white text-sm">🏪</span>
                        </div>
                        <div class="absolute -bottom-6 -left-8 bg-white/90 backdrop-blur-sm px-2 py-1 rounded-lg text-xs font-medium shadow-sm">
                            Mario's Pizza
                        </div>
                    </div>
                    
                    <!-- Delivery Partner Location (Animated) -->
                    <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2">
                        <div class="relative">
                            <div class="w-12 h-12 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center shadow-lg delivery-vehicle">
                                <span class="text-white text-lg">🛵</span>
                            </div>
                            <!-- Pulsing Circle -->
                            <div class="absolute inset-0 bg-blue-400 rounded-full animate-ping opacity-30"></div>
                            <div class="absolute -bottom-8 -left-6 bg-white/90 backdrop-blur-sm px-2 py-1 rounded-lg text-xs font-medium shadow-sm">
                                John Doe
                            </div>
                        </div>
                    </div>
                    
                    <!-- Your Location -->
                    <div class="absolute bottom-4 left-6">
                        <div class="w-8 h-8 bg-gradient-to-r from-green-400 to-emerald-500 rounded-full flex items-center justify-center shadow-lg">
                            <span class="text-white text-sm">📍</span>
                        </div>
                        <div class="absolute -bottom-6 -left-4 bg-white/90 backdrop-blur-sm px-2 py-1 rounded-lg text-xs font-medium shadow-sm">
                            Your Location
                        </div>
                    </div>
                    
                    <!-- Live Stats Overlay -->
                    <div class="absolute top-4 left-4 bg-white/90 backdrop-blur-sm rounded-2xl p-3 shadow-premium">
                        <div class="flex items-center space-x-2 mb-2">
                            <div class="tracking-dot"></div>
                            <span class="text-sm font-bold text-gray-800">Live Tracking</span>
                        </div>
                        <div class="text-xs text-gray-600 space-y-1">
                            <div class="flex justify-between">
                                <span>Distance:</span>
                                <span class="font-medium">2.3 km</span>
                            </div>
                            <div class="flex justify-between">
                                <span>Speed:</span>
                                <span class="font-medium">25 km/h</span>
                            </div>
                            <div class="flex justify-between">
                                <span>ETA:</span>
                                <span class="font-medium text-green-600">15 min</span>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Weather Info -->
                    <div class="absolute top-4 right-4 bg-white/90 backdrop-blur-sm rounded-xl p-2 shadow-sm">
                        <div class="flex items-center space-x-1">
                            <span class="text-lg">☀️</span>
                            <span class="text-xs font-medium">28°C</span>
                        </div>
                    </div>
                </div>

                <!-- Order Progress -->
                <div class="bg-white rounded-2xl p-4 mb-6 shadow-sm">
                    <h3 class="font-semibold text-gray-800 mb-4">Order Progress</h3>
                    <div class="space-y-4">
                        <div class="flex items-center space-x-4">
                            <div class="w-8 h-8 bg-green-500 rounded-full flex items-center justify-center">
                                <span class="text-white text-sm">✓</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Order confirmed</p>
                                <p class="text-sm text-gray-500">2:30 PM</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4">
                            <div class="w-8 h-8 bg-green-500 rounded-full flex items-center justify-center">
                                <span class="text-white text-sm">✓</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-800">Being prepared</p>
                                <p class="text-sm text-gray-500">2:45 PM</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4">
                            <div class="w-8 h-8 bg-blue-500 rounded-full flex items-center justify-center">
                                <span class="text-white text-sm">🚗</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-blue-600">Out for delivery</p>
                                <p class="text-sm text-gray-500">3:15 PM</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4">
                            <div class="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center">
                                <span class="text-gray-500 text-sm">4</span>
                            </div>
                            <div class="flex-1">
                                <p class="font-medium text-gray-500">Delivered</p>
                                <p class="text-sm text-gray-400">Expected: 3:45 PM</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Delivery Partner -->
                <div class="bg-white rounded-2xl p-4 mb-6 shadow-sm">
                    <h3 class="font-semibold text-gray-800 mb-3">Your delivery partner</h3>
                    <div class="flex items-center justify-between">
                        <div class="flex items-center space-x-3">
                            <div class="w-12 h-12 bg-gradient-to-br from-blue-400 to-purple-500 rounded-full flex items-center justify-center">
                                <span class="text-white font-bold">JD</span>
                            </div>
                            <div>
                                <p class="font-medium text-gray-800">John Doe</p>
                                <div class="flex items-center space-x-2">
                                    <span class="text-sm text-primary-600">⭐ 4.9</span>
                                    <span class="text-sm text-gray-500">• 2,847 deliveries</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center space-x-2">
                            <button class="bg-gray-100 text-gray-700 px-4 py-2 rounded-lg text-sm font-medium">💬</button>
                            <button class="bg-primary-500 text-white px-4 py-2 rounded-lg text-sm font-medium">📞 Call</button>
                        </div>
                    </div>
                </div>

                <!-- Order Details -->
                <div class="bg-white rounded-2xl p-4 mb-20 shadow-sm">
                    <h3 class="font-semibold text-gray-800 mb-3">Order details</h3>
                    <div class="space-y-3">
                        <div class="flex justify-between">
                            <span class="text-gray-600">1x Margherita Pizza</span>
                            <span class="text-gray-800">₹339</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-gray-600">1x Pepperoni Pizza</span>
                            <span class="text-gray-800">₹399</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Delivery fee</span>
                            <span class="text-green-600">Free</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Service fee</span>
                            <span class="text-gray-800">₹59</span>
                        </div>
                        <hr class="my-2">
                        <div class="flex justify-between font-semibold">
                            <span class="text-gray-800">Total</span>
                            <span class="text-gray-800">₹797</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Cart Page -->
        <div id="cart" class="page">
            <!-- Header -->
            <div class="bg-white border-b border-gray-100 p-4">
                <div class="flex items-center space-x-4">
                    <button onclick="goBackFromCart()" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center">
                        <span class="text-lg">←</span>
                    </button>
                    <div class="flex-1">
                        <h1 class="text-xl font-bold text-gray-800">Your Cart</h1>
                        <p class="text-sm text-gray-600" id="cart-restaurant-name">Mario's Pizza Palace</p>
                    </div>
                    <button onclick="clearCart()" class="text-red-500 text-sm font-medium">Clear All</button>
                </div>
            </div>

            <!-- Cart Items -->
            <div class="p-4 space-y-4 mb-32">
                <div id="cart-items">
                    <!-- Cart items will be populated by JavaScript -->
                </div>

                <!-- Add More Items -->
                <button onclick="showPage('restaurant')" class="w-full bg-gray-100 text-gray-700 py-3 rounded-xl font-medium">
                    + Add more items
                </button>

                <!-- Delivery Instructions -->
                <div class="bg-white rounded-2xl p-4 shadow-sm">
                    <h3 class="font-semibold text-gray-800 mb-3">Delivery instructions</h3>
                    <textarea placeholder="Add any special instructions for delivery..." 
                              class="w-full bg-gray-50 rounded-lg p-3 text-sm resize-none h-20 focus:outline-none focus:ring-2 focus:ring-primary-500"></textarea>
                </div>

                <!-- Bill Details -->
                <div class="bg-white rounded-2xl p-4 shadow-sm">
                    <h3 class="font-semibold text-gray-800 mb-3">Bill details</h3>
                    <div class="space-y-2">
                        <div class="flex justify-between">
                            <span class="text-gray-600">Item total</span>
                            <span class="text-gray-800" id="item-total">$0.00</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-gray-600">Delivery fee</span>
                            <span class="text-green-600">Free</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-gray-600">Service fee</span>
                            <span class="text-gray-800">₹59</span>
                        </div>
                        <div class="flex justify-between">
                            <span class="text-gray-600">Taxes</span>
                            <span class="text-gray-800" id="taxes">$0.00</span>
                        </div>
                        <hr class="my-2">
                        <div class="flex justify-between font-semibold text-lg">
                            <span class="text-gray-800">Total</span>
                            <span class="text-gray-800" id="total-amount">₹59</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Checkout Button -->
            <div class="fixed bottom-20 left-0 right-0 bg-white border-t border-gray-100 p-4">
                <div class="max-w-sm mx-auto">
                    <button onclick="checkout()" class="w-full bg-primary-500 text-white py-4 rounded-xl font-semibold text-lg">
                        Proceed to Checkout • <span id="checkout-total">₹59</span>
                    </button>
                </div>
            </div>
        </div>



        <!-- Floating Action Button -->
        <div class="fab" onclick="showQuickActions()" title="Quick Actions">
            ⚡
        </div>
        
        <!-- Quick Actions Menu -->
        <div id="quick-actions" class="fixed bottom-20 right-4 bg-white/95 backdrop-blur-lg rounded-2xl shadow-premium p-4 hidden z-50 border border-white/20">
            <div class="space-y-3">
                <button onclick="reorderLast()" class="flex items-center space-x-3 w-full p-3 rounded-xl hover:bg-gray-50 transition-colors">
                    <div class="w-10 h-10 bg-gradient-to-r from-green-400 to-blue-500 rounded-full flex items-center justify-center">
                        <span class="text-white text-sm">🔄</span>
                    </div>
                    <div class="text-left">
                        <p class="font-medium text-gray-800">Reorder</p>
                        <p class="text-xs text-gray-500">Last order</p>
                    </div>
                </button>
                <button onclick="emergencyMedicine()" class="flex items-center space-x-3 w-full p-3 rounded-xl hover:bg-gray-50 transition-colors">
                    <div class="w-10 h-10 bg-gradient-to-r from-red-400 to-pink-500 rounded-full flex items-center justify-center">
                        <span class="text-white text-sm">🚨</span>
                    </div>
                    <div class="text-left">
                        <p class="font-medium text-gray-800">Emergency</p>
                        <p class="text-xs text-gray-500">Medicine</p>
                    </div>
                </button>
                <button onclick="trackAllOrders()" class="flex items-center space-x-3 w-full p-3 rounded-xl hover:bg-gray-50 transition-colors">
                    <div class="w-10 h-10 bg-gradient-to-r from-purple-400 to-indigo-500 rounded-full flex items-center justify-center">
                        <span class="text-white text-sm">📍</span>
                    </div>
                    <div class="text-left">
                        <p class="font-medium text-gray-800">Track All</p>
                        <p class="text-xs text-gray-500">Live orders</p>
                    </div>
                </button>
            </div>
        </div>

        <!-- Bottom Navigation -->
        <div class="fixed bottom-0 left-0 right-0 bg-white/95 backdrop-blur-lg border-t border-gray-200/50 shadow-premium">
            <div class="max-w-sm mx-auto">
                <div class="flex justify-around py-3">
                    <button onclick="showPage('home')" class="bottom-nav-item active flex flex-col items-center py-2 px-4 rounded-xl">
                        <span class="text-xl mb-1">🏠</span>
                        <span class="text-xs font-bold">Home</span>
                    </button>
                    <button onclick="showPage('orders')" class="bottom-nav-item flex flex-col items-center py-2 px-4 text-gray-500 rounded-xl">
                        <span class="text-xl mb-1">📋</span>
                        <span class="text-xs font-medium">Orders</span>
                    </button>
                    <button onclick="showPage('cart')" class="bottom-nav-item flex flex-col items-center py-2 px-4 text-gray-500 relative rounded-xl">
                        <span class="text-xl mb-1">🛒</span>
                        <span class="text-xs font-medium">Cart</span>
                        <div id="cart-badge" class="absolute -top-1 -right-1 w-6 h-6 bg-gradient-to-r from-red-500 to-pink-600 rounded-full flex items-center justify-center hidden shadow-lg animate-bounce">
                            <span class="text-xs text-white font-bold" id="cart-count">0</span>
                        </div>
                    </button>
                    <button onclick="toggleCustomerSlider()" class="bottom-nav-item flex flex-col items-center py-2 px-4 text-gray-500 rounded-xl">
                        <span class="text-xl mb-1">👤</span>
                        <span class="text-xs font-medium">Profile</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Global cart state
        let cart = [];
        // Global state for navigation
        let previousPage = 'home';
        
        // ===== COMPREHENSIVE BUSINESS LOGIC SOLUTIONS =====
        
        // 1. OPERATIONAL COMPLEXITY SOLUTIONS
        
        // Multi-Category Supply Chain Management
        class SupplyChainManager {
            constructor() {
                this.categories = {
                    food: {
                        suppliers: new Map(),
                        qualityStandards: ['FSSAI', 'ISO22000', 'HACCP'],
                        temperatureControl: { min: -18, max: 65 },
                        maxDeliveryTime: 60,
                        perishabilityIndex: 0.8
                    },
                    medicine: {
                        suppliers: new Map(),
                        qualityStandards: ['WHO-GMP', 'FDA', 'CDSCO'],
                        temperatureControl: { min: 2, max: 25 },
                        maxDeliveryTime: 30,
                        prescriptionRequired: true,
                        regulatoryCompliance: ['Drug License', 'GST', 'Pharmacy License']
                    },
                    gifts: {
                        suppliers: new Map(),
                        qualityStandards: ['BIS', 'CE', 'ISO9001'],
                        maxDeliveryTime: 120,
                        customizationOptions: true,
                        seasonalDemand: true
                    }
                };
                this.inventoryBuffer = 0.15; // 15% safety stock
                this.demandForecastAccuracy = 0.85;
            }
            
            optimizeInventory(category, itemId, historicalData) {
                const categoryConfig = this.categories[category];
                const demandForecast = this.predictDemand(historicalData);
                const safetyStock = Math.ceil(demandForecast * this.inventoryBuffer);
                const reorderPoint = demandForecast + safetyStock;
                
                return {
                    optimalStock: reorderPoint,
                    reorderLevel: Math.ceil(reorderPoint * 0.7),
                    maxStock: reorderPoint * 2,
                    turnoverRate: this.calculateTurnover(historicalData)
                };
            }
            
            predictDemand(historicalData) {
                // Advanced demand forecasting using exponential smoothing
                const alpha = 0.3; // Smoothing factor
                let forecast = historicalData[0];
                
                for (let i = 1; i < historicalData.length; i++) {
                    forecast = alpha * historicalData[i] + (1 - alpha) * forecast;
                }
                
                return Math.ceil(forecast);
            }
            
            calculateTurnover(historicalData) {
                const totalSold = historicalData.reduce((sum, val) => sum + val, 0);
                const avgInventory = totalSold / historicalData.length;
                return totalSold / avgInventory;
            }
        }
        
        // Advanced Logistics Optimization
        class LogisticsOptimizer {
            constructor() {
                this.deliveryFleets = {
                    food: { vehicles: 150, avgSpeed: 25, capacity: 8 },
                    medicine: { vehicles: 50, avgSpeed: 30, capacity: 12 },
                    gifts: { vehicles: 75, avgSpeed: 20, capacity: 6 }
                };
                this.zones = new Map();
                this.trafficData = new Map();
                this.weatherImpact = new Map();
            }
            
            optimizeRoute(orders, category) {
                // Implement Vehicle Routing Problem (VRP) solution
                const sortedOrders = this.clusterOrders(orders);
                const optimizedRoutes = this.calculateOptimalRoutes(sortedOrders, category);
                
                return optimizedRoutes.map(route => ({
                    ...route,
                    estimatedTime: this.calculateDeliveryTime(route, category),
                    fuelCost: this.calculateFuelCost(route),
                    carbonFootprint: this.calculateEmissions(route)
                }));
            }
            
            clusterOrders(orders) {
                // K-means clustering for geographical optimization
                const clusters = [];
                const maxDistance = 5; // 5km radius clusters
                
                orders.forEach(order => {
                    let assigned = false;
                    for (let cluster of clusters) {
                        if (this.calculateDistance(order.location, cluster.center) <= maxDistance) {
                            cluster.orders.push(order);
                            assigned = true;
                            break;
                        }
                    }
                    if (!assigned) {
                        clusters.push({
                            center: order.location,
                            orders: [order]
                        });
                    }
                });
                
                return clusters;
            }
            
            calculateOptimalRoutes(clusters, category) {
                return clusters.map(cluster => {
                    const fleet = this.deliveryFleets[category];
                    const ordersPerVehicle = Math.ceil(cluster.orders.length / fleet.capacity);
                    
                    return {
                        clusterId: cluster.center,
                        orders: cluster.orders,
                        vehiclesNeeded: ordersPerVehicle,
                        category: category,
                        priority: this.calculatePriority(cluster.orders, category)
                    };
                });
            }
            
            calculatePriority(orders, category) {
                let priority = 0;
                orders.forEach(order => {
                    if (category === 'medicine' && order.urgent) priority += 10;
                    if (order.customerTier === 'premium') priority += 5;
                    if (order.orderValue > 1000) priority += 3;
                });
                return priority;
            }
        }
        
        // 2. TECHNICAL SOLUTIONS
        
        // Microservices Architecture Simulation
        class MicroserviceManager {
            constructor() {
                this.services = {
                    userService: new UserService(),
                    restaurantService: new RestaurantService(),
                    medicineService: new MedicineService(),
                    giftService: new GiftService(),
                    paymentService: new PaymentService(),
                    notificationService: new NotificationService(),
                    analyticsService: new AnalyticsService(),
                    inventoryService: new InventoryService()
                };
                this.serviceHealth = new Map();
                this.circuitBreakers = new Map();
            }
            
            async callService(serviceName, method, params) {
                const service = this.services[serviceName];
                const circuitBreaker = this.getCircuitBreaker(serviceName);
                
                if (circuitBreaker.isOpen()) {
                    return this.getFallbackResponse(serviceName, method);
                }
                
                try {
                    const result = await service[method](params);
                    circuitBreaker.recordSuccess();
                    return result;
                } catch (error) {
                    circuitBreaker.recordFailure();
                    throw error;
                }
            }
            
            getCircuitBreaker(serviceName) {
                if (!this.circuitBreakers.has(serviceName)) {
                    this.circuitBreakers.set(serviceName, new CircuitBreaker({
                        failureThreshold: 5,
                        recoveryTimeout: 30000
                    }));
                }
                return this.circuitBreakers.get(serviceName);
            }
        }
        
        // Circuit Breaker Pattern
        class CircuitBreaker {
            constructor(options) {
                this.failureThreshold = options.failureThreshold || 5;
                this.recoveryTimeout = options.recoveryTimeout || 30000;
                this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
                this.failureCount = 0;
                this.lastFailureTime = null;
            }
            
            isOpen() {
                if (this.state === 'OPEN') {
                    if (Date.now() - this.lastFailureTime >= this.recoveryTimeout) {
                        this.state = 'HALF_OPEN';
                        return false;
                    }
                    return true;
                }
                return false;
            }
            
            recordSuccess() {
                this.failureCount = 0;
                this.state = 'CLOSED';
            }
            
            recordFailure() {
                this.failureCount++;
                this.lastFailureTime = Date.now();
                
                if (this.failureCount >= this.failureThreshold) {
                    this.state = 'OPEN';
                }
            }
        }
        
        // 3. REGULATORY COMPLIANCE SOLUTIONS
        
        class RegulatoryComplianceManager {
            constructor() {
                this.regulations = {
                    food: {
                        fssai: { required: true, renewalPeriod: 365, cost: 7500 },
                        gst: { required: true, filingFrequency: 'monthly' },
                        laborLaws: { required: true, auditFrequency: 'quarterly' },
                        environmentClearance: { required: true, validityPeriod: 1095 }
                    },
                    medicine: {
                        drugLicense: { required: true, renewalPeriod: 1095, cost: 25000 },
                        pharmacyLicense: { required: true, renewalPeriod: 365, cost: 15000 },
                        cdscoApproval: { required: true, processingTime: 90 },
                        coldChainCertification: { required: true, auditFrequency: 'monthly' },
                        prescriptionValidation: { required: true, retentionPeriod: 1095 }
                    },
                    gifts: {
                        gst: { required: true, filingFrequency: 'monthly' },
                        bis: { required: false, category: 'electronics' },
                        customsDuty: { required: true, category: 'imported' },
                        copyrightCompliance: { required: true, category: 'branded' }
                    }
                };
                this.complianceStatus = new Map();
                this.auditTrail = [];
            }
            
            validateCompliance(category, operation) {
                const categoryRegs = this.regulations[category];
                const violations = [];
                
                Object.entries(categoryRegs).forEach(([regulation, config]) => {
                    if (config.required && !this.isCompliant(category, regulation)) {
                        violations.push({
                            regulation,
                            severity: this.getSeverity(regulation),
                            action: this.getRequiredAction(regulation, config),
                            deadline: this.getComplianceDeadline(config)
                        });
                    }
                });
                
                return {
                    isCompliant: violations.length === 0,
                    violations,
                    riskScore: this.calculateRiskScore(violations)
                };
            }
            
            isCompliant(category, regulation) {
                const key = `${category}_${regulation}`;
                const status = this.complianceStatus.get(key);
                
                if (!status) return false;
                
                const now = Date.now();
                return status.expiryDate > now && status.status === 'active';
            }
            
            getSeverity(regulation) {
                const criticalRegs = ['drugLicense', 'fssai', 'pharmacyLicense'];
                return criticalRegs.includes(regulation) ? 'CRITICAL' : 'MEDIUM';
            }
            
            calculateRiskScore(violations) {
                return violations.reduce((score, violation) => {
                    return score + (violation.severity === 'CRITICAL' ? 10 : 5);
                }, 0);
            }
        }
        
        // 4. RESOURCE OPTIMIZATION SOLUTIONS
        
        class ResourceOptimizer {
            constructor() {
                this.resources = {
                    humanResources: {
                        deliveryPartners: { total: 500, active: 350, efficiency: 0.85 },
                        customerSupport: { total: 50, active: 35, responseTime: 120 },
                        operations: { total: 25, active: 20, utilization: 0.90 }
                    },
                    infrastructure: {
                        servers: { capacity: 1000, utilization: 0.65, scalingThreshold: 0.80 },
                        warehouses: { count: 15, utilization: 0.75, capacity: 10000 },
                        vehicles: { total: 275, active: 200, maintenanceScheduled: 25 }
                    },
                    financial: {
                        workingCapital: 50000000, // ₹5 Crores
                        dailyBurnRate: 500000, // ₹5 Lakhs
                        revenueTarget: 2000000, // ₹20 Lakhs daily
                        profitMargin: 0.12
                    }
                };
                this.optimizationAlgorithms = new Map();
            }
            
            optimizeResourceAllocation(demand, category) {
                const allocation = {
                    deliveryPartners: this.optimizeDeliveryPartners(demand, category),
                    inventory: this.optimizeInventoryLevels(demand, category),
                    infrastructure: this.optimizeInfrastructure(demand),
                    budget: this.optimizeBudgetAllocation(demand, category)
                };
                
                return {
                    ...allocation,
                    efficiency: this.calculateEfficiency(allocation),
                    cost: this.calculateTotalCost(allocation),
                    roi: this.calculateROI(allocation, demand)
                };
            }
            
            optimizeDeliveryPartners(demand, category) {
                const baseRequirement = Math.ceil(demand.orders / 8); // 8 orders per partner
                const categoryMultiplier = {
                    food: 1.0,
                    medicine: 1.2, // Higher requirement due to urgency
                    gifts: 0.8 // Lower frequency
                };
                
                const required = Math.ceil(baseRequirement * categoryMultiplier[category]);
                const available = this.resources.humanResources.deliveryPartners.active;
                
                return {
                    required,
                    available,
                    shortage: Math.max(0, required - available),
                    utilizationRate: Math.min(1, required / available),
                    recommendation: this.getHRRecommendation(required, available)
                };
            }
            
            calculateEfficiency(allocation) {
                const weights = { deliveryPartners: 0.4, inventory: 0.3, infrastructure: 0.2, budget: 0.1 };
                let totalEfficiency = 0;
                
                Object.entries(weights).forEach(([resource, weight]) => {
                    const resourceEfficiency = allocation[resource].utilizationRate || 0.8;
                    totalEfficiency += resourceEfficiency * weight;
                });
                
                return Math.min(1, totalEfficiency);
            }
        }
        
        // Enhanced User Authentication with Security
        let currentUser = {
            id: 'user_001',
            name: 'Priya Sharma',
            email: 'priya.sharma@gmail.com',
            phone: '+91 98765 43210',
            isAuthenticated: true,
            membershipLevel: 'Gold',
            points: 2847,
            securityLevel: 'HIGH',
            twoFactorEnabled: true,
            biometricEnabled: true,
            sessionTimeout: 3600000, // 1 hour
            lastActivity: Date.now(),
            addresses: [
                { id: 1, type: 'Home', address: '123 HSR Layout, 2nd Sector, Bangalore, Karnataka 560102', isDefault: true, verified: true },
                { id: 2, type: 'Work', address: '456 Electronic City, Phase 1, Bangalore, Karnataka 560100', isDefault: false, verified: true }
            ],
            paymentMethods: [
                { id: 1, type: 'visa', last4: '4532', expiry: '12/26', isDefault: true, verified: true, limit: 100000 },
                { id: 2, type: 'mastercard', last4: '8901', expiry: '08/27', isDefault: false, verified: true, limit: 75000 },
                { id: 3, type: 'wallet', name: 'QuickPay Wallet', balance: 4750, isDefault: false, verified: true }
            ],
            preferences: {
                notifications: { orders: true, offers: true, marketing: false },
                privacy: { locationTracking: true, dataSharing: false },
                accessibility: { highContrast: false, largeText: false }
            },
            riskProfile: 'LOW',
            fraudScore: 0.05,
            creditScore: 785
        };

        // Business Logic - Restaurant Data with Inventory
        let restaurants = {
            'mario_pizza': {
                id: 'mario_pizza',
                name: "Mario's Pizza Palace",
                cuisine: 'Italian, Pizza, Pasta',
                rating: 4.8,
                reviewCount: 2100,
                deliveryTime: '25-30 min',
                deliveryFee: 0,
                minOrder: 200,
                isOpen: true,
                openHours: { open: '10:00', close: '23:00' },
                location: { lat: 12.9141, lng: 77.6101, distance: 2.3 },
                menu: {
                    'margherita': { name: 'Margherita Pizza', price: 339, category: 'pizza', inStock: 15, rating: 4.8, reviews: 234 },
                    'pepperoni': { name: 'Pepperoni Pizza', price: 399, category: 'pizza', inStock: 8, rating: 4.7, reviews: 189 },
                    'supreme': { name: 'Supreme Pizza', price: 499, category: 'pizza', inStock: 3, rating: 4.9, reviews: 156 },
                    'veggie_delight': { name: 'Veggie Delight Pizza', price: 359, category: 'pizza', inStock: 12, rating: 4.6, reviews: 178 },
                    'chicken_bbq': { name: 'Chicken BBQ Pizza', price: 459, category: 'pizza', inStock: 7, rating: 4.7, reviews: 203 },
                    'paneer_tikka': { name: 'Paneer Tikka Pizza', price: 419, category: 'pizza', inStock: 9, rating: 4.5, reviews: 156 },
                    'four_cheese': { name: 'Four Cheese Pizza', price: 549, category: 'pizza', inStock: 4, rating: 4.9, reviews: 89 },
                    'carbonara': { name: 'Spaghetti Carbonara', price: 299, category: 'pasta', inStock: 12, rating: 4.6, reviews: 98 },
                    'alfredo': { name: 'Fettuccine Alfredo', price: 279, category: 'pasta', inStock: 0, rating: 4.5, reviews: 87 },
                    'arrabbiata': { name: 'Penne Arrabbiata', price: 259, category: 'pasta', inStock: 15, rating: 4.4, reviews: 67 },
                    'lasagna': { name: 'Chicken Lasagna', price: 379, category: 'pasta', inStock: 6, rating: 4.8, reviews: 134 },
                    'caesar': { name: 'Caesar Salad', price: 259, category: 'salad', inStock: 20, rating: 4.4, reviews: 76 },
                    'greek_salad': { name: 'Greek Salad', price: 289, category: 'salad', inStock: 18, rating: 4.3, reviews: 54 },
                    'garlic_bread': { name: 'Garlic Bread', price: 139, category: 'sides', inStock: 25, rating: 4.7, reviews: 145 },
                    'cheese_sticks': { name: 'Mozzarella Sticks', price: 199, category: 'sides', inStock: 20, rating: 4.6, reviews: 98 },
                    'tiramisu': { name: 'Tiramisu', price: 179, category: 'dessert', inStock: 5, rating: 4.8, reviews: 92 },
                    'gelato': { name: 'Vanilla Gelato', price: 149, category: 'dessert', inStock: 12, rating: 4.5, reviews: 67 },
                    'coca_cola': { name: 'Coca Cola', price: 59, category: 'drinks', inStock: 50, rating: 4.3, reviews: 67 },
                    'fresh_lime': { name: 'Fresh Lime Soda', price: 79, category: 'drinks', inStock: 30, rating: 4.4, reviews: 45 }
                }
            },
            'biryani_house': {
                id: 'biryani_house',
                name: 'Biryani House',
                cuisine: 'North Indian, Biryani, Kebabs',
                rating: 4.6,
                reviewCount: 1800,
                deliveryTime: '20-25 min',
                deliveryFee: 59,
                minOrder: 150,
                isOpen: true,
                openHours: { open: '11:00', close: '23:30' },
                location: { lat: 12.9279, lng: 77.6271, distance: 1.8 },
                menu: {
                    'chicken_biryani': { name: 'Chicken Biryani', price: 299, category: 'biryani', inStock: 20, rating: 4.8, reviews: 456 },
                    'mutton_biryani': { name: 'Mutton Biryani', price: 399, category: 'biryani', inStock: 15, rating: 4.9, reviews: 234 },
                    'veg_biryani': { name: 'Vegetable Biryani', price: 249, category: 'biryani', inStock: 25, rating: 4.5, reviews: 189 },
                    'hyderabadi_biryani': { name: 'Hyderabadi Biryani', price: 449, category: 'biryani', inStock: 8, rating: 4.9, reviews: 167 },
                    'chicken_tikka': { name: 'Chicken Tikka', price: 329, category: 'kebab', inStock: 18, rating: 4.7, reviews: 203 },
                    'seekh_kebab': { name: 'Seekh Kebab', price: 279, category: 'kebab', inStock: 12, rating: 4.6, reviews: 145 },
                    'paneer_tikka': { name: 'Paneer Tikka', price: 259, category: 'kebab', inStock: 15, rating: 4.4, reviews: 98 },
                    'butter_chicken': { name: 'Butter Chicken', price: 349, category: 'curry', inStock: 20, rating: 4.8, reviews: 289 },
                    'dal_makhani': { name: 'Dal Makhani', price: 199, category: 'curry', inStock: 25, rating: 4.6, reviews: 156 },
                    'naan': { name: 'Butter Naan', price: 59, category: 'bread', inStock: 40, rating: 4.5, reviews: 234 },
                    'raita': { name: 'Boondi Raita', price: 89, category: 'sides', inStock: 30, rating: 4.3, reviews: 87 },
                    'gulab_jamun': { name: 'Gulab Jamun', price: 99, category: 'dessert', inStock: 20, rating: 4.7, reviews: 123 },
                    'lassi': { name: 'Sweet Lassi', price: 79, category: 'drinks', inStock: 25, rating: 4.5, reviews: 98 }
                }
            },
            'dosa_corner': {
                id: 'dosa_corner',
                name: 'Dosa Corner',
                cuisine: 'South Indian, Dosa, Idli',
                rating: 4.5,
                reviewCount: 1200,
                deliveryTime: '15-20 min',
                deliveryFee: 0,
                minOrder: 120,
                isOpen: true,
                openHours: { open: '06:00', close: '22:00' },
                location: { lat: 12.9352, lng: 77.6245, distance: 1.2 },
                menu: {
                    'masala_dosa': { name: 'Masala Dosa', price: 149, category: 'dosa', inStock: 30, rating: 4.7, reviews: 345 },
                    'plain_dosa': { name: 'Plain Dosa', price: 119, category: 'dosa', inStock: 35, rating: 4.5, reviews: 234 },
                    'rava_dosa': { name: 'Rava Dosa', price: 169, category: 'dosa', inStock: 20, rating: 4.6, reviews: 189 },
                    'cheese_dosa': { name: 'Cheese Dosa', price: 199, category: 'dosa', inStock: 15, rating: 4.4, reviews: 123 },
                    'idli_sambar': { name: 'Idli Sambar (4 pcs)', price: 99, category: 'idli', inStock: 40, rating: 4.6, reviews: 267 },
                    'vada_sambar': { name: 'Vada Sambar (3 pcs)', price: 129, category: 'vada', inStock: 25, rating: 4.5, reviews: 156 },
                    'uttapam': { name: 'Onion Uttapam', price: 139, category: 'uttapam', inStock: 20, rating: 4.4, reviews: 98 },
                    'sambar': { name: 'Sambar', price: 59, category: 'sides', inStock: 50, rating: 4.3, reviews: 87 },
                    'coconut_chutney': { name: 'Coconut Chutney', price: 39, category: 'sides', inStock: 50, rating: 4.5, reviews: 123 },
                    'filter_coffee': { name: 'Filter Coffee', price: 49, category: 'drinks', inStock: 30, rating: 4.8, reviews: 234 },
                    'buttermilk': { name: 'Buttermilk', price: 39, category: 'drinks', inStock: 25, rating: 4.4, reviews: 67 }
                }
            },
            'burger_junction': {
                id: 'burger_junction',
                name: 'Burger Junction',
                cuisine: 'American, Burgers, Fast Food',
                rating: 4.4,
                reviewCount: 980,
                deliveryTime: '15-25 min',
                deliveryFee: 39,
                minOrder: 180,
                isOpen: true,
                openHours: { open: '11:00', close: '01:00' },
                location: { lat: 12.9165, lng: 77.6101, distance: 2.8 },
                menu: {
                    'classic_burger': { name: 'Classic Beef Burger', price: 249, category: 'burger', inStock: 20, rating: 4.5, reviews: 189 },
                    'chicken_burger': { name: 'Grilled Chicken Burger', price: 229, category: 'burger', inStock: 25, rating: 4.4, reviews: 156 },
                    'veg_burger': { name: 'Veggie Delight Burger', price: 199, category: 'burger', inStock: 18, rating: 4.2, reviews: 123 },
                    'cheese_burger': { name: 'Double Cheese Burger', price: 299, category: 'burger', inStock: 15, rating: 4.6, reviews: 234 },
                    'chicken_wings': { name: 'Buffalo Wings (6 pcs)', price: 279, category: 'sides', inStock: 20, rating: 4.7, reviews: 167 },
                    'french_fries': { name: 'French Fries', price: 129, category: 'sides', inStock: 30, rating: 4.3, reviews: 298 },
                    'onion_rings': { name: 'Onion Rings', price: 149, category: 'sides', inStock: 25, rating: 4.4, reviews: 134 },
                    'chicken_nuggets': { name: 'Chicken Nuggets (8 pcs)', price: 199, category: 'sides', inStock: 22, rating: 4.5, reviews: 178 },
                    'chocolate_shake': { name: 'Chocolate Milkshake', price: 149, category: 'drinks', inStock: 20, rating: 4.6, reviews: 89 },
                    'vanilla_shake': { name: 'Vanilla Milkshake', price: 139, category: 'drinks', inStock: 18, rating: 4.4, reviews: 67 },
                    'pepsi': { name: 'Pepsi', price: 59, category: 'drinks', inStock: 40, rating: 4.2, reviews: 123 }
                }
            },
            'thai_garden': {
                id: 'thai_garden',
                name: 'Thai Garden',
                cuisine: 'Thai, Asian, Curry',
                rating: 4.6,
                reviewCount: 654,
                deliveryTime: '35-40 min',
                deliveryFee: 49,
                minOrder: 250,
                isOpen: true,
                openHours: { open: '12:00', close: '23:00' },
                location: { lat: 12.9298, lng: 77.6389, distance: 4.2 },
                menu: {
                    'pad_thai': { name: 'Pad Thai Noodles', price: 299, category: 'noodles', inStock: 15, rating: 4.7, reviews: 234 },
                    'green_curry': { name: 'Green Curry Chicken', price: 349, category: 'curry', inStock: 12, rating: 4.8, reviews: 189 },
                    'red_curry': { name: 'Red Curry Prawns', price: 399, category: 'curry', inStock: 10, rating: 4.6, reviews: 156 },
                    'tom_yum': { name: 'Tom Yum Soup', price: 199, category: 'soup', inStock: 20, rating: 4.5, reviews: 123 },
                    'thai_fried_rice': { name: 'Thai Fried Rice', price: 259, category: 'rice', inStock: 18, rating: 4.4, reviews: 167 },
                    'spring_rolls': { name: 'Vegetable Spring Rolls', price: 179, category: 'appetizer', inStock: 25, rating: 4.3, reviews: 98 },
                    'mango_sticky_rice': { name: 'Mango Sticky Rice', price: 149, category: 'dessert', inStock: 12, rating: 4.7, reviews: 87 },
                    'thai_tea': { name: 'Thai Iced Tea', price: 99, category: 'drinks', inStock: 20, rating: 4.5, reviews: 76 }
                }
            },
            'chaat_bazaar': {
                id: 'chaat_bazaar',
                name: 'Chaat Bazaar',
                cuisine: 'Street Food, Chaat, Snacks',
                rating: 4.3,
                reviewCount: 890,
                deliveryTime: '15-20 min',
                deliveryFee: 0,
                minOrder: 100,
                isOpen: true,
                openHours: { open: '16:00', close: '23:00' },
                location: { lat: 12.9141, lng: 77.6201, distance: 1.5 },
                menu: {
                    'pani_puri': { name: 'Pani Puri (8 pcs)', price: 89, category: 'chaat', inStock: 30, rating: 4.6, reviews: 345 },
                    'bhel_puri': { name: 'Bhel Puri', price: 79, category: 'chaat', inStock: 25, rating: 4.4, reviews: 234 },
                    'sev_puri': { name: 'Sev Puri (6 pcs)', price: 99, category: 'chaat', inStock: 20, rating: 4.5, reviews: 189 },
                    'dahi_puri': { name: 'Dahi Puri (6 pcs)', price: 109, category: 'chaat', inStock: 18, rating: 4.3, reviews: 156 },
                    'aloo_tikki': { name: 'Aloo Tikki Chaat', price: 119, category: 'chaat', inStock: 22, rating: 4.5, reviews: 167 },
                    'raj_kachori': { name: 'Raj Kachori', price: 149, category: 'chaat', inStock: 15, rating: 4.7, reviews: 123 },
                    'chole_bhature': { name: 'Chole Bhature', price: 159, category: 'main', inStock: 12, rating: 4.6, reviews: 198 },
                    'pav_bhaji': { name: 'Pav Bhaji', price: 139, category: 'main', inStock: 20, rating: 4.4, reviews: 234 },
                    'vada_pav': { name: 'Vada Pav (2 pcs)', price: 69, category: 'snacks', inStock: 30, rating: 4.2, reviews: 267 },
                    'masala_chai': { name: 'Masala Chai', price: 29, category: 'drinks', inStock: 40, rating: 4.5, reviews: 345 },
                    'fresh_juice': { name: 'Fresh Orange Juice', price: 79, category: 'drinks', inStock: 15, rating: 4.3, reviews: 89 }
                }
            }
        };

        // Business Logic - Medicine Stores Data
        let medicineStores = {
            'healthcare_plus': {
                id: 'healthcare_plus',
                name: 'HealthCare Plus Pharmacy',
                type: 'Licensed pharmacy',
                rating: 4.9,
                reviewCount: 1500,
                deliveryTime: '15-20 min',
                deliveryFee: 0,
                minOrder: 50,
                isOpen: true,
                is24x7: true,
                openHours: { open: '00:00', close: '23:59' },
                location: { lat: 12.9141, lng: 77.6101, distance: 1.2 },
                medicines: {
                    'paracetamol_500': { name: 'Paracetamol 500mg (10 tablets)', price: 25, category: 'pain_relief', inStock: 50, prescription: false, brand: 'Crocin' },
                    'ibuprofen_400': { name: 'Ibuprofen 400mg (10 tablets)', price: 45, category: 'pain_relief', inStock: 30, prescription: false, brand: 'Brufen' },
                    'cetirizine_10': { name: 'Cetirizine 10mg (10 tablets)', price: 35, category: 'allergy', inStock: 40, prescription: false, brand: 'Zyrtec' },
                    'omeprazole_20': { name: 'Omeprazole 20mg (10 capsules)', price: 89, category: 'acidity', inStock: 25, prescription: false, brand: 'Prilosec' },
                    'vitamin_c': { name: 'Vitamin C 500mg (30 tablets)', price: 149, category: 'vitamins', inStock: 35, prescription: false, brand: 'Limcee' },
                    'vitamin_d3': { name: 'Vitamin D3 60000 IU (4 capsules)', price: 199, category: 'vitamins', inStock: 20, prescription: false, brand: 'Calcirol' },
                    'multivitamin': { name: 'Multivitamin Tablets (30 tablets)', price: 299, category: 'vitamins', inStock: 25, prescription: false, brand: 'Revital' },
                    'calcium': { name: 'Calcium + Vitamin D (30 tablets)', price: 179, category: 'supplements', inStock: 30, prescription: false, brand: 'Shelcal' },
                    'antiseptic_cream': { name: 'Antiseptic Cream 20g', price: 65, category: 'first_aid', inStock: 40, prescription: false, brand: 'Soframycin' },
                    'bandages': { name: 'Elastic Bandages (Pack of 3)', price: 89, category: 'first_aid', inStock: 50, prescription: false, brand: 'Johnson & Johnson' },
                    'thermometer': { name: 'Digital Thermometer', price: 299, category: 'medical_devices', inStock: 15, prescription: false, brand: 'Omron' },
                    'bp_monitor': { name: 'Blood Pressure Monitor', price: 1899, category: 'medical_devices', inStock: 8, prescription: false, brand: 'Omron' },
                    'glucose_strips': { name: 'Glucose Test Strips (25 strips)', price: 449, category: 'diabetic_care', inStock: 20, prescription: false, brand: 'Accu-Chek' },
                    'insulin_pen': { name: 'Insulin Pen', price: 899, category: 'diabetic_care', inStock: 12, prescription: true, brand: 'NovoNordisk' },
                    'cough_syrup': { name: 'Cough Syrup 100ml', price: 89, category: 'cold_flu', inStock: 30, prescription: false, brand: 'Benadryl' },
                    'throat_lozenges': { name: 'Throat Lozenges (10 pieces)', price: 45, category: 'cold_flu', inStock: 35, prescription: false, brand: 'Strepsils' }
                }
            },
            'mediquick_store': {
                id: 'mediquick_store',
                name: 'MediQuick Store',
                type: 'General medicines',
                rating: 4.7,
                reviewCount: 892,
                deliveryTime: '10-15 min',
                deliveryFee: 29,
                minOrder: 75,
                isOpen: true,
                is24x7: false,
                openHours: { open: '08:00', close: '22:00' },
                location: { lat: 12.9200, lng: 77.6150, distance: 0.8 },
                medicines: {
                    'aspirin_75': { name: 'Aspirin 75mg (14 tablets)', price: 39, category: 'pain_relief', inStock: 45, prescription: false, brand: 'Disprin' },
                    'diclofenac_gel': { name: 'Diclofenac Gel 30g', price: 125, category: 'pain_relief', inStock: 20, prescription: false, brand: 'Volini' },
                    'antacid_tablets': { name: 'Antacid Tablets (20 tablets)', price: 55, category: 'acidity', inStock: 35, prescription: false, brand: 'ENO' },
                    'iron_tablets': { name: 'Iron Tablets (30 tablets)', price: 89, category: 'supplements', inStock: 25, prescription: false, brand: 'Ferrous Sulfate' },
                    'protein_powder': { name: 'Whey Protein Powder 1kg', price: 2499, category: 'supplements', inStock: 10, prescription: false, brand: 'Optimum Nutrition' },
                    'face_mask': { name: 'Surgical Face Masks (Pack of 50)', price: 199, category: 'safety', inStock: 40, prescription: false, brand: '3M' },
                    'hand_sanitizer': { name: 'Hand Sanitizer 500ml', price: 149, category: 'safety', inStock: 30, prescription: false, brand: 'Dettol' },
                    'pregnancy_test': { name: 'Pregnancy Test Kit', price: 89, category: 'women_health', inStock: 25, prescription: false, brand: 'Prega News' },
                    'contraceptive': { name: 'Contraceptive Pills (21 tablets)', price: 149, category: 'women_health', inStock: 15, prescription: true, brand: 'Mala-D' },
                    'baby_formula': { name: 'Baby Formula Milk 400g', price: 599, category: 'baby_care', inStock: 20, prescription: false, brand: 'Nestle Lactogen' },
                    'baby_diapers': { name: 'Baby Diapers Medium (54 pieces)', price: 899, category: 'baby_care', inStock: 15, prescription: false, brand: 'Pampers' },
                    'eye_drops': { name: 'Eye Drops 10ml', price: 79, category: 'eye_care', inStock: 30, prescription: false, brand: 'Refresh Tears' }
                }
            },
            'natural_remedies': {
                id: 'natural_remedies',
                name: 'Natural Remedies',
                type: 'Herbal medicines',
                rating: 4.6,
                reviewCount: 654,
                deliveryTime: '25-30 min',
                deliveryFee: 0,
                minOrder: 100,
                isOpen: true,
                is24x7: false,
                openHours: { open: '09:00', close: '21:00' },
                location: { lat: 12.9300, lng: 77.6200, distance: 2.1 },
                medicines: {
                    'ashwagandha': { name: 'Ashwagandha Capsules (60 capsules)', price: 399, category: 'herbal', inStock: 25, prescription: false, brand: 'Himalaya' },
                    'turmeric_capsules': { name: 'Turmeric Capsules (60 capsules)', price: 299, category: 'herbal', inStock: 30, prescription: false, brand: 'Organic India' },
                    'triphala': { name: 'Triphala Powder 100g', price: 199, category: 'herbal', inStock: 20, prescription: false, brand: 'Patanjali' },
                    'brahmi': { name: 'Brahmi Capsules (60 capsules)', price: 349, category: 'herbal', inStock: 18, prescription: false, brand: 'Baidyanath' },
                    'giloy_juice': { name: 'Giloy Juice 500ml', price: 249, category: 'herbal', inStock: 15, prescription: false, brand: 'Patanjali' },
                    'aloe_vera_juice': { name: 'Aloe Vera Juice 1L', price: 199, category: 'herbal', inStock: 22, prescription: false, brand: 'Kapiva' },
                    'honey_pure': { name: 'Pure Honey 500g', price: 299, category: 'natural', inStock: 25, prescription: false, brand: 'Dabur' },
                    'coconut_oil': { name: 'Virgin Coconut Oil 500ml', price: 399, category: 'natural', inStock: 20, prescription: false, brand: 'Parachute' },
                    'neem_capsules': { name: 'Neem Capsules (60 capsules)', price: 199, category: 'herbal', inStock: 30, prescription: false, brand: 'Himalaya' },
                    'amla_juice': { name: 'Amla Juice 500ml', price: 179, category: 'herbal', inStock: 25, prescription: false, brand: 'Baidyanath' }
                }
            }
        };

        // Business Logic - Gift Stores Data
        let giftStores = {
            'bloom_blossom': {
                id: 'bloom_blossom',
                name: 'Bloom & Blossom',
                type: 'Fresh flowers',
                rating: 4.8,
                reviewCount: 1200,
                deliveryTime: '30-45 min',
                deliveryFee: 0,
                minOrder: 200,
                isOpen: true,
                openHours: { open: '08:00', close: '22:00' },
                location: { lat: 12.9141, lng: 77.6101, distance: 1.5 },
                products: {
                    'red_roses_12': { name: 'Red Roses Bouquet (12 roses)', price: 599, category: 'flowers', inStock: 20, occasion: 'romance' },
                    'mixed_flowers': { name: 'Mixed Flowers Bouquet', price: 799, category: 'flowers', inStock: 15, occasion: 'birthday' },
                    'white_lilies': { name: 'White Lilies Bouquet (6 stems)', price: 899, category: 'flowers', inStock: 12, occasion: 'sympathy' },
                    'sunflowers': { name: 'Sunflowers Bouquet (8 stems)', price: 699, category: 'flowers', inStock: 18, occasion: 'friendship' },
                    'orchids_pot': { name: 'Orchid Plant in Decorative Pot', price: 1299, category: 'plants', inStock: 10, occasion: 'housewarming' },
                    'money_plant': { name: 'Money Plant in Ceramic Pot', price: 399, category: 'plants', inStock: 25, occasion: 'office' },
                    'succulent_set': { name: 'Succulent Plants Set (3 pots)', price: 799, category: 'plants', inStock: 15, occasion: 'decor' },
                    'flower_vase': { name: 'Crystal Flower Vase', price: 1599, category: 'accessories', inStock: 8, occasion: 'wedding' },
                    'greeting_card': { name: 'Handmade Greeting Card', price: 99, category: 'cards', inStock: 50, occasion: 'any' },
                    'chocolate_box': { name: 'Premium Chocolate Box', price: 899, category: 'chocolates', inStock: 20, occasion: 'valentine' }
                }
            },
            'sweet_celebrations': {
                id: 'sweet_celebrations',
                name: 'Sweet Celebrations',
                type: 'Custom cakes',
                rating: 4.9,
                reviewCount: 856,
                deliveryTime: '45-60 min',
                deliveryFee: 49,
                minOrder: 300,
                isOpen: true,
                openHours: { open: '09:00', close: '23:00' },
                location: { lat: 12.9200, lng: 77.6250, distance: 2.3 },
                products: {
                    'chocolate_cake_1kg': { name: 'Chocolate Truffle Cake 1kg', price: 899, category: 'cakes', inStock: 15, occasion: 'birthday' },
                    'vanilla_cake_1kg': { name: 'Vanilla Sponge Cake 1kg', price: 699, category: 'cakes', inStock: 20, occasion: 'birthday' },
                    'red_velvet_cake': { name: 'Red Velvet Cake 1kg', price: 1199, category: 'cakes', inStock: 12, occasion: 'anniversary' },
                    'black_forest_cake': { name: 'Black Forest Cake 1kg', price: 999, category: 'cakes', inStock: 18, occasion: 'celebration' },
                    'photo_cake': { name: 'Photo Print Cake 1kg', price: 1299, category: 'cakes', inStock: 10, occasion: 'personalized' },
                    'cupcakes_12': { name: 'Assorted Cupcakes (12 pieces)', price: 599, category: 'cupcakes', inStock: 25, occasion: 'party' },
                    'donuts_6': { name: 'Glazed Donuts (6 pieces)', price: 299, category: 'donuts', inStock: 30, occasion: 'snack' },
                    'brownies_9': { name: 'Chocolate Brownies (9 pieces)', price: 449, category: 'brownies', inStock: 20, occasion: 'dessert' },
                    'cookies_12': { name: 'Butter Cookies (12 pieces)', price: 199, category: 'cookies', inStock: 35, occasion: 'tea_time' },
                    'macarons_12': { name: 'French Macarons (12 pieces)', price: 799, category: 'macarons', inStock: 15, occasion: 'luxury' },
                    'party_balloons': { name: 'Birthday Balloons Set', price: 299, category: 'decorations', inStock: 40, occasion: 'birthday' },
                    'candles_set': { name: 'Number Candles Set', price: 149, category: 'candles', inStock: 50, occasion: 'birthday' }
                }
            },
            'gift_gallery': {
                id: 'gift_gallery',
                name: 'Gift Gallery',
                type: 'Personalized gifts',
                rating: 4.7,
                reviewCount: 743,
                deliveryTime: '20-30 min',
                deliveryFee: 0,
                minOrder: 250,
                isOpen: true,
                openHours: { open: '10:00', close: '22:00' },
                location: { lat: 12.9180, lng: 77.6120, distance: 1.8 },
                products: {
                    'photo_frame': { name: 'Personalized Photo Frame', price: 599, category: 'frames', inStock: 25, occasion: 'memory' },
                    'custom_mug': { name: 'Custom Photo Mug', price: 399, category: 'mugs', inStock: 30, occasion: 'office' },
                    'keychain_custom': { name: 'Personalized Keychain', price: 199, category: 'keychains', inStock: 50, occasion: 'friendship' },
                    'cushion_photo': { name: 'Photo Print Cushion', price: 799, category: 'cushions', inStock: 20, occasion: 'home' },
                    'watch_men': { name: 'Men\'s Analog Watch', price: 2499, category: 'watches', inStock: 15, occasion: 'formal' },
                    'watch_women': { name: 'Women\'s Fashion Watch', price: 1999, category: 'watches', inStock: 18, occasion: 'fashion' },
                    'perfume_men': { name: 'Men\'s Perfume 100ml', price: 1599, category: 'perfumes', inStock: 20, occasion: 'grooming' },
                    'perfume_women': { name: 'Women\'s Perfume 100ml', price: 1799, category: 'perfumes', inStock: 22, occasion: 'beauty' },
                    'wallet_leather': { name: 'Genuine Leather Wallet', price: 1299, category: 'wallets', inStock: 25, occasion: 'practical' },
                    'handbag_women': { name: 'Designer Handbag', price: 2999, category: 'bags', inStock: 12, occasion: 'fashion' },
                    'jewelry_set': { name: 'Artificial Jewelry Set', price: 899, category: 'jewelry', inStock: 18, occasion: 'traditional' },
                    'teddy_bear': { name: 'Cute Teddy Bear (Medium)', price: 699, category: 'toys', inStock: 30, occasion: 'love' },
                    'gift_hamper': { name: 'Premium Gift Hamper', price: 1999, category: 'hampers', inStock: 15, occasion: 'corporate' },
                    'wine_glasses': { name: 'Crystal Wine Glasses Set', price: 1499, category: 'glassware', inStock: 10, occasion: 'wedding' }
                }
            }
        };

        // Business Logic - Delivery Zones
        const deliveryZones = [
            { name: 'Koramangala', radius: 5, surcharge: 0 },
            { name: 'HSR Layout', radius: 3, surcharge: 0 },
            { name: 'Electronic City', radius: 8, surcharge: 29 },
            { name: 'Whitefield', radius: 15, surcharge: 59 }
        ];

        // Business Logic - Dynamic Pricing
        function calculateDynamicPrice(basePrice, demand = 'normal', weather = 'clear') {
            let multiplier = 1;
            
            // Demand-based pricing
            if (demand === 'high') multiplier += 0.15;
            else if (demand === 'low') multiplier -= 0.10;
            
            // Weather-based pricing
            if (weather === 'rain') multiplier += 0.20;
            else if (weather === 'storm') multiplier += 0.35;
            
            // Time-based pricing
            const hour = new Date().getHours();
            if ((hour >= 12 && hour <= 14) || (hour >= 19 && hour <= 21)) {
                multiplier += 0.10; // Peak hours
            }
            
            return Math.round(basePrice * multiplier);
        }

        // Business Logic - Inventory Management
        function checkInventory(restaurantId, itemId, quantity = 1) {
            const restaurant = restaurants[restaurantId];
            if (!restaurant || !restaurant.menu[itemId]) return false;
            
            const item = restaurant.menu[itemId];
            return item.inStock >= quantity;
        }

        function updateInventory(restaurantId, itemId, quantity) {
            const restaurant = restaurants[restaurantId];
            if (restaurant && restaurant.menu[itemId]) {
                restaurant.menu[itemId].inStock -= quantity;
                if (restaurant.menu[itemId].inStock < 0) {
                    restaurant.menu[itemId].inStock = 0;
                }
            }
        }

        // Business Logic - Search Functionality
        function searchRestaurants(query) {
            const searchTerm = query.toLowerCase();
            const results = [];
            
            Object.values(restaurants).forEach(restaurant => {
                // Search in restaurant name
                if (restaurant.name.toLowerCase().includes(searchTerm)) {
                    results.push({ ...restaurant, matchType: 'restaurant' });
                }
                
                // Search in cuisine
                if (restaurant.cuisine.toLowerCase().includes(searchTerm)) {
                    results.push({ ...restaurant, matchType: 'cuisine' });
                }
                
                // Search in menu items
                Object.values(restaurant.menu || {}).forEach(item => {
                    if (item.name.toLowerCase().includes(searchTerm)) {
                        results.push({ ...restaurant, matchType: 'dish', matchedDish: item.name });
                    }
                });
            });
            
            return results.filter((item, index, self) => 
                index === self.findIndex(t => t.id === item.id)
            );
        }

        // Business Logic - Filtering and Sorting
        function filterRestaurants(filters) {
            let filtered = Object.values(restaurants);
            
            if (filters.cuisine) {
                filtered = filtered.filter(r => 
                    r.cuisine.toLowerCase().includes(filters.cuisine.toLowerCase())
                );
            }
            
            if (filters.rating) {
                filtered = filtered.filter(r => r.rating >= filters.rating);
            }
            
            if (filters.deliveryTime) {
                filtered = filtered.filter(r => {
                    const maxTime = parseInt(r.deliveryTime.split('-')[1]);
                    return maxTime <= filters.deliveryTime;
                });
            }
            
            if (filters.freeDelivery) {
                filtered = filtered.filter(r => r.deliveryFee === 0);
            }
            
            return filtered;
        }

        function sortRestaurants(restaurants, sortBy) {
            const sorted = [...restaurants];
            
            switch (sortBy) {
                case 'rating':
                    return sorted.sort((a, b) => b.rating - a.rating);
                case 'deliveryTime':
                    return sorted.sort((a, b) => {
                        const aTime = parseInt(a.deliveryTime.split('-')[0]);
                        const bTime = parseInt(b.deliveryTime.split('-')[0]);
                        return aTime - bTime;
                    });
                case 'distance':
                    return sorted.sort((a, b) => a.location.distance - b.location.distance);
                case 'popularity':
                    return sorted.sort((a, b) => b.reviewCount - a.reviewCount);
                default:
                    return sorted;
            }
        }

        // Business Logic - Real-time Order Tracking
        let activeOrders = {
            'MP2024001': {
                id: 'MP2024001',
                restaurantId: 'mario_pizza',
                restaurantName: "Mario's Pizza Palace",
                status: 'out_for_delivery',
                items: [
                    { name: 'Margherita Pizza', price: 339, quantity: 1 },
                    { name: 'Pepperoni Pizza', price: 399, quantity: 1 }
                ],
                total: 797,
                estimatedDelivery: new Date(Date.now() + 18 * 60000), // 18 minutes from now
                deliveryPartner: {
                    name: 'John Doe',
                    phone: '+91 98765 43211',
                    rating: 4.9,
                    deliveries: 2847,
                    location: { lat: 12.9200, lng: 77.6150 }
                },
                timeline: [
                    { status: 'confirmed', time: '2:30 PM', completed: true },
                    { status: 'preparing', time: '2:45 PM', completed: true },
                    { status: 'out_for_delivery', time: '3:15 PM', completed: true },
                    { status: 'delivered', time: '3:45 PM', completed: false }
                ]
            },
            'HC2024002': {
                id: 'HC2024002',
                restaurantId: 'healthcare_plus',
                restaurantName: 'HealthCare Plus Pharmacy',
                status: 'preparing',
                items: [
                    { name: 'Paracetamol 500mg (10 tablets)', price: 25, quantity: 2 },
                    { name: 'Vitamin C 500mg (30 tablets)', price: 149, quantity: 1 }
                ],
                total: 199,
                estimatedDelivery: new Date(Date.now() + 25 * 60000), // 25 minutes from now
                deliveryPartner: {
                    name: 'Rajesh Kumar',
                    phone: '+91 98765 43212',
                    rating: 4.8,
                    deliveries: 1234,
                    location: { lat: 12.9141, lng: 77.6101 }
                },
                timeline: [
                    { status: 'confirmed', time: '3:00 PM', completed: true },
                    { status: 'preparing', time: '3:10 PM', completed: true },
                    { status: 'out_for_delivery', time: '', completed: false },
                    { status: 'delivered', time: '', completed: false }
                ]
            }
        };

        // Business Logic - Push Notifications (Simulated)
        function sendNotification(title, message, type = 'info') {
            if ('Notification' in window && Notification.permission === 'granted') {
                new Notification(title, {
                    body: message,
                    icon: '/favicon.ico',
                    tag: type
                });
            }
            
            // Also show in-app notification
            showToast(`${title}: ${message}`);
        }

        // Business Logic - Offline Support
        let isOnline = navigator.onLine;
        let offlineQueue = [];

        window.addEventListener('online', () => {
            isOnline = true;
            processOfflineQueue();
            showToast('Connection restored! 🌐');
        });

        window.addEventListener('offline', () => {
            isOnline = false;
            showToast('You are offline. Actions will be queued. 📱');
        });

        function processOfflineQueue() {
            while (offlineQueue.length > 0) {
                const action = offlineQueue.shift();
                executeAction(action);
            }
        }

        function executeAction(action) {
            // Process queued actions when back online
            switch (action.type) {
                case 'add_to_cart':
                    addToCart(action.data.itemName, action.data.price);
                    break;
                case 'place_order':
                    checkout();
                    break;
            }
        }

        // Business Logic - Geolocation and Delivery Zones
        function checkDeliveryAvailability(userLocation) {
            for (let zone of deliveryZones) {
                const distance = calculateDistance(userLocation, zone);
                if (distance <= zone.radius) {
                    return { available: true, zone: zone.name, surcharge: zone.surcharge };
                }
            }
            return { available: false, message: 'Delivery not available in your area' };
        }

        function calculateDistance(point1, point2) {
            // Simplified distance calculation (in km)
            const R = 6371;
            const dLat = (point2.lat - point1.lat) * Math.PI / 180;
            const dLon = (point2.lng - point1.lng) * Math.PI / 180;
            const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
                    Math.cos(point1.lat * Math.PI / 180) * Math.cos(point2.lat * Math.PI / 180) *
                    Math.sin(dLon/2) * Math.sin(dLon/2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
            return R * c;
        }

        // Business Logic - Restaurant Availability
        function checkRestaurantAvailability(restaurantId) {
            const restaurant = restaurants[restaurantId];
            if (!restaurant) return false;
            
            const now = new Date();
            const currentTime = now.getHours() * 100 + now.getMinutes();
            const openTime = parseInt(restaurant.openHours.open.replace(':', ''));
            const closeTime = parseInt(restaurant.openHours.close.replace(':', ''));
            
            return restaurant.isOpen && currentTime >= openTime && currentTime <= closeTime;
        }

        // Business Logic - Payment Processing
        function processPayment(paymentMethodId, amount) {
            return new Promise((resolve, reject) => {
                // Simulate payment processing
                setTimeout(() => {
                    const paymentMethod = currentUser.paymentMethods.find(pm => pm.id === paymentMethodId);
                    
                    if (!paymentMethod) {
                        reject({ error: 'Payment method not found' });
                        return;
                    }
                    
                    if (paymentMethod.type === 'wallet' && paymentMethod.balance < amount) {
                        reject({ error: 'Insufficient wallet balance' });
                        return;
                    }
                    
                    // Simulate payment success/failure (90% success rate)
                    if (Math.random() > 0.1) {
                        if (paymentMethod.type === 'wallet') {
                            paymentMethod.balance -= amount;
                        }
                        resolve({ 
                            transactionId: 'TXN' + Date.now(),
                            status: 'success',
                            amount: amount,
                            method: paymentMethod
                        });
                    } else {
                        reject({ error: 'Payment failed. Please try again.' });
                    }
                }, 2000);
            });
        }

        // Business Logic - Loyalty Points
        function calculateLoyaltyPoints(orderAmount) {
            const basePoints = Math.floor(orderAmount / 10); // 1 point per ₹10
            const membershipMultiplier = currentUser.membershipLevel === 'Gold' ? 1.5 : 1;
            return Math.floor(basePoints * membershipMultiplier);
        }

        function redeemLoyaltyPoints(points) {
            if (currentUser.points >= points) {
                currentUser.points -= points;
                return points / 10; // ₹1 for every 10 points
            }
            return 0;
        }

        // Business Logic - Caching Strategy
        const cache = {
            restaurants: new Map(),
            menu: new Map(),
            user: new Map()
        };

        function getCachedData(key, type = 'restaurants') {
            const cached = cache[type].get(key);
            if (cached && Date.now() - cached.timestamp < 300000) { // 5 minutes cache
                return cached.data;
            }
            return null;
        }

        function setCachedData(key, data, type = 'restaurants') {
            cache[type].set(key, {
                data: data,
                timestamp: Date.now()
            });
        }

        // Business Logic - A/B Testing
        const abTests = {
            checkoutFlow: Math.random() > 0.5 ? 'variant_a' : 'variant_b',
            deliveryFeeDisplay: Math.random() > 0.5 ? 'upfront' : 'at_checkout'
        };

        // Business Logic - Analytics Tracking
        function trackEvent(eventName, properties = {}) {
            const event = {
                name: eventName,
                properties: {
                    ...properties,
                    userId: currentUser.id,
                    timestamp: new Date().toISOString(),
                    sessionId: sessionStorage.getItem('sessionId') || 'session_' + Date.now()
                }
            };
            
            // In a real app, this would send to analytics service
            console.log('Analytics Event:', event);
            
            // Store locally for offline analytics
            const events = JSON.parse(localStorage.getItem('analytics_events') || '[]');
            events.push(event);
            localStorage.setItem('analytics_events', JSON.stringify(events.slice(-100))); // Keep last 100 events
        }

        // Enhanced Add to cart function with business logic
        function addToCart(itemName, price) {
            // Track analytics
            trackEvent('add_to_cart', { itemName, price });
            
            // Check if user is authenticated
            if (!currentUser.isAuthenticated) {
                showToast('Please login to add items to cart');
                return;
            }
            
            // Check if offline
            if (!isOnline) {
                offlineQueue.push({
                    type: 'add_to_cart',
                    data: { itemName, price }
                });
                showToast('Added to offline queue. Will sync when online.');
                return;
            }
            
            // Find restaurant and item for inventory check
            const restaurantId = 'mario_pizza'; // In real app, this would be dynamic
            const itemId = Object.keys(restaurants[restaurantId].menu).find(key => 
                restaurants[restaurantId].menu[key].name === itemName
            );
            
            // Check inventory
            if (itemId && !checkInventory(restaurantId, itemId, 1)) {
                showToast(`Sorry, ${itemName} is out of stock!`);
                return;
            }
            
            // Check restaurant availability
            if (!checkRestaurantAvailability(restaurantId)) {
                showToast('Restaurant is currently closed');
                return;
            }
            
            // Apply dynamic pricing
            const dynamicPrice = calculateDynamicPrice(price);
            
            const existingItem = cart.find(item => item.name === itemName);
            
            if (existingItem) {
                // Check inventory for additional quantity
                if (itemId && !checkInventory(restaurantId, itemId, existingItem.quantity + 1)) {
                    showToast(`Only ${restaurants[restaurantId].menu[itemId].inStock} ${itemName} available`);
                    return;
                }
                existingItem.quantity += 1;
                existingItem.price = dynamicPrice; // Update with current dynamic price
            } else {
                cart.push({
                    name: itemName,
                    price: dynamicPrice,
                    originalPrice: price,
                    quantity: 1,
                    restaurantId: restaurantId,
                    itemId: itemId
                });
            }
            
            // Update inventory (temporary reservation)
            if (itemId) {
                updateInventory(restaurantId, itemId, 1);
            }
            
            updateCartUI();
            
            // Show success message with dynamic pricing info
            const priceMessage = dynamicPrice !== price ? 
                ` (₹${dynamicPrice} - peak hour pricing)` : '';
            showToast(`${itemName} added to cart!${priceMessage}`);
            
            // Send notification if enabled
            if (currentUser.preferences?.notifications?.cartUpdates) {
                sendNotification('Item Added', `${itemName} added to your cart`);
            }
        }

        // Update cart UI
        function updateCartUI() {
            const cartItemsContainer = document.getElementById('cart-items');
            const cartBadge = document.getElementById('cart-badge');
            const cartCount = document.getElementById('cart-count');
            
            // Update cart badge
            const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
            if (totalItems > 0) {
                cartBadge.classList.remove('hidden');
                cartCount.textContent = totalItems;
            } else {
                cartBadge.classList.add('hidden');
            }
            
            // Update cart items
            if (cart.length === 0) {
                cartItemsContainer.innerHTML = `
                    <div class="text-center py-8">
                        <span class="text-6xl mb-4 block">🛒</span>
                        <h3 class="text-lg font-semibold text-gray-800 mb-2">Your cart is empty</h3>
                        <p class="text-gray-600 mb-4">Add some delicious items to get started</p>
                        <button onclick="showPage('restaurant')" class="bg-primary-500 text-white px-6 py-3 rounded-lg font-medium">Browse Menu</button>
                    </div>
                `;
            } else {
                cartItemsContainer.innerHTML = cart.map(item => `
                    <div class="bg-white rounded-2xl p-4 shadow-sm">
                        <div class="flex items-center justify-between">
                            <div class="flex-1">
                                <h3 class="font-semibold text-gray-800">${item.name}</h3>
                                <p class="text-lg font-bold text-gray-800">₹${item.price}</p>
                            </div>
                            <div class="flex items-center space-x-3">
                                <button onclick="updateQuantity('${item.name}', -1)" class="w-8 h-8 bg-gray-100 rounded-full flex items-center justify-center">-</button>
                                <span class="font-semibold">${item.quantity}</span>
                                <button onclick="updateQuantity('${item.name}', 1)" class="w-8 h-8 bg-primary-500 text-white rounded-full flex items-center justify-center">+</button>
                            </div>
                        </div>
                    </div>
                `).join('');
            }
            
            // Update totals
            const itemTotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const taxes = Math.round(itemTotal * 0.08); // 8% tax
            const total = itemTotal + taxes + 59; // Add service fee
            
            document.getElementById('item-total').textContent = `₹${itemTotal}`;
            document.getElementById('taxes').textContent = `₹${taxes}`;
            document.getElementById('total-amount').textContent = `₹${total}`;
            document.getElementById('checkout-total').textContent = `₹${total}`;
        }

        // Update quantity function
        function updateQuantity(itemName, change) {
            const item = cart.find(item => item.name === itemName);
            if (item) {
                item.quantity += change;
                if (item.quantity <= 0) {
                    cart = cart.filter(cartItem => cartItem.name !== itemName);
                }
                updateCartUI();
            }
        }

        // Enhanced Checkout function with business logic
        async function checkout() {
            if (cart.length === 0) {
                showToast('Your cart is empty!');
                return;
            }
            
            // Track analytics
            trackEvent('checkout_initiated', { 
                cartValue: cart.reduce((sum, item) => sum + (item.price * item.quantity), 0),
                itemCount: cart.reduce((sum, item) => sum + item.quantity, 0)
            });
            
            // Check if offline
            if (!isOnline) {
                offlineQueue.push({ type: 'place_order', data: { cart: [...cart] } });
                showToast('Order queued. Will process when online.');
                return;
            }
            
            // Validate minimum order amount
            const itemTotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const restaurant = restaurants['mario_pizza'];
            
            if (itemTotal < restaurant.minOrder) {
                showToast(`Minimum order amount is ₹${restaurant.minOrder}`);
                return;
            }
            
            // Check delivery availability
            const userLocation = { lat: 12.9141, lng: 77.6101 }; // User's location
            const deliveryCheck = checkDeliveryAvailability(userLocation);
            
            if (!deliveryCheck.available) {
                showToast(deliveryCheck.message);
                return;
            }
            
            // Calculate final amounts
            const taxes = itemTotal * 0.08;
            const serviceFee = 59;
            const deliveryFee = deliveryCheck.surcharge;
            const loyaltyDiscount = 0; // Could implement loyalty point redemption
            const total = itemTotal + taxes + serviceFee + deliveryFee - loyaltyDiscount;
            
            // Show loading state
            const checkoutBtn = document.querySelector('button[onclick="checkout()"]');
            const originalText = checkoutBtn.textContent;
            checkoutBtn.textContent = 'Processing...';
            checkoutBtn.disabled = true;
            
            try {
                // Process payment
                const defaultPaymentMethod = currentUser.paymentMethods.find(pm => pm.isDefault);
                const paymentResult = await processPayment(defaultPaymentMethod.id, total);
                
                // Create order
                const orderId = 'ORD' + Date.now();
                const newOrder = {
                    id: orderId,
                    restaurantId: 'mario_pizza',
                    restaurantName: restaurant.name,
                    status: 'confirmed',
                    items: [...cart],
                    subtotal: itemTotal,
                    taxes: taxes,
                    serviceFee: serviceFee,
                    deliveryFee: deliveryFee,
                    total: total,
                    paymentMethod: paymentResult.method,
                    transactionId: paymentResult.transactionId,
                    estimatedDelivery: new Date(Date.now() + 30 * 60000), // 30 minutes
                    deliveryAddress: currentUser.addresses.find(addr => addr.isDefault),
                    orderTime: new Date(),
                    timeline: [
                        { status: 'confirmed', time: new Date().toLocaleTimeString(), completed: true },
                        { status: 'preparing', time: '', completed: false },
                        { status: 'out_for_delivery', time: '', completed: false },
                        { status: 'delivered', time: '', completed: false }
                    ]
                };
                
                // Add to active orders
                activeOrders[orderId] = newOrder;
                
                // Award loyalty points
                const pointsEarned = calculateLoyaltyPoints(total);
                currentUser.points += pointsEarned;
                
                // Clear cart
                cart = [];
                updateCartUI();
                
                // Track successful order
                trackEvent('order_placed', {
                    orderId: orderId,
                    total: total,
                    paymentMethod: paymentResult.method.type,
                    pointsEarned: pointsEarned
                });
                
                // Show success message
                showToast(`Order placed successfully! 🎉 You earned ${pointsEarned} points!`);
                
                // Send notification
                sendNotification('Order Confirmed', `Your order #${orderId} has been placed`);
                
                // Navigate to orders page
                showPage('orders');
                
                // Simulate order status updates
                setTimeout(() => {
                    if (activeOrders[orderId]) {
                        activeOrders[orderId].status = 'preparing';
                        activeOrders[orderId].timeline[1].time = new Date().toLocaleTimeString();
                        activeOrders[orderId].timeline[1].completed = true;
                        sendNotification('Order Update', 'Your order is being prepared');
                    }
                }, 5000);
                
                setTimeout(() => {
                    if (activeOrders[orderId]) {
                        activeOrders[orderId].status = 'out_for_delivery';
                        activeOrders[orderId].timeline[2].time = new Date().toLocaleTimeString();
                        activeOrders[orderId].timeline[2].completed = true;
                        sendNotification('Out for Delivery', 'Your order is on the way!');
                    }
                }, 15000);
                
            } catch (error) {
                // Handle payment failure
                showToast(error.error || 'Payment failed. Please try again.');
                trackEvent('checkout_failed', { error: error.error, total: total });
            } finally {
                // Reset button state
                checkoutBtn.textContent = originalText;
                checkoutBtn.disabled = false;
            }
        }

        // Show toast notification
        function showToast(message) {
            const toast = document.createElement('div');
            toast.className = 'fixed top-4 left-4 right-4 bg-primary-500 text-white px-4 py-3 rounded-lg shadow-lg z-50 max-w-sm mx-auto';
            toast.textContent = message;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.remove();
            }, 3000);
        }

        // Toggle customer slider
        function toggleCustomerSlider() {
            const slider = document.getElementById('customerSlider');
            const sliderContent = document.getElementById('sliderContent');
            
            if (slider.classList.contains('hidden')) {
                slider.classList.remove('hidden');
                setTimeout(() => {
                    sliderContent.classList.remove('-translate-x-full');
                }, 10);
            } else {
                sliderContent.classList.add('-translate-x-full');
                setTimeout(() => {
                    slider.classList.add('hidden');
                }, 300);
            }
        }

        // Close slider when clicking outside
        document.getElementById('customerSlider').addEventListener('click', function(e) {
            if (e.target === this) {
                toggleCustomerSlider();
            }
        });

        // Show slider sub-pages
        function showSliderPage(pageId) {
            // Hide main slider content
            document.querySelector('#customerSlider .p-6').style.display = 'none';
            
            // Show slider pages container
            document.getElementById('sliderPages').classList.remove('hidden');
            
            // Hide all slider pages
            document.querySelectorAll('.slider-page').forEach(page => {
                page.classList.add('hidden');
            });
            
            // Show selected page
            document.getElementById(pageId + '-slider').classList.remove('hidden');
        }

        // Hide slider sub-pages and return to main menu
        function hideSliderPage() {
            // Show main slider content
            document.querySelector('#customerSlider .p-6').style.display = 'block';
            
            // Hide slider pages container
            document.getElementById('sliderPages').classList.add('hidden');
            
            // Hide all slider pages
            document.querySelectorAll('.slider-page').forEach(page => {
                page.classList.add('hidden');
            });
        }

        // Go back from cart
        function goBackFromCart() {
            if (cart.length > 0) {
                showPage('restaurant');
            } else {
                showPage(previousPage);
            }
        }

        // Clear cart function
        function clearCart() {
            if (cart.length === 0) {
                showToast('Cart is already empty!');
                return;
            }
            
            if (confirm('Are you sure you want to clear all items from your cart?')) {
                cart = [];
                updateCartUI();
                showToast('Cart cleared successfully!');
            }
        }

        // Enhanced show page function with navigation tracking
        function showPage(pageId) {
            // Store previous page for navigation
            const currentPage = document.querySelector('.page.active')?.id;
            if (currentPage && currentPage !== pageId) {
                previousPage = currentPage;
            }
            
            // Hide all pages
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show selected page
            document.getElementById(pageId).classList.add('active');
            
            // Update bottom navigation
            document.querySelectorAll('.bottom-nav-item').forEach(item => {
                item.classList.remove('active');
            });
            
            // Set active nav item based on page
            const navMap = {
                'home': 0,
                'orders': 1,
                'tracking': 1,
                'cart': 2,
                'profile': 3
            };
            
            if (navMap[pageId] !== undefined) {
                document.querySelectorAll('.bottom-nav-item')[navMap[pageId]].classList.add('active');
            }
        }

        // Search functionality
        let searchTimeout;
        function handleSearch(query) {
            clearTimeout(searchTimeout);
            searchTimeout = setTimeout(() => {
                if (query.length < 2) {
                    hideSearchResults();
                    return;
                }
                
                trackEvent('search', { query: query });
                const results = searchRestaurants(query);
                displaySearchResults(results, query);
            }, 300);
        }
        
        function handleSearchKeypress(event) {
            if (event.key === 'Enter') {
                const query = event.target.value;
                if (query.length >= 2) {
                    performFullSearch(query);
                }
            }
        }
        
        function displaySearchResults(results, query) {
            const resultsContainer = document.getElementById('search-results');
            
            if (results.length === 0) {
                resultsContainer.innerHTML = `
                    <div class="p-4 text-center text-gray-500">
                        <span class="text-2xl mb-2 block">🔍</span>
                        <p>No results found for "${query}"</p>
                        <p class="text-sm">Try searching for pizza, biryani, or restaurant names</p>
                    </div>
                `;
            } else {
                resultsContainer.innerHTML = results.slice(0, 5).map(restaurant => `
                    <div class="p-3 hover:bg-gray-50 cursor-pointer border-b border-gray-100 last:border-b-0" 
                         onclick="selectSearchResult('${restaurant.id}')">
                        <div class="flex items-center space-x-3">
                            <div class="w-10 h-10 bg-gradient-to-br from-orange-400 to-red-500 rounded-lg flex items-center justify-center">
                                <span class="text-white text-lg">🍽️</span>
                            </div>
                            <div class="flex-1">
                                <h4 class="font-medium text-gray-800">${restaurant.name}</h4>
                                <p class="text-sm text-gray-600">${restaurant.cuisine}</p>
                                <div class="flex items-center space-x-2 mt-1">
                                    <span class="text-xs text-green-600">⭐ ${restaurant.rating}</span>
                                    <span class="text-xs text-gray-500">${restaurant.deliveryTime}</span>
                                    ${restaurant.matchType === 'dish' ? `<span class="text-xs bg-blue-100 text-blue-800 px-2 py-1 rounded">${restaurant.matchedDish}</span>` : ''}
                                </div>
                            </div>
                        </div>
                    </div>
                `).join('');
                
                if (results.length > 5) {
                    resultsContainer.innerHTML += `
                        <div class="p-3 text-center">
                            <button onclick="performFullSearch('${query}')" class="text-primary-600 font-medium text-sm">
                                View all ${results.length} results
                            </button>
                        </div>
                    `;
                }
            }
            
            resultsContainer.classList.remove('hidden');
        }
        
        function hideSearchResults() {
            document.getElementById('search-results').classList.add('hidden');
        }
        
        function selectSearchResult(restaurantId) {
            hideSearchResults();
            document.getElementById('search-input').value = '';
            // Navigate to restaurant page or show restaurant details
            showPage('restaurant');
            trackEvent('search_result_clicked', { restaurantId: restaurantId });
        }
        
        function performFullSearch(query) {
            hideSearchResults();
            // In a real app, this would navigate to a full search results page
            showToast(`Showing all results for "${query}"`);
            showPage('food');
        }
        
        // Click outside to close search results
        document.addEventListener('click', function(event) {
            const searchContainer = event.target.closest('.relative');
            const searchResults = document.getElementById('search-results');
            
            if (!searchContainer && !searchResults.classList.contains('hidden')) {
                hideSearchResults();
            }
        });
        
        // Filter functionality for food page
        function applyFilters() {
            const filters = {
                cuisine: document.getElementById('cuisine-filter')?.value,
                rating: parseFloat(document.getElementById('rating-filter')?.value) || 0,
                deliveryTime: parseInt(document.getElementById('time-filter')?.value) || 999,
                freeDelivery: document.getElementById('free-delivery-filter')?.checked
            };
            
            let filtered = filterRestaurants(filters);
            const sortBy = document.getElementById('sort-filter')?.value || 'rating';
            filtered = sortRestaurants(filtered, sortBy);
            
            displayFilteredRestaurants(filtered);
            trackEvent('filters_applied', filters);
        }
        
        function displayFilteredRestaurants(restaurants) {
            // This would update the restaurant list on the food page
            // Implementation would depend on the specific UI structure
            showToast(`Found ${restaurants.length} restaurants matching your filters`);
        }
        
        // Real-time order updates
        function startOrderTracking() {
            setInterval(() => {
                Object.values(activeOrders).forEach(order => {
                    if (order.status === 'out_for_delivery') {
                        // Simulate delivery partner location updates
                        const randomLat = order.deliveryPartner.location.lat + (Math.random() - 0.5) * 0.01;
                        const randomLng = order.deliveryPartner.location.lng + (Math.random() - 0.5) * 0.01;
                        order.deliveryPartner.location = { lat: randomLat, lng: randomLng };
                        
                        // Update estimated delivery time
                        const now = new Date();
                        const timeDiff = order.estimatedDelivery - now;
                        if (timeDiff > 0) {
                            const minutesLeft = Math.floor(timeDiff / 60000);
                            // Update UI with new time estimate
                        }
                    }
                });
            }, 30000); // Update every 30 seconds
        }
        
        // Request notification permission
        function requestNotificationPermission() {
            if ('Notification' in window && Notification.permission === 'default') {
                Notification.requestPermission().then(permission => {
                    if (permission === 'granted') {
                        showToast('Notifications enabled! 🔔');
                    }
                });
            }
        }
        
        // ===== ENHANCED FUNCTIONALITY =====
        
        // Initialize Business Logic Systems
        const supplyChainManager = new SupplyChainManager();
        const logisticsOptimizer = new LogisticsOptimizer();
        const complianceManager = new RegulatoryComplianceManager();
        const resourceOptimizer = new ResourceOptimizer();
        
        // Quick Actions Functions
        function showQuickActions() {
            const quickActions = document.getElementById('quick-actions');
            quickActions.classList.toggle('hidden');
            
            // Add click outside to close
            if (!quickActions.classList.contains('hidden')) {
                setTimeout(() => {
                    document.addEventListener('click', closeQuickActions);
                }, 100);
            }
        }
        
        function closeQuickActions(event) {
            const quickActions = document.getElementById('quick-actions');
            const fab = document.querySelector('.fab');
            
            if (!quickActions.contains(event.target) && !fab.contains(event.target)) {
                quickActions.classList.add('hidden');
                document.removeEventListener('click', closeQuickActions);
            }
        }
        
        function reorderLast() {
            const lastOrder = Object.values(activeOrders)[0];
            if (lastOrder) {
                // Add last order items to cart
                lastOrder.items.forEach(item => {
                    addToCart(item.name, item.price);
                });
                showToast(`${lastOrder.items.length} items added from your last order! 🔄`);
                showPage('cart');
            } else {
                showToast('No previous orders found');
            }
            document.getElementById('quick-actions').classList.add('hidden');
        }
        
        function emergencyMedicine() {
            showToast('🚨 Emergency medicine delivery activated! Connecting to nearest pharmacy...');
            setTimeout(() => {
                showPage('medicine');
                showToast('📞 Call 1800-EMERGENCY for immediate assistance');
            }, 1500);
            document.getElementById('quick-actions').classList.add('hidden');
        }
        
        function trackAllOrders() {
            const activeOrderCount = Object.keys(activeOrders).length;
            if (activeOrderCount > 0) {
                showToast(`📍 Tracking ${activeOrderCount} active orders`);
                showPage('orders');
            } else {
                showToast('No active orders to track');
            }
            document.getElementById('quick-actions').classList.add('hidden');
        }
        
        // Enhanced Real-time Tracking
        function updateRealTimeTracking() {
            Object.values(activeOrders).forEach(order => {
                if (order.status === 'out_for_delivery') {
                    // Simulate real-time location updates
                    const partner = order.deliveryPartner;
                    const randomMovement = {
                        lat: partner.location.lat + (Math.random() - 0.5) * 0.001,
                        lng: partner.location.lng + (Math.random() - 0.5) * 0.001
                    };
                    
                    partner.location = randomMovement;
                    
                    // Update ETA based on distance and traffic
                    const distance = calculateDistance(partner.location, { lat: 12.9141, lng: 77.6101 });
                    const trafficMultiplier = getTrafficMultiplier();
                    const newETA = Math.ceil((distance / 25) * 60 * trafficMultiplier); // minutes
                    
                    order.estimatedDelivery = new Date(Date.now() + newETA * 60000);
                    
                    // Update UI if tracking page is active
                    if (document.getElementById('tracking').classList.contains('active')) {
                        updateTrackingUI(order);
                    }
                }
            });
        }
        
        function getTrafficMultiplier() {
            const hour = new Date().getHours();
            // Peak hours have higher traffic
            if ((hour >= 8 && hour <= 10) || (hour >= 17 && hour <= 20)) {
                return 1.5;
            } else if (hour >= 12 && hour <= 14) {
                return 1.2;
            }
            return 1.0;
        }
        
        function updateTrackingUI(order) {
            // Update live stats
            const distance = calculateDistance(order.deliveryPartner.location, { lat: 12.9141, lng: 77.6101 });
            const eta = Math.ceil((order.estimatedDelivery - Date.now()) / 60000);
            
            // Update DOM elements if they exist
            const distanceEl = document.querySelector('[data-distance]');
            const etaEl = document.querySelector('[data-eta]');
            
            if (distanceEl) distanceEl.textContent = `${distance.toFixed(1)} km`;
            if (etaEl) etaEl.textContent = `${eta} min`;
        }
        
        // Advanced Search with AI-like suggestions
        function enhancedSearch(query) {
            const results = searchRestaurants(query);
            const suggestions = generateSmartSuggestions(query, results);
            
            return {
                results,
                suggestions,
                trending: getTrendingSearches(),
                personalizedRecommendations: getPersonalizedRecommendations()
            };
        }
        
        function generateSmartSuggestions(query, results) {
            const suggestions = [];
            
            // Add cuisine-based suggestions
            if (query.toLowerCase().includes('spicy')) {
                suggestions.push('Thai Garden', 'Biryani House', 'Chaat Bazaar');
            }
            
            if (query.toLowerCase().includes('healthy')) {
                suggestions.push('Green Bowl Co.', 'Dosa Corner', 'Fresh & Fit');
            }
            
            if (query.toLowerCase().includes('quick')) {
                suggestions.push('Burger Junction', 'Chaat Bazaar', 'Subway Fresh');
            }
            
            return suggestions.slice(0, 3);
        }
        
        function getTrendingSearches() {
            return ['Biryani', 'Pizza', 'Dosa', 'Burger', 'Thai Food'];
        }
        
        function getPersonalizedRecommendations() {
            // Based on user's order history and preferences
            return ['Mario\'s Pizza Palace', 'Biryani House', 'Thai Garden'];
        }
        
        // Advanced Inventory Management
        function checkAdvancedInventory(restaurantId, itemId, quantity) {
            const restaurant = restaurants[restaurantId];
            if (!restaurant || !restaurant.menu[itemId]) return { available: false, reason: 'Item not found' };
            
            const item = restaurant.menu[itemId];
            const currentStock = item.inStock;
            
            // Check basic availability
            if (currentStock < quantity) {
                return { 
                    available: false, 
                    reason: 'Insufficient stock',
                    availableQuantity: currentStock,
                    suggestedAlternatives: findAlternatives(restaurantId, itemId)
                };
            }
            
            // Check supply chain constraints
            const supplyChainStatus = supplyChainManager.optimizeInventory('food', itemId, [10, 15, 12, 18, 20]);
            
            if (currentStock <= supplyChainStatus.reorderLevel) {
                return {
                    available: true,
                    warning: 'Low stock - order soon!',
                    estimatedRestockTime: '2-3 hours'
                };
            }
            
            return { available: true };
        }
        
        function findAlternatives(restaurantId, itemId) {
            const restaurant = restaurants[restaurantId];
            const targetItem = restaurant.menu[itemId];
            const alternatives = [];
            
            Object.entries(restaurant.menu).forEach(([id, item]) => {
                if (id !== itemId && 
                    item.category === targetItem.category && 
                    item.inStock > 0 &&
                    Math.abs(item.price - targetItem.price) <= 100) {
                    alternatives.push(item);
                }
            });
            
            return alternatives.slice(0, 3);
        }
        
        // Dynamic Pricing with Machine Learning Simulation
        function advancedDynamicPricing(basePrice, itemId, restaurantId) {
            let multiplier = 1;
            
            // Demand-based pricing
            const demandLevel = calculateDemandLevel(itemId, restaurantId);
            multiplier += demandLevel * 0.1;
            
            // Time-based pricing
            const timeMultiplier = getTimeBasedMultiplier();
            multiplier += timeMultiplier;
            
            // Weather impact
            const weatherMultiplier = getWeatherMultiplier();
            multiplier += weatherMultiplier;
            
            // Competition analysis
            const competitionMultiplier = getCompetitionMultiplier(itemId);
            multiplier += competitionMultiplier;
            
            // User-specific pricing (loyalty, location, etc.)
            const userMultiplier = getUserSpecificMultiplier();
            multiplier += userMultiplier;
            
            const finalPrice = Math.round(basePrice * Math.max(0.8, Math.min(1.5, multiplier)));
            
            return {
                originalPrice: basePrice,
                finalPrice: finalPrice,
                discount: basePrice > finalPrice ? basePrice - finalPrice : 0,
                surge: finalPrice > basePrice ? finalPrice - basePrice : 0,
                factors: {
                    demand: demandLevel,
                    time: timeMultiplier,
                    weather: weatherMultiplier,
                    competition: competitionMultiplier,
                    user: userMultiplier
                }
            };
        }
        
        function calculateDemandLevel(itemId, restaurantId) {
            // Simulate demand calculation based on recent orders
            const recentOrders = Math.random() * 100;
            if (recentOrders > 80) return 0.3; // High demand
            if (recentOrders > 50) return 0.1; // Medium demand
            return -0.05; // Low demand discount
        }
        
        function getTimeBasedMultiplier() {
            const hour = new Date().getHours();
            if ((hour >= 12 && hour <= 14) || (hour >= 19 && hour <= 21)) {
                return 0.15; // Peak hours
            }
            if (hour >= 22 || hour <= 6) {
                return -0.1; // Off-peak discount
            }
            return 0;
        }
        
        function getWeatherMultiplier() {
            // Simulate weather API response
            const weatherConditions = ['sunny', 'rainy', 'stormy'];
            const currentWeather = weatherConditions[Math.floor(Math.random() * weatherConditions.length)];
            
            switch (currentWeather) {
                case 'rainy': return 0.2;
                case 'stormy': return 0.35;
                default: return 0;
            }
        }
        
        function getCompetitionMultiplier(itemId) {
            // Simulate competitor price analysis
            const competitorPrices = [250, 280, 320, 290, 310];
            const avgCompetitorPrice = competitorPrices.reduce((a, b) => a + b) / competitorPrices.length;
            
            // If our price is significantly lower, we can increase it slightly
            return Math.random() * 0.05 - 0.025; // Random small adjustment
        }
        
        function getUserSpecificMultiplier() {
            if (currentUser.membershipLevel === 'Gold') return -0.05; // Loyalty discount
            if (currentUser.points > 5000) return -0.03; // High points discount
            if (currentUser.riskProfile === 'HIGH') return 0.1; // Risk surcharge
            return 0;
        }
        
        // Advanced Analytics and Business Intelligence
        function generateBusinessInsights() {
            const insights = {
                revenue: calculateRevenueMetrics(),
                customerBehavior: analyzeCustomerBehavior(),
                operationalEfficiency: calculateOperationalEfficiency(),
                marketTrends: identifyMarketTrends(),
                recommendations: generateBusinessRecommendations()
            };
            
            return insights;
        }
        
        function calculateRevenueMetrics() {
            return {
                dailyRevenue: 1850000, // ₹18.5 Lakhs
                monthlyGrowth: 0.15,
                categoryBreakdown: {
                    food: 0.75,
                    medicine: 0.15,
                    gifts: 0.10
                },
                profitMargin: 0.12,
                averageOrderValue: 450
            };
        }
        
        function analyzeCustomerBehavior() {
            return {
                averageOrderFrequency: 2.3, // orders per week
                peakOrderingHours: [12, 13, 19, 20],
                customerLifetimeValue: 15000,
                churnRate: 0.08,
                satisfactionScore: 4.6
            };
        }
        
        function calculateOperationalEfficiency() {
            return {
                averageDeliveryTime: 28, // minutes
                orderFulfillmentRate: 0.96,
                deliveryPartnerUtilization: 0.85,
                inventoryTurnover: 12, // times per year
                customerSupportResponseTime: 45 // seconds
            };
        }
        
        // Initialize app with enhanced features
        document.addEventListener('DOMContentLoaded', function() {
            updateCartUI();
            startOrderTracking();
            requestNotificationPermission();
            
            // Initialize business logic systems
            initializeBusinessSystems();
            
            // Start real-time updates
            setInterval(updateRealTimeTracking, 10000); // Update every 10 seconds
            
            // Set session ID for analytics
            if (!sessionStorage.getItem('sessionId')) {
                sessionStorage.setItem('sessionId', 'session_' + Date.now());
            }
            
            // Track app launch with enhanced analytics
            trackEvent('app_launched', {
                userAgent: navigator.userAgent,
                screenSize: `${screen.width}x${screen.height}`,
                timestamp: new Date().toISOString(),
                userTier: currentUser.membershipLevel,
                location: 'Koramangala, Bangalore'
            });
            
            // Initialize compliance monitoring
            startComplianceMonitoring();
            
            // Initialize resource optimization
            startResourceOptimization();
        });
        
        function initializeBusinessSystems() {
            // Initialize supply chain monitoring
            console.log('🏭 Supply Chain Management System: Online');
            
            // Initialize logistics optimization
            console.log('🚚 Logistics Optimization System: Online');
            
            // Initialize compliance monitoring
            console.log('📋 Regulatory Compliance System: Online');
            
            // Initialize resource optimization
            console.log('⚡ Resource Optimization System: Online');
            
            showToast('🚀 All business systems initialized successfully!');
        }
        
        function startComplianceMonitoring() {
            // Monitor compliance status every hour
            setInterval(() => {
                const foodCompliance = complianceManager.validateCompliance('food', 'delivery');
                const medicineCompliance = complianceManager.validateCompliance('medicine', 'delivery');
                const giftCompliance = complianceManager.validateCompliance('gifts', 'delivery');
                
                if (!foodCompliance.isCompliant || !medicineCompliance.isCompliant || !giftCompliance.isCompliant) {
                    console.warn('⚠️ Compliance issues detected');
                }
            }, 3600000); // Every hour
        }
        
        function startResourceOptimization() {
            // Optimize resources every 30 minutes
            setInterval(() => {
                const currentDemand = {
                    orders: Math.floor(Math.random() * 1000) + 500,
                    category: 'food'
                };
                
                const optimization = resourceOptimizer.optimizeResourceAllocation(currentDemand, 'food');
                console.log('📊 Resource optimization completed:', optimization.efficiency);
            }, 1800000); // Every 30 minutes
        }
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9709cf04e21adccb',t:'MTc1NTQ0MDM5MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
