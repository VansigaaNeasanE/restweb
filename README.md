# Ex.05 Complex Problem: Restaurant Website
## Date:

5/12/26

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

<html>
<head>
    <title>BORA NO HANA</title>
    <link rel="stylesheet" href="home.css">
</head>

<body>

    <div class="main">

        <img src="background.png" class="bg">

        <h1 class="ti">BORA NO HANA</h1>

        <h2 class="tag">A Little Seoul in Every Bite.</h2>

        <p class="about">
            Welcome to Bora No Hana! Experience the delightful
            flavours of Korean cuisine in a cozy and welcoming
            atmosphere. From traditional Korean favourites to
            delicious treats, we bring a little taste of Korea
            to your table.
        </p>

        <div class="interior">

            <img src="interior1.png">

            <img src="interior2.png">

        </div>

    </div>

    <div class="top-bar">

        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>

    </div>

    <div class="foot">
        VANSIGAA NEASAN E (26008707)
    </div>

</body>
</html>

home.css

body {
    margin: 0;
}

a {
    color: #49332D;
    text-decoration: none;
    font-family: Cambria, Georgia, serif;
}

.main {
    height: 700px;
    position: relative;
}

.bg {
    position: absolute;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.ti {
    position: absolute;
    top: 15%;
    left: 5%;
    font-size: 65px;
    color: #8D2635;
    font-family: Verdana, sans-serif;
}

.tag {
    position: absolute;
    top: 27%;
    left: 6%;
    color: #49332D;
    font-size: 25px;
}

.interior {
    display: flex;
    justify-content: space-evenly;
    gap: 30px;
    position: absolute;
    top: 52%;
    left: 5%;
    width: 90%;
}

.interior img {
    width: 45%;
    height: 260px;
    object-fit: cover;
    border-radius: 12px;
}

.about {
    position: absolute;
    top: 43%;
    left: 10%;
    text-align: center;
    width: 80%;
    font-size: 18px;
    color: #49332D;
}

.top-bar {
    display: flex;
    justify-content: space-evenly;
    position: fixed;
    top: 2%;
    right: 1%;
    width: 50%;
    padding: 10px 0;
    background-color: #F5E8D0;
    border-radius: 8px;
    z-index: 10;
}

.top-bar a {
    padding: 8px 12px;
    border-radius: 5px;
}

.top-bar a:hover {
    background-color: #8D2635;
    color: white;
}

.foot {
    display: flex;
    justify-content: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: #F5E8D0;
    color: #49332D;
}

menu.html

<html>
<head>
    <title>MENU</title>
    <link rel="stylesheet" href="menu.css">
</head>

<body>

    <div class="main">

        <img src="background.png" class="bg">

        <h1 class="ti">MENU</h1>

        <div class="food-items">

            <div class="card">
                <img src="tteokbokki.jpe">
                <h2>Tteokbokki</h2>
                <p>Rs. 190</p>
            </div>

            <div class="card">
                <img src="bibimbap.jpe">
                <h2>Bibimbap</h2>
                <p>Rs. 180</p>
            </div>

            <div class="card">
                <img src="japchae.jpe">
                <h2>Japchae</h2>
                <p>Rs. 200</p>
            </div>

            <div class="card">
                <img src="buldak.jpe">
                <h2>Buldak</h2>
                <p>Rs. 220</p>
            </div>

            <div class="card">
                <img src="mandu.jpe">
                <h2>Mandu</h2>
                <p>Rs. 170</p>
            </div>

            <div class="card">
                <img src="kimchi.jpe">
                <h2>Kimchi Jjigae</h2>
                <p>Rs. 210</p>
            </div>

            <div class="card">
                <img src="hotteok.jpe">
                <h2>Hotteok</h2>
                <p>Rs. 150</p>
            </div>

            <div class="card">
                <img src="bingsu.jpe">
                <h2>Bingsu</h2>
                <p>Rs. 200</p>
            </div>

        </div>
    </div>

    <div class="top-bar">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <div class="foot">
        VANSIGAA NEASAN E (26008707)
    </div>

</body>
</html>

menu.css

body {
    margin: 0;
}

a {
    color: black;
    text-decoration: none;
    font-family: Cambria, Georgia, serif;
}

.main {
    height: 700px;
    position: relative;
}

.bg {
    position: absolute;
    width: 100%;
    height: 100%;
    object-fit: cover;
}
    
.ti {
    position: absolute;
    top: 13%;
    left: 3%;
    font-size: 80px;
    color: #8D2635;
    font-family: Verdana, sans-serif;
}

.food-items {
    display: flex;
    flex-wrap: nowrap;
    justify-content: space-evenly;
    gap: 10px;
    position: relative;
    top: 40%;
    padding: 0 2%;
}

.card {
    width: 145px;
    padding: 15px;
    text-align: center;
    background-color: #f8f5d9;
    border-radius: 12px;
    flex-shrink: 1;
    min-width: 0;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 10px;
}

.card h2 {
    font-size: 22px;
}

.card p {
    font-size: 16px;
}

.top-bar {
    display: flex;
    justify-content: space-evenly;
    position: fixed;
    top: 2%;
    right: 1%;
    width: 50%;
    padding: 10px 0;
    background-color: #F5E8D0;
    border-radius: 8px;
    z-index: 10;
}

.top-bar a {
    padding: 8px 12px;
    border-radius: 5px;
}

.top-bar a:hover {
    background-color: #8D2635;
    color: white;
}

.foot {
    display: flex;
    justify-content: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: rgb(244, 197, 177);
}

admin.html


<html>
<head>
    <title>Our Team</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <div class="main">
        
        <img src="background.png" class="bg">

        <div class="top-bar">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>MEET OUR TEAM!</h1>
        <p class="subtitle">The people behind our little Seoul</p>

        <div class="team">

            <div class="member">
                <img src="vansi.jpeg">
                <h2>Vansigaa Neasan E</h2>
                <h3>CEO</h3>
            </div>

            <div class="member">
                <img src="natori.png">
                <h2>Natori</h2>
                <h3>Marketing Manager</h3>
            </div>

            <div class="member">
                <img src="chuuya.jpe">
                <h2>Chuuya Nakahara</h2>
                <h3>HR Manager</h3>
            </div>

            <div class="member">
                <img src="maomao.jpe">
                <h2>Maomao</h2>
                <h3>Executive Chef</h3>
            </div>

            <div class="member">
                <img src="miku.jpe">
                <h2>Hatsune Miku</h2>
                <h3>Customer Service Manager</h3>
            </div>
        </div>
    </div>

</body>
</html>

admin.css

body {
    margin: 0;
}


.main {
    position: relative;
}

.bg {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.top-bar {
    position: fixed;
    top: 2%;
    display: flex;
    justify-content: space-evenly;
    top: 20px;
    right: 20px;
    width: 50%;
    padding: 10px 0;
    background-color: #F5E8D0;
    border-radius: 8px;
    z-index: 1;
}

.top-bar a {
    color: #49332D;
    text-decoration: none;
    font-family: Cambria, Georgia, serif;
    padding: 8px 12px;
    border-radius: 5px;
}

.top-bar a:hover {
    background-color: #8D2635;
    color: white;
}

h1 {
    position: absolute;
    top: 3%;
    color: #6b2525;
    margin-bottom: 10px;
}

.subtitle {
    position: absolute;
    top: 8%;
    color: #765b4b;
    margin-bottom: 40px;
}

.team {
    position: absolute;
    top:20%;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.member {
    background-color: #F5E8D0;
    width: 200px;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 10px #d6c7b8;
}

.member img {
    width: 130px;
    height: 130px;
    border-radius: 50%;
    object-fit: cover;
}

.member h2 {
    color: #6b2525;
    font-size: 20px;
}

.member h3 {
    color: #a45b42;
    font-size: 15px;
}

contact.html


<!DOCTYPE html>
<html>
<head>
    <title>Contact - Bora No Hana</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>
    <div class="main">

        <img src="background.png" class="bg">



        <div class="top-bar">

            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>

        </div>

        <div class="contact">
            <h1>CONTACT</h1>

            <div class="details">
                <h3>Visit us at:</h3>
                <p>Bora No Hana</p>
                <p>12 Myeongdong Street, Seoul, South Korea</p>

                <h3>Phone:</h3>
                <p>+82 2-000-0000</p>

                <h3>Email ID:</h3>
                <p>boranohana@gmail.com</p>
            </div>
        </div>
    </div>

</body>
</html>

contact.css


body {
    margin: 0;
    font-family: Arial;
}

.main {
    min-height: 700px;
    position: relative;
}

.bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    z-index: 0;
}

.top-bar {
    display: flex;
    justify-content: space-evenly;
    position: fixed;
    top: 2%;
    right: 1%;
    width: 50%;
    padding: 10px 0;
    background-color: #F5E8D0;
    border-radius: 8px;
    z-index: 10;
}

.top-bar a {
    color: #49332D;
    text-decoration: none;
    font-family: Cambria, Georgia, serif;
    padding: 8px 12px;
    border-radius: 5px;
}

.top-bar a:hover {
    background-color: #8D2635;
    color: white;
}

.contact {
    position: relative;
    z-index: 1;
    text-align: center;
    padding: 50px;
}

h1 {
    font-size: 55px;
    color: #762f35;
    letter-spacing: 5px;
}

.details {
    background-color: #F5E8D0;
    padding: 30px;
    margin: 30px auto;
    width: 60%;
    border-radius: 10px;
}

h3 {
    color: #9b4545;
    margin-top: 25px;
}

p {
    font-size: 17px;
}

```

## OUTPUT:
webside:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

server side:
![alt text](image-4.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
