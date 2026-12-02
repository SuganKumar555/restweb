# Ex.05 Complex Problem: Restaurant Website
## Date:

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
        <title>THINNU PAARU</title>
        <link rel="stylesheet" href="home.css">
    </head>

    <body>

        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Food Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Adminstration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>

        

        <div class="font-child1">
            <h1>THINNU PAARU</h1>
            <h2>The Taste of Hostel!</h2>
        </div>
        <div class="font-child2">
            <h3>"THE TASTE OF HELL"</h3>
            <h3>
                Welcome to Thinnu Paaru Hotel!Where every bite brings a smile! We serve delicious food with lots of love. 
                From mouth-watering meals to tasty treats, everything is fresh, flavorful, and worth trying.
                Don't just hear about the taste… Thinnu Paaru! 
            </h3>
        </div>

        

        <div class="parent-image">
            <div class="image-child1">
                <img src="token1.jpeg">
            </div>

            <div class="image-child2">
                <img src="token2.jpeg">
            </div>
        </div>

        <footer>
            SUGANKUMAR K &copy; 26017521
        </footer>

    </body>
</html>

home.css
.header
{
    display: flex;
    border: 1px;
    padding: 9.5px;
    background-color: gray;
    position: fixed;
    width: 100%;
    top: 0%;
    left: 0%;
    right: 0%;
    justify-content: space-evenly;
}

a
{
    text-decoration: none;
    color: aquamarine;
}

.head-child1,.head-child2,
.head-child3,.head-child4
{
    background-color: beige;
    
}

body
{
    background-color: rgb(15, 201, 243);
    padding-top: 100px;
}

.font-child1
{
    font-size: 25px;
    color: purple;
    text-align: center;
}

.font-child2
{
    text-align: center;
    color: aliceblue;
}



.parent-image
{
    display: flex;
    justify-content: center;
}

.image-child1,.image-child2
{
    width: 56%;
    height: 300px;
    margin: 10px;
    
    
}

img
{
    width: 100%;
    height: 100%;
}

footer
{
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    width: 100%;
    background-color: aquamarine;
    color: blueviolet;
    text-align: center;
    padding: 9.5px;
}


admin.html
<html>
    <head>

        <title>ADMINISTRATION</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Food Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Adminstration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <div class="font1">
            <h1>ADMINISTRATION MEMBERS</h1>
        </div>
        <div class="parent-card">
            <div class="card1">
                <div class="card1-child1">
                    <img src = "SuganKumar.jpeg">
                </div>
                <div class="card1-child2">
                    <h3>SUGANKUMAR</h3>
                </div>
                <div class="card1-child3">
                    <h3>PRESIDENT</h3>
                </div>
            </div>

            <div class="card2">
                <div class="card2-child1">
                    <img src = "arya.jpeg">
                </div>
                <div class="card2-child2">
                    <h3>ARYA</h3>
                </div>
                <div class="card2-child3">
                    <h3>MARKETING MANAGER</h3>
                </div>
            </div>
            <div class="card3">
                <div class="card3-child1">
                    <img src = "christopher.jpeg">
                </div>
                <div class="card3-child2">
                    <h3>CHRISTOPHER</h3>
                </div>
                <div class="card3-child3">
                    <h3>OPERATION MANAGER</h3>
                </div>
            </div>
            <div class="card4">
                <div class="card4-child1">
                    <img src = "lingesan.jpeg">
                </div>
                <div class="card4-child2">
                    <h3>LINGESAN</h3>
                </div>
                <div class="card4-child3">
                    <h3>HR MANAGER</h3>
                </div>
            </div>
            <div class="card5">
                <div class="card5-child1">
                    <img src = "sethu.jpeg">
                </div>
                <div class="card5-child2">
                    <h3>SETHU</h3>
                </div>
                <div class="card5-child3">
                    <h3>EXECUTIVE CHEF</h3>
                </div>
            </div>
            <div class="card6">
                <div class="card6-child1">
                    <img src = "thirisha.jpeg">
                </div>
                <div class="card6-child2">
                    <h3>THIRISHA</h3>
                </div>
                <div class="card6-child3">
                    <h3>CUSTOMER SERVICE MANAGER</h3>
                </div>
            </div>
            <div class="card8">
                <div class="card8-child1">
                    <img src = "vadivelu.jpeg">
                </div>
                <div class="card8-child2">
                    <h3>VADIVELU</h3>
                </div>
                <div class="card8-child3">
                    <h3>CLEANING MANAGER</h3>
                </div>
            </div>
        </div>

        
        <footer>
            SUGANKUMAR K &copy; 26017521
        </footer>
    </body>
</html>

admin.css


.header
    {
        display: flex;
        border: 1px;
        padding: 9.5px;
        background-color: gray;
        position: fixed;
        width: 100%;
        top:0%;
        left:0%;
        right:0%;
        justify-content: space-evenly;
    }
    a
    {
        text-decoration: none;
        color: aquamarine;
    }
    .head-child1,.head-child2,
    .head-child3,.head-child4
    {
        background-color: beige;
    }
    
    footer
    {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        width: 100%;
        background-color:rgb(98,78,98);
        color: silver;
        text-align: center;
        padding: 9.5px;
    }
    body
    {
        background-color: rgb(5, 215, 238);
        padding-top: 100px;
        
    }
    .font1
    {
        font-size: 22px;
        text-align: center;
    }
    .parent-card
    {
        display: flex;
        justify-content: center;
        background-color: rgb(10,250,221);
        border-radius: 20px;
    }
    .card1,.card2,.card3,.card4,
    .card5,.card6,.card7,.card8
    {
        margin: 10px;
        display: flex;
        flex-direction: column;
        border: 2px solid aquamarine;
        background-color: blueviolet;
        border-radius: 50px;
        padding: 9.5px;
        text-align: center;
        padding-bottom: 0%;
    }
    img
     {
        width: 100%;
        height: 100%;
        border-radius: 40px;
     }
     .card1-child1,.card2-child1,.card3-child1,.card4-child1,
     .card5-child1,.card6-child1,.card7-child1,.card8-child1
     {
        width: 100%;
        height: 50%;
        border-radius: 10px;
     }
menu.html

<html>
    <head>
        <title>FOOD MENU</title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child2">
                <a href="menu.html">Food Menu</a>
            </div>
            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
    <br>
    <div class="font1">
        <h1 >MENU</h1>
    </div>
    <br><br>
        <div class="parent-card">
        <div class="card1">
            <div class="card1-child1">
                <img src = "dino.jpeg">
            </div>
            <div class="card1-child2">
                <h3>DINO NUGGATES</h3>
            </div>
            <div class="card1-child3">
                <h3>Rs:599</h3>
            </div>
        </div>
        <div class="card2">
            <div class="card2-child1">
                <img src = "fishpie.jpeg">
            </div>
            <div class="card2-child2">
                <h3>FISH PIE</h3>
            </div>
            <div class="card2-child3">
                <h3>Rs:899</h3>
            </div>
        </div>
        <div class="card3">
            <div class="card3-child1">
                <img src = "pasta.jpeg">
            </div>
            <div class="card3-child2">
                <h3>GHOST PASTA</h3>
            </div>
            <div class="card3-child3">
                <h3>Rs:789</h3>
            </div>
        </div>
        <div class="card4">
            <div class="card4-child1">
                <img src = "rat.jpeg">
            </div>
            <div class="card4-child2">
                <h3>RAT CAKE</h3>
            </div>
            <div class="card4-child3">
                <h3>Rs:1299</h3>
            </div>
        </div>
        <div class="card5">
            <div class="card5-child1">
                <img src = "sharke fry.jpeg">
            </div>
            <div class="card5-child2">
                <h3>SHARKE FRY</h3>
            </div>
            <div class="card5-child3">
                <h3>Rs:3299</h3>
            </div>
        </div>
        <div class="card6">
            <div class="card6-child1">
                <img src = "spider.jpeg">
            </div>
            <div class="card6-child2">
                <h3>SPIDER SANDWISH</h3>
            </div>
            <div class="card6-child3">
                <h3>Rs:967</h3>
            </div>
        </div>
        <div class="card7">
            <div class="card7-child1">
                <img src = "worm.jpeg">
            </div>
            <div class="card7-child2">
                <h3>WORM FRY</h3>
            </div>
            <div class="card7-child3">
                <h3>Rs:399</h3>
            </div>
        </div>
        <div class="card8">
            <div class="card8-child1">
                <img src = "octopop.jpeg">
            </div>
            <div class="card8-child2">
                <h3>OCTO LOLLIPOP</h3>
            </div>
            <div class="card8-child3">
                <h3>Rs:1299</h3>
            </div>
        </div>
        </div>
        <footer>
            SUGANKUMAR K &copy; 26017521
        </footer>
    </body>
</html>

menu.css

     .header
    {
        display: flex;
        border: 1px;
        padding: 9.5px;
        background-color: gray;
        position: fixed;
        width: 100%;
        top:0%;
        left:0%;
        right:0%;
        justify-content: space-evenly;
    }
    a
    {
        text-decoration: none;
        color: aquamarine;
    }
    .head-child1,.head-child2,
    .head-child3,.head-child4
    {
        background-color: beige;
    }
    
    footer
    {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        width: 100%;
        background-color:rgb(98,78,98);
        color: aquamarine;
        text-align: center;
        padding: 9.5px;
    }
    body
    {
        background-color: rgb(15, 154, 255);
        padding-top: 100px;
        
    }
    
     img
     {
        width: 100%;
        height: 100%;
        border-radius: 10px;
     }
     .font1
     {
        font-size: 31px;
        color: aquamarine;
        text-align: center;

     }
    
    .parent-card
    {
        display: flex;
        justify-content: center;
        background-color: rgb(92, 58, 92);

    }
    .card1,.card2,.card3,.card4,
    .card5,.card6,.card7,.card8
    {
        margin: 10px;
        display: flex;
        flex-direction: column;
        border: 2px solid black;
        background-color: white;
        border-radius: 20px;
        padding: 4.5px;
        text-align: center;
    }

 contact.html   
<html>
    <head>
        <title>Contact Us</title>
        <link rel="stylesheet" href="contact.css">
    </head>

    <body>

        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Food Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Adminstration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <div class="font1">
            <h1>Contact</h1>
        </div>
        <div class="font2">

            <h2>VISIT US AGAIN:</h2>

            <p><b>GANDHI NAGAR,
                KODAMBAKKAM,
                CHENNAI-24
            </b></p>

            <h2>PHONE:</h2>
            <h3>9876543210</h3>

            <h2>EMAIL ID:</h2>
            <h3>thinnupaaru69@gmail.COM</h3>

        </div>
        <footer>
            SUGANKUMAR K &copy; 26017521
        </footer>
    </body>
</html>
contact.css

.header
    {
        display: flex;
        border: 1px;
        padding: 9.5px;
        background-color: aquamarine;
        position: fixed;
        width: 100%;
        top:0%;
        left:0%;
        right:0%;
        justify-content: space-evenly;
    }
    a
    {
        text-decoration: none;
        color: aquamarine;
    }
    .head-child1,.head-child2,
    .head-child3,.head-child4
    {
        background-color: beige;
    }
    
    footer
    {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        width: 100%;
        background-color:rgb(98,78,98);
        color: slategray;
        text-align: center;
        padding: 9.5px;
    }
    body
    {
        background-color: rgb(15, 154, 255);
        padding-top: 100px;
        
    }

   .font1
   {
    font-size: 38px;
   }




```

## OUTPUT:
![alt text](<Screenshot (21).png>)
![alt text](<Screenshot (20).png>)
![alt text](<Screenshot (19).png>)
![alt text](<Screenshot (18).png>)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
