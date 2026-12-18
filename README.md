
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Glowify - Beauty & Cosmetics Store</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #fff8fa;
    color: #333;
}

header {
    background: #fff;
    padding: 18px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 12px #00000012;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    color: #d63384;
    font-size: 28px;
    font-weight: bold;
}

nav a {
    text-decoration: none;
    color: #444;
    margin: 0 12px;
    font-weight: bold;
}

nav a:hover {
    color: #d63384;
}

.header-actions {
    display: flex;
    gap: 12px;
}

.header-actions button {
    background: #d63384;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 20px;
    cursor: pointer;
}

.hero {
    min-height: 390px;
    padding: 70px 8%;
    display: flex;
    align-items: center;
    background: linear-gradient(110deg, #fce4ec, #fff0f5);
}

.hero-content {
    max-width: 550px;
}

.hero h1 {
    font-size: 48px;
    color: #9c2860;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    line-height: 1.6;
    margin-bottom: 25px;
}

.primary-btn {
    background: #d63384;
    color: white;
    border: none;
    padding: 13px 25px;
    border-radius: 25px;
    cursor: pointer;
    font-size: 16px;
}

.section {
    padding: 45px 6%;
}

.section h2 {
    text-align: center;
    color: #9c2860;
    font-size: 30px;
    margin-bottom: 25px;
}

.categories {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 18px;
}

.category {
    background: white;
    padding: 25px 10px;
    border-radius: 15px;
    text-align: center;
    cursor: pointer;
    box-shadow: 0 3px 12px #0000000c;
    transition: 0.3s;
}

.category:hover {
    transform: translateY(-5px);
    background: #fce4ec;
}

.category span {
    font-size: 35px;
    display: block;
    margin-bottom: 10px;
}

.toolbar {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.toolbar input,
.toolbar select {
    padding: 12px;
    border: 1px solid #e5b7ca;
    border-radius: 8px;
    background: white;
    min-width: 180px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.product {
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 3px 15px #00000012;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-5px);
}

.product img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    background: #fce4ec;
}

.product-info {
    padding: 16px;
}

.product-info h3 {
    margin-bottom: 8px;
}

.price {
    color: #d63384;
    font-size: 19px;
    font-weight: bold;
    margin: 10px 0;
}

.old-price {
    color: #999;
    text-decoration: line-through;
    font-size: 14px;
    margin-left: 5px;
}

.rating {
    color: #e6a000;
    margin-bottom: 12px;
}

.product-buttons {
    display: flex;
    gap: 8px;
}

.add-btn,
.wish-btn {
    padding: 10px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

.add-btn {
    background: #d63384;
    color: white;
    flex: 1;
}

.wish-btn {
    background: #fce4ec;
    color: #d63384;
    font-size: 18px;
}

.add-btn:hover,
.primary-btn:hover {
    background: #a92365;
}

.offer {
    text-align: center;
    background: #fce4ec;
    padding: 35px 15px;
    color: #9c2860;
}

.offer h2 {
    margin-bottom: 10px;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
    text-align: center;
}

.feature {
    background: white;
    padding: 25px;
    border-radius: 12px;
}

.feature span {
    font-size: 30px;
}

footer {
    background: #492437;
    color: white;
    text-align: center;
    padding: 30px 15px;
    line-height: 2;
}

.cart-panel {
    position: fixed;
    right: -420px;
    top: 0;
    width: 380px;
    max-width: 100%;
    height: 100%;
    background: white;
    z-index: 200;
    padding: 22px;
    box-shadow: -5px 0 20px #00000020;
    transition: 0.3s;
    overflow-y: auto;
}

.cart-panel.active {
    right: 0;
}

.cart-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 20px;
}

.close-btn {
    border: none;
    background: none;
    font-size: 25px;
    cursor: pointer;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #eee;
    padding: 12px 0;
    gap: 10px;
}

.cart-item button {
    padding: 5px 9px;
    border: none;
    background: #fce4ec;
    cursor: pointer;
    border-radius: 5px;
}

.cart-total {
    font-size: 20px;
    font-weight: bold;
    margin: 20px 0;
}

.checkout-btn {
    width: 100%;
    padding: 13px;
    background: #d63384;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
}

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #0008;
    z-index: 300;
    justify-content: center;
    align-items: center;
    padding: 15px;
}

.modal-content {
    background: white;
    padding: 25px;
    border-radius: 15px;
    width: 420px;
    max-width: 100%;
}

.modal-content h2 {
    color: #9c2860;
    margin-bottom: 15px;
}

.modal-content input,
.modal-content select,
.modal-content textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    border: 1px solid #ddd;
    border-radius: 7px;
}

.modal-content button {
    margin-top: 10px;
}

@media(max-width: 700px) {
    header {
        flex-wrap: wrap;
        gap: 15px;
    }

    nav {
        width: 100%;
        text-align: center;
    }

    nav a {
        margin: 5px;
        display: inline-block;
    }

    .hero h1 {
        font-size: 35px;
    }

    .toolbar input,
    .toolbar select {
        width: 100%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">✨ Glowify</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#categories">Categories</a>
        <a href="#products">Shop</a>
        <a href="#services">Services</a>
    </nav>

    <div class="header-actions">
        <button onclick="showWishlist()">♡ Wishlist</button>
        <button onclick="openCart()">🛒 Cart (<span id="cart-count">0</span>)</button>
    </div>
</header>

<section class="hero" id="home">
    <div class="hero-content">
        <h1>Discover Your Natural Glow ✨</h1>
        <p>Explore beauty, skincare and makeup products. Find your favourites and enjoy shopping with Glowify.</p>
        <button class="primary-btn" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">
            Shop Now →
        </button>
    </div>
</section>

<section class="section" id="categories">
    <h2>Shop By Category</h2>

    <div class="categories">
        <div class="category" onclick="filterCategory('Skincare')">
            <span>🧴</span>
            <h3>Skincare</h3>
        </div>

        <div class="category" onclick="filterCategory('Makeup')">
            <span>💄</span>
            <h3>Makeup</h3>
        </div>

        <div class="category" onclick="filterCategory('Haircare')">
            <span>🧖‍♀️</span>
            <h3>Haircare</h3>
        </div>

        <div class="category" onclick="filterCategory('Fragrance')">
            <span>🌸</span>
            <h3>Fragrance</h3>
        </div>

        <div class="category" onclick="filterCategory('Accessories')">
            <span>🪞</span>
            <h3>Beauty Tools</h3>
        </div>
    </div>
</section>

<div class="offer">
    <h2>💖 Special Beauty Sale!</h2>
    <p>Discover selected beauty favourites at special prices.</p>
</div>

<section class="section" id="products">
    <h2>Our Beauty Collection</h2>

    <div class="toolbar">
        <input type="text" id="search" placeholder="🔍 Search products..." oninput="displayProducts()">

        <select id="category-filter" onchange="displayProducts()">
            <option value="All">All Categories</option>
            <option value="Skincare">Skincare</option>
            <option value="Makeup">Makeup</option>
            <option value="Haircare">Haircare</option>
            <option value="Fragrance">Fragrance</option>
            <option value="Accessories">Beauty Tools</option>
        </select>

        <select id="sort" onchange="displayProducts()">
            <option value="default">Sort By</option>
            <option value="low">Price: Low to High</option>
            <option value="high">Price: High to Low</option>
            <option value="rating">Top Rated</option>
        </select>
    </div>

    <div class="products" id="product-list"></div>
</section>

<section class="section" id="services">
    <h2>Why Shop With Glowify?</h2>

    <div class="features">
        <div class="feature">
            <span>🚚</span>
            <h3>Fast Delivery</h3>
            <p>Convenient doorstep delivery.</p>
        </div>

        <div class="feature">
            <span>🔒</span>
            <h3>Secure Shopping</h3>
            <p>Safe shopping experience.</p>
        </div>

        <div class="feature">
            <span>↩️</span>
            <h3>Easy Returns</h3>
            <p>Return support according to store policy.</p>
        </div>

        <div class="feature">
            <span>💬</span>
            <h3>Customer Support</h3>
            <p>We're here to help you.</p>
        </div>
    </div>
</section>

<footer>
    <h2>✨ Glowify Beauty Store</h2>
    <p>Beauty begins with confidence.</p>
    <p>Contact: support@glowify.example</p>
    <p>© 2026 Glowify. Demo shopping website.</p>
</footer>

<div class="cart-panel" id="cart-panel">
    <div class="cart-header">
        <h2>🛒 Your Cart</h2>
        <button class="close-btn" onclick="closeCart()">×</button>
    </div>

    <div id="cart-items"></div>
    <div class="cart-total" id="cart-total">Total: ₹0</div>
    <button class="checkout-btn" onclick="checkout()">Proceed to Checkout</button>
</div>

<div class="modal" id="checkout-modal">
    <div class="modal-content">
        <h2>Checkout 🛍️</h2>

        <form id="checkout-form">
            <input type="text" id="customer-name" placeholder="Full Name" required>
            <input type="email" id="customer-email" placeholder="Email Address" required>
            <input type="tel" id="customer-phone" placeholder="Phone Number" required>
            <textarea id="customer-address" placeholder="Delivery Address" required></textarea>

            <select id="payment-method" required>
                <option value="">Select Payment Method</option>
                <option value="Cash on Delivery">Cash on Delivery</option>
                <option value="UPI">UPI</option>
                <option value="Card">Credit / Debit Card</option>
            </select>

            <button type="submit" class="checkout-btn">Place Demo Order</button>
            <button type="button" class="checkout-btn" style="background:#777" onclick="closeCheckout()">Cancel</button>
        </form>
    </div>
</div>

<script type="application/json" id="product-data">
[
    {
        "id": 1,
        "name": "Vitamin C Face Serum",
        "category": "Skincare",
        "price": 499,
        "oldPrice": 699,
        "rating": 4.8,
        "image": "https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500"
    },
    {
        "id": 2,
        "name": "Hydrating Face Cream",
        "category": "Skincare",
        "price": 399,
        "oldPrice": 549,
        "rating": 4.5,
        "image": "https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?w=500"
    },
    {
        "id": 3,
        "name": "Matte Liquid Lipstick",
        "category": "Makeup",
        "price": 299,
        "oldPrice": 399,
        "rating": 4.7,
        "image": "https://images.unsplash.com/photo-1586495777744-4413f21062fa?w=500"
    },
    {
        "id": 4,
        "name": "Rose Face Toner",
        "category": "Skincare",
        "price": 349,
        "oldPrice": 449,
        "rating": 4.4,
        "image": "https://images.unsplash.com/photo-1571781926291-c477ebfd024b?w=500"
    },
    {
        "id": 5,
        "name": "Luxury Perfume",
        "category": "Fragrance",
        "price": 899,
        "oldPrice": 1199,
        "rating": 4.9,
        "image": "https://images.unsplash.com/photo-1541643600914-78b084683601?w=500"
    },
    {
        "id": 6,
        "name": "Hair Repair Shampoo",
        "category": "Haircare",
        "price": 279,
        "oldPrice": 349,
        "rating": 4.3,
        "image": "https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500"
    },
    {
        "id": 7,
        "name": "Makeup Brush Set",
        "category": "Accessories",
        "price": 599,
        "oldPrice": 799,
        "rating": 4.6,
        "image": "https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500"
    },
    {
        "id": 8,
        "name": "Glow Highlighter",
        "category": "Makeup",
        "price": 449,
        "oldPrice": 599,
        "rating": 4.8,
        "image": "https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500"
    }
]
</script>

<script>
const products = JSON.parse(
    document.getElementById("product-data").textContent
);

let cart = JSON.parse(localStorage.getItem("glowify-cart")) || [];
let wishlist = JSON.parse(localStorage.getItem("glowify-wishlist")) || [];

function saveData() {
    localStorage.setItem("glowify-cart", JSON.stringify(cart));
    localStorage.setItem("glowify-wishlist", JSON.stringify(wishlist));
}

function displayProducts() {
    const search = document.getElementById("search").value.toLowerCase();
    const category = document.getElementById("category-filter").value;
    const sort = document.getElementById("sort").value;

    let filtered = products.filter(product => {
        return product.name.toLowerCase().includes(search) &&
            (category === "All" || product.category === category);
    });

    if (sort === "low") filtered.sort((a, b) => a.price - b.price);
    if (sort === "high") filtered.sort((a, b) => b.price - a.price);
    if (sort === "rating") filtered.sort((a, b) => b.rating - a.rating);

    const list = document.getElementById("product-list");

    if (filtered.length === 0) {
        list.innerHTML = "<p>No products found.</p>";
        return;
    }

    list.innerHTML = filtered.map(product => `
        <div class="product">
            <img src="${product.image}" alt="${product.name}"
                 onerror="this.src='https://placehold.co/500x500/fce4ec/9c2860?text=Beauty+Product'">

            <div class="product-info">
                <h3>${product.name}</h3>
                <p>${product.category}</p>
                <div class="rating">⭐ ${product.rating} / 5</div>

                <div class="price">
                    ₹${product.price}
                    <span class="old-price">₹${product.oldPrice}</span>
                </div>

                <div class="product-buttons">
                    <button class="add-btn" onclick="addToCart(${product.id})">
                        Add to Cart
                    </button>

                    <button class="wish-btn" onclick="toggleWishlist(${product.id})">
                        ${wishlist.includes(product.id) ? "❤️" : "♡"}
                    </button>
                </div>
            </div>
        </div>
    `).join("");
}

function filterCategory(category) {
    document.getElementById("category-filter").value = category;
    document.getElementById("products").scrollIntoView({behavior:"smooth"});
    displayProducts();
}

function addToCart(id) {
    const item = cart.find(product => product.id === id);

    if (item) {
        item.quantity++;
    } else {
        cart.push({id, quantity: 1});
    }

    saveData();
    updateCart();
    alert("Product added to cart! 💖");
}

function updateCart() {
    const count = cart.reduce((sum, item) => sum + item.quantity, 0);
    document.getElementById("cart-count").textContent = count;

    const container = document.getElementById("cart-items");

    if (cart.length === 0) {
        container.innerHTML = "<p>Your cart is empty.</p>";
    } else {
        container.innerHTML = cart.map(item => {
            const product = products.find(p => p.id === item.id);

            return `
                <div class="cart-item">
                    <div>
                        <strong>${product.name}</strong>
                        <p>₹${product.price} × ${item.quantity}</p>
                    </div>

                    <div>
                        <button onclick="changeQuantity(${item.id}, -1)">−</button>
                        <button onclick="changeQuantity(${item.id}, 1)">+</button>
                        <button onclick="removeFromCart(${item.id})">🗑️</button>
                    </div>
                </div>
            `;
        }).join("");
    }

    const total = cart.reduce((sum, item) => {
        const product = products.find(p => p.id === item.id);
        return sum + product.price * item.quantity;
    }, 0);

    document.getElementById("cart-total").textContent =
        "Total: ₹" + total;

    saveData();
}

function changeQuantity(id, amount) {
    const item = cart.find(product => product.id === id);

    if (!item) return;

    item.quantity += amount;

    if (item.quantity <= 0) {
        cart = cart.filter(product => product.id !== id);
    }

    updateCart();
}

function removeFromCart(id) {
    cart = cart.filter(product => product.id !== id);
    updateCart();
}

function openCart() {
    document.getElementById("cart-panel").classList.add("active");
}

function closeCart() {
    document.getElementById("cart-panel").classList.remove("active");
}

function toggleWishlist(id) {
    if (wishlist.includes(id)) {
        wishlist = wishlist.filter(item => item !== id);
    } else {
        wishlist.push(id);
    }

    saveData();
    displayProducts();
}

function showWishlist() {
    const items = products.filter(product => wishlist.includes(product.id));

    if (items.length === 0) {
        alert("Your wishlist is empty!");
        return;
    }

    alert("Your Wishlist:\n" + items.map(item =>
        item.name + " - ₹" + item.price
    ).join("\n"));
}

function checkout() {
    if (cart.length === 0) {
        alert("Your cart is empty!");
        return;
    }

    document.getElementById("checkout-modal").style.display = "flex";
}

function closeCheckout() {
    document.getElementById("checkout-modal").style.display = "none";
}

document.getElementById("checkout-form").addEventListener("submit", function(event) {
    event.preventDefault();

    const name = document.getElementById("customer-name").value;
    const payment = document.getElementById("payment-method").value;

    const orderId = "GLW" + Date.now().toString().slice(-7);

    alert(
        "Thank you, " + name + "! 💖\n" +
        "Your demo order ID: " + orderId + "\n" +
        "Payment method: " + payment + "\n\n" +
        "This is a demo order. No real payment has been made."
    );

    cart = [];
    saveData();
    updateCart();
    closeCheckout();
    closeCart();
    this.reset();
});

displayProducts();
updateCart();
</script>

</body>
</html>
