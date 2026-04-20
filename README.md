# lab5-tap3
kvadratlar ic ice sari qirmizi yasil goy
<!DOCTYPE html>
<html>
<head>
    <style>
        .container {
            position: relative;
            width: 500px;
            height: 300px;
            background-color: #d3d3d3;
        }
        .box {
            width: 100px;
            height: 100px;
            position: absolute;
        }
        .green {
            background-color: green;
            top: 70px;
            left: 70px;
            z-index: 1;
        }
        .blue {
            background-color: blue;
            top: 70px;
            left: 180px;
            z-index: 2;
        }
        .yellow {
            background-color: yellow;
            top: 125px;
            left: 115px;
            z-index: 4;
        }
        .red {
            background-color: red;
            top: 125px;
            left: 225px;
            z-index: 3;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="box green"></div>
        <div class="box blue"></div>
        <div class="box yellow"></div>
        <div class="box red"></div>
    </div>
</body>
</html>
