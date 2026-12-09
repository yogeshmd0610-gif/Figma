# Ex08 Event Registration Web Application
## Date:03/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Page1:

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
<div class="android-compact" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >celanza 2026</div>
<img class="image" src="img/image-1.png" />
<p class="date-to" >Date: 02.03.26 to 06.03.26<br/>Time: 5:00 to 10:00</p></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-compact {
  background-color: #800a1e8f;
  width: 100%;
  min-width: 496px;
  min-height: 1104px;
  position: relative;
}

.android-compact .logo {
  position: absolute;
  top: 28px;
  left: 16px;
  width: 470px;
  height: 71px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 179px;
  left: 68px;
  width: 180px;
  height: 51px;
  background-color: #e31212;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 190px;
  left: 79px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .image {
  position: absolute;
  top: 256px;
  left: 55px;
  width: 377px;
  height: 472px;
  aspect-ratio: 0.8;
  object-fit: cover;
}

.android-compact .date-to {
  position: absolute;
  top: 805px;
  left: 55px;
  width: 385px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

Page2:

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
<div class="android-compact" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >celanza 2026</div>
<div class="div" >Reference no:</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-2" >Name:</div>
<div class="text-wrapper-3" >Department:</div>
<div class="text-wrapper-4" >Year:</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-5" >Register to the ticket</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-compact {
  background-color: #590406ba;
  width: 100%;
  min-width: 496px;
  min-height: 1104px;
  position: relative;
}

.android-compact .logo {
  position: absolute;
  top: 28px;
  left: 16px;
  width: 470px;
  height: 71px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 125px;
  left: 63px;
  width: 180px;
  height: 51px;
  background-color: #e31212;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 136px;
  left: 76px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 286px;
  left: 52px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 334px;
  left: 79px;
  width: 300px;
  height: 62px;
  background-color: #d9d9d9;
  border-radius: 4px;
}

.android-compact .rectangle-3 {
  position: absolute;
  top: 500px;
  left: 79px;
  width: 300px;
  height: 62px;
  background-color: #d9d9d9;
  border-radius: 4px;
}

.android-compact .rectangle-4 {
  position: absolute;
  top: 694px;
  left: 79px;
  width: 300px;
  height: 62px;
  background-color: #d9d9d9;
  border-radius: 4px;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 432px;
  left: 52px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 611px;
  left: 52px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 788px;
  left: 52px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-5 {
  position: absolute;
  top: 888px;
  left: 82px;
  width: 300px;
  height: 62px;
  background-color: #d9d9d9;
  border-radius: 4px;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 215px;
  left: 73px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}
```

## OUTPUT:

<img width="763" height="798" alt="735037356-b5aea234-1e02-4638-8c98-7225d86d6448" src="https://github.com/user-attachments/assets/0fb44eec-33e8-4cb2-b8f6-679b897b05d4" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
