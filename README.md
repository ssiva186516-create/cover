# Ex.06 Book Front Cover Page Design
## Date:08/12/2026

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Power of Dreams - Book Cover</title>
    <style>
        body {
            background-color: #ebe6de;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            font-family: Georgia, 'Times New Roman', serif;
        }

        .book-cover {
            width: 360px;
            height: 540px;
            background: linear-gradient(145deg, #1b4353 0%, #12313e 100%);
            border-left: 14px solid #c59b47;
            box-shadow: 12px 18px 30px rgba(0, 0, 0, 0.35);
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 38px 25px 0 25px;
            box-sizing: border-box;
            text-align: center;
            position: relative;
        }

        .subtitle-top {
            font-size: 11px;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: #d6c5a3;
            margin-bottom: 30px;
        }

        .main-title {
            font-size: 38px;
            font-weight: bold;
            line-height: 1.15;
            letter-spacing: 2px;
            color: #d4af63;
            text-transform: uppercase;
            margin: 0 0 20px 0;
        }

        .subtitle-middle {
            font-size: 15px;
            color: #d6c5a3;
            letter-spacing: 0.5px;
            margin-bottom: 18px;
        }

        .symbols {
            font-size: 20px;
            color: #d4af63;
            letter-spacing: 10px;
            margin-bottom: 28px;
        }

        .image-wrapper {
            width: 215px;
            height: 170px;
            border: 2px solid #d4af63;
            border-radius: 4px;
            position: relative;
            bottom: -18px;
            background-color: #111;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.5);
            overflow: hidden;
            margin-top: auto;
        }

        .image-wrapper img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .author-overlay {
            position: absolute;
            bottom: 8px;
            left: 0;
            width: 100%;
            text-align: center;
            font-size: 13px;
            font-weight: bold;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: #f3e5c8;
            text-shadow: 0 2px 6px rgba(0, 0, 0, 0.95);
        }
    </style>
</head>
<body>

    <div class="book-cover">
        <div class="subtitle-top">A Journey Beyond Limits</div>

        <h1 class="main-title">
            THE<br>
            POWER OF<br>
            DREAMS
        </h1>

        <div class="subtitle-middle">Believe &bull; Explore &bull; Achieve</div>

        <div class="symbols">&#9728; &#9790; &#9679; &#9733; &#10022;</div>

        <div class="image-wrapper">
            <!-- Replace 'vijay.jpg' with your actual photo file name -->
            <img src="vijay.jpg.jpeg" alt="Cover Photo">
            <div class="author-overlay">By SIVA</div>
        </div>
    </div>

</body>
</html>
```
OUTPUT:
![alt text](<Screenshot 2026-12-08 205925.png>)


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
