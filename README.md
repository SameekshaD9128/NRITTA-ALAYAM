# NRITTA-ALAYAM

<!DOCTYPE html>
<html>
<head>
    <title>Nritta Alayam</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #fff3df;
            font-family: Georgia, serif;
            color: #501525;
        }

        header {
            background-color: #501525;
            color: #f5d99b;
            text-align: center;
            padding: 35px;
            border-bottom: 5px solid #d6ad60;
        }

        nav {
            background-color: #6b2437;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: #f5d99b;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: white;
        }

        h2 {
            color: #501525;
            text-align: center;
            margin: 30px;
        }

        .product {
            background-color: #fffaf0;
            padding: 15px;
            margin-bottom: 20px;
            text-align: center;
            border: 2px solid #d6ad60;
            border-radius: 8px;
        }

        .product img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-radius: 5px;
        }

        .product h4 {
            color: #501525;
            margin-top: 15px;
        }

        button {
            background-color: #501525;
            color: #f5d99b;
            border: 1px solid #d6ad60;
            padding: 10px 18px;
            border-radius: 5px;
        }

        button:hover {
            background-color: #d6ad60;
            color: #501525;
        }

        .about {
            background-color: #ead5b5;
            padding: 35px;
            text-align: center;
        }

        .contact {
            padding: 35px;
        }

        footer {
            background-color: #501525;
            color: #f5d99b;
            text-align: center;
            padding: 25px;
            border-top: 4px solid #d6ad60;
        }

        @media(max-width: 600px) {
            nav a {
                display: inline-block;
                margin: 7px;
            }
        }
    </style>
</head>

<body>

<!-- HEADER -->
<header id="home">
    <h1>NRITTA ALAYAM</h1>
    <h3>Bharatanatyam Shopping Store</h3>
    <p>Where Tradition Meets Elegance</p>
</header>

<!-- NAVIGATION -->
<nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<!-- HOME -->
<section class="container text-center mt-4">

    <h2>Welcome to Nritta Alayam</h2>

    <p>
        Discover the beauty of Bharatanatyam.
        Shop traditional costumes, jewellery,
        makeup, salangai and dance accessories.
    </p>

    <img
    src="https://www.happiffie.com/hp-images/stage-dance-performance-cultural-program-event-arangetram/classical-bharatanatyam-performance-gallery_section-2-2.jpg"
    alt="Bharatanatyam dancer in traditional red costume"
    class="img-fluid rounded"
    style="max-height:400px;">

</section>

<!-- SHOP -->
<section id="shop" class="container">

    <h2>Our Collections</h2>

    <div class="row">

        <!-- DRESSES -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://shanthitailor.com/media/products/nritya_export_1776774590816iozoqov-d60be343.jpg"
                alt="Bharatanatyam dance costume">

                <h4>Bharatanatyam Dresses</h4>
                <p>Traditional silk dance costumes.</p>

                <button onclick="buy('Dance Dresses')">
                    Enquire
                </button>
            </div>
        </div>

        <!-- MAKEUP -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://cdn.exoticindia.com/images/products/original/jajewelry/ldb329.webp"
                alt="Bharatanatyam stage makeup">

                <h4>Dance Makeup</h4>
                <p>Traditional stage makeup essentials.</p>

                <button onclick="buy('Dance Makeup')">
                    Enquire
                </button>
            </div>
        </div>

        <!-- JEWELLERY -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://www.goldencollections.com/cdn/shop/files/Bharatanatyam-Classical-Temple-set.jpg?v=1685380613&width=1445"
                alt="Bharatanatyam temple jewellery">

                <h4>Temple Jewellery</h4>
                <p>Traditional necklaces and earrings.</p>

                <button onclick="buy('Temple Jewellery')">
                    Enquire
                </button>
            </div>
        </div>

        <!-- SALANGAI -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://www.sstore.sg/cdn/shop/files/Untitleddesign_44.png?v=1756192938&width=1445"
                alt="Bharatanatyam salangai ankle bells">

                <h4>Salangai</h4>
                <p>Traditional ankle bells for dancers.</p>

                <button onclick="buy('Salangai')">
                    Enquire
                </button>
            </div>
        </div>

        <!-- HAIR ACCESSORIES -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://www.goldencollections.com/cdn/shop/files/kuchulu-kupullu-kunjalam.jpg?v=1741850223&width=1445"
                alt="Bharatanatyam kunjam hair ornament">

                <h4>Hair Accessories</h4>
                <p>Jadai, kunjam and traditional ornaments.</p>

                <button onclick="buy('Hair Accessories')">
                    Enquire
                </button>
            </div>
        </div>

        <!-- DANCE ACCESSORIES -->
        <div class="col-md-4">
            <div class="product">
                <img src="https://www.sriman.com/cdn/shop/files/0S3A4141.jpg?v=1764944454&width=1445"
                alt="Bharatanatyam dance jewellery accessories">

                <h4>Dance Accessories</h4>
                <p>Traditional dance ornaments and accessories.</p>

                <button onclick="buy('Dance Accessories')">
                    Enquire
                </button>
            </div>
        </div>

    </div>
</section>

<!-- ABOUT -->
<section id="about" class="about">

    <h2>About Nritta Alayam</h2>

    <p>
        Nritta Alayam is a shopping destination
        specially designed for Bharatanatyam dancers.

        We bring together traditional dance dresses,
        makeup, temple jewellery, salangai and
        beautiful hair accessories.

        Our aim is to celebrate Indian classical
        dance and its rich cultural heritage.
    </p>

    <h4>
        Every Step Has a Story, Every Dance Has a Tradition.
    </h4>

</section>

<!-- CONTACT -->
<section id="contact" class="contact container">

    <h2>Contact Us</h2>

    <form onsubmit="submitForm(event)">

        <label>Name</label>
        <input type="text" id="name"
        class="form-control mb-3" required>

        <label>Email</label>
        <input type="email"
        class="form-control mb-3" required>

        <label>Message</label>
        <textarea class="form-control mb-3"
        required></textarea>

        <button type="submit">
            Submit
        </button>

    </form>

</section>

<!-- FOOTER -->
<footer>
    <h3>NRITTA ALAYAM</h3>
    <p>Celebrating Bharatanatyam and Indian Culture</p>
    <p>© 2026 Nritta Alayam</p>
</footer>

<!-- JAVASCRIPT -->
<script>

function buy(product) {

    alert("You selected " + product);

}

function submitForm(event) {

    event.preventDefault();

    let name = document.getElementById("name").value;

    alert("Thank you " + name +
    "! Your enquiry has been received.");

}

</script>

</body>
</html>
