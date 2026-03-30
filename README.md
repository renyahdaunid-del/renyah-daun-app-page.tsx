# renyah-daun-app-page.tsx
renyah-daun/ ├── app/ │   ├── page.tsx │   ├── layout.tsx │   └── globals.css ├── public/ ├── package.json ├── tailwind.config.js ├── postcss.config.js ├── tsconfig.json └── next.config.js
export default function RenyahDaunStore() { const products = [ { name: 'Aneka Keripik Premium', price: 'Rp25.000', desc: 'Keripik renyah homemade dengan rasa gurih khas rumahan.', image: 'https://images.unsplash.com/photo-1585238342024-78d387f4a707?auto=format&fit=crop&w=800&q=80', badge: 'Best Seller' }, { name: 'Kue Kering Artisan', price: 'Rp35.000', desc: 'Kue kering premium cocok untuk hampers dan suguhan keluarga.', image: 'https://images.unsplash.com/photo-1541599540903-216a46ca1dc0?auto=format&fit=crop&w=800&q=80', badge: 'Premium' }, { name: 'Bolu Homemade Lembut', price: 'Rp45.000', desc: 'Bolu lembut dengan cita rasa rumahan, cocok untuk segala momen.', image: 'https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80', badge: 'Fresh Daily' }, { name: 'Frozen Snack Mix', price: 'Rp50.000', desc: 'Aneka camilan frozen homemade praktis, lezat, dan siap stok.', image: 'https://images.unsplash.com/photo-1606787366850-de6330128bfc?auto=format&fit=crop&w=800&q=80', badge: 'Ready to Cook' }, ];

return ( <div className="min-h-screen bg-[#f8f5ef] text-[#3d4d3c] font-sans"> <header className="bg-[#7a8f68] text-white shadow-md"> <div className="max-w-7xl mx-auto px-6 py-5 flex flex-col md:flex-row items-center justify-between gap-4"> <div> <h1 className="text-3xl md:text-4xl font-bold tracking-wide">Renyah Daun</h1> <p className="text-sm md:text-base text-[#f2f0e8]">Rasa rumahan, renyah berkesan 🌿</p> </div> <nav className="flex gap-5 text-sm md:text-base font-medium"> <a href="#produk" className="hover:text-[#f3e7c9]">Produk</a> <a href="#tentang" className="hover:text-[#f3e7c9]">Tentang</a> <a href="#kontak" className="hover:text-[#f3e7c9]">Kontak</a> </nav> </div> </header>

<section className="max-w-7xl mx-auto px-6 py-12 md:py-20 grid md:grid-cols-2 gap-10 items-center">
    <div>
      <span className="inline-block bg-[#dce6d3] text-[#506147] px-4 py-2 rounded-full text-sm font-semibold mb-4">
        Homemade • Premium • Natural
      </span>
      <h2 className="text-4xl md:text-6xl font-bold leading-tight mb-5">
        Toko Online <span className="text-[#7a8f68]">Renyah Daun</span>
      </h2>
      <p className="text-lg text-[#5c6955] mb-6 leading-relaxed">
        Aneka kue tradisional, kue kering, bolu, frozen food, dan camilan homemade premium dengan sentuhan hangat rasa rumahan.
      </p>
      <div className="flex flex-wrap gap-4">
        <a href="#produk" className="bg-[#7a8f68] text-white px-6 py-3 rounded-2xl font-semibold shadow hover:scale-105 transition">
          Lihat Produk
        </a>
        <a href="https://wa.me/6282295840557" target="_blank" rel="noreferrer" className="bg-white border border-[#7a8f68] text-[#7a8f68] px-6 py-3 rounded-2xl font-semibold shadow hover:scale-105 transition">
          Pesan via WhatsApp
        </a>
      </div>
    </div>

    <div className="rounded-3xl overflow-hidden shadow-2xl bg-white">
      <img
        src="https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=1200&q=80"
        alt="Renyah Daun Hero"
        className="w-full h-[420px] object-cover"
      />
    </div>
  </section>

  <section id="produk" className="max-w-7xl mx-auto px-6 py-12">
    <div className="text-center mb-10">
      <h3 className="text-3xl md:text-4xl font-bold mb-3">Produk Andalan</h3>
      <p className="text-[#65735e] max-w-2xl mx-auto">
        Pilihan produk terbaik Renyah Daun untuk camilan harian, hampers, stok keluarga, dan sajian spesial.
      </p>
    </div>

    <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
      {products.map((product, index) => (
        <div key={index} className="bg-white rounded-3xl shadow-md overflow-hidden hover:shadow-xl transition duration-300">
          <div className="relative">
            <img src={product.image} alt={product.name} className="w-full h-56 object-cover" />
            <span className="absolute top-3 left-3 bg-[#7a8f68] text-white text-xs font-semibold px-3 py-1 rounded-full shadow">
              {product.badge}
            </span>
          </div>
          <div className="p-5">
            <h4 className="text-xl font-bold mb-2">{product.name}</h4>
            <p className="text-[#65735e] text-sm mb-3">{product.desc}</p>
            <div className="flex items-center justify-between">
              <span className="text-lg font-bold text-[#7a8f68]">{product.price}</span>
              <a
                href="https://wa.me/6282295840557"
                target="_blank"
                rel="noreferrer"
                className="bg-[#f3f1ea] hover:bg-[#e7e2d7] px-4 py-2 rounded-xl text-sm font-semibold"
              >
                Pesan
              </a>
            </div>
          </div>
        </div>
      ))}
    </div>
  </section>

  <section id="tentang" className="bg-white py-14 mt-8">
    <div className="max-w-6xl mx-auto px-6 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <img
          src="https://images.unsplash.com/photo-1483695028939-5bb13f8648b0?auto=format&fit=crop&w=1200&q=80"
          alt="Tentang Renyah Daun"
          className="rounded-3xl shadow-xl w-full h-[360px] object-cover"
        />
      </div>
      <div>
        <h3 className="text-3xl font-bold mb-4">Tentang Renyah Daun</h3>
        <p className="text-[#5f6d58] leading-relaxed mb-4">
          Renyah Daun menghadirkan aneka camilan dan sajian homemade dengan cita rasa rumahan yang hangat, dikemas cantik, premium, dan cocok untuk keluarga maupun hampers.
        </p>
        <p className="text-[#5f6d58] leading-relaxed">
          Brand ini dirancang dengan nuansa natural, premium, dan elegan, selaras dengan identitas hijau sage yang khas dan berkesan.
        </p>
      </div>
    </div>
  </section>

  <section id="kontak" className="max-w-6xl mx-auto px-6 py-14">
    <div className="bg-[#7a8f68] text-white rounded-3xl p-8 md:p-12 shadow-xl text-center">
      <h3 className="text-3xl font-bold mb-4">Hubungi & Pesan Sekarang</h3>
      <p className="text-[#eef3e9] mb-6 max-w-2xl mx-auto">
        Siap melayani pesanan harian, hampers, reseller, hingga pre-order produk homemade premium favorit keluarga.
      </p>
      <div className="flex flex-wrap justify-center gap-4">
        <a href="https://wa.me/6281234567890" target="_blank" rel="noreferrer" className="bg-white text-[#6f8460] px-6 py-3 rounded-2xl font-bold hover:scale-105 transition">
          WhatsApp Order
        </a>
        <a href="https://instagram.com/renyahdaun" target="_blank" rel="noreferrer" className="border border-white px-6 py-3 rounded-2xl font-bold hover:bg-white hover:text-[#6f8460] transition">
          Instagram
        </a>
        <a href="https://www.tiktok.com" target="_blank" rel="noreferrer" className="border border-white px-6 py-3 rounded-2xl font-bold hover:bg-white hover:text-[#6f8460] transition">
          TikTok
        </a>
      </div>
    </div>
  </section>

  <footer className="bg-[#5d6f51] text-white py-6 mt-10">
    <div className="max-w-7xl mx-auto px-6 text-center text-sm md:text-base">
      © 2026 Renyah Daun • Rasa rumahan, renyah berkesan 🌿
    </div>
  </footer>
</div>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Renyah Daun | Rasa Rumahan, Renyah Berkesan</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&family=Playfair+Display:ital,wght@0,600;1,600&display=swap" rel="stylesheet">
    <style>
        :root {
            --sage: #8A9A5B;
            --cream: #F5F5DC;
            --dark-green: #4A5D23;
        }
        body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #FCFAFA; }
        .serif { font-family: 'Playfair Display', serif; }
        .bg-sage { background-color: var(--sage); }
        .text-sage { color: var(--sage); }
        .border-sage { border-color: var(--sage); }
        .btn-wa { background-color: #25D366; transition: all 0.3s ease; }
        .btn-wa:hover { background-color: #128C7E; transform: translateY(-2px); }
        .product-card:hover img { transform: scale(1.05); }
    </style>
</head>
<body>

    <nav class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <span class="text-2xl">🌿</span>
                <h1 class="text-xl font-bold text-sage tracking-tight">RENYAH DAUN</h1>
            </div>
            <a href="https://wa.me/6282295840557" class="text-sm font-semibold bg-sage text-white px-5 py-2 rounded-full">Pesan Sekarang</a>
        </div>
    </nav>

    <section class="max-w-6xl mx-auto px-6 py-16 text-center">
        <span class="inline-block px-4 py-1 rounded-full bg-sage/10 text-sage text-xs font-bold mb-4 tracking-widest uppercase">Homemade & Freshly Baked</span>
        <h2 class="serif text-4xl md:text-6xl text-gray-800 mb-6">Rasa Rumahan, <br><span class="italic text-sage">Renyah Berkesan.</span></h2>
        <p class="text-gray-500 max-w-lg mx-auto mb-8">Menghadirkan kehangatan dapur rumah melalui camilan dan donat premium dengan bahan pilihan terbaik.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#produk" class="px-8 py-3 bg-sage text-white rounded-xl font-semibold shadow-lg shadow-sage/20">Lihat Menu</a>
            <a href="https://wa.me/6282295840557" class="px-8 py-3 border border-sage text-sage rounded-xl font-semibold">Hubungi Kami</a>
        </div>
    </section>

    <section id="produk" class="max-w-6xl mx-auto px-6 py-12">
        <div class="flex justify-between items-end mb-10">
            <div>
                <h3 class="serif text-3xl text-gray-800">Menu Andalan</h3>
                <p class="text-gray-500 text-sm">Pilih favoritmu dan langsung pesan via WhatsApp</p>
            </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="product-card group overflow-hidden bg-white rounded-2xl shadow-sm border border-gray-100">
                <div class="h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=800&q=80" alt="Soft Donuts" class="w-full h-full object-cover transition-transform duration-500">
                </div>
                <div class="p-6">
                    <h4 class="font-bold text-lg text-gray-800">Soft Homemade Donuts</h4>
                    <p class="text-gray-500 text-sm mb-4">Donat kentang super lembut dengan topping artisan.</p>
                    <div class="flex justify-between items-center">
                        <span class="font-bold text-sage">Rp 45.000 <small class="text-gray-400 font-normal">/box</small></span>
                        <a href="https://wa.me/6282295840557?text=Halo%20Renyah%20Daun,%20saya%20ingin%20pesan%20Soft%20Donuts" class="p-2 rounded-lg bg-gray-50 text-sage hover:bg-sage hover:text-white">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
                            </svg>
                        </a>
                    </div>
                </div>
            </div>

            <div class="product-card group overflow-hidden bg-white rounded-2xl shadow-sm border border-gray-100">
                <div class="h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1558961363-fa8fdf82db35?auto=format&fit=crop&w=800&q=80" alt="Artisan Cookies" class="w-full h-full object-cover transition-transform duration-500">
                </div>
                <div class="p-6">
                    <h4 class="font-bold text-lg text-gray-800">Classic Butter Cookies</h4>
                    <p class="text-gray-500 text-sm mb-4">Kue kering renyah dengan aroma mentega premium.</p>
                    <div class="flex justify-between items-center">
                        <span class="font-bold text-sage">Rp 65.000 <small class="text-gray-400 font-normal">/jar</small></span>
                        <a href="https://wa.me/6282295840557?text=Halo%20Renyah%20Daun,%20saya%20ingin%20pesan%20Butter%20Cookies" class="p-2 rounded-lg bg-gray-50 text-sage hover:bg-sage hover:text-white">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
                            </svg>
                        </a>
                    </div>
                </div>
            </div>

            <div class="product-card group overflow-hidden bg-white rounded-2xl shadow-sm border border-gray-100">
                <div class="h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&w=800&q=80" alt="Pastry" class="w-full h-full object-cover transition-transform duration-500">
                </div>
                <div class="p-6">
                    <h4 class="font-bold text-lg text-gray-800">Savory Garlic Bread</h4>
                    <p class="text-gray-500 text-sm mb-4">Roti bawang gurih dengan rempah daun pilihan.</p>
                    <div class="flex justify-between items-center">
                        <span class="font-bold text-sage">Rp 35.000 <small class="text-gray-400 font-normal">/pcs</small></span>
                        <a href="https://wa.me/6282295840557?text=Halo%20Renyah%20Daun,%20saya%20ingin%20pesan%20Garlic%20Bread" class="p-2 rounded-lg bg-gray-50 text-sage hover:bg-sage hover:text-white">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
                            </svg>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="bg-sage mt-20 py-12 text-white">
        <div class="max-w-6xl mx-auto px-6 text-center">
            <h4 class="serif text-2xl mb-4 text-cream">Renyah Daun</h4>
            <p class="text-sage-100 text-sm mb-6 opacity-80">Rasa Rumahan, Renyah Berkesan</p>
            <div class="flex justify-center gap-6 mb-8">
                </div>
            <p class="text-xs opacity-50 uppercase tracking-widest">&copy; 2026 Renyah Daun Bakery. All Rights Reserved.</p>
        </div>
    </footer>

    <a href="https://wa.me/6282295840557" class="fixed bottom-6 right-6 btn-wa text-white p-4 rounded-full shadow-2xl flex items-center gap-3 z-[100]">
        <span class="font-bold pl-2 hidden md:inline">Order via WhatsApp</span>
        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L0 24l6.335-1.662c1.72.938 3.659 1.434 5.627 1.435h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
    </a>

</body>
</html>// Konfigurasi Toko
const WHATSAPP_NUMBER = "6282295840557";
let cart = [];

// Fungsi menambah produk ke keranjang
function addToCart(name, price) {
    const existingItem = cart.find(item => item.name === name);
    
    if (existingItem) {
        existingItem.quantity += 1;
    } else {
        cart.push({ name, price, quantity: 1 });
    }
    
    updateCartUI();
    showCart();
}

// Update tampilan keranjang
function updateCartUI() {
    const cartItemsElement = document.getElementById('cart-items');
    const cartTotalElement = document.getElementById('cart-total');
    let total = 0;

    cartItemsElement.innerHTML = '';
    
    cart.forEach((item, index) => {
        const subtotal = item.price * item.quantity;
        total += subtotal;
        
        cartItemsElement.innerHTML += `
            <div class="flex justify-between items-center bg-gray-50 p-2 rounded-lg">
                <div>
                    <p class="font-semibold text-xs">${item.name}</p>
                    <p class="text-[10px] text-gray-500">${item.quantity}x @ Rp ${item.price.toLocaleString()}</p>
                </div>
                <button onclick="removeFromCart(${index})" class="text-red-400 font-bold px-2">×</button>
            </div>
        `;
    });

    cartTotalElement.innerText = `Rp ${total.toLocaleString()}`;
    
    // Tampilkan/Sembunyikan panel keranjang
    const summary = document.getElementById('cart-summary');
    if (cart.length > 0) {
        summary.classList.remove('hidden');
    } else {
        summary.classList.add('hidden');
    }
}

function removeFromCart(index) {
    cart.splice(index, 1);
    updateCartUI();
}

function showCart() {
    document.getElementById('cart-summary').classList.remove('hidden');
}

function toggleCart() {
    document.getElementById('cart-summary').classList.add('hidden');
}

// Fungsi utama kirim ke WhatsApp
function sendToWhatsApp() {
    if (cart.length === 0) return;

    let message = `*PESANAN BARU - RENYAH DAUN* 🌿\n`;
    message += `----------------------------\n`;
    
    let total = 0;
    cart.forEach(item => {
        const subtotal = item.price * item.quantity;
        message += `• ${item.name} (${item.quantity}x) = Rp ${subtotal.toLocaleString()}\n`;
        total += subtotal;
    });

    message += `----------------------------\n`;
    message += `*TOTAL PEMBAYARAN: Rp ${total.toLocaleString()}*\n\n`;
    message += `Mohon info detail pengiriman & metode pembayaran ya Min! ✨`;

    const encodedMessage = encodeURIComponent(message);
    const whatsappURL = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodedMessage}`;
    
    window.open(whatsappURL, '_blank');
}
); }// Konfigurasi Toko
const WHATSAPP_NUMBER = "6282295840557";
let cart = [];

// Fungsi menambah produk ke keranjang
function addToCart(name, price) {
    const existingItem = cart.find(item => item.name === name);
    
    if (existingItem) {
        existingItem.quantity += 1;
    } else {
        cart.push({ name, price, quantity: 1 });
    }
    
    updateCartUI();
    showCart();
}

// Update tampilan keranjang
function updateCartUI() {
    const cartItemsElement = document.getElementById('cart-items');
    const cartTotalElement = document.getElementById('cart-total');
    let total = 0;

    cartItemsElement.innerHTML = '';
    
    cart.forEach((item, index) => {
        const subtotal = item.price * item.quantity;
        total += subtotal;
        
        cartItemsElement.innerHTML += `
            <div class="flex justify-between items-center bg-gray-50 p-2 rounded-lg">
                <div>
                    <p class="font-semibold text-xs">${item.name}</p>
                    <p class="text-[10px] text-gray-500">${item.quantity}x @ Rp ${item.price.toLocaleString()}</p>
                </div>
                <button onclick="removeFromCart(${index})" class="text-red-400 font-bold px-2">×</button>
            </div>
        `;
    });

    cartTotalElement.innerText = `Rp ${total.toLocaleString()}`;
    
    // Tampilkan/Sembunyikan panel keranjang
    const summary = document.getElementById('cart-summary');
    if (cart.length > 0) {
        summary.classList.remove('hidden');
    } else {
        summary.classList.add('hidden');
    }
}

function removeFromCart(index) {
    cart.splice(index, 1);
    updateCartUI();
}

function showCart() {
    document.getElementById('cart-summary').classList.remove('hidden');
}

function toggleCart() {
    document.getElementById('cart-summary').classList.add('hidden');
}

// Fungsi utama kirim ke WhatsApp
function sendToWhatsApp() {
    if (cart.length === 0) return;

    let message = `*PESANAN BARU - RENYAH DAUN* 🌿\n`;
    message += `----------------------------\n`;
    
    let total = 0;
    cart.forEach(item => {
        const subtotal = item.price * item.quantity;
        message += `• ${item.name} (${item.quantity}x) = Rp ${subtotal.toLocaleString()}\n`;
        total += subtotal;
    });

    message += `----------------------------\n`;
    message += `*TOTAL PEMBAYARAN: Rp ${total.toLocaleString()}*\n\n`;
    message += `Mohon info detail pengiriman & metode pembayaran ya Min! ✨`;

    const encodedMessage = encodeURIComponent(message);
    const whatsappURL = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodedMessage}`;
    
    window.open(whatsappURL, '_blank');
}/* RENYAH DAUN - Official Stylesheet 🌿
   Palet: Sage Green, Cream, & Off-White
*/

:root {
    --sage: #8A9A5B;
    --sage-light: #A7B486;
    --sage-pale: #F1F4E9;
    --cream: #F5F5DC;
    --dark-green: #4A5D23;
    --text-main: #2D3436;
    --text-muted: #636E72;
    --white: #FFFFFF;
    --shadow: 0 10px 30px rgba(138, 154, 91, 0.1);
}

/* Base Setup */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Plus Jakarta Sans', sans-serif;
    background-color: #FCFAFA;
    color: var(--text-main);
    line-height: 1.6;
    scroll-behavior: smooth;
}

h1, h2, h3, .serif {
    font-family: 'Playfair Display', serif;
}

/* Navigation */
nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid #eee;
    padding: 1rem 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: 700;
    color: var(--sage);
    letter-spacing: 1px;
}

/* Hero Section */
.hero {
    text-align: center;
    padding: 80px 5%;
    max-width: 1000px;
    margin: 0 auto;
}

.badge {
    display: inline-block;
    padding: 6px 16px;
    background: var(--sage-pale);
    color: var(--sage);
    border-radius: 50px;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 2px;
    margin-bottom: 20px;
}

.hero h2 {
    font-size: clamp(2.5rem, 5vw, 4rem);
    line-height: 1.1;
    margin-bottom: 25px;
}

.hero p {
    color: var(--text-muted);
    font-size: 1.1rem;
    max-width: 600px;
    margin: 0 auto 40px;
}

/* Product Grid */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 40px 5%;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.card {
    background: var(--white);
    border-radius: 20px;
    overflow: hidden;
    border: 1px solid #f0f0f0;
    transition: all 0.4s ease;
}

.card:hover {
    transform: translateY(-10px);
    box-shadow: var(--shadow);
}

.card-img {
    height: 250px;
    overflow: hidden;
}

.card-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s ease;
}

.card:hover .card-img img {
    transform: scale(1.1);
}

.card-body {
    padding: 25px;
}

.price {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--sage);
}

/* Buttons */
.btn-primary {
    background: var(--sage);
    color: var(--white);
    padding: 12px 30px;
    border-radius: 12px;
    text-decoration: none;
    font-weight: 600;
    display: inline-block;
    transition: 0.3s;
}

.btn-primary:hover {
    background: var(--dark-green);
}

.btn-wa-float {
    position: fixed;
    bottom: 30px;
    right: 30px;
    background: #25D366;
    color: white;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: 0 10px 25px rgba(37, 211, 102, 0.3);
    z-index: 1000;
    transition: 0.3s;
}

.btn-wa-float:hover {
    transform: scale(1.1) rotate(10deg);
}

/* Footer */
footer {
    background: var(--sage);
    color: var(--white);
    padding: 60px 5%;
    text-align: center;
    margin-top: 100px;
}
