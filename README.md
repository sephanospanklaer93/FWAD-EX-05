Ex.05 Complex Problem: Restaurant Website
04-12-2026
AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:
homepage.html
```
<html>
<head>
    <title>Olive Table - Home</title>
    <link rel="stylesheet" href="homepage.css">
</head>

<body>


    <div class="header">

        <div class="logo">
            OLIVE TABLE.
        </div>

        <div class="navbar">
            <a href="homepage.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </div>

    </div>

    <div class="content">

        <div class="hero">

            <div class="hero-content">

                <p class="tagline">FRESH • DELICIOUS • MADE WITH LOVE</p>

                <h1>Good Food.<br>Great Moments.</h1>

                <h3 class="description">
                    Welcome to Olive Table, where every meal is prepared
                    with fresh ingredients and delicious flavours.
                    We bring people together through great food.
                </h3>

                <a href="menu.html" class="btn-primary">Explore Our Menu</a>

                <a href="contact.html" class="btn-secondary">Contact Us</a>

            </div>

            <div class="hero-image">
                <img src="olive.jpg"
                alt="Delicious food">
            </div>

        </div>


        <div class="features">

            <div class="feature-card">
                <h3>Fresh Ingredients</h3>
                <p>We use fresh and quality ingredients in every dish.</p>
            </div>

            <div class="feature-card">
                <h3>Expert Chefs</h3>
                <p>Our chefs prepare tasty food with care and creativity.</p>
            </div>

            <div class="feature-card">
                <h3>Best Experience</h3>
                <p>Enjoy delicious food with your family and friends.</p>
            </div>

        </div>

    </div>


    <div class="footer">

        <p>&copy; 2026 SEPHANO SPANKLAER S (26011253)</p>

    </div>

</body>
</html>
```
homepage.css
```

body {
    margin: 0px;
    padding: 0px;
    font-family: Arial;
}

.header {
    background-color: DarkOliveGreen;
    color: white;
    height: 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 50px;
    position: fixed;
    width: 100%;
    box-sizing: border-box;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: rgb(174, 189, 149);
}

.navbar a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
}

.navbar a:hover {
    color: olive;
}

.content {
    padding-top: 70px;
    padding-bottom: 70px;
}

.content h3 {
    color: OliveDrab;
}

.hero {
    background-color: rgb(229, 234, 217);
    display: flex;
    padding: 70px;
}

.tagline {
    color: OliveDrab;
    font-weight: bold;
}

.hero h1 {
    font-size: 45px;
    color: DarkGreen;
}

.description {
    padding: 5px;
}

.hero-image img {
    width: 600px;
    height: 400px;
    border-radius: 10px;
}


.btn-primary {
    background-color: darkolivegreen;
    color: white;
    padding: 20px;
    text-decoration: none;
    display: inline-block;

}

.btn-secondary {
    color: olive;
    padding: 20px;
    text-decoration: none;
    display: inline-block;
}


.features {
    background-color: oldlace;
    display: flex;
    padding: 50px;
}

.feature-card {
    padding: 25px;
    text-align: center;
    width: 30%;
}

.feature-card h3 {
    color: olivedrab;
}

.footer {
  background-color: DarkOliveGreen;
  color: white;
  position: fixed;
  bottom: 0;
  width: 100%;
  text-align: center;
  padding: 18px; 
  font-size: 13px;
}

```
menu.html
```

<html>
<head>
    <title>Olive Table - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>

<body>

    <div class="header">

        <div class="logo">
            OLIVE TABLE.
        </div>

        <div class="navbar">
            <a href="homepage.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </div>

    </div>


    <div class="content">

        <h1>MENU</h1>

        <div class="food-list">

            <div class="food">
                <img src="pizza.jpg">
                <h2>Pizza</h2>
                <p>Fresh pizza with cheese and tomato sauce.</p>
                <h3>Rs. 349</h3>
            </div>

            <div class="food">
                <img src="paratha.jpg">
                <h2>Malabar Parotta</h2>
                <p>Classic, flaky, multi-layered South Indian flatbread.</p>
                <h3>Rs. 99</h3>
            </div>

            <div class="food">
                <img src="chicken.jpg">
                <h2>Chicken Parmesan</h2>
                <p>Crispy chicken with cheese and tomato sauce</p>
                <h3>Rs. 429</h3>
            </div>

            <div class="food">
                <img src="shawarma.jpg">
                <h2>Shawarma</h2>
                <p>Spiced, spit-roasted meat wrapped in warm flatbread with crisp veggies and garlic sauce.</p>
                <h3>Rs. 299</h3>
            </div>

            <div class="food">
                <img src="garlic.jpg">
                <h2>Garlic Bread</h2>
                <p>Toasted bread with garlic butter and herbs</p>
                <h3>Rs. 249</h3>
            </div>

            <div class="food">
                <img src="grilled.jpg">
                <h2>Grilled Kebabs</h2>
                <p>Grilled pieces seasoned with tasty spices.</p>
                <h3>Rs. 449</h3>
            </div>

            <div class="food">
                <img src="ramen.jpg">
                <h2>Ramen</h2>
                <p>Japanese noodles served in hot broth with vegetables and tasty toppings.</p>
                <h3>Rs. 249</h3>
            </div>

            <div class="food">
                <img src="cheese.jpeg">
                <h2>Lemon Cheesecake</h2>
                <p>Creamy cheesecake with a refreshing lemon flavour</p>
                <h3>Rs. 229</h3>
            </div>

            <div class="food">
                <img src="garden.jpg">
                <h2>Garden Salad</h2>
                <p>Fresh vegetables with homemade dressing.</p>
                <h3>Rs. 149</h3>
            </div>

            <div class="food">
                <img src="burger.jpg">
                <h2>Veg Burger</h2>
                <p>Fresh vegetable burger with cheese and sauce.</p>
                <h3>Rs. 149</h3>
            </div>

        </div>

    </div>


    <div class="footer">
        <p>&copy; 2026 SEPHANO SPANKLAER S(26011253)</p>
    </div>

</body>
</html>

```
menu.css
```

body {
    margin: 0px;
    padding: 0px;
    font-family: Arial, sans-serif;
}

.header {
    background-color: DarkOliveGreen;
    color: white;
    height: 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 50px;
    position: fixed;
    width: 100%;
    box-sizing: border-box;
}
.logo {
    font-size: 24px;
    font-weight: bold;
    color: rgb(174, 189, 149);
}

.navbar a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
}

.navbar a:hover {
    color: olive;
}

.content {
    padding-top: 200px;
    padding-bottom: 320px;
    background-image: url(bckg.jpg);
    background-size: 100%;
}

.content h1 {
    color: oldlace;
    text-align: center;
    font-size: 50px;
    margin: 20px;
}

.food-list {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    padding-top: 40px;
}

.food {
    background-color: oldlace;
    width: 200px;
    padding: 10px;
    text-align: center;
    border-radius: 10px;
}

.food img {
    width: 100%;
    height: 140px;
    border-radius: 5px;
}

.food h2 {
    font-size: 20px;
    color: olivedrab;
}

.food p {
    font-size: 13px;
    color: seagreen;
}

.food h3 {
    color: green;
    font-size: 17px;
}

.footer {
  background-color: darkolivegreen;
  color: white;
  position: fixed;
  bottom: 0px;
  width: 100%;
  text-align: center;
  padding: 18px; 
  font-size: 13px;
}
```
administration.html
```
<html>
<head>
    <title>Olive Table - Administration</title>
    <link rel="stylesheet" href="administration.css">
</head>

<body>
    <div class="header">

        <div class="logo">
            OLIVE TABLE.
        </div>

        <div class="navbar">
            <a href="homepage.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </div>

    </div>
    
    <br>
    <br>

    <div class="content">

        <h1>OUR ADMINISTRATION TEAM</h1>

        <p class="intro">
            Meet the people behind Olive Table
        </p>


        <div class="team">

            <div class="member-card">
                <img src="jan.jpg" alt="Owner">
                <h2>SEPHANO SPANKLAER S</h2>
                <p>Founder & Owner</p>
            </div>

            <div class="member-card">
                <img src="chris.jpg" alt="CEO">
                <h2>Chris Hemsworth</h2>
                <p>CEO</p>
            </div>

            <div class="member-card">
                <img src="tobey.jpg" alt="Marketing Manager">
                <h2>Tobey Maguire</h2>
                <p>Marketing Manager</p>
            </div>

            <div class="member-card">
                <img src="andrew.jpg" alt="Operations Manager">
                <h2>Andrew Garfield</h2>
                <p>Operations Manager</p>
            </div>

            <div class="member-card">
                <img src="tom.jpg" alt="HR Manager">
                <h2>Tom Holland</h2>
                <p>HR Manager</p>
            </div>

            <div class="member-card">
                <img src="robertt.jpg" alt="Chef">
                <h2>Robert Downey jr</h2>
                <p>Executive Chef</p>
            </div>

        </div>

    </div>

    <div class="footer">
        <p>&copy; 2026 SEPHANO SPANKLAER S (26011253)</p>
    </div>

</body>
</html>
```
administration.css
```
body {
    margin: 0px;
    padding: 0px;
    font-family: Arial;
}

.header {
    background-color: darkolivegreen;
    color: white;
    height: 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 50px;
    position: fixed;
    width: 100%;
    box-sizing: border-box;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: rgb(174, 189, 149);
}

.navbar a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
}

.navbar a:hover {
    color: olive;
}

.content {
    padding-top: 150px;
    padding-bottom: 250px;
    background-image: url(bckg.jpg);
    background-size: 100%;
}

.content h1 {
    color: oldlace;
    text-align: center;
    font-size: 40px;
    margin: 25px;
}

.intro {
    color: white;
    text-align: center;
    font-size: 17px;
    padding-bottom: 25px;
}

.team {
    display: flex;
    gap: 20px;
    padding: 25px;
}

.member-card {
    background-color: oldlace;
    width: 15%;
    padding: 20px;
    text-align: center;
    border-radius: 10px;
}

.member-card img {
    width: 165px;
    height: 165px;
    border-radius: 50%;
}

.member-card h2 {
    color: darkgreen;
    font-size: 18px;
}

.member-card p {
    color: stalegrey;
    font-size: 14px;
}

.footer {
  background-color: darkolivegreen;
  color: white;
  position: fixed;
  bottom: 0px;
  width: 100%;
  text-align: center;
  padding: 18px; 
  font-size: 13px;
}
```
contact.html
```

<html>
<head>
    <title>Olive Table - Contact Us</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>

    <div class="header">

        <div class="logo">
            OLIVE TABLE.
        </div>

        <div class="navbar">
            <a href="homepage.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </div>

    </div>

    <div class="content"> 

        <h1>CONTACT US</h1>

        <p class="intro">
            We would love to hear from you!
            Feel free to contact us for any enquiries.
        </p>


        <div class="contact-box">

            <h2>Get In Touch</h2>

            <div class="details">

                <h3>Our Address</h3>
                <p>153, Dubai kurukku sandhu</p>
                <p>Thandalam</p>
                <p>Melur</p>

                <h3>Email Address</h3>
                <p>
                    olivetable@gmail.com
                </p>

                <h3>Phone Number</h3>
                <p>
                    9999966666
                </p>

            </div>

        </div>


        <div class="message">

            <h2>Thank You!</h2>

            <p>
                Thank you for choosing Olive Table.
                We look forward to serving you soon!
            </p>

        </div>

    </div>

    <div class="footer">

        <p>&copy; 2026 SEPHANO SPANKLAER S M (26011253)</p>

    </div>

</body>
</html>

```
contact.css
```
body {
    margin: 0px;
    padding: 0px;
    font-family: Arial;
}


.header {
    background-color: darkolivegreen;
    color: white;
    height: 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 50px;
    position: fixed;
    top: 0px;
    left: 0px;
    width: 100%;
    box-sizing: border-box;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: rgb(174, 189, 149);
}

.navbar a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
}

.navbar a:hover {
    color: olive;
}

.content {
    background-color: rgb(229, 234, 217);
    margin-top: 100px;
    padding: 20px;
    padding-bottom: 70px;
}

.content h1 {
    text-align: center;
    color: darkgreen;
    font-size: 40px;
}

.intro {
    text-align: center;
    color: seagreen;
    font-size: 16px;
}

.contact-box {
    background-color: oldlace;
    width: 50%;
    margin: 40px;
    padding: 30px;
    text-align: center;
    border-radius: 10px;
}

.contact-box h2 {
    color: darkgreen;
    font-size: 28px;
}

.details h3 {
    color: olivedrab;
    margin-top: 25px;
}

.details p {
    color: black;
    font-size: 16px;
}

.message {
    text-align: center;
    padding: 20px;
}

.message h2 {
    color: black;
}

.message p {
    color: stalegrey;
}

.footer {
  background-color: darkolivegreen;
  color: white;
  position: fixed;
  bottom: 0;
  width: 100%;
  text-align: center;
  padding: 18px; 
  font-size: 13px;
}
```
OUTPUT:
HOMEPAGE
<img width="1442" height="672" alt="image" src="https://github.com/user-attachments/assets/7245fdcf-73b4-44e9-b68b-5d333d27fa84" />
MENU
<img width="1438" height="637" alt="image" src="https://github.com/user-attachments/assets/b5058e7d-3f07-407a-8b73-3ae9680a6e7f" />
ADMINISTRATION
<img width="1512" height="672" alt="image" src="https://github.com/user-attachments/assets/d86f8d8f-9740-4dd2-a839-eb481e39daf5" />
CONTACT
<img width="937" height="412" alt="image" src="https://github.com/user-attachments/assets/e6e9212d-9621-40bb-a8f2-85fe37b35b30" />
RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
