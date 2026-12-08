# Ex08 Event Registration Web Application
## Date:08.12.2026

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
html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="logo" src="img/logo-1.png" />
<div class="text-wrapper" >DRESTEIN’26</div>
<p class="div" >Wanna join our event ? ...</p>
<img class="screenshot" src="img/screenshot-2026-12-08-143444-1.png" />
<p class="p" >Are you a SEC student ?..</p>
<div class="rectangle" ></div>
<div class="text-wrapper-2" >LOGIN HERE</div>
<p class="text-wrapper-3" >Are you from another college?</p>
<div class="rectangle-2" ></div>
<div class="text-wrapper-4" >LOGIN HERE</div></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Gorditas-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Gorditas-Bold";
  src: local("Gorditas-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Google Sans Flex-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Google Sans Flex-Medium";
  src: local("Google Sans Flex-Medium");
}

style.css

.iphone-pro-max {
  background-color: #f041449c;
  width: 100%;
  min-width: 736px;
  min-height: 1238px;
  position: relative;
}

.iphone-pro-max .logo {
  position: absolute;
  top: 60px;
  left: 14px;
  width: 708px;
  height: 107px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 214px;
  left: 179px;
  width: 543px;
  font-family: "Gorditas-Bold", Helvetica;
  font-weight: 700;
  color: #660a0a;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .div {
  position: absolute;
  top: 619px;
  left: 193px;
  width: 543px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .screenshot {
  position: absolute;
  top: 296px;
  left: 57px;
  width: 562px;
  height: 306px;
  aspect-ratio: 1.84;
  object-fit: cover;
}

.iphone-pro-max .p {
  position: absolute;
  top: 687px;
  left: 14px;
  width: 464px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  top: 764px;
  left: 144px;
  width: 276px;
  height: 84px;
  position: absolute;
  background-color: #17c11da3;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 781px;
  left: 184px;
  width: 210px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #07023e;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 882px;
  left: 14px;
  width: 496px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-2 {
  top: 990px;
  left: 154px;
  width: 266px;
  height: 78px;
  position: absolute;
  background-color: #17c11da3;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 1010px;
  left: 194px;
  width: 186px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

PAGE 2:

html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="text-wrapper" >LIST OF EVENTS :</div>
<div class="CSS-battle-field" >---&gt;&nbsp;&nbsp; CSS Battle Field</div>
<div class="UI-UX-glitch-era" >---&gt;&nbsp;&nbsp; UI/UX Glitch Era</div>
<div class="python-rapper" >---&gt;&nbsp;&nbsp;Python Raper</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >join</div>
<div class="text-wrapper-3" >join</div>
<div class="text-wrapper-4" >join</div>
<img class="screenshot" src="img/screenshot-2026-12-08-165320-1.png" />
<img class="img" src="img/screenshot-2026-12-08-165516-1.png" />
<div class="coordinated-by-dr" >coordinated<br/> by :<br/>Dr.selvasachein</div>
<div class="coordinated-by-dr-2" >coordinated <br/>by:<br/>Dr.Kishore Kumar</div>
<div class="coodinated-by-dr" >coodinated <br/>by:<br/>Dr.Kaviyarasu</div>
<img class="screenshot-2" src="img/screenshot-2026-12-08-170405-1.png" /></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Google Sans Flex-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Google Sans Flex-Medium";
  src: local("Google Sans Flex-Medium");
}

style.css

.iphone-pro-max {
  background-color: #e16767e6;
  overflow: hidden;
  width: 100%;
  min-width: 737px;
  min-height: 1215px;
  position: relative;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 39px;
  left: 53px;
  width: 626px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .CSS-battle-field {
  position: absolute;
  top: 161px;
  left: 16px;
  width: 733px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .UI-UX-glitch-era {
  position: absolute;
  top: 513px;
  left: -8px;
  width: 672px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .python-raper {
  position: absolute;
  top: 871px;
  left: -8px;
  width: 643px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  top: 166px;
  left: 493px;
  position: absolute;
  width: 186px;
  height: 54px;
  background-color: #d9d9d9;
}

.iphone-pro-max .div {
  top: 871px;
  left: 488px;
  position: absolute;
  width: 186px;
  height: 54px;
  background-color: #d9d9d9;
}

.iphone-pro-max .rectangle-2 {
  top: 527px;
  left: 493px;
  position: absolute;
  width: 186px;
  height: 54px;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 166px;
  left: 555px;
  width: 124px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-3 {
  top: 527px;
  width: 124px;
  position: absolute;
  left: 540px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-4 {
  top: 871px;
  width: 81px;
  position: absolute;
  left: 540px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .screenshot {
  position: absolute;
  top: 262px;
  left: 379px;
  width: 349px;
  height: 210px;
  aspect-ratio: 1.66;
  object-fit: cover;
}

.iphone-pro-max .img {
  position: absolute;
  top: 621px;
  left: 366px;
  width: 312px;
  height: 197px;
  aspect-ratio: 1.59;
  object-fit: cover;
}

.iphone-pro-max .coordinated-by-dr {
  position: absolute;
  top: 275px;
  left: 53px;
  width: 289px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .coordinated-by-dr-2 {
  position: absolute;
  top: 631px;
  left: 69px;
  width: 257px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .coodinated-by-dr {
  position: absolute;
  top: 971px;
  left: 53px;
  width: 278px;
  font-family: "Google Sans Flex-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .screenshot-2 {
  position: absolute;
  top: 949px;
  left: 414px;
  width: 234px;
  height: 227px;
  aspect-ratio: 1.03;
  object-fit: cover;
}

PAGE 3:

html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="ENROLL-THE" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ENROLL THE REGISTERATON</div>
<p class="name-register-number" >Name:<br/><br/><br/>Register Number:<br/><br/><br/>Phone no:<br/><br/><br/>Department:<br/><br/><br/>E-Mail:<br/><br/><br/>College:<br/><br/><br/>Event you registered:</p>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper" >REGISTER</div>
<p class="THANK-YOU" ><span class="span" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; THANK</span>
<span class="text-wrapper-2" >&nbsp;</span>
<span class="span" >YOU!</span></p></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Google Sans Flex-Medium", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Google Sans Flex-Medium";
  src: local("Google Sans Flex-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Henny Penny-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Henny Penny-Regular";
  src: local("Henny Penny-Regular");
}

style.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Google Sans Flex-Medium", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Google Sans Flex-Medium";
  src: local("Google Sans Flex-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Henny Penny-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Henny Penny-Regular";
  src: local("Henny Penny-Regular");
}
```


## OUTPUT:

## Page 1:

<img width="452" height="758" alt="image" src="https://github.com/user-attachments/assets/08ead032-c16b-4aa8-a9ff-4fc4bd3e833f" />

## Page 2:
<img width="460" height="758" alt="image" src="https://github.com/user-attachments/assets/0f820c9e-2ab4-43fe-8366-03ed2cbe6c9a" />



## Page 3:

<img width="406" height="693" alt="image" src="https://github.com/user-attachments/assets/21fef648-7441-4496-9708-a020eb10b639" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
