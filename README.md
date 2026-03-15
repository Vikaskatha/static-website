
@import url("https://fonts.googleapis.com/css2?family=Bree+Serif&family=Caveat:wght@400;700&family=Lobster&family=Monoton&family=Open+Sans:ital,wght@0,400;0,700;1,400;1,700&family=Playfair+Display+SC:ital,wght@0,400;0,700;1,700&family=Playfair+Display:ital,wght@0,400;0,700;1,700&family=Roboto:ital,wght@0,400;0,700;1,400;1,700&family=Source+Sans+Pro:ital,wght@0,400;0,700;1,700&family=Work+Sans:ital,wght@0,400;0,700;1,700&display=swap");

.homepage-container {
    background-image: url("https://assets.ccbp.in/frontend/static-website/yoga-bg.png");
    background-size: cover;
    text-align: center;
    padding: 35px;
<!DOCTYPE html>
<html>


<link href= "CSS\index.css" rel="stylesheet" type="text/css">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">




<head>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous" />
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js" integrity="sha384-9/reFTGAW83EW2RDu2S0VKaIzap3H66lZH81PoYlFhbGU+6BZp6G7niu735Sk7lN" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js" integrity="sha384-B4gt1jrGC7Jh4AgTPSdUtOBvfO8shuf57BaghqFfPlYxofvL8/KUEfYiJOMMV+rV" crossorigin="anonymous"></script>
</head>

<body>
    <div id="sectionhome">
        <div class="homepage-container">
            <h1 class="homepage-heading">discover the yogi life on the yoga experience platform</h1>
            <img src="https://assets.ccbp.in/frontend/static-website/yoga-girl-with-headphones-img.png" class="home-image" />
            <h1 class="homepage-descripition">yoga poses strengthen and open tight areas of the body</h1>
            <button class="button" onclick="display('sectiontypesofyoga')" target="blank"> get started</button>
        </div>
    </div>


    <div id="sectiontypesofyoga">
        <div class="types-of-yoga-container  ">
            <img src="https://assets.ccbp.in/frontend/static-website/yoga-girl-with-headphones-img.png" class="yoga-girl" />
            <h1 class="homepage-heading">types of yoga</h1>

            <div class="types-card-container d-flex flex-row ">
                <img src="https://assets.ccbp.in/frontend/static-website/yoga-girl-without-headphones-img.png" class="yoga-image" />
                <div>
                    <h1>acro yoga</h1>
                    <p>shasjh,av,hjavx, hx,jhxajsx hvs,hxvs,xhv,s,jxjx </p>
                </div>
            </div>


            <div class="types-card-container d-flex flex-row " onclick="display('sectionvikas')">
                <img src="https://assets.ccbp.in/frontend/static-website/yoga-girl-without-headphones-img.png" class="yoga-image" />
                <div>
                    <h1>acro yoga</h1>
                    <p>shasjh,av,hjavx, hx,jhxajsx hvs,hxvs,xhv,s,jxjx </p>
                </div>
            </div>
            <div id="sectionvikas">

            </div>







            <button onclick="display('sectionhome')">home</button>
        </div>


    </div>

















    <script type="text/javascript" src="https://new-assets.ccbp.in/frontend/content/static-ccbp-ui-kit/static-ccbp-ui-kit.js"></script>
</body>

</html>
}

.homepage-heading {
    text-align: center;

    font-size: 24px;
    color: #132d84;
    font-family: roboto;

}



.home-image {
    height: 100vh;
    background-size: cover;
    margin-top: 10px;
}

.homepage-descripition {
    text-align: center;
    font-size: 15px;
    color: #323f4b;
}

.button {
    background-color: #132d84;
    color: #fad693;
    font-size: 15px;
    border-radius: 5px;
    width: 30vw;

}

.types-of-yoga-container {
    background-color: #ffedcb;
    background-size: cover;
    text-align: center;

}

.yoga-girl {
    height: 80vh;
    width: 350px;
    margin-top: 15px;
}

.types-card-container {
    background-color: #fad693;
    margin: 10px;
    border-radius: 10px;
    padding: 10px;
    margin-bottom: 20px;
}

.yoga-image {
    height: 20vh;
    width: 20vw;
    margin: 10px;
}
