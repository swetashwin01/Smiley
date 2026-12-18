# Ex07 Smiley Drawing using HTML5 Canvas
## Date:18.12.2026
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
<html>
<body>
<h2>Smiley Face</h2>
<canvas id="c" width="200" height="200"></canvas>

<script>
let a = document.getElementById("c").getContext("2d");

a.beginPath();
a.arc(100,100,80,0,7);
a.fillStyle="yellow";
a.fill();

a.fillStyle="black";
a.fillRect(70,75,10,10);
a.fillRect(120,75,10,10);

a.beginPath();
a.arc(100,110,40,0,3.14);
a.stroke();
</script>
</body>
</html>

```


## OUTPUT
![alt text](<Screenshot 2026-12-18 190744.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
