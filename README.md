# Ex09 Event Registration Web Application
# Date:5.12.26
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
index.html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="CHRISTMAS-DAY-FEST" >CHRISTMAS&nbsp;&nbsp; DAY&nbsp;&nbsp;FEST</div>
<img class="fl" src="img/f3l2-1.png" />
<div class="text-wrapper" >REGISTER TO PARTICIPATE</div>
<img class="rectangle" src="img/rectangle-2.svg" />
<div class="REGISTER-NOW" > REGISTER&nbsp;&nbsp;&nbsp;&nbsp;NOW</div>
<img class="LOGO" src="img/LOGO-1.png" /></div>
</body>
</html>
style.html
.iphone-pro-max {
  overflow: hidden;
  width: 100%;
  min-width: 491px;
  min-height: 845px;
  position: relative;
}

.iphone-pro-max .CHRISTMAS-DAY-FEST {
  position: absolute;
  top: 253px;
  left: 85px;
  width: 423px;
  font-family: "Gravitas One-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .fl {
  position: absolute;
  top: 0;
  left: 54px;
  width: 394px;
  height: 379px;
  background-blend-mode: darken;
  aspect-ratio: 1.02;
  object-fit: cover;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 382px;
  left: 110px;
  width: 348px;
  -webkit-text-stroke: 1px #9e2d2d;
  background: linear-gradient(
    90deg,
    rgba(255, 0, 4, 1) 0%,
    rgba(153, 0, 3, 1) 100%
  );
  -webkit-background-clip: text !important;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  text-fill-color: transparent;
  font-family: "Rampart One-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  position: absolute;
  top: 473px;
  left: 120px;
  width: 306px;
  height: 37px;
}

.iphone-pro-max .REGISTER-NOW {
  position: absolute;
  top: 473px;
  left: 172px;
  width: 249px;
  font-family: "Kavoon-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .LOGO {
  position: absolute;
  top: 517px;
  left: 211px;
  width: 170px;
  height: 164px;
  aspect-ratio: 1.04;
  object-fit: cover;
}
```
```
index.html2

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="text-wrapper" >COMPETITIONS</div>
<div class="element-SWEET-MAKING" >1.SWEET&nbsp;&nbsp; MAKING<br/>2.SINGING<br/>3.DANCE<br/>4.PAPER&nbsp;&nbsp;CRAFT<br/>5.CARVING<br/>6.DRAMA</div></div>
</body>
</html>

.iphone-pro-max {
  background-image: url(./img/iphone-18-pro-max-1.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 489px;
  min-height: 860px;
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.iphone-pro-max .text-wrapper {
  margin-left: 104px;
  width: 230px;
  height: 40px;
  margin-top: 189px;
  font-family: "Kavoon-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .element-SWEET-MAKING {
  margin-left: 115px;
  width: 299px;
  height: 240px;
  font-family: "Kavoon-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
```
```
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <style>
      .iphone-pro-max {
        background-image: url(./img/iphone-18-pro-max-3.png);
        background-size: cover;
        background-position: 50% 50%;
        width: 100%;
        min-width: 472px;
        min-height: 833px;
        position: relative;
      }

      .iphone-pro-max .EVENT-REGISTRATION {
        position: absolute;
        top: 45px;
        left: 19px;
        width: 434px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #ffffff;
        font-size: 32px;
        letter-spacing: 0;
        line-height: normal;
      }

      .iphone-pro-max .rectangle {
        position: absolute;
        top: 166px;
        left: 19px;
        width: 326px;
        height: 42px;
        background-color: #d9d9d9;
      }

      .iphone-pro-max .FULL-NAME {
        position: absolute;
        top: 168px;
        left: 19px;
        font-family: "Lalezar-Regular", Helvetica;
        font-weight: 400;
        color: #000000;
        font-size: 32px;
        letter-spacing: 0;
        line-height: normal;
      }

      .iphone-pro-max .div {
        position: absolute;
        top: 226px;
        left: 19px;
        width: 326px;
        height: 40px;
        background-color: #d9d9d9;
      }

      .iphone-pro-max .rectangle-2 {
        position: absolute;
        top: 283px;
        left: 19px;
        width: 326px;
        height: 46px;
        background-color: #d9d9d9;
      }

      .iphone-pro-max .text-wrapper {
        position: absolute;
        top: 287px;
        left: 19px;
        width: 186px;
        font-family: "Lalezar-Regular", Helvetica;
        font-weight: 400;
        color: #000000;
        font-size: 32px;
        letter-spacing: 0;
        line-height: normal;
      }

      .iphone-pro-max .rectangle-3 {
        position: absolute;
        top: 346px;
        left: 19px;
        width: 326px;
        height: 44px;
      }

      .iphone-pro-max .text-wrapper-2 {
        position: absolute;
        top: 494px;
        left: 146px;
        width: 129px;
        font-family: "Lalezar-Regular", Helvetica;
        font-weight: 400;
        color: #c20000;
        font-size: 32px;
        letter-spacing: 0;
        line-height: normal;
        white-space: nowrap;
      }

      .iphone-pro-max .text-wrapper-3 {
        position: absolute;
        top: 226px;
        left: 19px;
      }

      .iphone-pro-max .img {
        position: absolute;
        top: 404px;
        left: 19px;
        width: 318px;
        height: 41px;
      }

      .iphone-pro-max .EVENTS-REGISTERED {
        position: absolute;
        top: 401px;
        left: 19px;
        font-family: "Lalezar-Regular", Helvetica;
        font-weight: 400;
        color: #000000;
        font-size: 32px;
        letter-spacing: 0;
        line-height: normal;
      }
    </style>
  </head>
  <body>
    <div class="iphone-pro-max">
      <div class="EVENT-REGISTRATION">EVENT&nbsp;&amp;&nbsp;REGISTRATION</div>
      <div class="rectangle"></div>
      <div class="FULL-NAME">FULL&nbsp;&amp;&nbsp;NAME</div>
      <div class="div"></div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper">DEPARTMENT</div>
      <div class="rectangle-3"></div>
      <div class="MOBILE-NUMBER">MOBILE&nbsp;&amp;&nbsp;NUMBER</div>
      <div class="rectangle-4"></div>
      <div class="text-wrapper-2">REGISTER</div>
      <div class="text-wrapper-3">REGISTER NUMBER</div>
      <img class="img" src="img/rectangle-8.svg" />
      <div class="EVENTS-REGISTERED">EVENTS&nbsp;&amp;&nbsp;REGISTERED</div>
    </div>
  </body>
</html>
```
```
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <style>
      .iphone-pro-max {
        background-image: url(./img/iphone-18-pro-max-2.png);
        background-size: cover;
        background-position: 50% 50%;
        width: 100%;
        min-width: 483px;
        min-height: 833px;
        position: relative;
      }

      .iphone-pro-max .CHRISTMAS-SURPRISES {
        position: absolute;
        top: 55px;
        left: 34px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #fefe77c;
        font-size: 36px;
        letter-spacing: 0;
        line-height: normal;
      }

      .iphone-pro-max .SPECIAL-GIFTS-FOR {
        position: absolute;
        top: 152px;
        left: 46px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
      }

      .iphone-pro-max .text-wrapper {
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #ffffff;
        font-size: 36px;
        letter-spacing: 0;
      }

      .iphone-pro-max .span {
        font-size: 32px;
      }

      .iphone-pro-max .SURPRISE-GOODIES-FOR {
        position: absolute;
        top: 250px;
        left: 34px;
        width: 426px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
      }

      .iphone-pro-max .SPREAD-JOY-SHARE {
        position: absolute;
        top: 372px;
        left: 12px;
        width: 460px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #f7d053;
        font-size: 36px;
        letter-spacing: 0;
        line-height: normal;
      }

      .iphone-pro-max .div {
        position: absolute;
        top: 431px;
        left: 19px;
        width: 223px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #e0d757;
        font-size: 36px;
        letter-spacing: 0;
        line-height: normal;
        white-space: nowrap;
      }

      .iphone-pro-max .text-wrapper-2 {
        position: absolute;
        top: 426px;
        left: 242px;
        font-family: "Kavoon-Regular", Helvetica;
        font-weight: 400;
        color: #ffffff;
        font-size: 36px;
        letter-spacing: 0;
        line-height: normal;
      }
    </style>
  </head>
  <body>
    <div class="iphone-pro-max">
      <div class="CHRISTMAS-SURPRISES">CHRISTMAS&nbsp;SURPRISES</div>
      <p class="SPECIAL-GIFTS-FOR">
        <span class="text-wrapper">🎁&nbsp;&nbsp;</span>
        <span class="span">SPECIAL&nbsp;&nbsp;GIFTS&nbsp;&nbsp;FOR <br />WINNERS</span>
      </p>
      <p class="SURPRISE-GOODIES-FOR">
        <span class="text-wrapper">🎁&nbsp;&nbsp;</span>
        <span class="span">SURPRISE&nbsp;&nbsp;GOODIES FOR PARTICIPANTS</span>
      </p>
      <div class="SPREAD-JOY-SHARE">SPREAD&nbsp;&nbsp;JOY&nbsp;&nbsp;SHARE LOVE</div>
      <div class="div">CONTACT US:</div>
      <div class="text-wrapper-2">📞9941554541</div>
    </div>
  </body>
</html>
```
# OUTPUT:
<img width="1212" height="625" alt="image" src="https://github.com/user-attachments/assets/164ccc9a-89b0-44af-acf6-26cd63226710" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
