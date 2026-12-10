# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19 Nov 2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Drawing Application</title>

    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background-color: lightgray;
        }

        h1 {
            color: blue;
        }

        select {
            padding: 8px;
            margin: 15px;
        }

        canvas {
            border: 2px solid black;
            background-color: white;
            cursor: crosshair;
        }

        button {
            padding: 10px 20px;
            background-color: blue;
            color: white;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>JavaScript Drawing Application</h1>

    <label>Select Shape:</label>

    <select id="shape">
        <option value="line">Line</option>
        <option value="rectangle">Rectangle</option>
        <option value="circle">Circle</option>
    </select>

    <br><br>

    <canvas id="canvas" width="600" height="400"></canvas>

    <br><br>

    <button onclick="clearCanvas()">Clear Canvas</button>

    <script>
        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        let startX, startY;

        canvas.addEventListener("mousedown", function(e) {
            startX = e.offsetX;
            startY = e.offsetY;
        });

        canvas.addEventListener("mouseup", function(e) {

            let endX = e.offsetX;
            let endY = e.offsetY;

            let shape = document.getElementById("shape").value;

            ctx.beginPath();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 2;

            if (shape === "line") {
                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.stroke();
            }

            else if (shape === "rectangle") {
                ctx.strokeRect(
                    startX,
                    startY,
                    endX - startX,
                    endY - startY
                );
            }

            else if (shape === "circle") {
                let radius = Math.sqrt(
                    Math.pow(endX - startX, 2) +
                    Math.pow(endY - startY, 2)
                );

                ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
                ctx.stroke();
            }

        });

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>
```

## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
