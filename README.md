<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js"></script>
</head>
<body>
    <header>
        <img src="logo.png" alt="logo">
        <nav>
            <ul>
                <a href="#">STRONA GŁÓWNA</a>
                <a href="#">KALKULATOR RAT</a>
                <a href="#">NASZ PARTNER</a>
            </ul>
        </nav>        
    </header>
    
    <main>


        <article></article>



        <section>

            
        </section>

    </main>


    <aside>
        <h1>KURSY KOMPUTEROWE</h1>
    <footer class="stopa">
            <p>AUTOR STRONY: XYZ</p>
        </footer>
    </aside>

</body>

</html>




@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap');

:root{
    --czarny: #000000;
    --szary: #4B4B4B;
    --zolty: #EAC100;
    --bialy: #FAFAFA;
    --jasnoniebieski: #61DBFB;
    --jasnyzielony: #42B883;
    --jasnybardzoniebieski: #787CB5;
    --czerwony: #BC0B15;
    --jasnyszary: #D9D9D9;
}

body{
display: flex;
flex-direction: row;
background-color: var(--jasnyszary)
}

main{
width: 80vw;
}

header{
    height: 100vw;
    background-color: var(--jasnyszary);
}
header, a{
    color: var(--bialy);
    font-family: 'Inter';
}

nav{
    width: 75vw;
    height: 3vw;
    background-color: var(--szary);
}

section{



}

aside{
width: 25vw;




}

h1{
    font-family: 'Inter';
    
}

footer{
    display: flex;
    flex-direction:row;
    width: 25vw;
    height: 5vw;
    background-color: var(--szary);
}

.stopa{
    color: var(--bialy);
    font-family: 'Inter';
    

}
