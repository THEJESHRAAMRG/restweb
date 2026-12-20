# Ex.05 Complex Problem: Restaurant Website
## Date: 30.11.26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TVK GRAND</title>
    <link rel="stylesheet" href="home.css">
</head>
<body class="home-page">

    <header>
        <h1>TVK GRAND</h1>
        <p>The Authentic Flavour!</p>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Food Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main class="home-content">
        <h2>Where Every Meal Feels Special.</h2>
        <p>Welcome to TVK GRAND, where delicious food, warm hospitality, and unforgettable dining experiences come together.</p>
        <img src="Restaurant_interior.jpg" alt="TVK GRAND">
    </main>

</body>
</html>

home.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding-bottom: 60px;
    font-family:Arial,sans-serif;
    background: rgb(115, 166, 177);
}

header {
    background: rgb(134, 95, 134);
    color: white;
    text-align: center;
    padding: 15px;
}

header h1 {
    margin: 0;
    font-size: 36px;
}

header p {
    font-size: 20px;
}

nav a {
    display: inline-block;
    color: white;
    text-decoration: none;
    padding: 12px 18px;
}

nav a:hover {
    background: gold;
    color: black;
}

.home-content {
    text-align: center;
    padding: 40px 20px;
}

.home-content h2 {
    font-size: 32px;
}

.home-content p {
    font-size: 20px;
    line-height: 1.5;
}

.home-content img {
    width: 80%;
    max-width: 850px;
    max-height: 430px;
    object-fit: cover;
    border-radius: 10px;
}

footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    background: rgb(187, 118, 187);
    color: white;
    text-align: center;
    padding: 15px;
}
body{
    zoom: 90%;
}

menu.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Menu - TVK GRAND</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

    <header>
        <h1>TVK GRAND</h1>
        <p>The Authentic Flavour!</p>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Food Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <h2>Our Food Menu</h2>

    <main class="food-grid">
        <div class="food-card">
            <img src="Panner_photo.jpg" alt="Paneer Butter Masala">
            <h3>Paneer Butter Masala</h3>
            <p>Rs 399</p>
        </div>

        <div class="food-card">
            <img src="Butter chicken masala_photo.jpg" alt="Butter Chicken">
            <h3>Butter Chicken Masala</h3>
            <p>Rs 550</p>
        </div>

        <div class="food-card">
            <img src="Masala dosa_photo.jpg" alt="Masala Dosa">
            <h3>Masala Dosa</h3>
            <p>Rs 299</p>
        </div>

        <div class="food-card">
            <img src="Chicken biriyani_photo.jpg" alt="Chicken Biriyani">
            <h3>Chicken Biriyani</h3>
            <p>Rs 599</p>
        </div>

        <div class="food-card">
            <img src="Mutton biriyani_photo.jpg" alt="Mutton Biriyani">
            <h3>Mutton Biriyani</h3>
            <p>Rs 799</p>
        </div>

        <div class="food-card">
            <img src="Chicken noodles_photo.jpg" alt="Chicken Noodles">
            <h3>Chicken Noodles</h3>
            <p>Rs 650</p>
        </div>

        <div class="food-card">
            <img src="Naan_photo.jpg" alt="Garlic Naan">
            <h3>Garlic Naan</h3>
            <p>Rs 250</p>
        </div>

        <div class="food-card">
            <img src="Gulab Jamun_photo.jpg" alt="Gulab Jamun">
            <h3>Gulab Jamun</h3>
            <p>Rs 150</p>
        </div>
    </main>

    <footer>R G THEJESH RAAM &copy; 26018315</footer>

</body>
</html>

menu.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding-bottom: 60px;
    font-family:Arial,sans-serif;
    background: rgb(54, 96, 100);
    color: white;
}

header {
    background: rgb(134, 95, 134);
    text-align: center;
    padding: 15px;
}

header h1 {
    margin: 0;
    font-size: 36px;
}

nav a {
    display: inline-block;
    color: white;
    text-decoration: none;
    padding: 12px 18px;
}

nav a:hover {
    background: gold;
    color: black;
}

h2 {
    text-align: center;
    font-size: 30px;
    margin: 25px;
}

.food-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 20px;
    padding: 20px;
}

.food-card {
    background: rgb(207, 102, 11);
    text-align: center;
    padding: 15px;
    border-radius: 10px;
}

.food-card img {
    width: 100%;
    height: 165px;
    object-fit: cover;
    border-radius: 7px;
}

.food-card h3 {
    font-size: 21px;
}

.food-card p {
    font-size: 19px;
    font-weight: bold;
}

footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    background: rgb(187, 118, 187);
    text-align: center;
    padding: 15px;
}
body{
    zoom: 80%;
}

administration.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration - TVK GRAND</title>
    <link rel="stylesheet" href="administration.css">
</head>
<body>

    <header>
        <h1>TVK GRAND</h1>
        <p>The Authentic Flavour!</p>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Food Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <h2>Our Administration</h2>

    <main class="team-grid">
        <div class="team-card">
            <img src="Thejesh Raam R G.photo.jpeg" alt="Thejesh Raam">
            <h3>R G THEJESH RAAM</h3>
            <p>CEO</p>
        </div>

        <div class="team-card">
            <img src="TVK1.jpg" alt="Selvakumar">
            <h3>SELVAKUMAR</h3>
            <p>General Manager</p>
        </div>

        <div class="team-card">
            <img src="TVK2.jpg" alt="Vijay">
            <h3>VIJAY</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="team-card">
            <img src="TVK3.jpg" alt="Leo">
            <h3>LEO</h3>
            <p>Head Chef</p>
        </div>

        <div class="team-card">
            <img src="TVK4.jpg" alt="Sanjay">
            <h3>SANJAY</h3>
            <p>Sous Chef</p>
        </div>

        <div class="team-card">
            <img src="TVK5.jpg" alt="Joseph">
            <h3>JOSEPH</h3>
            <p>Assistant Chef</p>
        </div>

        <div class="team-card">
            <img src="TVK6.jpg" alt="Aadhav">
            <h3>AADHAV</h3>
            <p>Restaurant Supervisor</p>
        </div>

        <div class="team-card">
            <img src="TVK7.jpg" alt="Anand">
            <h3>ANAND</h3>
            <p>HR Manager</p>
        </div>
    </main>

</body>
</html>

administration.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding-bottom: 60px;
    font-family:sans-serif;
    background: rgb(72, 182, 195);
}

header {
    background: rgb(134, 95, 134);
    color: white;
    text-align: center;
    padding: 15px;
}

header h1 {
    margin: 0;
    font-size: 36px;
}

nav a {
    display: inline-block;
    color: white;
    text-decoration: none;
    padding: 12px 18px;
}

nav a:hover {
    background: gold;
    color: black;
}

h2 {
    text-align: center;
    font-size: 28px;
    margin: 25px;
}

.team-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(205px, 1fr));
    gap: 20px;
    padding: 20px;
}

.team-card {
    background: rgb(207, 102, 11);
    color: white;
    text-align: center;
    padding: 15px;
    border-radius: 10px;
}

.team-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 7px;
}

.team-card h3 {
    font-size: 18px;
}

.team-card p {
    font-size: 15px;
}

footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    background: rgb(187, 118, 187);
    color: white;
    text-align: center;
    padding: 15px;
}
body{
    zoom: 80%;
}

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact - TVK GRAND</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <header>
        <h1>TVK GRAND</h1>
        <p>The Authentic Flavour!</p>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Food Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <h2>Contact Us</h2>

    <main>
        <div class="contact-card">
            <p><strong>Address:</strong> No:14, Anna Nagar East, Chennai - 600001</p>
            <p><strong>Phone:</strong> +91 9654328912</p>
            <p><strong>Email:</strong> tvkgrand@gmail.com</p>
        </div>
    </main>

</body>
</html>

contact.css

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding-bottom: 60px;
    font-family:sans-serif;
    background: rgb(126, 134, 139);
}

header {
    background: rgb(134, 95, 134);
    color: white;
    text-align: center;
    padding: 15px;
}

header h1 {
    margin: 0;
    font-size: 36px;
}

nav a {
    display: inline-block;
    color: white;
    text-decoration: none;
    padding: 12px 18px;
}

nav a:hover {
    background: gold;
    color: black;
}

h2 {
    text-align: center;
    font-size: 30px;
    margin: 30px;
}

.contact-card {
    background: rgb(134, 95, 134);
    color: white;
    max-width: 720px;
    margin: 30px auto;
    padding: 25px;
    border-radius: 10px;
    font-size: 20px;
    line-height: 1.7;
    overflow-wrap: anywhere;
}

footer {
    position: fixed;
    bottom: 0;
    width: 100%;
    background: rgb(187, 118, 187);
    color: white;
    text-align: center;
    padding: 15px;
}

@media (max-width: 600px) {
    .contact-card {
        margin: 20px;
        padding: 18px;
    }
}
body{
    zoom: 90%;
}
```

## OUTPUT:
![alt text](<Screenshot (51).png>)
![alt text](<Screenshot (52).png>)
![alt text](<Screenshot (53).png>)
![alt text](<Screenshot (54).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
