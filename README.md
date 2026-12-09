# Ex.03 Book Front Cover Page Design
## Date:02-12-2026
## Ref No:26019228

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Cover Design</title>

    <style>
        body {
            background-color: #e0e0e0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: Georgia, serif;
        }

        .book-cover {
            width: 300px;
            height: 450px;
            background: linear-gradient(135deg, #14213d, #000000);
            color: white;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
            box-shadow: 10px 10px 20px gray;
            border-left: 10px solid #fca311;
            position: relative;
        }

        .book-cover h1 {
            font-size: 35px;
            margin-top: 50px;
            color: #fca311;
            letter-spacing: 3px;
        }

        .book-cover h2 {
            font-size: 18px;
            font-weight: normal;
            margin-top: 20px;
        }

        .book-cover .image {
            font-size: 70px;
            margin-top: 40px;
        }

        .book-cover .author {
            position: absolute;
            bottom: 30px;
            left: 0;
            right: 0;
            font-size: 18px;
            letter-spacing: 2px;
        }
    </style>
</head>

<body>

    <div class="book-cover">
        <h1>THE<br>JOURNEY</h1>

        <h2>A Story of Dreams and Adventure</h2>

        <div class="image">🌄</div>

        <p class="author">BY NAVEENKUMAR M</p>
    </div>

</body>
</html>



## OUTPUT:
<img width="580" height="752" alt="Screenshot 2026-12-09 175209" src="https://github.com/user-attachments/assets/355e28f1-152d-4969-b987-8dd273ae9941" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
