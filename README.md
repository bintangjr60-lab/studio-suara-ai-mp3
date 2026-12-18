<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Studio Suara AI - Text to Speech</title>
    <!-- Memuat Tailwind CSS untuk styling modern dan responsif -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Memuat Font Inter dari Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Memuat Font Awesome untuk ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Memuat LameJS untuk konversi audio ke MP3 langsung di browser -->
    <script src="https://cdn.jsdelivr.net/npm/lamejs@1.2.1/lame.min.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            900: '#312e81',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col justify-between selection:bg-brand-500 selection:text-white">

    <!-- Header / Navbar -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-10 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brand-500 to-purple-600 flex items-center justify-center text-white shadow-md">
                    <i class="fa-solid fa-wave-square text-lg"></i>
                </div>
                <div>
                    <h1 class="font-bold text-lg sm:text-xl text-slate-900 leading-tight">Studio Suara AI</h1>
                    <p class="text-xs text-slate-500 hidden sm:block">Ubah teks menjadi narasi suara alami & emosional</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                    Siap Digunakan
                </span>
            </div>
        </div>
    </header>

    <!-- Konten Utama -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">
        
        <!-- Kotak Pesan Notifikasi (Pengganti alert) -->
        <div id="notificationBox" class="hidden mb-6 p-4 rounded-xl border flex items-start gap-3 transition-all duration-300 shadow-sm" role="alert">
            <i id="notificationIcon" class="fa-solid fa-circle-info mt-0.5 text-lg"></i>
            <div class="flex-1">
                <h3 id="notificationTitle" class="font-semibold text-sm">Pemberitahuan</h3>
                <p id="notificationMessage" class="text-sm mt-0.5 opacity-90"></p>
            </div>
            <button onclick="hideNotification()" class="text-slate-400 hover:text-slate-600 p-1">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Panel Pengaturan (Kiri / Atas) -->
            <div class="lg:col-span-5 space-y-5">
                <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-5">
                    <h2 class="font-semibold text-base text-slate-900 flex items-center gap-2 border-b border-slate-100 pb-3">
                        <i class="fa-solid fa-sliders text-brand-600"></i>
                        Pengaturan Suara & Gaya
                    </h2>

                    <!-- Input API Key (Untuk Penggunaan di VS Code / Lokal) -->
                    <div class="bg-amber-50/70 p-3.5 rounded-xl border border-amber-200/80">
                        <label for="apiKeyInput" class="block text-xs font-semibold text-amber-900 mb-1 flex items-center justify-between">
                            <span><i class="fa-solid fa-key mr-1 text-amber-600"></i> Gemini API Key (Wajib di Lokal)</span>
                            <a href="https://aistudio.google.com/app/apikey" target="_blank" class="text-brand-600 hover:underline font-medium">Dapatkan Key &rarr;</a>
                        </label>
                        <div class="relative">
                            <input type="password" id="apiKeyInput" placeholder="Tempel AIzaSy... di sini" 
                                class="w-full bg-white border border-amber-300 text-slate-800 text-xs rounded-lg focus:ring-2 focus:ring-brand-500 focus:border-brand-500 block p-2.5 pr-9 transition-colors">
                            <button type="button" onclick="toggleApiKeyVisibility()" class="absolute inset-y-0 right-0 flex items-center px-2.5 text-slate-400 hover:text-slate-600 cursor-pointer" title="Tampilkan/Sembunyikan API Key">
                                <i id="eyeIcon" class="fa-solid fa-eye text-xs"></i>
                            </button>
                        </div>
                        <p class="text-[11px] text-amber-800/80 mt-1">Tersimpan otomatis di browser Anda. Kosongkan jika dijalankan di pratinjau Canvas.</p>
                    </div>

                    <!-- Pilihan Bahasa -->
                    <div>
                        <label for="languageSelect" class="block text-sm font-medium text-slate-700 mb-1.5">
                            Pilih Bahasa
                        </label>
                        <div class="relative">
                            <select id="languageSelect" class="w-full appearance-none bg-slate-50 border border-slate-300 text-slate-800 text-sm rounded-xl focus:ring-2 focus:ring-brand-500 focus:border-brand-500 block p-3 pr-10 transition-colors cursor-pointer">
                                <option value="id-ID" selected>🇮🇩 Bahasa Indonesia (Default)</option>
                                <option value="en-US">🇺🇸 Bahasa Inggris (US)</option>
                                <option value="ja-JP">🇯🇵 Bahasa Jepang</option>
                                <option value="ko-KR">🇰🇷 Bahasa Korea</option>
                                <option value="ar-EG">🇸🇦 Bahasa Arab</option>
                                <option value="es-US">🇪🇸 Bahasa Spanyol</option>
                                <option value="fr-FR">🇫🇷 Bahasa Prancis</option>
                            </select>
                            <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-3 text-slate-500">
                                <i class="fa-solid fa-chevron-down text-xs"></i>
                            </div>
                        </div>
                    </div>

                    <!-- Pilihan Gender / Kategori Suara -->
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-1.5">
                            Kategori Karakter Suara
                        </label>
                        <div class="grid grid-cols-2 gap-2.5">
                            <button type="button" id="btnGenderFemale" onclick="selectGender('female')" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border-2 border-brand-600 bg-brand-50 text-brand-700 font-medium text-sm transition-all cursor-pointer">
                                <i class="fa-solid fa-venus"></i>
                                Wanita
                            </button>
                            <button type="button" id="btnGenderMale" onclick="selectGender('male')" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:bg-slate-50 font-medium text-sm transition-all cursor-pointer">
                                <i class="fa-solid fa-mars"></i>
                                Pria
                            </button>
                        </div>
                    </div>

                    <!-- Pilihan Karakter Spesifik -->
                    <div>
                        <label for="voiceSelect" class="block text-sm font-medium text-slate-700 mb-1.5">
                            Karakter Pengisi Suara
                        </label>
                        <div class="relative">
                            <select id="voiceSelect" class="w-full appearance-none bg-slate-50 border border-slate-300 text-slate-800 text-sm rounded-xl focus:ring-2 focus:ring-brand-500 focus:border-brand-500 block p-3 pr-10 transition-colors cursor-pointer">
                                <!-- Opsi diisi secara dinamis oleh JavaScript -->
                            </select>
                            <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-3 text-slate-500">
                                <i class="fa-solid fa-chevron-down text-xs"></i>
                            </div>
                        </div>
                        <p id="voiceDesc" class="text-xs text-slate-500 mt-1.5 italic">Karakter suara lembut dan jernih.</p>
                    </div>

                    <!-- Pilihan Emosi / Vibe -->
                    <div>
                        <label for="emotionSelect" class="block text-sm font-medium text-slate-700 mb-1.5">
                            Emosi / Vibe Narasi
                        </label>
                        <div class="relative">
                            <select id="emotionSelect" class="w-full appearance-none bg-slate-50 border border-slate-300 text-slate-800 text-sm rounded-xl focus:ring-2 focus:ring-brand-500 focus:border-brand-500 block p-3 pr-10 transition-colors cursor-pointer">
                                <option value="normal">😐 Normal / Netral (Alami)</option>
                                <option value="ceria">😄 Ceria & Antusias (Bersemangat)</option>
                                <option value="sedih">😢 Sedih & Melankolis (Mendalam)</option>
                                <option value="puitis">🎭 Puitis & Dramatis (Penuh Penghayatan)</option>
                                <option value="tenang">🧘 Tenang & Lembut (Menenangkan)</option>
                                <option value="tegas">📢 Tegas & Berwibawa (Profesional)</option>
                                <option value="berbisik">🤫 Berbisik & Misterius (Pelan)</option>
                            </select>
                            <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-3 text-slate-500">
                                <i class="fa-solid fa-chevron-down text-xs"></i>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Kartu Tips Singkat -->
                <div class="bg-gradient-to-br from-indigo-50 to-purple-50 p-5 rounded-2xl border border-indigo-100">
                    <h3 class="text-xs font-bold uppercase tracking-wider text-indigo-800 mb-2 flex items-center gap-1.5">
                        <i class="fa-solid fa-lightbulb text-amber-500"></i> Tips Intonasi
                    </h3>
                    <p class="text-xs text-indigo-900/80 leading-relaxed">
                        Gunakan tanda baca seperti koma (<b>,</b>), titik (<b>.</b>), tanda seru (<b>!</b>), atau elipsis (<b>...</b>) untuk memberikan jeda napas dan penekanan emosi yang lebih natural pada hasil suara.
                    </p>
                </div>
            </div>

            <!-- Panel Input Teks & Output Audio (Kanan / Bawah) -->
            <div class="lg:col-span-7 flex flex-col space-y-5">
                
                <!-- Kolom Narasi Tanpa Batas -->
                <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm flex-grow flex flex-col">
                    <div class="flex items-center justify-between mb-3">
                        <label for="narrativeInput" class="font-semibold text-base text-slate-900 flex items-center gap-2">
                            <i class="fa-solid fa-align-left text-brand-600"></i>
                            Teks Narasi
                        </label>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="insertSampleText()" class="text-xs font-medium text-brand-600 hover:text-brand-700 bg-brand-50 hover:bg-brand-100 px-2.5 py-1.5 rounded-lg transition-colors cursor-pointer">
                                <i class="fa-solid fa-wand-magic-sparkles mr-1"></i> Contoh Teks
                            </button>
                            <button type="button" onclick="clearText()" class="text-xs font-medium text-slate-500 hover:text-rose-600 bg-slate-100 hover:bg-rose-50 px-2.5 py-1.5 rounded-lg transition-colors cursor-pointer" title="Hapus semua teks">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Textarea tanpa atribut maxlength (bebas/tanpa batas karakter) -->
                    <textarea id="narrativeInput" rows="9" 
                        class="w-full flex-grow bg-slate-50 border border-slate-300 text-slate-800 text-base rounded-xl focus:ring-2 focus:ring-brand-500 focus:border-brand-500 p-4 leading-relaxed resize-y transition-colors"
                        placeholder="Ketik atau tempel naskah narasi Anda di sini tanpa batas karakter..."></textarea>

                    <div class="flex flex-wrap items-center justify-between gap-2 mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500">
                        <div class="flex items-center gap-4">
                            <span><strong id="charCount" class="text-slate-700">0</strong> Karakter (Tanpa Batas)</span>
                            <span><strong id="wordCount" class="text-slate-700">0</strong> Kata</span>
                        </div>
                        <span class="text-emerald-600 font-medium flex items-center gap-1">
                            <i class="fa-solid fa-infinity"></i> Bebas Panjang Teks
                        </span>
                    </div>

                    <!-- Tombol Generate Utama -->
                    <div class="mt-5">
                        <button type="button" id="generateBtn" onclick="generateSpeech()" 
                            class="w-full py-3.5 px-6 rounded-xl bg-gradient-to-r from-brand-600 to-purple-600 hover:from-brand-700 hover:to-purple-700 text-white font-semibold text-base shadow-md hover:shadow-lg transform active:scale-[0.99] transition-all flex items-center justify-center gap-2.5 cursor-pointer disabled:opacity-60 disabled:cursor-not-allowed">
                            <i class="fa-solid fa-microphone-lines text-lg"></i>
                            <span>Buat Suara Sekarang</span>
                        </button>
                    </div>
                </div>

                <!-- Panel Hasil Audio & Unduh WAV -->
                <div id="audioResultCard" class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm hidden transition-all duration-300">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-semibold text-base text-slate-900 flex items-center gap-2">
                            <i class="fa-solid fa-volume-high text-emerald-600"></i>
                            Hasil Audio Siap
                        </h3>
                        <span id="audioMetaBadge" class="text-xs font-medium px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600">
                            Format MP3 • 24kHz
                        </span>
                    </div>

                    <!-- Pemutar Audio Bawaan Browser -->
                    <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 mb-4">
                        <audio id="audioPlayer" controls class="w-full h-10 outline-none"></audio>
                    </div>

                    <!-- Tombol Unduh MP3 -->
                    <div class="flex flex-col sm:flex-row gap-3">
                        <a id="downloadWavBtn" href="#" download="narasi-suara.mp3" 
                            class="flex-1 py-3 px-5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-sm hover:shadow transition-all flex items-center justify-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-file-arrow-down text-base"></i>
                            <span>Unduh Audio (.MP3)</span>
                        </a>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-5 mt-8">
        <div class="max-w-5xl mx-auto px-4 text-center text-xs text-slate-500">
            Studio Suara AI &copy; 2026 &bull; Ditenagai oleh Gemini TTS Engine
        </div>
    </footer>

    <!-- Logika JavaScript -->
    <script>
        // Konfigurasi Daftar Suara Pria dan Wanita menggunakan Prebuilt Voices Gemini TTS
        const voiceProfiles = {
            female: [
                { id: 'Aoede', name: 'Sari (Aoede)', desc: 'Suara wanita segar, ramah, dan natural.' },
                { id: 'Kore', name: 'Nadia (Kore)', desc: 'Suara wanita tegas, jelas, dan profesional.' },
                { id: 'Leda', name: 'Putri (Leda)', desc: 'Suara wanita muda, ringan, dan ekspresif.' },
                { id: 'Despina', name: 'Ayu (Despina)', desc: 'Suara wanita halus, lembut, dan menenangkan.' },
                { id: 'Sulafat', name: 'Ratna (Sulafat)', desc: 'Suara wanita hangat dan bersahabat.' }
            ],
            male: [
                { id: 'Puck', name: 'Bima (Puck)', desc: 'Suara pria enerjik, ceria, dan dinamis.' },
                { id: 'Charon', name: 'Arif (Charon)', desc: 'Suara pria informatif, tenang, dan berwibawa.' },
                { id: 'Fenrir', name: 'Raka (Fenrir)', desc: 'Suara pria ekspresif, kuat, dan bersemangat.' },
                { id: 'Orus', name: 'Damar (Orus)', desc: 'Suara pria mantap, dalam, dan serius.' },
                { id: 'Achird', name: 'Bagas (Achird)', desc: 'Suara pria ramah, santai, dan hangat.' }
            ]
        };

        // Instruksi gaya bahasa untuk setiap pilihan emosi/vibe
        const emotionPrompts = {
            normal: "Bacakan teks berikut dengan nada yang alami, jelas, dan netral",
            ceria: "Bacakan teks berikut dengan nada yang sangat ceria, bersemangat, antusias, dan penuh kebahagiaan",
            sedih: "Bacakan teks berikut dengan nada yang sedih, melankolis, pelan, dan penuh perasaan haru",
            puitis: "Bacakan teks berikut dengan gaya puitis, dramatis, berirama indah, dan penuh penghayatan mendalam",
            tenang: "Bacakan teks berikut dengan suara yang sangat tenang, lembut, damai, dan menenangkan hati",
            tegas: "Bacakan teks berikut dengan nada yang tegas, berwibawa, lugas, dan penuh keyakinan",
            berbisik: "Bacakan teks berikut dengan suara berbisik yang pelan, intim, dan penuh misteri"
        };

        let currentGender = 'female';
        let currentAudioBlobUrl = null;

        // Elemen DOM
        const narrativeInput = document.getElementById('narrativeInput');
        const charCountEl = document.getElementById('charCount');
        const wordCountEl = document.getElementById('wordCount');
        const voiceSelect = document.getElementById('voiceSelect');
        const voiceDesc = document.getElementById('voiceDesc');
        const generateBtn = document.getElementById('generateBtn');
        const audioResultCard = document.getElementById('audioResultCard');
        const audioPlayer = document.getElementById('audioPlayer');
        const downloadWavBtn = document.getElementById('downloadWavBtn');
        const apiKeyInput = document.getElementById('apiKeyInput');

        // Inisialisasi saat halaman dimuat
        window.addEventListener('DOMContentLoaded', () => {
            populateVoices('female');
            updateCounts();
            
            // Muat API Key yang tersimpan di browser (jika ada)
            const savedKey = localStorage.getItem('gemini_tts_api_key');
            if (savedKey) {
                apiKeyInput.value = savedKey;
            }
        });

        // Simpan API Key otomatis saat diketik
        apiKeyInput.addEventListener('input', () => {
            localStorage.setItem('gemini_tts_api_key', apiKeyInput.value.trim());
        });

        // Fungsi tampilkan/sembunyikan teks API Key
        function toggleApiKeyVisibility() {
            const eyeIcon = document.getElementById('eyeIcon');
            if (apiKeyInput.type === 'password') {
                apiKeyInput.type = 'text';
                eyeIcon.classList.replace('fa-eye', 'fa-eye-slash');
            } else {
                apiKeyInput.type = 'password';
                eyeIcon.classList.replace('fa-eye-slash', 'fa-eye');
            }
        }

        // Fungsi untuk memilih kategori gender (Pria / Wanita)
        function selectGender(gender) {
            currentGender = gender;
            const btnFemale = document.getElementById('btnGenderFemale');
            const btnMale = document.getElementById('btnGenderMale');

            if (gender === 'female') {
                btnFemale.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border-2 border-brand-600 bg-brand-50 text-brand-700 font-medium text-sm transition-all cursor-pointer";
                btnMale.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:bg-slate-50 font-medium text-sm transition-all cursor-pointer";
            } else {
                btnMale.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border-2 border-brand-600 bg-brand-50 text-brand-700 font-medium text-sm transition-all cursor-pointer";
                btnFemale.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:bg-slate-50 font-medium text-sm transition-all cursor-pointer";
            }

            populateVoices(gender);
        }

        // Mengisi dropdown karakter suara berdasarkan gender
        function populateVoices(gender) {
            voiceSelect.innerHTML = '';
            const voices = voiceProfiles[gender];
            voices.forEach(v => {
                const option = document.createElement('option');
                option.value = v.id;
                option.textContent = v.name;
                option.dataset.desc = v.desc;
                voiceSelect.appendChild(option);
            });
            updateVoiceDescription();
        }

        // Memperbarui deskripsi karakter suara saat dropdown berubah
        voiceSelect.addEventListener('change', updateVoiceDescription);
        function updateVoiceDescription() {
            const selectedOption = voiceSelect.options[voiceSelect.selectedIndex];
            if (selectedOption) {
                voiceDesc.textContent = selectedOption.dataset.desc;
            }
        }

        // Menghitung jumlah karakter dan kata secara real-time (tanpa batas)
        narrativeInput.addEventListener('input', updateCounts);
        function updateCounts() {
            const text = narrativeInput.value;
            charCountEl.textContent = text.length.toLocaleString('id-ID');
            const words = text.trim() ? text.trim().split(/\s+/).length : 0;
            wordCountEl.textContent = words.toLocaleString('id-ID');
        }

        // Memasukkan contoh teks sesuai emosi yang dipilih
        function insertSampleText() {
            const emotion = document.getElementById('emotionSelect').value;
            const samples = {
                normal: "Selamat datang di Studio Suara AI. Teknologi ini memungkinkan Anda mengubah tulisan apa pun menjadi suara manusia yang jernih dan alami dalam hitungan detik.",
                ceria: "Halo semuanya! Wah, hari ini cuacanya cerah sekali ya! Ayo kita mulai petualangan baru dengan penuh semangat dan senyuman lebar!",
                sedih: "Hujan turun perlahan di balik jendela... Mengingatkanku pada semua kenangan indah yang kini hanya tersisa dalam ingatan.",
                puitis: "Di bawah langit senja yang memerah, angin berbisik membawa rindu yang tak pernah usai, menari di antara dedaunan yang gugur perlahan.",
                tenang: "Tarik napas dalam-dalam... hembuskan perlahan. Biarkan semua beban pikiranmu mengalir pergi, dan rasakan ketenangan menyelimuti dirimu.",
                tegas: "Perhatian kepada seluruh tim! Keberhasilan proyek ini bergantung pada kedisiplinan dan kerja keras kita bersama mulai hari ini.",
                berbisik: "Ssst... jangan bersuara terlalu keras. Ada rahasia besar yang tersembunyi di balik pintu tua itu..."
            };
            narrativeInput.value = samples[emotion] || samples.normal;
            updateCounts();
            hideNotification();
        }

        // Menghapus teks
        function clearText() {
            narrativeInput.value = '';
            updateCounts();
            narrativeInput.focus();
        }

        // Sistem Notifikasi UI (Pengganti alert)
        function showNotification(title, message, type = 'info') {
            const box = document.getElementById('notificationBox');
            const icon = document.getElementById('notificationIcon');
            const titleEl = document.getElementById('notificationTitle');
            const msgEl = document.getElementById('notificationMessage');

            box.classList.remove('hidden', 'bg-rose-50', 'border-rose-200', 'text-rose-800', 'bg-emerald-50', 'border-emerald-200', 'text-emerald-800', 'bg-amber-50', 'border-amber-200', 'text-amber-800');
            icon.className = 'fa-solid mt-0.5 text-lg';

            if (type === 'error') {
                box.classList.add('bg-rose-50', 'border-rose-200', 'text-rose-800');
                icon.classList.add('fa-circle-exclamation', 'text-rose-600');
            } else if (type === 'success') {
                box.classList.add('bg-emerald-50', 'border-emerald-200', 'text-emerald-800');
                icon.classList.add('fa-circle-check', 'text-emerald-600');
            } else {
                box.classList.add('bg-amber-50', 'border-amber-200', 'text-amber-800');
                icon.classList.add('fa-circle-info', 'text-amber-600');
            }

            titleEl.textContent = title;
            msgEl.textContent = message;
        }

        function hideNotification() {
            document.getElementById('notificationBox').classList.add('hidden');
        }

        // Fungsi utama memanggil Gemini TTS API dengan Exponential Backoff
        async function generateSpeech() {
            const rawText = narrativeInput.value.trim();
            if (!rawText) {
                showNotification('Teks Kosong', 'Silakan masukkan teks narasi terlebih dahulu sebelum membuat suara.', 'error');
                narrativeInput.focus();
                return;
            }

            hideNotification();
            setLoadingState(true);

            const language = document.getElementById('languageSelect').options[document.getElementById('languageSelect').selectedIndex].text;
            const voiceName = voiceSelect.value;
            const emotionKey = document.getElementById('emotionSelect').value;
            const emotionInstruction = emotionPrompts[emotionKey];

            // Menggabungkan instruksi bahasa & emosi dengan teks narasi
            const fullPrompt = `${emotionInstruction} dalam ${language}:\n\n"${rawText}"`;

            // Ambil API Key dari input pengguna (jika dijalankan di VS Code/lokal)
            const apiKey = apiKeyInput.value.trim(); 
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{
                    parts: [{ text: fullPrompt }]
                }],
                generationConfig: {
                    responseModalities: ["AUDIO"],
                    speechConfig: {
                        voiceConfig: {
                            prebuiltVoiceConfig: {
                                voiceName: voiceName
                            }
                        }
                    }
                },
                model: "gemini-2.5-flash-preview-tts"
            };

            try {
                const responseData = await fetchWithBackoff(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const part = responseData?.candidates?.[0]?.content?.parts?.[0];
                const audioBase64 = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioBase64 && mimeType && mimeType.startsWith("audio/")) {
                    // Ekstrak sample rate dari mimeType (default 24000Hz untuk Gemini TTS)
                    const rateMatch = mimeType.match(/rate=(\d+)/);
                    const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;

                    // Konversi Base64 -> PCM 16-bit -> File MP3
                    const pcmBuffer = base64ToArrayBuffer(audioBase64);
                    const pcm16 = new Int16Array(pcmBuffer);
                    const mp3Blob = pcmToMp3(pcm16, sampleRate);

                    // Bersihkan URL blob lama jika ada
                    if (currentAudioBlobUrl) {
                        URL.revokeObjectURL(currentAudioBlobUrl);
                    }
                    currentAudioBlobUrl = URL.createObjectURL(mp3Blob);

                    // Pasang ke pemutar audio dan tombol unduh MP3
                    audioPlayer.src = currentAudioBlobUrl;
                    downloadWavBtn.href = currentAudioBlobUrl;
                    
                    // Buat nama file dinamis berformat .mp3
                    const timestamp = new Date().toISOString().slice(0,19).replace(/[:T]/g, '-');
                    downloadWavBtn.download = `suara-${voiceName.toLowerCase()}-${emotionKey}-${timestamp}.mp3`;
                    
                    document.getElementById('audioMetaBadge').textContent = `Format MP3 • ${sampleRate / 1000}kHz • ${voiceName}`;
                    audioResultCard.classList.remove('hidden');
                    
                    // Putar otomatis
                    audioPlayer.play().catch(() => {});
                    showNotification('Berhasil!', 'Audio narasi berhasil dibuat dan siap diputar atau diunduh dalam format MP3.', 'success');
                } else {
                    throw new Error('Format respons audio tidak valid dari server.');
                }

            } catch (error) {
                let errorMsg = error.message || 'Terjadi kendala saat memproses suara.';
                if (errorMsg.includes('400') || errorMsg.includes('403') || !apiKey) {
                    errorMsg = 'API Key belum diisi atau tidak valid. Silakan masukkan Gemini API Key Anda di kolom pengaturan sebelah kiri.';
                }
                showNotification('Gagal Membuat Audio', errorMsg, 'error');
            } finally {
                setLoadingState(false);
            }
        }

        // Helper Fetch dengan Exponential Backoff (1s, 2s, 4s, 8s)
        async function fetchWithBackoff(url, options, maxRetries = 4) {
            let delay = 1000;
            for (let attempt = 0; attempt <= maxRetries; attempt++) {
                try {
                    const response = await fetch(url, options);
                    if (!response.ok) {
                        const errData = await response.json().catch(() => ({}));
                        const detail = errData?.error?.message || `HTTP Error: ${response.status}`;
                        throw new Error(detail);
                    }
                    return await response.json();
                } catch (err) {
                    // Jangan retry jika error karena API Key salah/kosong (400/403)
                    if (err.message.includes('API key') || err.message.includes('400') || err.message.includes('403') || attempt === maxRetries) {
                        throw err;
                    }
                    await new Promise(resolve => setTimeout(resolve, delay));
                    delay *= 2;
                }
            }
        }

        // Mengubah status tombol saat proses berjalan
        function setLoadingState(isLoading) {
            if (isLoading) {
                generateBtn.disabled = true;
                generateBtn.innerHTML = `
                    <svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                    </svg>
                    <span>Sedang Memproses Suara...</span>
                `;
            } else {
                generateBtn.disabled = false;
                generateBtn.innerHTML = `
                    <i class="fa-solid fa-microphone-lines text-lg"></i>
                    <span>Buat Suara Sekarang</span>
                `;
            }
        }

        // Konversi Base64 ke ArrayBuffer
        function base64ToArrayBuffer(base64) {
            const binaryString = window.atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        // Konversi Raw Signed PCM 16-bit menjadi Blob WAV standar (dengan RIFF header)
        function pcmToWav(pcm16Data, sampleRate) {
            const numChannels = 1; // Mono
            const bitsPerSample = 16;
            const byteRate = sampleRate * numChannels * (bitsPerSample / 8);
            const blockAlign = numChannels * (bitsPerSample / 8);
            const dataSize = pcm16Data.length * 2;
            const buffer = new ArrayBuffer(44 + dataSize);
            const view = new DataView(buffer);

            // Helper menulis string ASCII ke DataView
            function writeString(view, offset, string) {
                for (let i = 0; i < string.length; i++) {
                    view.setUint8(offset + i, string.charCodeAt(i));
                }
            }

            // RIFF chunk descriptor
            writeString(view, 0, 'RIFF');
            view.setUint32(4, 36 + dataSize, true);
            writeString(view, 8, 'WAVE');

            // fmt sub-chunk
            writeString(view, 12, 'fmt ');
            view.setUint32(16, 16, true); // Subchunk1Size (16 untuk PCM)
            view.setUint16(20, 1, true);  // AudioFormat (1 untuk PCM)
            view.setUint16(22, numChannels, true);
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, byteRate, true);
            view.setUint16(32, blockAlign, true);
            view.setUint16(34, bitsPerSample, true);

            // data sub-chunk
            writeString(view, 36, 'data');
            view.setUint32(40, dataSize, true);

            // Salin sampel PCM 16-bit
            let offset = 44;
            for (let i = 0; i < pcm16Data.length; i++, offset += 2) {
                view.setInt16(offset, pcm16Data[i], true);
            }

            return new Blob([buffer], { type: 'audio/wav' });
        }

        // Konversi Raw Signed PCM 16-bit menjadi Blob MP3 menggunakan LameJS
        function pcmToMp3(pcm16Data, sampleRate) {
            const mp3Encoder = new lamejs.Mp3Encoder(1, sampleRate, 128); // Mono, sampleRate, 128 kbps
            const sampleBlockSize = 1152;
            const mp3Data = [];

            for (let i = 0; i < pcm16Data.length; i += sampleBlockSize) {
                const sampleChunk = pcm16Data.subarray(i, i + sampleBlockSize);
                const mp3buf = mp3Encoder.encodeBuffer(sampleChunk);
                if (mp3buf.length > 0) {
                    mp3Data.push(mp3buf);
                }
            }

            const mp3buf = mp3Encoder.flush();
            if (mp3buf.length > 0) {
                mp3Data.push(mp3buf);
            }

            return new Blob(mp3Data, { type: 'audio/mp3' });
        }
    </script>
</body>
</html>
