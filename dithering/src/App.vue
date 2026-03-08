<template>
  <div class="app-container">
    <aside class="controls">
      <h1>Dithering Lab 🕹️</h1>

      <div class="group">
        <label>1. Upload image:</label>
        <input type="file" @change="handleUpload" accept="image/*" />
      </div>

      <div class="group">
        <label>2. Trichrome algorithm:</label>
        <select v-model="trichromeAlgorithm">
          <option value="floyd">Floyd-Steinberg</option>
          <option value="atkinson">Atkinson</option>
        </select>
      </div>

      <button @click="runComparison" :disabled="!imageLoaded">Dither!</button>

      <div class="info" v-if="imageLoaded">
        <p>Размер: {{ imgWidth }}x{{ imgHeight }}</p>
      </div>
    </aside>

    <main class="preview-grid">
      <div class="canvas-card" title="Click to download">
        <span>Original image</span>
        <canvas ref="canvasOrig" @click="downloadImage('orig')"></canvas>
      </div>
      <div class="canvas-card" title="Click to download">
        <span>Option 1 (Floyd-Steinberg)</span>
        <canvas ref="canvasV1" @click="downloadImage('v1')"></canvas>
      </div>
      <div class="canvas-card" title="Click to download">
        <span>Option 2 (Atkinson)</span>
        <canvas ref="canvasV2" @click="downloadImage('v2')"></canvas>
      </div>
      <div class="canvas-card" title="Click to download">
        <span>Option 3 (Trichrome)</span>
        <canvas ref="canvasV3" @click="downloadImage('v3')"></canvas>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const originalFileName = ref('image');

const canvasOrig = ref(null);
const canvasV1 = ref(null);
const canvasV2 = ref(null);
const canvasV3 = ref(null);

const imageLoaded = ref(false);
const imgWidth = ref(0);
const imgHeight = ref(0);
let originalImage = null;

const trichromeAlgorithm = ref('floyd');

const handleUpload = (event) => {
  const file = event.target.files[0];
  if (!file) return;

  originalFileName.value = file.name.replace(/\.[^/.]+$/, "");

  const reader = new FileReader();
  reader.onload = (e) => {
    const img = new Image();
    img.onload = () => {
      originalImage = img;
      imgWidth.value = img.width;
      imgHeight.value = img.height;
      updateAllCanvases(img);
      imageLoaded.value = true;
    };
    img.src = e.target.result;
  };
  reader.readAsDataURL(file);
};

const downloadImage = (type) => {
  if (!imageLoaded.value) return;

  let targetCanvas;
  let suffix = '';

  if (type === 'orig') {
    targetCanvas = canvasOrig.value;
    suffix = '-orig';
  } else if (type === 'v1') {
    targetCanvas = canvasV1.value;
    suffix = '-fld-stbrg';
  } else if (type === 'v2') {
    targetCanvas = canvasV2.value;
    suffix = '-atk';
  } else if (type === 'v3') {
    targetCanvas = canvasV3.value;

    const algo = trichromeAlgorithm.value === 'floyd' ? 'fld-stbrg' : 'atk';
    suffix = `-trichrome-${algo}`;
  }

  if (!targetCanvas) return;
  //file to canvas
  targetCanvas.toBlob((blob) => {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `${originalFileName.value}${suffix}.png`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }, 'image/png');
};

const updateAllCanvases = (img) => {
  const canvases = [canvasOrig.value, canvasV1.value, canvasV2.value, canvasV3.value];
  canvases.forEach(canvas => {
    if (!canvas) return;
    canvas.width = img.width;
    canvas.height = img.height;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(img, 0, 0);
  });
};

const runComparison = () => {
  if (!originalImage) return;
  console.log("Start dithering...");

  processCanvas(canvasV1.value, (pixels) => {
    applyGrayscale(pixels);
    applyFloydSteinberg(pixels, imgWidth.value, imgHeight.value);
  });

  processCanvas(canvasV2.value, (pixels) => {
    applyGrayscale(pixels);
    applyAtkinson(pixels, imgWidth.value, imgHeight.value);
  });

  processCanvas(canvasV3.value, (pixels) => {
    applyTrichrome(pixels, imgWidth.value, imgHeight.value, trichromeAlgorithm.value);
  });

  console.log("Done!");
};

function processCanvas(canvas, filterFn) {
  if (!canvas) return;
  try {
    const ctx = canvas.getContext('2d');
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);

    filterFn(imageData.data);

    ctx.putImageData(imageData, 0, 0);
  } catch (error) {
    console.error("Error happened while processing:", error);
  }
}

function applyGrayscale(pixels) {
  for (let i = 0; i < pixels.length; i += 4) {
    const r = pixels[i];
    const g = pixels[i + 1];
    const b = pixels[i + 2];
    const avg = 0.299 * r + 0.587 * g + 0.114 * b;
    pixels[i] = avg;
    pixels[i + 1] = avg;
    pixels[i + 2] = avg;
  }
}

function applyFloydSteinberg(pixels, width, height) {
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const i = (y * width + x) * 4;
      const oldR = pixels[i];
      const newR = oldR > 128 ? 255 : 0;

      pixels[i] = pixels[i + 1] = pixels[i + 2] = newR;
      const err = oldR - newR;

      distributeError(pixels, x + 1, y, width, height, err * 7 / 16);
      distributeError(pixels, x - 1, y + 1, width, height, err * 3 / 16);
      distributeError(pixels, x, y + 1, width, height, err * 5 / 16);
      distributeError(pixels, x + 1, y + 1, width, height, err * 1 / 16);
    }
  }
}

function applyAtkinson(pixels, width, height) {
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const i = (y * width + x) * 4;
      const oldR = pixels[i];
      const newR = oldR > 128 ? 255 : 0;

      pixels[i] = pixels[i + 1] = pixels[i + 2] = newR;

      const err = (oldR - newR) / 8;

      distributeError(pixels, x + 1, y, width, height, err);
      distributeError(pixels, x + 2, y, width, height, err);
      distributeError(pixels, x - 1, y + 1, width, height, err);
      distributeError(pixels, x, y + 1, width, height, err);
      distributeError(pixels, x + 1, y + 1, width, height, err);
      distributeError(pixels, x, y + 2, width, height, err);
    }
  }
}

function applyTrichrome(pixels, width, height, mode) {
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const i = (y * width + x) * 4;

      const oldR = pixels[i];
      const oldG = pixels[i + 1];
      const oldB = pixels[i + 2];

      const newR = oldR > 128 ? 255 : 0;
      const newG = oldG > 128 ? 255 : 0;
      const newB = oldB > 128 ? 255 : 0;

      pixels[i] = newR;
      pixels[i + 1] = newG;
      pixels[i + 2] = newB;

      const errR = oldR - newR;
      const errG = oldG - newG;
      const errB = oldB - newB;

      if (mode === 'floyd') {
        distributeColorError(pixels, x + 1, y, width, height, errR, errG, errB, 7 / 16);
        distributeColorError(pixels, x - 1, y + 1, width, height, errR, errG, errB, 3 / 16);
        distributeColorError(pixels, x, y + 1, width, height, errR, errG, errB, 5 / 16);
        distributeColorError(pixels, x + 1, y + 1, width, height, errR, errG, errB, 1 / 16);
      } else if (mode === 'atkinson') {
        const eR = errR / 8, eG = errG / 8, eB = errB / 8;
        distributeColorError(pixels, x + 1, y, width, height, eR, eG, eB, 1);
        distributeColorError(pixels, x + 2, y, width, height, eR, eG, eB, 1);
        distributeColorError(pixels, x - 1, y + 1, width, height, eR, eG, eB, 1);
        distributeColorError(pixels, x, y + 1, width, height, eR, eG, eB, 1);
        distributeColorError(pixels, x + 1, y + 1, width, height, eR, eG, eB, 1);
        distributeColorError(pixels, x, y + 2, width, height, eR, eG, eB, 1);
      }
    }
  }
}

function distributeError(pixels, x, y, width, height, err) {
  if (x < 0 || x >= width || y < 0 || y >= height) return;
  const i = (y * width + x) * 4;

  const roundedErr = Math.round(err);
  pixels[i] += roundedErr;
  pixels[i + 1] += roundedErr;
  pixels[i + 2] += roundedErr;
}

function distributeColorError(pixels, x, y, width, height, errR, errG, errB, ratio) {
  if (x < 0 || x >= width || y < 0 || y >= height) return;
  const i = (y * width + x) * 4;

  pixels[i]     += Math.round(errR * ratio);
  pixels[i + 1] += Math.round(errG * ratio);
  pixels[i + 2] += Math.round(errB * ratio);
}
</script>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
  background: #ffffff;
  color: #2c3e50;
  font-family: 'Inter', -apple-system, sans-serif;
}

.controls {
  width: 280px;
  padding: 2rem;
  background: #f8f9fa;
  border-right: 1px solid #eaeaea;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  box-shadow: 2px 0 5px rgba(0,0,0,0.02);
}

.preview-grid {
  flex-grow: 1;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 20px;
  padding: 25px;
  background: #f0f2f5;
  overflow: auto;
}

.canvas-card {
  background: #ffffff;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 15px;
  border: 1px solid #e0e0e0;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  transition: box-shadow 0.2s ease;
}

.canvas-card:hover {
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
}

canvas {
  max-width: 100%;
  max-height: 475px;
  width: auto;
  height: auto;
  object-fit: contain;
  background: #fafafa;
  border: 2px solid transparent;
  border-radius: 4px;
  transition: border-color 0.2s ease, transform 0.2s ease;
}

canvas:hover {
  cursor: pointer;
  border-color: #42b883;
  transform: scale(1.02);
}

.group { display: flex; flex-direction: column; gap: 8px; }

h1 {
  font-size: 1.4rem;
  margin: 0;
  color: #2c3e50;
  border-bottom: 2px solid #42b883;
  padding-bottom: 10px;
}

button {
  padding: 12px;
  background: #42b883;
  border: none;
  border-radius: 8px;
  color: white;
  cursor: pointer;
  font-weight: 600;
  transition: filter 0.2s;
}

button:hover:not(:disabled) {
  filter: brightness(1.1);
}

button:disabled {
  background: #ccd1d9;
  cursor: not-allowed;
}

.info {
  font-size: 0.85rem;
  color: #666;
  background: #fff;
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #eee;
}
</style>