<!DOCTYPE html>

<html>
<head>
    <title>SOLAR SYSTEM</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: black;
            overflow: hidden;
        }


    .container {
        font-size: 10px;
        width: 80em;
        height: 80em;
        position: relative;
    }

    .sun {
        position: absolute;
        top: 35em;
        left: 35em;
        width: 10em;
        height: 10em;
        background-color: yellow;
        border-radius: 50%;
        box-shadow: 0 0 3em white;
        z-index: 10;
    }

    .orbit {
        position: absolute;
        border-style: solid;
        border-color: white transparent transparent transparent;
        border-width: 0.1em 0.1em 0 0;
        border-radius: 50%;
        animation: orbit linear infinite;
    }

    .planet {
        content: '';
        position: absolute;
        border-radius: 50%;
    }

    /* Mercury */
    .mercury {
        top: 34em;
        left: 34em;
        width: 12em;
        height: 12em;
        animation-duration: 20s;
    }

    .mercury .planet {
        top: 1.8em;
        right: 1.8em;
        width: 1.2em;
        height: 1.2em;
        background: #B7B8B9;
    }

    /* Venus */
    .venus {
        top: 32em;
        left: 32em;
        width: 16em;
        height: 16em;
        animation-duration: 20s;
    }

    .venus .planet {
        top: 2em;
        right: 2em;
        width: 1.5em;
        height: 1.5em;
        background: #ef9d05;
    }

    /* Earth */
    .earth {
        top: 30em;
        left: 30em;
        width: 20em;
        height: 20em;
        animation-duration: 20s;
    }

    .earth .planet {
        top: 2.8em;
        right: 2.8em;
        width: 2em;
        height: 2em;
        background-color: aqua;
    }

    .moon {
        position: absolute;
        top: 0;
        right: 0;
        width: 6em;
        height: 6em;
        animation: orbit 2s linear infinite;
        border-style: solid;
        border-color: white transparent transparent transparent;
        border-width: 0.1em 0.1em 0 0;
        border-radius: 50%;
    }

    .moon::before {
        content: '';
        position: absolute;
        top: 1em;
        right: 1em;
        width: 0.8em;
        height: 0.8em;
        background-color: silver;
        border-radius: 50%;
    }

    /* Mars */
    .mars {
        top: 27em;
        left: 27em;
        width: 26em;
        height: 26em;
        animation-duration: 20s;
    }

    .mars .planet {
        top: 3em;
        right: 3em;
        width: 1.2em;
        height: 1.2em;
        background-color: red;
    }

    /* Jupiter */
    .jupiter {
        top: 22em;
        left: 22em;
        width: 36em;
        height: 36em;
        animation-duration: 20s;
    }

    .jupiter .planet {
        top: 4em;
        right: 4em;
        width: 3em;
        height: 3em;
        background: #a2620e;
    }

    /* Saturn */
    .saturn {
        top: 18em;
        left: 18em;
        width: 44em;
        height: 44em;
        animation-duration: 20s;
    }

    .saturn .planet {
        top: 5em;
        right: 5em;
        width: 2.6em;
        height: 2.6em;
        background: #deb887;
    }

    /* Uranus */
    .uranus {
        top: 12em;
        left: 12em;
        width: 56em;
        height: 56em;
        animation-duration: 20s;
    }

    .uranus .planet {
        top: 6em;
        right: 6em;
        width: 2em;
        height: 2em;
        background: lightblue;
    }

    /* Neptune */
    .neptune {
        top: 8em;
        left: 8em;
        width: 64em;
        height: 64em;
        animation-duration: 20s;
    }

    .neptune .planet {
        top: 7em;
        right: 7em;
        width: 2em;
        height: 2em;
        background: blue;
    }

    /* Pluto */
    .pluto {
        top: 5em;
        left: 5em;
        width: 74em;
        height: 74em;
        animation-duration: 20s;
    }

    .pluto .planet {
        top: 8em;
        right: 8em;
        width: 1.6em;
        height: 1.6em;
        background: rgb(197, 113, 22);
    }

    @keyframes orbit {
        to {
            transform: rotate(360deg);
        }
    }
</style>


</head>
<body>
    <div class="container">
        <div class="sun"></div>
        <div class="orbit mercury"><div class="planet"></div></div>
        <div class="orbit venus"><div class="planet"></div></div>
        <div class="orbit earth">
            <div class="planet"></div>
            <div class="moon"></div>
        </div>
        <div class="orbit mars"><div class="planet"></div></div>
        <div class="orbit jupiter"><div class="planet"></div></div>
        <div class="orbit saturn"><div class="planet"></div></div>
        <div class="orbit uranus"><div class="planet"></div></div>
        <div class="orbit neptune"><div class="planet"></div></div>
        <div class="orbit pluto"><div class="planet"></div></div>
    </div>
</body>
</html>
