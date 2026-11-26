# Ex02 Commercial Website
## Date: 26/11/2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
index.html
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Seoul Bites | Korean Restaurant</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <header>
        <div class="logo">
            SEOUL BITES
        </div>

        <nav>
            <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#menu">Our Menu</a>
    <a href="#specials">Specials</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
</nav>
        </nav>

        <a href="#menu" class="nav-button">Order Now</a>
    </header>


    <!-- Hero Section -->
    <section class="hero" id="home">

        <div class="hero-content">

            <p class="welcome">ANNYEONG! WELCOME TO SEOUL BITES</p>

            <h1>
                A Little Taste of Korea,
                <span>A Lot of Love.</span>
            </h1>

            <p>
                Experience the authentic flavours of Korea
                right here in Chennai. From spicy street food
                to delicious traditional meals, every bite
                tells a story.
            </p>

            <a href="#menu" class="hero-button">Explore Our Menu</a>

        </div>

        <div class="hero-image">
            <img src="images/hero.jpg" alt="Delicious Korean food">
        </div>

    </section>


    <!-- About Section -->
    <section class="about" id="about">

        <h2>Our Story</h2>

        <p>
            Seoul Bites brings the warmth and flavours of
            Korean cuisine to Tamil Nadu. We believe good
            food connects cultures, creates memories and
            brings people together.
        </p>

    </section>


    <!-- Menu Section -->
    <section class="menu" id="menu">

        <h2>Explore Our Menu</h2>

        <p>Discover your favourite Korean flavours.</p>

        <div class="menu-container">

            <div class="menu-card">
                <img src="images/bibimbap.jpg" alt="Bibimbap">
                <h3>Veg Bibimbap</h3>
                <p>₹199</p>
            </div>

            <div class="menu-card">
                <img src="images/tteokbokki.jpg" alt="Tteokbokki">
                <h3>Tteokbokki</h3>
                <p>₹179</p>
            </div>

            <div class="menu-card">
                <img src="images/Kimbab.jpg" alt="Kimbap">
                <h3>Korean Kimbap</h3>
                <p>₹159</p>
            </div>

            <div class="menu-card">
                <img src="images/friedrice.jpg" alt="Kimchi Fried Rice">
                <h3>Kimchi Fried Rice</h3>
                <p>₹189</p>
            </div>

            <div class="menu-card">
                <img src="images/chicken.jpg" alt="Korean Fried Chicken">
                <h3>Korean Fried Chicken</h3>
                <p>₹249</p>
            </div>

            <div class="menu-card">
                <img src="images/bingsu.jpg" alt="Purple Cloud Bingsu">
                <h3>Purple Cloud Bingsu</h3>
                <p>₹149</p>
            </div>

        </div>

    </section>
    <!-- Specials Section -->
    <section class="specials" id="specials">

        <h2>Our Special Experience</h2>

        <p>
            Every dish is prepared with love, fresh ingredients
            and authentic Korean-inspired flavours.
        </p>

        <a href="#menu">Discover More</a>

    </section>
    <!-- Restaurant Gallery -->
<section class="gallery" id="gallery">

    <h2>Moments at Seoul Bites</h2>

    <p>Good food, beautiful memories and unforgettable flavours.</p>

    <div class="gallery-container">

        <div class="gallery-item">
            <img src="images/Cream Cheese Garlic Bread.jpg" alt="Cheese Garlic Ppang">
        </div>

        <div class="gallery-item">
            <img src="images/Jajangmyeon.jpg" alt="Black bean noodles">
        </div>

        <div class="gallery-item">
            <img src="images/Japchae.jpg" alt="Japchae">
        </div>

    </div>

</section>

<!-- Location and Contact Section -->
<section class="location" id="contact">

    <h2>Visit Us</h2>

    <p class="location-subtitle">
        Your favourite Korean food destination in Chennai!
    </p>

    <div class="location-container">

        <div class="location-card">

            <h3>📍 Our Location</h3>

            <p>
                Seoul Bites Korean Restaurant,<br>
                Anna Nagar,<br>
                Chennai, Tamil Nadu – 600040.
            </p>

            <a href="https://www.google.com/maps/search/?api=1&query=Anna+Nagar+Chennai"
               target="_blank">
                View on Google Maps
            </a>

        </div>

        <div class="location-card">

            <h3>📞 Contact Us</h3>

            <p>Phone: +91 98765 43210</p>

            <p>Email: hello@seoulbites.com</p>

        </div>

        <div class="location-card">

            <h3>🕒 Opening Hours</h3>

            <p>Monday – Sunday</p>

            <p>11:00 AM – 10:00 PM</p>

            <p>Come and enjoy your favourite Korean dishes!</p>

        </div>

    </div>
</section>
    <!-- Footer -->
    <footer id="contact">

        <h2>SEOUL BITES</h2>

        <p>A Little Taste of Korea, A Lot of Love.</p>

        <p>Location: Chennai, Tamil Nadu</p>

        <p>Opening Hours: 11:00 AM – 10:00 PM</p>

        <p>© 2026 Seoul Bites. All Rights Reserved.</p>

    </footer>

</body>
</html>
```

style.css

```
/* General Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fffaf2;
    color: #292323;
}

/* Navigation Bar */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 7%;
    background-color: #fffaf2;
}

/* Website Logo */
.logo {
    font-size: 26px;
    font-weight: bold;
    color: #a52a2a;
    letter-spacing: 2px;
}

/* Navigation Links */
nav {
    display: flex;
    gap: 30px;
}

nav a {
    text-decoration: none;
    color: #292323;
    font-size: 15px;
    font-weight: 600;
    transition: 0.3s;
}

nav a:hover {
    color: #a52a2a;
}

/* Order Button */
.nav-button {
    text-decoration: none;
    background-color: #a52a2a;
    color: white;
    padding: 12px 23px;
    border-radius: 25px;
    font-size: 14px;
    font-weight: bold;
    transition: 0.3s;
}

.nav-button:hover {
    background-color: #762020;
}

/* Hero Section */
.hero {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 70px 7%;
    gap: 50px;
    min-height: 550px;
}

/* Hero Content */
.hero-content {
    flex: 1;
}

.welcome {
    color: #a52a2a;
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 2px;
    margin-bottom: 20px;
}

.hero-content h1 {
    font-size: 52px;
    line-height: 1.2;
    margin-bottom: 20px;
    color: #292323;
}

.hero-content h1 span {
    color: #a52a2a;
}

.hero-content > p:not(.welcome) {
    font-size: 17px;
    line-height: 1.8;
    color: #665d5d;
    margin-bottom: 30px;
    max-width: 500px;
}

/* Hero Button */
.hero-button {
    display: inline-block;
    text-decoration: none;
    background-color: #a52a2a;
    color: white;
    padding: 15px 28px;
    border-radius: 30px;
    font-weight: bold;
    transition: 0.3s;
}

.hero-button:hover {
    background-color: #762020;
    transform: translateY(-3px);
}

/* Hero Image */
.hero-image {
    flex: 1;
}

.hero-image img {
    width: 100%;
    height: 400px;
    object-fit: cover;
    border-radius: 20px;
}

/* About Section */
.about {
    padding: 80px 10%;
    text-align: center;
    background-color: #f8eee3;
}

.about h2 {
    font-size: 36px;
    color: #a52a2a;
    margin-bottom: 25px;
}

.about p {
    max-width: 750px;
    margin: auto;
    font-size: 17px;
    line-height: 1.9;
    color: #665d5d;
}
/* Menu Section */
.menu {
    padding: 80px 7%;
    text-align: center;
    background-color: #fffaf2;
}

.menu h2 {
    font-size: 36px;
    color: #a52a2a;
    margin-bottom: 15px;
}

.menu > p {
    font-size: 16px;
    color: #665d5d;
    margin-bottom: 40px;
}

/* Menu Container */
.menu-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 30px;
}

/* Menu Cards */
.menu-card {
    width: 300px;
    background-color: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
    transition: 0.3s;
}

.menu-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
}

.menu-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
}

.menu-card h3 {
    font-size: 21px;
    margin: 18px 10px 10px;
    color: #292323;
}

.menu-card p {
    font-size: 19px;
    font-weight: bold;
    color: #a52a2a;
    margin-bottom: 20px;
}

/* Special Experience Section */
.specials {
    background-color: #8f2424;
    color: #fffaf2;
    padding: 75px 10%;
    text-align: center;
}

.specials h2 {
    font-size: 36px;
    margin-bottom: 20px;
}

.specials p {
    font-size: 17px;
    line-height: 1.8;
    max-width: 650px;
    margin: 0 auto 30px;
    color: #f5e4d8;
}

.specials a {
    display: inline-block;
    text-decoration: none;
    background-color: #fffaf2;
    color: #8f2424;
    padding: 14px 30px;
    border-radius: 30px;
    font-weight: bold;
    transition: 0.3s;
}

.specials a:hover {
    background-color: #e9c9b5;
    transform: translateY(-3px);
}
/* Footer Section */
footer {
    background-color: #292323;
    color: #fffaf2;
    padding: 45px 7%;
    text-align: center;
}

footer h2 {
    font-size: 27px;
    color: #e6a09a;
    letter-spacing: 2px;
    margin-bottom: 15px;
}

footer p {
    font-size: 14px;
    margin-bottom: 12px;
    color: #e5d9d2;
}

footer p:last-child {
    margin-top: 25px;
    font-size: 13px;
    color: #b9aaa3;
}
/* Responsive Design */

/* Tablets and Small Laptops */
@media screen and (max-width: 992px) {

    header {
        padding: 20px 4%;
    }

    nav {
        gap: 15px;
    }

    .hero {
        padding: 50px 5%;
        gap: 30px;
    }

    .hero-content h1 {
        font-size: 40px;
    }

    .menu-card {
        width: 280px;
    }
}


/* Mobile Devices */
@media screen and (max-width: 768px) {

    header {
        flex-direction: column;
        gap: 20px;
    }

    nav {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
        padding: 40px 6%;
    }

    .hero-content h1 {
        font-size: 35px;
    }

    .hero-content > p:not(.welcome) {
        margin-left: auto;
        margin-right: auto;
    }

    .hero-image {
        width: 100%;
    }

    .hero-image img {
        height: 300px;
    }

    .menu-container {
        flex-direction: row;
        justify-content: center;
    }

    .menu-card {
        width: 100%;
        max-width: 350px;
    }

    .about {
        padding: 55px 7%;
    }

    .specials {
        padding: 55px 7%;
    }
}


/* Small Mobile Devices */
@media screen and (max-width: 480px) {

    .logo {
        font-size: 22px;
    }

    .nav-button {
        padding: 10px 20px;
    }

    .hero-content h1 {
        font-size: 30px;
    }

    .hero-content > p:not(.welcome) {
        font-size: 15px;
    }

    .about h2,
    .menu h2,
    .specials h2 {
        font-size: 28px;
    }

    .menu-card img {
        height: 200px;
    }

    footer {
        padding: 35px 5%;
    }
}
/* Restaurant Gallery */

.gallery {
    padding: 80px 7%;
    text-align: center;
    background-color: #f8eee3;
}

.gallery h2 {
    font-size: 36px;
    color: #a52a2a;
    margin-bottom: 15px;
}

.gallery > p {
    font-size: 16px;
    color: #665d5d;
    margin-bottom: 40px;
}

/* Gallery Flexbox */

.gallery-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.gallery-item {
    flex: 1 1 280px;
    max-width: 350px;
    height: 250px;
    overflow: hidden;
    border-radius: 15px;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s;
}

.gallery-item:hover img {
    transform: scale(1.1);
}
/* Location Section */

.location {
    padding: 80px 7%;
    text-align: center;
    background-color: #fffaf2;
}

.location h2 {
    font-size: 36px;
    color: #a52a2a;
    margin-bottom: 15px;
}

.location-subtitle {
    color: #665d5d;
    margin-bottom: 40px;
}

/* Location Cards */

.location-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.location-card {
    flex: 1 1 250px;
    max-width: 350px;
    background-color: #f8eee3;
    padding: 30px 20px;
    border-radius: 15px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.07);
    transition: 0.3s;
}

.location-card:hover {
    transform: translateY(-6px);
}

.location-card h3 {
    color: #a52a2a;
    margin-bottom: 20px;
    font-size: 21px;
}

.location-card p {
    color: #665d5d;
    line-height: 1.8;
    font-size: 15px;
    margin-bottom: 12px;
}

.location-card a {
    display: inline-block;
    margin-top: 15px;
    background-color: #a52a2a;
    color: white;
    text-decoration: none;
    padding: 11px 20px;
    border-radius: 25px;
    font-size: 14px;
}

.location-card a:hover {
    background-color: #762020;
}
```


## OUTPUT

Home
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/38339fcc-13cd-474d-9a2f-d078088c3a90" />

About
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7b099415-7177-4942-89f3-a26a2b27183f" />

Our Menu
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e716978a-2b46-402b-8d6c-3c6459432800" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5823e35d-1e8c-4755-b0fc-65835b62bea8" />

Special
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d54efa19-ba26-4474-94d6-e63d3d601fdb" />

Gallery
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fd9007f9-1723-4141-b082-fc35a61e289c" />

Contact
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/71c7e1af-db01-4d1e-90b1-5a4c31b1e9a8" />

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
