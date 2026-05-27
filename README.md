<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Ordering Application - HCI Prototype</title>
    <style>
      
        :root {
            --primary-bg: #FFFFFF;
            --secondary-bg: #F9F9F9;
            --text-main: #2D2D2D;
            --text-muted: #7C7C7C;
            --accent: #FF5A36; 
            --border-color: #E0E0E0;
            --error-color: #D32F2F;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #E2E8F0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        
        .phone-container {
            width: 375px;
            height: 700px;
            background-color: var(--primary-bg);
            border-radius: 32px;
            box-shadow: 0 16px 32px rgba(0,0,0,0.15);
            border: 8px solid #1A1A1A;
            overflow: hidden;
            position: relative;
            display: flex;
            flex-direction: column;
        }

        
        .app-header {
            background-color: var(--primary-bg);
            padding: 16px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .app-title {
            font-size: 16px;
            font-weight: bold;
            color: var(--accent);
        }

        .screen {
            display: none; 
            flex-direction: column;
            height: 100%;
            overflow-y: auto;
            padding: 16px;
            background-color: var(--secondary-bg);
        }

        .screen.active {
            display: flex;
        }

        
        .btn-primary {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            min-height: 48px; 
            transition: background 0.2s;
        }

        .btn-primary:hover {
            background-color: #E04826;
        }

        .form-group {
            margin-bottom: 16px;
        }

        .form-group label {
            display: block;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--text-main);
        }

        .form-control {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            font-size: 14px;
            background-color: white;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--accent);
        }

        
        #screen-login {
            justify-content: center;
            background-color: var(--primary-bg);
        }
        .logo-area {
            text-align: center;
            margin-bottom: 32px;
        }
        .logo-area h1 {
            color: var(--accent);
            font-size: 26px;
            margin-bottom: 4px;
        }
        .error-message {
            color: var(--error-color);
            font-size: 12px;
            margin-top: 4px;
            display: none;
        }

        /* --- SCREEN 2: HOME & MENU --- */
        .search-bar {
            background-color: white;
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 10px 16px;
            margin-bottom: 16px;
            font-size: 14px;
            color: var(--text-muted);
        }
        .section-title {
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 12px;
            color: var(--text-main);
        }
        .categories {
            display: flex;
            gap: 12px;
            overflow-x: auto;
            padding-bottom: 12px;
            margin-bottom: 16px;
        }
        .category-pill {
            background-color: white;
            padding: 8px 16px;
            border-radius: 16px;
            white-space: nowrap;
            font-size: 13px;
            border: 1px solid var(--border-color);
            cursor: pointer;
        }
        .category-pill.active {
            background-color: var(--accent);
            color: white;
            border-color: var(--accent);
        }
        .food-card {
            background-color: white;
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 12px;
            display: flex;
            gap: 12px;
            border: 1px solid var(--border-color);
            cursor: pointer;
        }
        .food-img {
            width: 80px;
            height: 80px;
            background-color: #E2E8F0;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }
        .food-info {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        .food-name {
            font-weight: 600;
            font-size: 15px;
            color: var(--text-main);
        }
        .food-meta {
            font-size: 12px;
            color: var(--text-muted);
            margin: 4px 0;
        }
        .food-price {
            font-weight: bold;
            color: var(--accent);
        }

        /* --- SCREEN 3: FOOD DETAIL CUSTOMIZATION --- */
        .detail-hero {
            height: 160px;
            background-color: #FFEBE7;
            margin: -16px -16px 16px -16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 64px;
        }
        .radio-group, .checkbox-group {
            background: white;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 16px;
            border: 1px solid var(--border-color);
        }
        .option-row {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid var(--secondary-bg);
        }
        .option-row:last-child { border-bottom: none; }
        
        /* --- SCREEN 4: CHECKOUT FORM --- */
        .cart-summary {
            background: white;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 16px;
            border: 1px solid var(--border-color);
        }
        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 14px;
        }
        .summary-total {
            border-top: 1px dashed var(--border-color);
            padding-top: 8px;
            font-weight: bold;
            font-size: 16px;
            color: var(--text-main);
        }

        /* --- SCREEN 5: ORDER TRACKER (Feedback & Status) --- */
        .tracker-box {
            background: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            border: 1px solid var(--border-color);
        }
        .status-steps {
            margin: 24px 0;
            text-align: left;
            padding-left: 20px;
        }
        .step {
            position: relative;
            padding-bottom: 24px;
            padding-left: 20px;
            color: var(--text-muted);
            font-size: 14px;
        }
        .step::before {
            content: '';
            position: absolute;
            left: -4px;
            top: 4px;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: var(--border-color);
        }
        .step::after {
            content: '';
            position: absolute;
            left: 0;
            top: 14px;
            width: 2px;
            height: calc(100% - 10px);
            background: var(--border-color);
        }
        .step:last-child::after { display: none; }
        .step.done { color: var(--text-main); font-weight: 600; }
        .step.done::before { background: #4CAF50; }
        .step.active { color: var(--accent); font-weight: bold; }
        .step.active::before { background: var(--accent); }

        /* --- FIXED BOTTOM NAVIGATION --- */
        .bottom-nav {
            background-color: var(--primary-bg);
            border-top: 1px solid var(--border-color);
            height: 60px;
            display: flex;
            justify-content: space-around;
            align-items: center;
        }
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            font-size: 11px;
            color: var(--text-muted);
            cursor: pointer;
            background: none;
            border: none;
        }
        .nav-item.active {
            color: var(--accent);
        }
        .nav-icon {
            font-size: 20px;
            margin-bottom: 2px;
        }
    </style>
</head>
<body>

    <div class="phone-container">
        
        <!-- HEADER COMPONENT (Visibility of System Status / Navigation Help) -->
        <div id="app-header-bar" class="app-header" style="display:none;">
            <button onclick="goBack()" style="background:none; border:none; font-size:18px; cursor:pointer; color:var(--text-main);">←</button>
            <div class="app-title" id="header-title">Food Ordering Application</div>
            <div style="font-size: 18px; cursor: pointer;" onclick="navigateTo('screen-cart')">🛒</div>
        </div>

        <!-- ==================== SCREEN 1: LOGIN ==================== -->
        <div id="screen-login" class="screen active">
            <div class="logo-area">
                <h1>Food Ordering Application</h1>
                <p style="color: var(--text-muted); font-size: 14px;">User-Centered HCI Prototype</p>
            </div>
            <div class="form-group">
                <label for="login-email">Email Address</label>
                <input type="email" id="login-email" class="form-control" placeholder="student@university.edu">
                <div id="email-error" class="error-message">Error: Please enter a valid email address.</div>
            </div>
            <div class="form-group">
                <label for="login-pass">Password</label>
                <input type="password" id="login-pass" class="form-control" placeholder="••••••••">
            </div>
            <button class="btn-primary" onclick="handleLogin()">Log In</button>
        </div>

        <!-- ==================== SCREEN 2: HOME / MENU ==================== -->
        <div id="screen-home" class="screen">
            <div class="search-bar">🔍 Search for dishes or cuisines...</div>
            
            <div class="categories">
                <div class="category-pill active">All Items</div>
                <div class="category-pill">Burgers</div>
                <div class="category-pill">Pizza</div>
                <div class="category-pill">Desserts</div>
            </div>

            <div class="section-title">Popular Near You</div>
            
            <!-- Food Card 1 -->
            <div class="food-card" onclick="openFoodItem('Classic Cheeseburger', 'Php 149.00', '🍔')">
                <div class="food-img">🍔</div>
                <div class="food-info">
                    <div class="food-name">Classic Cheeseburger</div>
                    <div class="food-meta">⭐ 4.8 | 15-25 mins</div>
                    <div class="food-price">Php 149.00</div>
                </div>
            </div>

            <!-- Food Card 2 -->
            <div class="food-card" onclick="openFoodItem('Pepperoni Feast Pizza', 'Php 349.00', '🍕')">
                <div class="food-img">🍕</div>
                <div class="food-info">
                    <div class="food-name">Pepperoni Feast Pizza</div>
                    <div class="food-meta">⭐ 4.9 | 25-35 mins</div>
                    <div class="food-price">Php 349.00</div>
                </div>
            </div>
        </div>

        <!-- ==================== SCREEN 3: FOOD CUSTOMIZATION ==================== -->
        <div id="screen-detail" class="screen">
            <div class="detail-hero" id="detail-emoji">🍔</div>
            <h2 id="detail-title" class="section-title" style="font-size: 20px; margin-bottom: 4px;">Food Item Name</h2>
            <p id="detail-price" style="color: var(--accent); font-weight: bold; font-size: 18px; margin-bottom: 16px;">Php 0.00</p>
            
            <!-- Error Prevention System: Using explicitly safe Radio Inputs -->
            <div class="section-title">Select Size (Choose One)</div>
            <div class="radio-group">
                <div class="option-row">
                    <label><input type="radio" name="size" checked> Regular</label>
                    <span>+ Php 0.00</span>
                </div>
                <div class="option-row">
                    <label><input type="radio" name="size"> Large</label>
                    <span>+ Php 49.00</span>
                </div>
            </div>

            <div class="section-title">Add-ons</div>
            <div class="checkbox-group">
                <div class="option-row">
                    <label><input type="checkbox"> Extra Cheese</label>
                    <span>+ Php 20.00</span>
                </div>
                <div class="option-row">
                    <label><input type="checkbox"> Special Sauce</label>
                    <span>+ Php 15.00</span>
                </div>
            </div>

            <button class="btn-primary" style="margin-top: auto;" onclick="addToCart()">Add to Basket</button>
        </div>

        <!-- ==================== SCREEN 4: SHOPPING CART & CHECKOUT ==================== -->
        <div id="screen-cart" class="screen">
            <div class="section-title">Your Items</div>
            <div class="cart-summary" id="cart-item-list">
                <!-- Injected dynamically via script -->
            </div>

            <div class="section-title">Delivery Details</div>
            <div class="form-group">
                <label for="address">Delivery Address</label>
                <input type="text" id="address" class="form-control" value="Room 302, Building A, Tech Campus">
            </div>

            <div class="section-title">Payment Method</div>
            <div class="radio-group">
                <div class="option-row"><label><input type="radio" name="payment" checked> Cash on Delivery</label></div>
                <div class="option-row"><label><input type="radio" name="payment"> GCash / Digital Wallet</label></div>
            </div>

            <div class="cart-summary">
                <div class="summary-row"><span>Subtotal</span><span id="summary-subtotal">Php 0.00</span></div>
                <div class="summary-row"><span>Delivery Fee</span><span>Php 49.00</span></div>
                <div class="summary-row summary-total"><span>Total</span><span id="summary-total">Php 0.00</span></div>
            </div>

            <button class="btn-primary" onclick="placeOrder()">Place Order</button>
        </div>

        <!-- ==================== SCREEN 5: REAL-TIME TRACKER ==================== -->
        <div id="screen-tracker" class="screen">
            <div class="tracker-box">
                <div style="font-size: 48px; margin-bottom: 8px;">🛵</div>
                <h3 style="color: var(--text-main);">Your order is on the way!</h3>
                <p style="color: var(--text-muted); font-size: 13px; margin-top: 4px;">Estimated Arrival: 20 mins</p>
            </div>

            <!-- Visual Feedback: Informing system state clearly to user -->
            <div class="status-steps">
                <div class="step done">Order Confirmed (10:24 PM)</div>
                <div class="step done">Food is being prepared</div>
                <div class="step active">Driver is heading to your location</div>
                <div class="step">Arrived / Order Completed</div>
            </div>

            <button class="btn-primary" style="margin-top:auto; background-color: var(--text-main);" onclick="resetToHome()">Order Received & Close</button>
        </div>

        <!-- FIXED NAVIGATION BOTTOM BAR (Learnability & Efficiency Principle) -->
        <div id="app-bottom-nav" class="bottom-nav" style="display:none;">
            <button class="nav-item active" id="nav-home" onclick="navigateTo('screen-home')">
                <span class="nav-icon">🏠</span>
                <span>Home</span>
            </button>
            <button class="nav-item" id="nav-cart" onclick="navigateTo('screen-cart')">
                <span class="nav-icon">🛒</span>
                <span>Cart</span>
            </button>
            <button class="nav-item" id="nav-tracker" onclick="navigateTo('screen-tracker')">
                <span class="nav-icon">📍</span>
                <span>Track</span>
            </button>
        </div>

    </div>

    <!-- ==================== INTERACTIVE JAVASCRIPT PROTOTYPE ENGINE ==================== -->
    <script>
        // Prototype State System
        let historyStack = [];
        let currentCartItem = null;

        // Validation Engine (Error Prevention / System Feedback)
        function handleLogin() {
            const emailInput = document.getElementById('login-email').value;
            const errorText = document.getElementById('email-error');
            
            if (!emailInput.includes('@') || emailInput.length < 5) {
                errorText.style.display = 'block'; // Direct visual error mapping
                return;
            }
            
            errorText.style.display = 'none';
            // Successful Transition
            document.getElementById('app-header-bar').style.display = 'flex';
            document.getElementById('app-bottom-nav').style.display = 'flex';
            navigateTo('screen-home');
        }

        // Context Router 
        function navigateTo(screenId) {
            // Unset active class everywhere
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            
            // Set targets active
            const activeScreen = document.getElementById(screenId);
            activeScreen.classList.add('active');
            activeScreen.scrollTop = 0;

            // Map Header Titles dynamically for user orientation context
            const titles = {
                'screen-home': 'Application Menu',
                'screen-detail': 'Customize Order',
                'screen-cart': 'Checkout Summary',
                'screen-tracker': 'Live Tracking Status'
            };
            if(titles[screenId]) {
                document.getElementById('header-title').innerText = titles[screenId];
            } else {
                document.getElementById('header-title').innerText = 'Food Ordering Application';
            }

            // Highlight Bottom Bar Links matching screens
            if (screenId === 'screen-home') document.getElementById('nav-home').classList.add('active');
            if (screenId === 'screen-cart') document.getElementById('nav-cart').classList.add('active');
            if (screenId === 'screen-tracker') document.getElementById('nav-tracker').classList.add('active');

            // Track back button states smoothly
            if(historyStack[historyStack.length - 1] !== screenId) {
                historyStack.push(screenId);
            }
        }

        function goBack() {
            if (historyStack.length > 1) {
                historyStack.pop(); // Remove current screen view state
                const previousScreen = historyStack[historyStack.length - 1];
                navigateTo(previousScreen);
            }
        }

        // Functional Dynamic Actions
        function openFoodItem(name, price, emoji) {
            currentCartItem = { name, price, emoji };
            document.getElementById('detail-title').innerText = name;
            document.getElementById('detail-price').innerText = price;
            document.getElementById('detail-emoji').innerText = emoji;
            navigateTo('screen-detail');
        }

        function addToCart() {
            if(!currentCartItem) return;
            
            // Build checkout state elements directly using variables
            const rawPrice = parseInt(currentCartItem.price.replace(/[^0-9]/g, ''));
            
            document.getElementById('cart-item-list').innerHTML = `
                <div class="summary-row" style="font-weight: 600;">
                    <span>${currentCartItem.emoji} ${currentCartItem.name} (x1)</span>
                    <span>Php ${rawPrice.toFixed(2)}</span>
                </div>
            `;
            
            document.getElementById('summary-subtotal').innerText = `Php ${rawPrice.toFixed(2)}`;
            document.getElementById('summary-total').innerText = `Php ${(rawPrice + 49).toFixed(2)}`;
            
            navigateTo('screen-cart');
        }

        function placeOrder() {
            // Jump directly into the real-time feedback tracker loop
            navigateTo('screen-tracker');
        }

        function resetToHome() {
            historyStack = [];
            currentCartItem = null;
            navigateTo('screen-home');
        }
    </script>
</body>
</html>
