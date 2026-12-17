let cart = [];

const products = [
    {id:1,name:'Sugar 1 KG',price:170,category:'Food',emoji:'🍚',image:'sugar'},
    {id:2,name:'Rice 1 KG',price:300,category:'Food',emoji:'🍚',image:'rice'},
    {id:3,name:'Cooking Oil 1 L',price:550,category:'Food',emoji:'🫗',image:'cooking oil bottle'},
    {id:4,name:'Flour 1 KG',price:150,category:'Food',emoji:'🌾',image:'flour wheat bag'},
    {id:5,name:'Tea Pack',price:450,category:'Drinks',emoji:'🍵',image:'tea packet'},
    {id:6,name:'Milk Pack',price:220,category:'Drinks',emoji:'🥛',image:'milk carton'},
    {id:7,name:'Biscuits',price:100,category:'Food',emoji:'🍪',image:'biscuits cookies'},
    {id:8,name:'Salt',price:60,category:'Food',emoji:'🧂',image:'salt shaker'},
    {id:9,name:'Shampoo',price:350,category:'Personal Care',emoji:'🧴',image:'shampoo bottle'},
    {id:10,name:'Soap',price:120,category:'Personal Care',emoji:'🧼',image:'soap bar'},
    {id:11,name:'Washing Powder',price:280,category:'Household',emoji:'🫧',image:'washing powder detergent'},
    {id:12,name:'Dishwashing Liquid',price:200,category:'Household',emoji:'🧽',image:'dishwashing liquid bottle'},
    {id:13,name:'Cold Drink',price:150,category:'Drinks',emoji:'🥤',image:'soft drink bottle'},
    {id:14,name:'Juice',price:180,category:'Drinks',emoji:'🧃',image:'fruit juice carton'},
    {id:15,name:'Lentils 1 KG',price:280,category:'Food',emoji:'🫘',image:'lentils pulses'},
    {id:16,name:'Red Beans 1 KG',price:320,category:'Food',emoji:'🫘',image:'red kidney beans'},
    {id:17,name:'Chickpeas 1 KG',price:260,category:'Food',emoji:'🫘',image:'chickpeas'},
    {id:18,name:'Black Pepper',price:140,category:'Food',emoji:'🧂',image:'black pepper spice'},
    {id:19,name:'Turmeric Powder',price:90,category:'Food',emoji:'🟡',image:'turmeric powder'},
    {id:20,name:'Red Chili Powder',price:110,category:'Food',emoji:'🌶️',image:'red chili powder'},
    {id:21,name:'Ghee 1 KG',price:620,category:'Food',emoji:'🧈',image:'ghee cooking fat'},
    {id:22,name:'Eggs (Dozen)',price:360,category:'Food',emoji:'🥚',image:'eggs carton'},
    {id:23,name:'Bread',price:140,category:'Food',emoji:'🍞',image:'bread loaf'},
    {id:24,name:'Jam',price:250,category:'Food',emoji:'🍓',image:'jam jar'},
    {id:25,name:'Honey',price:480,category:'Food',emoji:'🍯',image:'honey jar'},
    {id:26,name:'Mineral Water',price:100,category:'Drinks',emoji:'💧',image:'mineral water bottle'},
    {id:27,name:'Green Tea',price:390,category:'Drinks',emoji:'🍵',image:'green tea box'},
    {id:28,name:'Coffee',price:520,category:'Drinks',emoji:'☕',image:'coffee jar'},
    {id:29,name:'Yogurt',price:180,category:'Food',emoji:'🥣',image:'yogurt bowl'},
    {id:30,name:'Cheese Slices',price:320,category:'Food',emoji:'🧀',image:'cheese slices'},
    {id:31,name:'Toothpaste',price:190,category:'Personal Care',emoji:'🪥',image:'toothpaste tube'},
    {id:32,name:'Toothbrush',price:100,category:'Personal Care',emoji:'🪥',image:'toothbrush'},
    {id:33,name:'Hand Wash',price:230,category:'Personal Care',emoji:'🧴',image:'hand wash pump bottle'},
    {id:34,name:'Face Wash',price:380,category:'Personal Care',emoji:'🧴',image:'face wash tube'},
    {id:35,name:'Tissue Box',price:160,category:'Household',emoji:'🧻',image:'tissue box'},
    {id:36,name:'Floor Cleaner',price:290,category:'Household',emoji:'🧹',image:'floor cleaner bottle'},
    {id:37,name:'Toilet Cleaner',price:240,category:'Household',emoji:'🧴',image:'toilet cleaner bottle'},
    {id:38,name:'Garbage Bags',price:130,category:'Household',emoji:'🗑️',image:'garbage bags roll'},
    {id:39,name:'Potato Chips',price:80,category:'Food',emoji:'🥔',image:'potato chips packet'},
    {id:40,name:'Chocolate',price:150,category:'Food',emoji:'🍫',image:'chocolate bar'}
];

const originalProducts = products.map(p => ({...p}));

function saveProductsToBrowser() {
    try { localStorage.setItem("malikStoreProducts", JSON.stringify(products)); }
    catch (error) { console.warn("Browser storage is unavailable.", error); }
}

function loadProductsFromBrowser() {
    try {
        const saved = localStorage.getItem("malikStoreProducts");
        if (saved) {
            const parsed = JSON.parse(saved);
            if (Array.isArray(parsed) && parsed.every(p =>
                p && Number.isInteger(p.id) && typeof p.name === "string" &&
                Number.isFinite(Number(p.price)) && typeof p.category === "string"
            )) {
                products.splice(0, products.length, ...parsed);
            }
        }
    } catch (error) { console.warn("Saved product data could not be loaded.", error); }
}

function showProducts() {
    const search = document.getElementById("search").value.toLowerCase();
    const category = document.getElementById("category").value;

    const filtered = products.filter(p =>
        p.name.toLowerCase().includes(search) &&
        (category === "All" || p.category === category)
    );

    document.getElementById("productList").innerHTML =
        filtered.length ? filtered.map(p => `
            <div class="product">
                <img class="product-image"
                     src="https://loremflickr.com{encodeURIComponent(p.image)}?lock=${p.id}"
                     alt="${p.name}" loading="lazy"
                     onload="this.nextElementSibling.style.display='none';"
                     onerror="this.style.display='none'; this.nextElementSibling.style.display='block';">
                <div class="emoji">${p.emoji}</div>
                <h3>${p.name}</h3>
                <p>${p.category}</p>
                <p class="price">Rs. ${p.price.toLocaleString("en-PK")}</p>
                <button onclick="addToCart(${p.id})">Add to Cart</button>
            </div>
        `).join("") : "<p>No products found.</p>";
    document.getElementById("productCount").innerText =
        `Showing ${filtered.length} of ${products.length} products`;
}

function addToCart(id) {
    const product = products.find(p => p.id === id);
    const existing = cart.find(item => item.id === id);

    if (existing) {
        existing.quantity++;
    } else {
        cart.push({...product, quantity:1});
    }

    updateCart();
}

function changeQuantity(id, amount) {
    const item = cart.find(p => p.id === id);
    if (!item) return;

    item.quantity += amount;

    if (item.quantity <= 0) {
        cart = cart.filter(p => p.id !== id);
    }

    updateCart();
}

function updateCart() {
    const cartItems = document.getElementById("cartItems");

    if (cart.length === 0) {
        cartItems.innerHTML = "Your cart is empty.";
    } else {
        cartItems.innerHTML = cart.map(item => `
            <div class="cart-item">
                <span>
                    ${item.name} × ${item.quantity}
                    <br>Rs. ${item.price * item.quantity}
                </span>
                <span>
                    <button onclick="changeQuantity(${item.id},1)">+</button>
                    <button onclick="changeQuantity(${item.id},-1)">−</button>
                </span>
            </div>
        `).join("");
    }

    const subtotal = cart.reduce(
        (sum,item) => sum + item.price * item.quantity, 0
    );

    let rate = 0;

    if (subtotal >= 5000) {
        rate = 0.10;
    } else if (subtotal >= 3000) {
        rate = 0.05;
    } else if (subtotal >= 200) {
        rate = 0.02;
    }

    const discount = subtotal * rate;
    const total = subtotal - discount;

    document.getElementById("subtotal").innerText =
        "Subtotal: Rs. " + subtotal;

    document.getElementById("discount").innerText =
        "Discount (" + (rate * 100) + "%): Rs. " + discount.toFixed(2);

    document.getElementById("grandTotal").innerText =
        "Total: Rs. " + total.toFixed(2);
}

function clearCart() {
    cart = [];
    updateCart();
}

function checkout() {
    if (cart.length === 0) {
        alert("Please add products to your cart first.");
        return;
    }

    const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
    let rate = 0;
    if (subtotal >= 5000) rate = 0.10;
    else if (subtotal >= 3000) rate = 0.05;
    else if (subtotal >= 200) rate = 0.02;

    const discount = subtotal * rate;
    const total = subtotal - discount;

    let message = "Assalam-o-Alaikum Malik Store!\n";
    message += "I would like to place this order:\n\n";
    cart.forEach(item => {
        message += `${item.name} x ${item.quantity} = Rs. ${item.price * item.quantity}\n`;
    });
    message += `\nSubtotal: Rs. ${subtotal}`;
    message += `\nDiscount (${rate * 100}%): Rs. ${discount.toFixed(2)}`;
    message += `\nTotal: Rs. ${total.toFixed(2)}`;

    const whatsappNumber = "923237375746";
    const whatsappURL = "https://wa.me" + whatsappNumber +
                        "?text=" + encodeURIComponent(message);
    window.open(whatsappURL, "_blank", "noopener,noreferrer");
}

showProducts();
updateCart();
