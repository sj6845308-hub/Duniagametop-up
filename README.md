# Duniagametop-up
Website reseller top up siap deploy
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Reseller Top Up</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f5f5f5;
        }
        header {
            background: #1a73e8;
            color: white;
            padding: 20px 30px;
            text-align: center;
        }
        nav {
            background: #0d47a1;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }
        .hero {
            padding: 60px 20px;
            text-align: center;
            background: white;
        }
        .hero h1 {
            font-size: 36px;
            margin-bottom: 10px;
        }
        .container {
            width: 90%;
            max-width: 1100px;
            margin: auto;
            padding: 30px 0;
        }
        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }
        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 20px;
        }
        .service-box {
            background: #ffffff;
            padding: 20px;
            border-radius: 10px;
            border: 1px solid #e0e0e0;
            text-align: center;
        }
        .service-box h3 {
            margin-top: 0;
        }
        footer {
            background: #1a73e8;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
        button {
            background: #1a73e8;
            color: white;
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }
        button:hover {
            background: #1559b2;
        }
        input, select {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            border-radius: 6px;
            border: 1px solid #ccc;
        }
    </style>
</head>

<body>

<header>
    <h1>Reseller Top Up</h1>
    <p>Layanan Top Up Cepat – Murah – Resmi</p>
</header>

<nav>
    <a href="#layanan">Layanan</a>
    <a href="#order">Order</a>
    <a href="#kontak">Kontak</a>
</nav>

<section class="hero">
    <h1>Top Up Game & Pulsa Termurah!</h1>
    <p>Proses cepat 1–5 detik. Harga reseller terbaik untuk kamu.</p>
    <button onclick="document.getElementById('order').scrollIntoView()">Order Sekarang</button>
</section>

<div class="container">

    <section id="layanan" class="card">
        <h2>🔥 Layanan Top Up</h2>
        <div class="services">
            <div class="service-box">
                <h3>Mobile Legends</h3>
                <p>Diamond ML mulai Rp 1.400</p>
            </div>
            <div class="service-box">
                <h3>Free Fire</h3>
                <p>Diamond FF mulai Rp 1.000</p>
            </div>
            <div class="service-box">
                <h3>PUBG Mobile</h3>
                <p>UC PUBG mulai Rp 2.000</p>
            </div>
            <div class="service-box">
                <h3>Genshin Impact</h3>
                <p>Genesis Crystal mulai Rp 10.000</p>
            </div>
        </div>
    </section>

    <section id="order" class="card">
        <h2>🛒 Form Order</h2>
        <form>
            <label>Nama</label>
            <input type="text" placeholder="Nama kamu" required />

            <label>Pilih Layanan</label>
            <select required>
                <option value="">-- pilih layanan --</option>
                <option>Mobile Legends</option>
                <option>Free Fire</option>
                <option>PUBG Mobile</option>
                <option>Genshin Impact</option>
            </select>

            <label>ID Game / Nomor Tujuan</label>
            <input type="text" placeholder="Masukkan ID atau nomor" required />

            <label>Nominal</label>
            <input type="number" placeholder="Contoh: 86 diamond" required />

            <button type="submit">Kirim Order</button>
        </form>
    </section>

</div>

<footer id="kontak">
    <p>Hubungi Admin: WhatsApp 08xxxxxxx</p>
    <p>© 2025 Reseller Top Up</p>
</footer>

</body>h
</html
