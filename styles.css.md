*{ 
    margin: 0;
    padding:0;
    list-style: none;
    text-decoration: none;
    font-family: 'Russo One', sans-serif;
    scroll-behavior: smooth;
    }

h1,
h2,
h3,
h4,
h5,
h6,

body {
    overflow-x: hidden;
    max-width: 1920px;
}   

/* Header donc navbar*/

header {
    height: 100px;
    width: 100%;
    top: 0;
    left: 0;
    background-color: rgba(0, 0, 0, 0.582);
    position:fixed;
    z-index: 3;
}


header .container {
    width: 1500px;
    height: 100%;
    display: flex;
    flex-direction: row;
    padding:0px;
    align-items: center;
    justify-content: space-between;
    box-sizing: border-box;
    
}

header .container ul{
    display: flex;
    align-items: center;
    font-size: 40px;
}

header .container ul a{

    font-size:1em ;
    color: rgb(161, 11, 11);
    z-index: 3;
    margin: 0 20px;
}
/* Navbar petite image */
@media (max-width: 1500px){
    header{
        position: fixed;
        background-color: rgba(0, 0, 0, 0.582);
        font-size: 100px;
    }
}




/* Texte Partie 1 petite image */

    header .container {
    width: 100%;
}




    .container .nav-links ul li{
        margin:25px 0 ;
        font-size: 1.5em;
    }


/* Section 1*/
/* Partie 1 petite image */
@media (max-width: 1500px){
    .sec1 {
        height: 100vh;
        width: 100%;
        font-size: 7px;
        background-image: url(images/tarkov.jpg);
        background-repeat:no-repeat; 
        background-position: center;
    }

}
/* Partie 1 grosse image */
@media (min-width: 1500px){

    .sec1 {
        height: 100vh;
        width: 100%;
        background-image: url(images/tarkov.jpg);
        background-repeat: no-repeat;
        background-position:center;
    }
}

.sec1 h1 {
    color: rgb(255, 255, 255);
    font-size: 6em ;
    margin-bottom: 90px;

}

 button {
    height: 100px;
    width: 300px;
    border-radius: 50px;
    background-color: rgba(29, 21, 21, 0.445);
    border: none;
    font-size: 1.6em;
    color:rgb(255, 255, 255);

    padding-bottom: 100px;
    
}

.sec1 h2{
    color: rgb(255, 255, 255);
    font-size: 6em ;
    margin-bottom: 70px;

}

.sec1 h3 {
    color: rgb(255, 255, 255);
    font-size: 5em ;
    margin-bottom: 70px;

}


/* Section 2 */


@media (max-width: 1500px){

    .sec2 {
        height: 100vh;
        width: 100%;
        background-image: url(images/bear.jpg);
        background-repeat: no-repeat;
        background-position:center;
        font-size: 6px;


    }
}


@media (min-width: 1500px){

    .sec2 {
        height: 100vh;
        width: 100%;
        background-image: url(images/bear.jpg);
        background-repeat: no-repeat;
        background-position:center;
        font-size: 12px;
    }
}


.sec2 h1{
    color: white;
    font-size: 6em;
}

/* Section 3 */
.sec3{
    height: 100vh;
    width: 100%;
    z-index: 2;
}



#background-video {
    height: 100vh;
    width: 100vw;
    object-fit: cover;
    position: relative;
    z-index: -1;
    }
    
#Titre_2{
    color: rgb(141, 24, 24);
    font-size: 10em ;
    margin-top: 0px;
}
    


#Titre_3{
    color: rgb(141, 24, 24);
    font-size: 10em ;
    margin-top: 0px;
}


#Titre_4{
    color: rgb(141, 24, 24);
    font-size: 10em ;
    margin-top: 0px;
}


/* Section 4 */

@media (max-width: 1500px){

    .sec4 {
        height: 100vh;
        width: 100%;
        background-image: url(images/usec.png);
        background-repeat: no-repeat;
        background-position:center;



    }
}
.sec4 h1{
    color: rgb(0, 0, 0);
    font-size: 5em;
    text-align: center;
    text-align: top;

}






@media (min-width: 1500px){

    .sec4 {
        height: 100vh;
        width: 100%;
        background-image: url(images/usec.png);
        background-repeat: no-repeat;
        background-position:top;
    }

    .sec4 h1{
        color: rgb(0, 0, 0);
        font-size: 6em;
        text-align: center;

    }

}


p{
    font-size: 3em;
    color: white;
    z-index: 2;
    margin-bottom: 150px;
}

dl{

 justify-content: left;
 padding-left: 0%;
 color: rgba(255, 255, 255, 0);
 font-size: 2em;
}


