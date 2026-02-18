<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Funny Sticker Maker</title>
    <style>
        body {
            font-family: 'Comic Sans MS', cursive, sans-serif; /* Playful font */
            background: linear-gradient(135deg, #ffeaa7, #fab1a0, #a29bfe); /* Pastel gradient */
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }
        h1 {
            color: #2d3436;
            text-shadow: 2px 2px #ffeaa7;
            margin-bottom: 20px;
        }
        .container {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 20px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 600px;
            width: 100%;
        }
        .sticker-canvas {
            border: 2px solid #a29bfe;
            border-radius: 15px;
            margin: 20px 0;
            position: relative;
            overflow: hidden;
        }
        img {
            width: 100%;
            height: auto;
            border-radius: 10px;
        }
        .text-overlay {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 24px;
            color: #fff;
            text-shadow: 2px 2px #000;
            pointer-events: none;
        }
        .controls {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin: 20px 0;
        }
        input, select, button {
            padding: 10px;
            border: none;
            border-radius: 10px;
            font-family: inherit;
        }
        input[type="text"] {
            flex: 1;
            min-width: 200px;
        }
        button {
            background: #6c5ce7;
            color: white;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover {
            background: #a29bfe;
        }
        .image-selector {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        .image-selector img {
            width: 80px;
            height: 80px;
            cursor: pointer;
            border: 2px solid transparent;
            border-radius: 10px;
            transition: border 0.3s;
        }
        .image-selector img:hover, .image-selector img.selected {
            border-color: #6c5ce7;
        }
    </style>
</head>
<body>
    <h1>Funny Sticker Maker</h1>
    <div class="container">
        <div class="image-selector">
            <img src="https://via.placeholder.com/100x100/ffcccc?text=Funny+Cat" alt="Funny Cat" onclick="selectImage(this)">
            <img src="https://via.placeholder.com/100x100/ccffcc?text=Dancing+Banana" alt="Dancing Banana" onclick="selectImage(this)">
            <img src="https://via.placeholder.com/100x100/ccccff?text=Meme+Face" alt="Meme Face" onclick="selectImage(this)">
        </div>
        <div class="sticker-canvas">
            <img id="stickerImage" src="https://via.placeholder.com/400x300/ffcccc?text=Select+an+Image" alt="Sticker Base">
            <div id="textOverlay" class="text-overlay">Your Funny Text</div>
        </div>
        <div class="controls">
            <input type="text" id="textInput" placeholder="Enter funny text" value="Your Funny Text">
            <select id="fontSelect">
                <option value="'Comic Sans MS', cursive">Comic Sans</option>
                <option value="'Impact', sans-serif">Impact</option>
                <option value="'Arial', sans-serif">Arial</option>
            </select>
            <input type="color" id="colorPicker" value="#ffffff">
            <input type="range" id="sizeSlider" min="12" max="48" value="24">
            <button onclick="updateSticker()">Update</button>
            <button onclick="downloadSticker()">Download Sticker</button>
        </div>
    </div>

    <script>
        let selectedImage = null;

        function selectImage(img) {
            document.querySelectorAll('.image-selector img').forEach(i => i.classList.remove('selected'));
            img.classList.add('selected');
            selectedImage = img.src;
            document.getElementById('stickerImage').src = selectedImage;
        }

        function updateSticker() {
            const text = document.getElementById('textInput').value;
            const font = document.getElementById('fontSelect').value;
            const color = document.getElementById('colorPicker').value;
            const size = document.getElementById('sizeSlider').value;

            const overlay = document.getElementById('textOverlay');
            overlay.textContent = text;
            overlay.style.fontFamily = font;
            overlay.style.color = color;
            overlay.style.fontSize = size + 'px';
        }

        function downloadSticker() {
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            const img = document.getElementById('stickerImage');
            const overlay = document.getElementById('textOverlay');

            canvas.width = img.naturalWidth;
            canvas.height = img.naturalHeight;
            ctx.drawImage(img, 0, 0);

            // Draw text
            ctx.font = overlay.style.fontSize + ' ' + overlay.style.fontFamily;
            ctx.fillStyle = overlay.style.color;
            ctx.textAlign = 'center';
            ctx.fillText(overlay.textContent, canvas.width / 2, canvas.height / 2);

            // Download
            const link = document.createElement('a');
            link.download = 'funny-sticker.png';
            link.href = canvas.toDataURL();
            link.click();
        }

        // Auto-update on input changes
        document.getElementById('textInput').addEventListener('input', updateSticker);
        document.getElementById('fontSelect').addEventListener('change', updateSticker);
        document.getElementById('colorPicker').addEventListener('input', updateSticker);
        document.getElementById('sizeSlider').addEventListener('input', updateSticker);
    </script>
</body>
</html>
