<!DOCTYPE html>
<html lang="no">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Grid oppsett</title>
    <style>
        .oppsett {
            display: flexbox;
            grid-template-columns: repeat(1, 5fr);
            gap: 16px;
            max-width: 1000px;
            margin:  20px auto;
        }
        .oppsett div {
            border: 2px solid #000;
            padding: 50px;
            font-size: 18px;
            color: #fff;
            text-align: center;
            display: flex;
            align-items: left;
            justify-content: right;

        }

       
         

        
        .oppsett div:nth-child(1) { background-color: #ff6b6b; }
        .oppsett div:nth-child(2) { background-color: #4ecdc4; }
        .oppsett div:nth-child(3) { background-color: #ffd93d; color: #222; }
        .oppsett div:nth-child(4) { background-color: #6a4c93; }
        .oppsett div:nth-child(5) { background-color: #f08c00; }
    </style>
</head>
<body>
        

    <div class="oppsett">
        <div>Jeg heter Yonis</div>
        <div>Jeg liker å spille</div>
        <div>Jeg synes koding er interessant</div>
        <div>Jeg går på VGS sør</div>
       <div> <img src="https://tse3.mm.bing.net/th/id/OIP.lNiyHau5puuZMWZ84f596QHaFW?pid=Api&P=0&h=180 alt= "" class="src">        </div>
        
    </div>
</body>
</html>
