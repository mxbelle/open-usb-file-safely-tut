<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tutorial for Charbel</title>
  <style>
    /* add a gradient background using CSS */
    body {
      /* dark gradient from black to dark blue */
      background: linear-gradient(black, #000033);
      font-family: 'Comic Sans MS', cursive, sans-serif;
      color: #eee; /* light text on dark background */
      margin: 20px auto;
      max-width: 600px;
      padding: 10px;
    }

    h1 {
      color: #7ec0ee;
      text-align: center;
      text-shadow: 1px 1px 2px #000;
    }

    .step {
      background: rgba(255,255,255,0.1);
      border: 1px solid #444;
      border-radius: 10px;
      padding: 10px 15px;
      margin-bottom: 10px;
      position: relative;
    }
    .step::before {
      content: '🔹';
      position: absolute;
      left: -25px;
      top: 10px;
    }

    a.button {
      display: inline-block;
      background: #ffcc00;
      color: #000;
      padding: .5em 1em;
      border-radius: 8px;
      text-decoration: none;
      font-weight: bold;
      margin-top: 10px;
    }
    a.button:hover { background: #ffaa00; }

    p { line-height: 1.6; }
  </style>
</head>
<body>
<h1>Tutorial for Charbel: how to open a usb file on windows 10.</h1>
<p class="step">1. First, you need to connect your usb to your computer.</p>
<p class="step">2. Then, you need to open the file explorer by clicking on the folder icon
on the taskbar or by pressing the Windows key + E on your keyboard.</p>
<p class="step">3. In the file explorer, you should see your usb drive listed under "This PC" or "My Computer". It may be labeled with the name of the usb drive or as "Removable Disk".</p>
<p class="step">4. Click on the usb drive to open it and view the files stored on it.</p>
<p class="step">5. You can now access, copy, or move the files from the usb drive
to your computer or vice versa.</p>
<p class="step">6. When you are finished, make sure to safely eject the usb drive by right-clicking on it and selecting "Eject" before physically removing it from your computer.</p>
<p><a href="#" class="button">Eject safely</a></p>
</body>
</html>

