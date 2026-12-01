<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>All-in-One File Converter | Fast, Free & Private</title>
  <!-- Tailwind CSS for Clean Modern UI -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- jsPDF for Image/Text to PDF -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <!-- PDF.js for PDF to Image -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <!-- JSZip for Batch Download -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
    body { font-family: 'Inter', sans-serif; }
    .drag-active { border-color: #4f46e5 !important; background-color: #eef2ff !important; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

  <!-- Navbar -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
    <div class="max-w-5xl mx-auto px-4 py-4 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="bg-indigo-600 text-white p-2 rounded-xl shadow-sm">
          <i data-lucide="refresh-cw" class="w-5 h-5"></i>
        </div>
        <div>
          <h1 class="font-bold text-lg text-slate-900 leading-tight">All-in-One Converter</h1>
          <p class="text-xs text-slate-500">Fast • Secure • Browser-Based</p>
        </div>
      </div>
      <span class="hidden sm:inline-flex items-center gap-1.5 text-xs font-medium bg-emerald-50 text-emerald-700 px-3 py-1.5 rounded-full border border-emerald-200">
        <i data-lucide="shield-check" class="w-3.5 h-3.5"></i> 100% Private (No Server Upload)
      </span>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-grow max-w-4xl w-full mx-auto px-4 py-8 sm:py-12">
    <!-- Hero Heading -->
    <div class="text-center mb-8">
      <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-3">
        Convert Any File in Seconds
      </h2>
      <p class="text-slate-600 max-w-xl mx-auto text-sm sm:text-base">
        Images (JPG, PNG, WebP), PDFs, Text, JSON, aur CSV files ko aasani se convert karein. Ek saath multiple files chunein.
      </p>
    </div>

    <!-- Supported Categories Pills -->
    <div class="flex flex-wrap justify-center gap-2 mb-8 text-xs font-medium">
      <span class="px-3 py-1.5 bg-white border border-slate-200 rounded-full text-slate-700 shadow-xs">🖼️ JPG / PNG / WebP</span>
      <span class="px-3 py-1.5 bg-white border border-slate-200 rounded-full text-slate-700 shadow-xs">📄 Image ↔ PDF</span>
      <span class="px-3 py-1.5 bg-white border border-slate-200 rounded-full text-slate-700 shadow-xs">📝 TXT → PDF / JSON</span>
      <span class="px-3 py-1.5 bg-white border border-slate-200 rounded-full text-slate-700 shadow-xs">📊 CSV ↔ JSON</span>
    </div>

    <!-- Upload Card -->
    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8">
      <!-- Dropzone -->
      <div id="dropzone" class="border-2 border-dashed border-slate-300 rounded-xl p-8 sm:p-12 text-center cursor-pointer hover:border-indigo-500 hover:bg-slate-50 transition-all">
        <input type="file" id="fileInput" class="hidden" multiple accept="image/*,.pdf,.txt,.csv,.json,.md" />
        <div class="w-14 h-14 bg-indigo-50 text-indigo-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
          <i data-lucide="upload-cloud" class="w-7 h-7"></i>
        </div>
        <h3 class="text-lg font-semibold text-slate-900 mb-1">Files yahan drop karein ya click karke chunein</h3>
        <p class="text-sm text-slate-500 mb-4">Supports JPG, PNG, WebP, GIF, BMP, PDF, TXT, CSV, JSON</p>
        <button type="button" onclick="document.getElementById('fileInput').click()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium text-sm px-5 py-2.5 rounded-xl shadow-xs transition">
          Select Files
        </button>
      </div>

      <!-- Controls Panel (Hidden until files are added) -->
      <div id="controlsPanel" class="hidden mt-8 pt-6 border-t border-slate-200">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-5">
          <div>
            <h4 class="font-semibold text-slate-900">Selected Files (<span id="fileCount">0</span>)</h4>
            <p class="text-xs text-slate-500">Har file ke liye output format chunein ya sabko ek saath set karein</p>
          </div>
          <div class="flex items-center gap-2">
            <button id="clearAllBtn" class="text-xs font-medium text-rose-600 hover:bg-rose-50 px-3 py-2 rounded-lg border border-rose-200 transition">
              Clear All
            </button>
          </div>
        </div>

        <!-- Global Settings Bar -->
        <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 mb-5 grid grid-cols-1 sm:grid-cols-3 gap-4 items-center">
          <div>
            <label class="block text-xs font-medium text-slate-600 mb-1">Apply Format to All (Same Type)</label>
            <select id="bulkFormatSelect" class="w-full bg-white border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="">-- Choose Bulk Format --</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-medium text-slate-600 mb-1">
              Image Quality: <span id="qualityValue" class="font-bold text-indigo-600">90%</span>
            </label>
            <input type="range" id="qualitySlider" min="10" max="100" value="90" class="w-full accent-indigo-600 cursor-pointer" />
          </div>
          <div id="mergePdfWrapper" class="hidden">
            <label class="flex items-center gap-2 cursor-pointer mt-4 sm:mt-5">
              <input type="checkbox" id="mergeImagesToSinglePdf" class="w-4 h-4 accent-indigo-600 rounded" />
              <span class="text-xs font-medium text-slate-700">Saari images ko 1 PDF mein merge karein</span>
            </label>
          </div>
        </div>

        <!-- File List -->
        <div id="fileList" class="space-y-3 mb-6"></div>

        <!-- Convert Action Button -->
        <div class="flex flex-col sm:flex-row items-center justify-end gap-3">
          <button id="convertBtn" class="w-full sm:w-auto bg-indigo-600 hover:bg-indigo-700 text-white font-semibold px-6 py-3 rounded-xl shadow-sm flex items-center justify-center gap-2 transition">
            <i data-lucide="zap" class="w-4 h-4"></i>
            <span>Convert All Files</span>
          </button>
        </div>
      </div>

      <!-- Output / Download Section -->
      <div id="outputPanel" class="hidden mt-8 pt-6 border-t border-slate-200">
        <div class="flex items-center justify-between mb-4">
          <h4 class="font-semibold text-emerald-700 flex items-center gap-2">
            <i data-lucide="check-circle-2" class="w-5 h-5"></i> Converted Files Ready!
          </h4>
          <button id="downloadAllZipBtn" class="hidden bg-slate-900 hover:bg-slate-800 text-white text-xs font-medium px-4 py-2 rounded-lg flex items-center gap-1.5 transition">
            <i data-lucide="archive" class="w-3.5 h-3.5"></i> Download All (ZIP)
          </button>
        </div>
        <div id="outputList" class="space-y-2.5"></div>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-6 text-center text-xs text-slate-500">
    <p>All-in-One File Converter • Files never leave your device.</p>
  </footer>

  <script>
    // Initialize Icons & PDF.js Worker
    lucide.createIcons();
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

    const dropzone = document.getElementById('dropzone');
    const fileInput = document.getElementById('fileInput');
    const controlsPanel = document.getElementById('controlsPanel');
    const fileListEl = document.getElementById('fileList');
    const fileCountEl = document.getElementById('fileCount');
    const bulkFormatSelect = document.getElementById('bulkFormatSelect');
    const qualitySlider = document.getElementById('qualitySlider');
    const qualityValue = document.getElementById('qualityValue');
    const mergePdfWrapper = document.getElementById('mergePdfWrapper');
    const mergeImagesCheckbox = document.getElementById('mergeImagesToSinglePdf');
    const convertBtn = document.getElementById('convertBtn');
    const outputPanel = document.getElementById('outputPanel');
    const outputListEl = document.getElementById('outputList');
    const downloadAllZipBtn = document.getElementById('downloadAllZipBtn');
    const clearAllBtn = document.getElementById('clearAllBtn');

    let filesQueue = [];
    let convertedResults = [];

    // Format Options Map by Category
    const FORMAT_OPTIONS = {
      image: [
        { value: 'image/jpeg', label: 'JPG / JPEG', ext: 'jpg' },
        { value: 'image/png', label: 'PNG', ext: 'png' },
        { value: 'image/webp', label: 'WebP', ext: 'webp' },
        { value: 'application/pdf', label: 'PDF Document', ext: 'pdf' }
      ],
      pdf: [
        { value: 'image/png', label: 'PNG Images (All Pages)', ext: 'png' },
        { value: 'image/jpeg', label: 'JPG Images (All Pages)', ext: 'jpg' },
        { value: 'text/plain', label: 'Extract Text (.txt)', ext: 'txt' }
      ],
      text: [
        { value: 'application/pdf', label: 'PDF Document', ext: 'pdf' },
        { value: 'application/json', label: 'JSON (.json)', ext: 'json' },
        { value: 'text/csv', label: 'CSV (.csv)', ext: 'csv' },
        { value: 'text/plain', label: 'Plain Text (.txt)', ext: 'txt' }
      ]
    };

    function getFileCategory(file) {
      const name = file.name.toLowerCase();
      if (file.type.startsWith('image/')) return 'image';
      if (file.type === 'application/pdf' || name.endsWith('.pdf')) return 'pdf';
      return 'text';
    }

    function formatBytes(bytes) {
      if (bytes === 0) return '0 B';
      const k = 1024;
      const sizes = ['B', 'KB', 'MB', 'GB'];
      const i = Math.floor(Math.log(bytes) / Math.log(k));
      return parseFloat((bytes / Math.pow(k, i)).toFixed(1)) + ' ' + sizes[i];
    }

    // Drag & Drop Events
    ['dragenter', 'dragover'].forEach(evt => {
      dropzone.addEventListener(evt, e => {
        e.preventDefault();
        dropzone.classList.add('drag-active');
      });
    });

    ['dragleave', 'drop'].forEach(evt => {
      dropzone.addEventListener(evt, e => {
        e.preventDefault();
        dropzone.classList.remove('drag-active');
      });
    });

    dropzone.addEventListener('drop', e => {
      handleFiles(e.dataTransfer.files);
    });

    fileInput.addEventListener('change', e => {
      handleFiles(e.target.files);
      fileInput.value = '';
    });

    qualitySlider.addEventListener('input', () => {
      qualityValue.textContent = qualitySlider.value + '%';
    });

    clearAllBtn.addEventListener('click', () => {
      filesQueue = [];
      convertedResults = [];
      renderQueue();
      outputPanel.classList.add('hidden');
    });

    function handleFiles(fileList) {
      Array.from(fileList).forEach(file => {
        const category = getFileCategory(file);
        const options = FORMAT_OPTIONS[category];
        // Pick a smart default different from source
        let defaultTarget = options[0].value;
        if (file.type === 'image/jpeg' && options[1]) defaultTarget = options[1].value;

        filesQueue.push({
          id: Math.random().toString(36).substring(2, 9),
          file,
          category,
          targetFormat: defaultTarget
        });
      });
      renderQueue();
    }

    function renderQueue() {
      fileCountEl.textContent = filesQueue.length;
      if (filesQueue.length === 0) {
        controlsPanel.classList.add('hidden');
        return;
      }
      controlsPanel.classList.remove('hidden');

      // Check if multiple images exist for PDF merge option
      const imageCount = filesQueue.filter(f => f.category === 'image').length;
      if (imageCount > 1) {
        mergePdfWrapper.classList.remove('hidden');
      } else {
        mergePdfWrapper.classList.add('hidden');
        mergeImagesCheckbox.checked = false;
      }

      // Populate Bulk Select
      const categoriesPresent = [...new Set(filesQueue.map(f => f.category))];
      bulkFormatSelect.innerHTML = '<option value="">-- Choose Bulk Format --</option>';
      categoriesPresent.forEach(cat => {
        FORMAT_OPTIONS[cat].forEach(opt => {
          const optionEl = document.createElement('option');
          optionEl.value = `${cat}|${opt.value}`;
          optionEl.textContent = `${cat.toUpperCase()} → ${opt.label}`;
          bulkFormatSelect.appendChild(optionEl);
        });
      });

      // Render Each File Row
      fileListEl.innerHTML = '';
      filesQueue.forEach((item, index) => {
        const optionsHtml = FORMAT_OPTIONS[item.category].map(opt =>
          `<option value="${opt.value}" ${item.targetFormat === opt.value ? 'selected' : ''}>${opt.label}</option>`
        ).join('');

        const row = document.createElement('div');
        row.className = 'flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-3.5 bg-slate-50 border border-slate-200 rounded-xl';
        row.innerHTML = `
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-9 h-9 rounded-lg bg-indigo-100 text-indigo-600 flex items-center justify-center shrink-0 font-bold text-xs uppercase">
              ${item.file.name.split('.').pop().slice(0, 4)}
            </div>
            <div class="min-w-0">
              <p class="text-sm font-medium text-slate-900 truncate">${item.file.name}</p>
              <p class="text-xs text-slate-500">${formatBytes(item.file.size)}</p>
            </div>
          </div>
          <div class="flex items-center gap-2 self-end sm:self-center">
            <span class="text-xs text-slate-500">Convert to:</span>
            <select data-id="${item.id}" class="target-select bg-white border border-slate-300 rounded-lg px-2.5 py-1.5 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500">
              ${optionsHtml}
            </select>
            <button data-index="${index}" class="remove-btn p-1.5 text-slate-400 hover:text-rose-600 rounded-lg transition" title="Remove">
              <i data-lucide="x" class="w-4 h-4"></i>
            </button>
          </div>
        `;
        fileListEl.appendChild(row);
      });

      lucide.createIcons();

      // Bind row listeners
      document.querySelectorAll('.target-select').forEach(sel => {
        sel.addEventListener('change', e => {
          const item = filesQueue.find(f => f.id === e.target.dataset.id);
          if (item) item.targetFormat = e.target.value;
        });
      });

      document.querySelectorAll('.remove-btn').forEach(btn => {
        btn.addEventListener('click', e => {
          const idx = parseInt(e.currentTarget.dataset.index);
          filesQueue.splice(idx, 1);
          renderQueue();
        });
      });
    }

    bulkFormatSelect.addEventListener('change', e => {
      if (!e.target.value) return;
      const [cat, target] = e.target.value.split('|');
      filesQueue.forEach(item => {
        if (item.category === cat) item.targetFormat = target;
      });
      renderQueue();
    });

    // Conversion Helpers
    function loadImage(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = e => {
          const img = new Image();
          img.onload = () => resolve(img);
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function convertImageFile(file, targetMime, quality) {
      const img = await loadImage(file);
      const canvas = document.createElement('canvas');
      canvas.width = img.width;
      canvas.height = img.height;
      const ctx = canvas.getContext('2d');
      if (targetMime === 'image/jpeg') {
        ctx.fillStyle = '#FFFFFF';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
      }
      ctx.drawImage(img, 0, 0);

      if (targetMime === 'application/pdf') {
        const { jsPDF } = window.jspdf;
        const orientation = img.width > img.height ? 'l' : 'p';
        const pdf = new jsPDF({ orientation, unit: 'px', format: [img.width, img.height] });
        const imgData = canvas.toDataURL('image/jpeg', quality);
        pdf.addImage(imgData, 'JPEG', 0, 0, img.width, img.height);
        return pdf.output('blob');
      }

      return new Promise(resolve => {
        canvas.toBlob(blob => resolve(blob), targetMime, quality);
      });
    }

    async function mergeImagesToPdf(imageItems, quality) {
      const { jsPDF } = window.jspdf;
      let pdf = null;

      for (let i = 0; i < imageItems.length; i++) {
        const img = await loadImage(imageItems[i].file);
        const canvas = document.createElement('canvas');
        canvas.width = img.width;
        canvas.height = img.height;
        const ctx = canvas.getContext('2d');
        ctx.fillStyle = '#FFFFFF';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.drawImage(img, 0, 0);
        const imgData = canvas.toDataURL('image/jpeg', quality);
        const orientation = img.width > img.height ? 'l' : 'p';

        if (i === 0) {
          pdf = new jsPDF({ orientation, unit: 'px', format: [img.width, img.height] });
        } else {
          pdf.addPage([img.width, img.height], orientation);
        }
        pdf.addImage(imgData, 'JPEG', 0, 0, img.width, img.height);
      }
      return pdf.output('blob');
    }

    async function convertPdfFile(file, targetMime, quality) {
      const arrayBuffer = await file.arrayBuffer();
      const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      const outputs = [];
      const baseName = file.name.replace(/\.pdf$/i, '');

      if (targetMime === 'text/plain') {
        let fullText = '';
        for (let p = 1; p <= pdf.numPages; p++) {
          const page = await pdf.getPage(p);
          const content = await page.getTextContent();
          const pageText = content.items.map(item => item.str).join(' ');
          fullText += `--- Page ${p} ---\n${pageText}\n\n`;
        }
        outputs.push({
          name: `${baseName}.txt`,
          blob: new Blob([fullText], { type: 'text/plain' })
        });
        return outputs;
      }

      const ext = targetMime === 'image/png' ? 'png' : 'jpg';
      for (let p = 1; p <= pdf.numPages; p++) {
        const page = await pdf.getPage(p);
        const viewport = page.getViewport({ scale: 2.0 });
        const canvas = document.createElement('canvas');
        canvas.width = viewport.width;
        canvas.height = viewport.height;
        const ctx = canvas.getContext('2d');
        await page.render({ canvasContext: ctx, viewport }).promise;

        const blob = await new Promise(res => canvas.toBlob(res, targetMime, quality));
        outputs.push({
          name: `${baseName}_page_${p}.${ext}`,
          blob
        });
      }
      return outputs;
    }

    async function convertTextFile(file, targetMime) {
      const text = await file.text();
      const baseName = file.name.replace(/\.[^/.]+$/, '');

      if (targetMime === 'application/pdf') {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF();
        const lines = doc.splitTextToSize(text, 180);
        let y = 15;
        lines.forEach(line => {
          if (y > 280) {
            doc.addPage();
            y = 15;
          }
          doc.text(line, 15, y);
          y += 7;
        });
        return { name: `${baseName}.pdf`, blob: doc.output('blob') };
      }

      if (targetMime === 'application/json') {
        // Try CSV to JSON if CSV, else wrap lines
        const lines = text.trim().split(/\r?\n/);
        if (file.name.toLowerCase().endsWith('.csv') && lines.length > 1) {
          const headers = lines[0].split(',').map(h => h.trim());
          const jsonArr = lines.slice(1).map(row => {
            const vals = row.split(',');
            const obj = {};
            headers.forEach((h, idx) => obj[h] = (vals[idx] || '').trim());
            return obj;
          });
          return {
            name: `${baseName}.json`,
            blob: new Blob([JSON.stringify(jsonArr, null, 2)], { type: 'application/json' })
          };
        }
        return {
          name: `${baseName}.json`,
          blob: new Blob([JSON.stringify({ content: lines }, null, 2)], { type: 'application/json' })
        };
      }

      if (targetMime === 'text/csv') {
        try {
          const parsed = JSON.parse(text);
          if (Array.isArray(parsed) && parsed.length > 0 && typeof parsed[0] === 'object') {
            const headers = Object.keys(parsed[0]);
            const csvRows = [
              headers.join(','),
              ...parsed.map(obj => headers.map(h => JSON.stringify(obj[h] ?? '')).join(','))
            ];
            return {
              name: `${baseName}.csv`,
              blob: new Blob([csvRows.join('\n')], { type: 'text/csv' })
            };
          }
        } catch (e) {}
        return { name: `${baseName}.csv`, blob: new Blob([text], { type: 'text/csv' }) };
      }

      return { name: `${baseName}.txt`, blob: new Blob([text], { type: 'text/plain' }) };
    }

    // Main Convert Handler
    convertBtn.addEventListener('click', async () => {
      if (filesQueue.length === 0) return;

      convertBtn.disabled = true;
      convertBtn.innerHTML = `<i data-lucide="loader-2" class="w-4 h-4 animate-spin"></i><span>Converting...</span>`;
      lucide.createIcons();

      convertedResults = [];
      const quality = parseInt(qualitySlider.value) / 100;

      try {
        let itemsToProcess = [...filesQueue];

        // Handle Merged Image PDF if checked
        if (mergeImagesCheckbox.checked) {
          const imgItems = itemsToProcess.filter(i => i.category === 'image');
          if (imgItems.length > 0) {
            const mergedBlob = await mergeImagesToPdf(imgItems, quality);
            convertedResults.push({ name: 'Merged_Images.pdf', blob: mergedBlob });
            itemsToProcess = itemsToProcess.filter(i => i.category !== 'image');
          }
        }

        for (const item of itemsToProcess) {
          const baseName = item.file.name.replace(/\.[^/.]+$/, '');
          const optObj = FORMAT_OPTIONS[item.category].find(o => o.value === item.targetFormat);
          const ext = optObj ? optObj.ext : 'bin';

          if (item.category === 'image') {
            const blob = await convertImageFile(item.file, item.targetFormat, quality);
            convertedResults.push({ name: `${baseName}.${ext}`, blob });
          } else if (item.category === 'pdf') {
            const pdfOuts = await convertPdfFile(item.file, item.targetFormat, quality);
            convertedResults.push(...pdfOuts);
          } else {
            const txtOut = await convertTextFile(item.file, item.targetFormat);
            convertedResults.push(txtOut);
          }
        }

        renderOutputs();
      } catch (err) {
        alert('Conversion mein error aaya: ' + err.message);
      } finally {
        convertBtn.disabled = false;
        convertBtn.innerHTML = `<i data-lucide="zap" class="w-4 h-4"></i><span>Convert All Files</span>`;
        lucide.createIcons();
      }
    });

    function renderOutputs() {
      if (convertedResults.length === 0) return;
      outputPanel.classList.remove('hidden');
      outputListEl.innerHTML = '';

      if (convertedResults.length > 1) {
        downloadAllZipBtn.classList.remove('hidden');
      } else {
        downloadAllZipBtn.classList.add('hidden');
      }

      convertedResults.forEach(res => {
        const url = URL.createObjectURL(res.blob);
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-3 p-3 bg-emerald-50/60 border border-emerald-200 rounded-xl';
        row.innerHTML = `
          <div class="min-w-0">
            <p class="text-sm font-medium text-slate-900 truncate">${res.name}</p>
            <p class="text-xs text-slate-500">${formatBytes(res.blob.size)}</p>
          </div>
          <a href="${url}" download="${res.name}" class="shrink-0 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-medium px-3.5 py-2 rounded-lg flex items-center gap-1.5 transition">
            <i data-lucide="download" class="w-3.5 h-3.5"></i> Download
          </a>
        `;
        outputListEl.appendChild(row);
      });

      lucide.createIcons();
      outputPanel.scrollIntoView({ behavior: 'smooth' });
    }

    // Download All as ZIP
    downloadAllZipBtn.addEventListener('click', async () => {
      const zip = new JSZip();
      convertedResults.forEach(res => {
        zip.file(res.name, res.blob);
      });
      const zipBlob = await zip.generateAsync({ type: 'blob' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(zipBlob);
      link.download = 'Converted_Files.zip';
      link.click();
    });
  </script>
</body>
</html>
