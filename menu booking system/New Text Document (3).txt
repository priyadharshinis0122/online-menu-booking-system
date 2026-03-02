// 1. Data: 12 Signature Menu Items using foodie2.png to foodie13.png
const foodItems = [
    { id: 1, name: "Zinger Burger", price: 5.99, img: "foodie2.png" },
    { id: 2, name: "8pc Chicken Bucket", price: 14.99, img: "foodie3.png" },
    { id: 3, name: "Popcorn Chicken", price: 4.50, img: "foodie4.png" },
    { id: 4, name: "Crispy Strips (5pc)", price: 7.25, img: "foodie5.png" },
    { id: 5, name: "Classic Cheese Burger", price: 4.99, img: "foodie6.png" },
    { id: 6, name: "BBQ Bacon Burger", price: 6.50, img: "foodie7.png" },
    { id: 7, name: "Large French Fries", price: 3.00, img: "foodie8.png" },
    { id: 8, name: "Hot Wings (10pc)", price: 9.99, img: "foodie9.png" },
    { id: 9, name: "Chicken Rice Bowl", price: 7.99, img: "foodie10.png" },
    { id: 10, name: "Grilled Chicken Wrap", price: 5.25, img: "foodie11.png" },
    { id: 11, name: "Coleslaw Salad", price: 2.50, img: "foodie12.png" },
    { id: 12, name: "Onion Rings Basket", price: 3.50, img: "foodie13.png" }
];

let cart = [];
let total = 0;

const menuGrid = document.getElementById('menu-grid');
const cartList = document.getElementById('cart-items');
const totalDisplay = document.getElementById('total-price');

// Initialize Menu
function initMenu() {
    menuGrid.innerHTML = foodItems.map(item => `
        <div class="card">
            <img src="${item.img}" alt="${item.name}" onerror="this.src='https://via.placeholder.com'">
            <div class="card-info">
                <h4>${item.name}</h4>
                <p>$${item.price.toFixed(2)}</p>
                <button onclick="addToCart(${item.id})">Add to Bucket</button>
            </div>
        </div>
    `).join('');
}

// Add to Cart
function addToCart(id) {
    const item = foodItems.find(p => p.id === id);
    if (item) {
        cart.push(item);
        total += item.price;
        updateCartUI();
    }
}

// Update UI
function updateCartUI() {
    cartList.innerHTML = cart.map(item => `
        <li>
            <span>${item.name}</span>
            <span>$${item.price.toFixed(2)}</span>
        </li>
    `).join('');
    totalDisplay.innerText = total.toFixed(2);
}

// Modal Transitions
function checkout() {
    if (cart.length === 0) {
        alert("Your bucket is empty!");
        return;
    }
    document.getElementById('info-modal').style.display = 'flex';
}

function showPaymentModal() {
    const name = document.getElementById('cust-name').value;
    const phone = document.getElementById('cust-phone').value;
    
    if (name.trim() === "" || phone.trim() === "") {
        alert("Please enter your name and phone number.");
        return;
    }
    
    document.getElementById('info-modal').style.display = 'none';
    document.getElementById('payment-modal').style.display = 'flex';
}

function processPayment() {
    const name = document.getElementById('cust-name').value;
    document.getElementById('payment-modal').style.display = 'none';
    document.getElementById('success-modal').style.display = 'flex';
    document.getElementById('summary-text').innerText = `Thank you, ${name}! Your order worth $${total.toFixed(2)} is confirmed.`;
    
    // Reset Cart
    cart = [];
    total = 0;
    updateCartUI();
}

function closeModals() {
    document.querySelectorAll('.modal').forEach(modal => {
        modal.style.display = 'none';
    });
    // Clear inputs
    document.getElementById('cust-name').value = "";
    document.getElementById('cust-phone').value = "";
}

// Start App
initMenu();
