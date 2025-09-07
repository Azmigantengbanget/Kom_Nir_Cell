<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Komunikasi Nirkabel?", "id": "Transmisi Informasi Tanpa Kabel." },
  { "en": "Medium Transmisi Nirkabel?", "id": "Ruang Bebas (Gelombang Elektromagnetik)." },
  { "en": "Gelombang Yang Digunakan?", "id": "Gelombang Radio." },
  { "en": "Contoh Komunikasi Nirkabel?", "id": "Wi-Fi, Bluetooth, Seluler." },
  { "en": "Komponen Dasar Sistem Nirkabel?", "id": "Pemancar (Transmitter) Dan Penerima (Receiver)." },
  { "en": "Fungsi Pemancar (Transmitter)?", "id": "Mengubah Informasi Menjadi Sinyal Radio." },
  { "en": "Fungsi Penerima (Receiver)?", "id": "Mengubah Sinyal Radio Kembali Ke Informasi." },
  { "en": "Apa Itu 'Transceiver'?", "id": "Perangkat Transmitter Dan Receiver." },
  { "en": "Apa Itu Antena?", "id": "Mengubah Sinyal Listrik Ke Gelombang EM." },
  { "en": "Singkatan EM (Electromagnetic)?", "id": "Electromagnetic." },
  { "en": "Apa Itu Spektrum Frekuensi?", "id": "Rentang Semua Frekuensi Yang Mungkin." },
  { "en": "Siapa Yang Mengatur Spektrum Frekuensi?", "id": "Badan Regulator Pemerintah." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Informasi Pada Gelombang Pembawa." },
  { "en": "Apa Itu Gelombang Pembawa (Carrier)?", "id": "Gelombang Frekuensi Tinggi." },
  { "en": "Mengapa Modulasi Diperlukan?", "id": "Untuk Transmisi Efisien Dan Multiplexing." },
  { "en": "Jenis Modulasi Analog?", "id": "AM, FM, PM." },
  { "en": "Singkatan AM (Amplitude Modulation)?", "id": "Amplitude Modulation." },
  { "en": "Singkatan FM (Frequency Modulation)?", "id": "Frequency Modulation." },
  { "en": "Jenis Modulasi Digital?", "id": "ASK, FSK, PSK." },
  { "en": "Singkatan ASK (Amplitude-Shift Keying)?", "id": "Amplitude-Shift Keying." },
  { "en": "Singkatan FSK (Frequency-Shift Keying)?", "id": "Frequency-Shift Keying." },
  { "en": "Singkatan PSK (Phase-Shift Keying)?", "id": "Phase-Shift Keying." },
  { "en": "Apa Itu 'Bandwidth'?", "id": "Lebar Pita Frekuensi Yang Digunakan." },
  { "en": "Satuan 'Bandwidth'?", "id": "Hertz (Hz)." },
  { "en": "Apa Itu 'Channel' (Kanal)?", "id": "Segmen Spektrum Untuk Satu Komunikasi." },
  { "en": "Apa Itu Propagasi?", "id": "Cara Gelombang Merambat Melalui Medium." },
  { "en": "Fenomena Propagasi Yang Utama?", "id": "Refleksi, Difraksi, Hamburan." },
  { "en": "Apa Itu Refleksi?", "id": "Pantulan Gelombang Dari Permukaan Besar." },
  { "en": "Apa Itu Difraksi?", "id": "Penyebaran Gelombang Mengelilingi Penghalang." },
  { "en": "Apa Itu Hamburan (Scattering)?", "id": "Penyebaran Gelombang Oleh Objek Kecil." },
  { "en": "Apa Itu 'Line-Of-Sight' (LOS)?", "id": "Jalur Lurus Tanpa Halangan." },
  { "en": "Singkatan LOS (Line-of-Sight)?", "id": "Line-of-Sight." },
  { "en": "Apa Itu 'Non-Line-Of-Sight' (NLOS)?", "id": "Kondisi Di Mana Jalur Lurus Terhalang." },
  { "en": "Singkatan NLOS (Non-Line-of-Sight)?", "id": "Non-Line-of-Sight." },
  { "en": "Apa Itu 'Multipath'?", "id": "Sinyal Tiba Melalui Beberapa Jalur." },
  { "en": "Efek Dari 'Multipath'?", "id": "Menyebabkan 'Fading'." },
  { "en": "Apa Itu 'Fading'?", "id": "Fluktuasi Kekuatan Sinyal Yang Diterima." },
  { "en": "Apa Itu 'Path Loss'?", "id": "Pelemahan Sinyal Seiring Jarak." },
  { "en": "Apa Itu 'Shadowing'?", "id": "Pelemahan Sinyal Akibat Halangan Besar." },
  { "en": "Apa Itu Komunikasi Seluler?", "id": "Sistem Komunikasi Nirkabel Berbasis Sel." },
  { "en": "Apa Itu 'Cell' (Sel)?", "id": "Area Geografis Yang Dilayani Satu BTS." },
  { "en": "Bentuk Sel Ideal?", "id": "Heksagonal." },
  { "en": "Apa Itu 'Base Transceiver Station' (BTS)?", "id": "Stasiun Pemancar-Penerima Di Setiap Sel." },
  { "en": "Singkatan BTS (Base Transceiver Station)?", "id": "Base Transceiver Station." },
  { "en": "Apa Itu 'Frequency Reuse'?", "id": "Menggunakan Frekuensi Sama Di Sel Non-Berdekatan." },
  { "en": "Tujuan 'Frequency Reuse'?", "id": "Meningkatkan Kapasitas Jaringan." },
  { "en": "Apa Itu 'Handoff' Atau 'Handover'?", "id": "Proses Perpindahan Panggilan Antar Sel." },
  { "en": "Jenis 'Handoff'?", "id": "Hard Handoff Dan Soft Handoff." },
  { "en": "Apa Itu 'Mobile Switching Center' (MSC)?", "id": "Pusat Penyambungan Di Jaringan Seluler." },
  { "en": "Singkatan MSC (Mobile Switching Center)?", "id": "Mobile Switching Center." },
  { "en": "Generasi Pertama (1G) Berbasis Teknologi?", "id": "Analog (Misal: AMPS)." },
  { "en": "Singkatan AMPS (Advanced Mobile Phone System)?", "id": "Advanced Mobile Phone System." },
  { "en": "Generasi Kedua (2G) Berbasis Teknologi?", "id": "Digital (Misal: GSM, CDMA)." },
  { "en": "Singkatan GSM (Global System for Mobiles)?", "id": "Global System for Mobiles." },
  { "en": "Singkatan CDMA (Code Division Multiple Access)?", "id": "Code Division Multiple Access." },
  { "en": "Layanan Utama 2G?", "id": "Panggilan Suara Dan SMS." },
  { "en": "Singkatan SMS (Short Message Service)?", "id": "Short Message Service." },
  { "en": "Generasi Ketiga (3G) Menawarkan?", "id": "Layanan Data Mobile (Internet)." },
  { "en": "Teknologi Utama 3G?", "id": "UMTS." },
  { "en": "Singkatan UMTS (Universal Mobile Telecommunications System)?", "id": "Universal Mobile Telecommunications System." },
  { "en": "Generasi Keempat (4G) Menawarkan?", "id": "Kecepatan Data Sangat Tinggi (Broadband)." },
  { "en": "Teknologi Utama 4G?", "id": "LTE (Long-Term Evolution)." },
  { "en": "Singkatan LTE (Long-Term Evolution)?", "id": "Long-Term Evolution." },
  { "en": "Generasi Kelima (5G) Menawarkan?", "id": "Latensi Sangat Rendah, Kecepatan Ekstrem." },
  { "en": "Tiga Kasus Penggunaan Utama 5G?", "id": "eMBB, URLLC, mMTC." },
  { "en": "Singkatan eMBB (Enhanced Mobile Broadband)?", "id": "Enhanced Mobile Broadband." },
  { "en": "Singkatan URLLC (Ultra-Reliable Low-Latency Communications)?", "id": "Ultra-Reliable Low-Latency Communications." },
  { "en": "Singkatan mMTC (Massive Machine-Type Communications)?", "id": "Massive Machine-Type Communications." },
  { "en": "Apa Itu 'Multiple Access'?", "id": "Teknik Berbagi Kanal Oleh Banyak Pengguna." },
  { "en": "Contoh Teknik 'Multiple Access'?", "id": "FDMA, TDMA, CDMA, OFDMA." },
  { "en": "Singkatan FDMA (Frequency Division Multiple Access)?", "id": "Frequency Division Multiple Access." },
  { "en": "Prinsip FDMA (Frequency Division Multiple Access)?", "id": "Berbagi Kanal Berdasarkan Frekuensi." },
  { "en": "Singkatan TDMA (Time Division Multiple Access)?", "id": "Time Division Multiple Access." },
  { "en": "Prinsip TDMA (Time Division Multiple Access)?", "id": "Berbagi Kanal Berdasarkan Slot Waktu." },
  { "en": "Prinsip CDMA (Code Division Multiple Access)?", "id": "Berbagi Kanal Menggunakan Kode Unik." },
  { "en": "Singkatan OFDMA (Orthogonal Frequency Division Multiple Access)?", "id": "Orthogonal Frequency Division Multiple Access." },
  { "en": "Teknologi 4G/5G Menggunakan?", "id": "OFDMA." },
  { "en": "Apa Itu 'Duplexing'?", "id": "Teknik Komunikasi Dua Arah." },
  { "en": "Jenis 'Duplexing'?", "id": "FDD Dan TDD." },
  { "en": "Singkatan FDD (Frequency Division Duplex)?", "id": "Frequency Division Duplex." },
  { "en": "Prinsip FDD (Frequency Division Duplex)?", "id": "Uplink Dan Downlink Di Frekuensi Beda." },
  { "en": "Singkatan TDD (Time Division Duplex)?", "id": "Time Division Duplex." },
  { "en": "Prinsip TDD (Time Division Duplex)?", "id": "Uplink Dan Downlink Di Slot Waktu Beda." },
  { "en": "Apa Itu 'Uplink'?", "id": "Transmisi Dari Pengguna Ke BTS." },
  { "en": "Apa Itu 'Downlink'?", "id": "Transmisi Dari BTS Ke Pengguna." },
  { "en": "Apa Itu 'Signal-To-Noise Ratio' (SNR)?", "id": "Rasio Daya Sinyal Terhadap Daya Noise." },
  { "en": "Singkatan SNR (Signal-to-Noise Ratio)?", "id": "Signal-to-Noise Ratio." },
  { "en": "Apa Itu Interferensi?", "id": "Sinyal Tak Diinginkan Dari Sumber Lain." },
  { "en": "Apa Itu 'Co-Channel Interference'?", "id": "Interferensi Dari Sel Lain Di Kanal Sama." },
  { "en": "Apa Itu 'Adjacent Channel Interference'?", "id": "Interferensi Dari Sinyal Di Kanal Sebelah." },
  { "en": "Apa Itu 'Bit Error Rate' (BER)?", "id": "Rasio Bit Error Terhadap Total Bit." },
  { "en": "Singkatan BER (Bit Error Rate)?", "id": "Bit Error Rate." },
  { "en": "Apa Itu 'Diversity'?", "id": "Teknik Untuk Melawan 'Fading'." },
  { "en": "Contoh 'Diversity'?", "id": "Space, Frequency, Time, Polarization." },
  { "en": "'Space Diversity' Menggunakan?", "id": "Beberapa Antena Yang Terpisah." },
  { "en": "Apa Itu 'Quadrature Amplitude Modulation' (QAM)?", "id": "Modulasi Yang Mengubah Amplitudo Dan Fasa." },
  { "en": "Singkatan QAM (Quadrature Amplitude Modulation)?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa Itu Diagram Konstelasi?", "id": "Visualisasi Simbol-Simbol Modulasi Digital." },
  { "en": "Apa Itu 'Symbol' Dalam Modulasi?", "id": "Satu Keadaan Sinyal Merepresentasikan Bit." },
  { "en": "Apa Itu 'Spectral Efficiency'?", "id": "Ukuran Efisiensi Penggunaan Bandwidth." },
  { "en": "Satuan 'Spectral Efficiency'?", "id": "Bit Per Detik Per Hertz." },
  { "en": "Apa Itu 'Wireless Local Area Network' (WLAN)?", "id": "Jaringan Area Lokal Nirkabel." },
  { "en": "Singkatan WLAN (Wireless Local Area Network)?", "id": "Wireless Local Area Network." },
  { "en": "Standar IEEE Untuk WLAN?", "id": "Standar IEEE 802.11." },
  { "en": "Nama Populer Untuk IEEE 802.11?", "id": "Wi-Fi." },
  { "en": "Perangkat Titik Akses WLAN Disebut?", "id": "Access Point (AP)." },
  { "en": "Apa Itu SSID (Service Set Identifier)?", "id": "Nama Dari Sebuah Jaringan Wi-Fi." },
  { "en": "Singkatan SSID (Service Set Identifier)?", "id": "Service Set Identifier." },
  { "en": "Apa Itu 'Personal Area Network' (PAN)?", "id": "Jaringan Nirkabel Jarak Sangat Pendek." },
  { "en": "Singkatan PAN (Personal Area Network)?", "id": "Personal Area Network." },
  { "en": "Contoh Teknologi PAN?", "id": "Bluetooth, Zigbee." },
  { "en": "Apa Itu Bluetooth?", "id": "Standar Komunikasi Nirkabel Jarak Pendek." },
  { "en": "Aplikasi Bluetooth?", "id": "Headset, Speaker, Transfer File." },
  { "en": "Apa Itu 'Bluetooth Low Energy' (BLE)?", "id": "Varian Bluetooth Untuk Daya Rendah." },
  { "en": "Singkatan BLE (Bluetooth Low Energy)?", "id": "Bluetooth Low Energy." },
  { "en": "Aplikasi BLE (Bluetooth Low Energy)?", "id": "Perangkat Wearable, Sensor IoT." },
  { "en": "Apa Itu Zigbee?", "id": "Standar Jaringan Mesh Daya Rendah." },
  { "en": "Aplikasi Zigbee?", "id": "Otomasi Rumah (Smart Home)." },
  { "en": "Apa Itu 'Smart Antenna'?", "id": "Antena Yang Bisa Beradaptasi Dengan Lingkungan." },
  { "en": "Apa Itu 'Beamforming'?", "id": "Teknik Memfokuskan Dan Mengarahkan Sinyal." },
  { "en": "Apa Itu 'MIMO (Multiple-Input Multiple-Output)'?", "id": "Menggunakan Beberapa Antena Di Tx/Rx." },
  { "en": "Singkatan MIMO (Multiple-Input Multiple-Output)?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Tujuan MIMO (Multiple-Input Multiple-Output)?", "id": "Meningkatkan Kecepatan Dan Keandalan." },
  { "en": "Teknologi Kunci Pada 4G Dan 5G?", "id": "MIMO Dan OFDMA." },
  { "en": "Apa Itu 'Spatial Multiplexing'?", "id": "Mengirim Stream Data Berbeda Via MIMO." },
  { "en": "Apa Itu 'Doppler Shift'?", "id": "Pergeseran Frekuensi Akibat Gerakan Relatif." },
  { "en": "Efek Doppler Menyebabkan Apa Pada Sinyal?", "id": "Pergeseran Frekuensi Pembawa." },
  { "en": "Apa Itu 'Delay Spread'?", "id": "Sebaran Waktu Tunda Sinyal Multipath." },
  { "en": "Akibat Dari 'Delay Spread'?", "id": "Menyebabkan 'Inter-Symbol Interference' (ISI)." },
  { "en": "Singkatan ISI (Inter-Symbol Interference)?", "id": "Inter-Symbol Interference." },
  { "en": "Apa Itu Model Kanal (Channel Model)?", "id": "Model Matematis Dari Kanal Propagasi." },
  { "en": "Contoh Model Kanal Fading?", "id": "Rayleigh Fading, Rician Fading." },
  { "en": "Model 'Rayleigh Fading' Untuk Skenario?", "id": "NLOS (Non-Line-of-Sight)." },
  { "en": "Model 'Rician Fading' Untuk Skenario?", "id": "LOS (Line-of-Sight) Dengan Pantulan." },
  { "en": "Apa Itu 'Subscriber Identity Module' (SIM)?", "id": "Kartu Untuk Mengidentifikasi Pelanggan." },
  { "en": "Singkatan SIM (Subscriber Identity Module)?", "id": "Subscriber Identity Module." },
  { "en": "Apa Itu IMEI (International Mobile Equipment Identity)?", "id": "Nomor Identitas Unik Perangkat Mobile." },
  { "en": "Singkatan IMEI (International Mobile Equipment Identity)?", "id": "International Mobile Equipment Identity." },
  { "en": "Apa Itu 'Roaming'?", "id": "Menggunakan Jaringan Operator Lain." },
  { "en": "Apa Itu 'Interference Cancellation'?", "id": "Teknik Mengurangi Atau Menghilangkan Interferensi." },
  { "en": "Apa Itu 'Equalization'?", "id": "Proses Mengkompensasi Distorsi Kanal." },
  { "en": "Apa Itu 'Channel Coding'?", "id": "Menambahkan Redundansi Untuk Koreksi Error." },
  { "en": "Contoh 'Channel Coding'?", "id": "Turbo Codes, LDPC Codes." },
  { "en": "Singkatan LDPC (Low-Density Parity-Check)?", "id": "Low-Density Parity-Check." },
  { "en": "Apa Itu 'Source Coding'?", "id": "Menghilangkan Redundansi (Kompresi Data)." },
  { "en": "Apa Itu 'Cellular Network'?", "id": "Jaringan Komunikasi Berbasis Sel." },
  { "en": "Apa Itu 'Base Station' (BS)?", "id": "Sinonim Untuk BTS." },
  { "en": "Singkatan BS (Base Station)?", "id": "Base Station." },
  { "en": "Apa Itu 'Mobile Station' (MS)?", "id": "Perangkat Pengguna (Ponsel)." },
  { "en": "Singkatan MS (Mobile Station)?", "id": "Mobile Station." },
  { "en": "Apa Itu 'Frequency Hopping'?", "id": "Melompat-Lompat Antar Frekuensi." },
  { "en": "Teknologi Yang Menggunakan 'Frequency Hopping'?", "id": "Bluetooth." },
  { "en": "Apa Itu 'Spread Spectrum'?", "id": "Teknik Menyebarkan Sinyal Di Spektrum." },
  { "en": "Tujuan 'Spread Spectrum'?", "id": "Tahan Terhadap Noise Dan Penyadapan." },
  { "en": "CDMA (Code Division Multiple Access) Adalah Bentuk Dari?", "id": "Spread Spectrum." },
  { "en": "Apa Itu 'Orthogonality'?", "id": "Sifat Tidak Saling Mengganggu." },
  { "en": "Prinsip OFDMA (Orthogonal Frequency Division Multiple Access)?", "id": "Sub-Carrier Saling Ortogonal." },
  { "en": "Apa Itu 'Cyclic Prefix'?", "id": "Melindungi Terhadap 'Delay Spread'." },
  { "en": "Apa Itu 'Small Cell'?", "id": "Base Station Daya Rendah Jangkauan Pendek." },
  { "en": "Tujuan 'Small Cell'?", "id": "Meningkatkan Kapasitas Jaringan Di Area Padat." },
  { "en": "Contoh 'Small Cell'?", "id": "Femtocell, Picocell." },
  { "en": "Apa Itu 'Heterogeneous Network' (HetNet)?", "id": "Jaringan Dengan Berbagai Jenis Sel." },
  { "en": "Singkatan HetNet (Heterogeneous Network)?", "id": "Heterogeneous Network." },
  { "en": "Apa Itu 'Backhaul'?", "id": "Koneksi Antara Jaringan Akses Dan Inti." },
  { "en": "Contoh 'Backhaul'?", "id": "Serat Optik, Link Microwave." },
  { "en": "Apa Itu 'Last Mile'?", "id": "Koneksi Terakhir Ke Pelanggan." },
  { "en": "Apa Itu WiMAX (Worldwide Interoperability for Microwave Access)?", "id": "Standar Komunikasi Nirkabel Broadband." },
  { "en": "Singkatan WiMAX (Worldwide Interoperability for Microwave Access)?", "id": "Worldwide Interoperability for Microwave Access." },
  { "en": "Apa Itu 'Satellite Communication'?", "id": "Komunikasi Menggunakan Satelit." },
  { "en": "Satelit Untuk Siaran TV Menggunakan Orbit?", "id": "Geostationary Orbit (GEO)." },
  { "en": "Satelit Untuk Internet Global (Starlink) Menggunakan?", "id": "Low Earth Orbit (LEO)." },
  { "en": "Singkatan GPS (Global Positioning System)?", "id": "Global Positioning System." },
  { "en": "GPS (Global Positioning System) Menggunakan Sinyal Dari?", "id": "Satelit." },
  { "en": "Apa Itu 'Trilateration'?", "id": "Metode Menentukan Posisi Berdasarkan Jarak." },
  { "en": "Apa Itu 'Internet of Things' (IoT)?", "id": "Jaringan Perangkat Fisik Yang Terhubung." },
  { "en": "Singkatan IoT (Internet of Things)?", "id": "Internet of Things." },
  { "en": "Teknologi Nirkabel Populer Untuk IoT?", "id": "LoRaWAN, NB-IoT, BLE." },
  { "en": "Singkatan LoRa (Long Range)?", "id": "Long Range." },
  { "en": "Apa Itu 'Latency'?", "id": "Waktu Tunda Dalam Transmisi Data." },
  { "en": "5G Memiliki 'Latency' Yang?", "id": "Sangat Rendah." },
  { "en": "Apa Itu 'Throughput'?", "id": "Laju Transfer Data Aktual." },
  { "en": "Apa Itu 'Shannon Capacity'?", "id": "Batas Atas Teoritis Laju Data." },
  { "en": "Kapasitas Shannon Bergantung Pada?", "id": "Bandwidth Dan SNR." },
  { "en": "Apa Itu 'Modulation Index'?", "id": "Ukuran Seberapa Dalam Sinyal Dimodulasi." },
  { "en": "Apa Itu 'Demodulation'?", "id": "Proses Mengambil Kembali Sinyal Informasi." },
  { "en": "Apa Itu 'Radio Receiver'?", "id": "Perangkat Penerima Sinyal Radio." },
  { "en": "Arsitektur Penerima Yang Umum?", "id": "Superheterodyne." },
  { "en": "Apa Itu 'Local Oscillator' (LO)?", "id": "Osilator Lokal Untuk Proses Mixing." },
  { "en": "Singkatan LO (Local Oscillator)?", "id": "Local Oscillator." },
  { "en": "Apa Itu 'Home Location Register' (HLR)?", "id": "Database Utama Informasi Pelanggan Tetap." },
  { "en": "Singkatan HLR (Home Location Register)?", "id": "Home Location Register." },
  { "en": "Apa Itu 'Visitor Location Register' (VLR)?", "id": "Database Sementara Pelanggan Yang Berkunjung." },
  { "en": "Singkatan VLR (Visitor Location Register)?", "id": "Visitor Location Register." },
  { "en": "Apa Itu Jaringan Inti (Core Network)?", "id": "Pusat Operasi Dari Jaringan Seluler." },
  { "en": "Apa Itu Jaringan Akses (Access Network)?", "id": "Bagian Jaringan Yang Terhubung Ke Pengguna." },
  { "en": "Contoh Jaringan Akses Radio?", "id": "RAN, UTRAN, E-UTRAN." },
  { "en": "Singkatan RAN (Radio Access Network)?", "id": "Radio Access Network." },
  { "en": "Apa Itu 'Gain' Antena?", "id": "Kemampuan Antena Memfokuskan Daya." },
  { "en": "Satuan 'Gain' Antena?", "id": "dBi Atau dBd." },
  { "en": "Apa Itu 'Beamwidth' Antena?", "id": "Lebar Sudut Dari Pancaran Utama." },
  { "en": "Apa Itu Polarisasi Gelombang?", "id": "Orientasi Dari Medan Listrik Gelombang." },
  { "en": "Jenis Polarisasi Linear?", "id": "Vertikal, Horizontal, Miring." },
  { "en": "Kapan Polarisasi Sirkular Digunakan?", "id": "Saat Orientasi Antena Berubah." },
  { "en": "Contoh Aplikasi Polarisasi Sirkular?", "id": "GPS, Komunikasi Satelit." },
  { "en": "Apa Itu 'Forward Error Correction' (FEC)?", "id": "Menambahkan Bit Redundan Untuk Koreksi Error." },
  { "en": "Singkatan FEC (Forward Error Correction)?", "id": "Forward Error Correction." },
  { "en": "Apa Itu 'Cyclic Redundancy Check' (CRC)?", "id": "Kode Untuk Mendeteksi Error Transmisi." },
  { "en": "Singkatan CRC (Cyclic Redundancy Check)?", "id": "Cyclic Redundancy Check." },
  { "en": "CRC (Cyclic Redundancy Check) Bisa Memperbaiki Error?", "id": "Tidak, Hanya Mendeteksi." },
  { "en": "Apa Itu Transponder Satelit?", "id": "Unit Penerima Dan Pemancar Di Satelit." },
  { "en": "Apa Itu 'Link Budget'?", "id": "Perhitungan Semua Gain Dan Loss Sinyal." },
  { "en": "Tujuan 'Link Budget'?", "id": "Memastikan Sinyal Cukup Kuat Di Penerima." },
  { "en": "Apa Itu 'Rain Fade'?", "id": "Pelemahan Sinyal Akibat Hujan Lebat." },
  { "en": "'Rain Fade' Signifikan Pada Frekuensi?", "id": "Sangat Tinggi (Pita Ku Dan Ka)." },
  { "en": "Apa Itu 'Packet Switching'?", "id": "Data Dibagi Menjadi Paket-Paket Kecil." },
  { "en": "Apa Itu 'Circuit Switching'?", "id": "Jalur Komunikasi Khusus Disediakan." },
  { "en": "Jaringan Telepon Tradisional Menggunakan?", "id": "Circuit Switching." },
  { "en": "Internet Menggunakan?", "id": "Packet Switching." },
  { "en": "Apa Itu 'Quality of Service' (QoS)?", "id": "Manajemen Kualitas Layanan Jaringan." },
  { "en": "Singkatan QoS (Quality of Service)?", "id": "Quality of Service." },
  { "en": "Parameter QoS (Quality of Service)?", "id": "Latency, Jitter, Packet Loss." },
  { "en": "Apa Itu 'Authentication'?", "id": "Proses Verifikasi Identitas Pengguna." },
  { "en": "Apa Itu 'Encryption'?", "id": "Proses Mengamankan Data Dengan Kode." },
  { "en": "Apa Itu Algoritma Enkripsi Simetris?", "id": "Kunci Enkripsi Dan Dekripsi Sama." },
  { "en": "Apa Itu Algoritma Enkripsi Asimetris?", "id": "Kunci Publik Dan Privat Berbeda." },
  { "en": "Apa Itu 'Public Key Infrastructure' (PKI)?", "id": "Sistem Untuk Mengelola Kunci Publik." },
  { "en": "Singkatan PKI (Public Key Infrastructure)?", "id": "Public Key Infrastructure." },
  { "en": "Apa Itu 'Man-in-the-Middle' (MITM) Attack?", "id": "Serangan Penyadap Di Tengah Komunikasi." },
  { "en": "Singkatan MITM (Man-in-the-Middle)?", "id": "Man-in-the-Middle." },
  { "en": "Apa Itu 'Baseband Signal'?", "id": "Sinyal Informasi Asli Frekuensi Rendah." },
  { "en": "Apa Itu 'Passband Signal'?", "id": "Sinyal Termodulasi Di Frekuensi Tinggi." },
  { "en": "Apa Itu 'Carrier Frequency'?", "id": "Frekuensi Dari Gelombang Pembawa." },
  { "en": "Apa Itu 'Sideband'?", "id": "Pita Frekuensi Di Samping Carrier." },
  { "en": "Modulasi AM (Amplitude Modulation) Menghasilkan Berapa 'Sideband'?", "id": "Dua (Upper Dan Lower)." },
  { "en": "Apa Itu 'Single-Sideband' (SSB) Modulation?", "id": "Modulasi Yang Hanya Mengirim Satu Sideband." },
  { "en": "Singkatan SSB (Single-Sideband)?", "id": "Single-Sideband." },
  { "en": "Keuntungan SSB (Single-Sideband)?", "id": "Bandwidth Lebih Efisien." },
  { "en": "Apa Itu 'Channel Capacity'?", "id": "Laju Data Maksimum Teoritis Suatu Kanal." },
  { "en": "Hukum Yang Menjelaskan 'Channel Capacity'?", "id": "Hukum Shannon-Hartley." },
  { "en": "Apa Itu 'Noise Figure' (NF)?", "id": "Ukuran Noise Yang Ditambahkan Perangkat." },
  { "en": "Singkatan NF (Noise Figure)?", "id": "Noise Figure." },
  { "en": "NF (Noise Figure) Yang Baik Bernilai?", "id": "Sangat Rendah." },
  { "en": "Apa Itu 'Low-Noise Amplifier' (LNA)?", "id": "Penguat Awal Pada Sistem Penerima." },
  { "en": "Singkatan LNA (Low-Noise Amplifier)?", "id": "Low-Noise Amplifier." },
  { "en": "Karakteristik Utama LNA (Low-Noise Amplifier)?", "id": "Noise Figure Sangat Rendah." },
  { "en": "Apa Itu 'Power Amplifier' (PA)?", "id": "Penguat Akhir Pada Sistem Pemancar." },
  { "en": "Singkatan PA (Power Amplifier)?", "id": "Power Amplifier." },
  { "en": "Karakteristik Utama PA (Power Amplifier)?", "id": "Daya Output Tinggi Dan Efisien." },
  { "en": "Apa Itu 'Intermodulation Distortion'?", "id": "Distorsi Akibat Sinyal Non-Linear." },
  { "en": "Apa Itu 'Spectrum Analyzer'?", "id": "Instrumen Untuk Melihat Sinyal Di Domain Frekuensi." },
  { "en": "Apa Itu 'Vector Signal Analyzer' (VSA)?", "id": "Menganalisis Sinyal Termodulasi Kompleks." },
  { "en": "Singkatan VSA (Vector Signal Analyzer)?", "id": "Vector Signal Analyzer." },
  { "en": "Apa Itu 'Cell Sectoring'?", "id": "Membagi Satu Sel Menjadi Beberapa Sektor." },
  { "en": "Antena Untuk 'Cell Sectoring'?", "id": "Antena Directional (Terarah)." },
  { "en": "Apa Itu 'Cell Splitting'?", "id": "Membagi Satu Sel Menjadi Sel-Sel Kecil." },
  { "en": "Tujuan 'Cell Splitting'?", "id": "Meningkatkan Kapasitas Di Area Padat." },
  { "en": "Apa Itu 'Trunking'?", "id": "Berbagi Sedikit Kanal Di Antara Banyak Pengguna." },
  { "en": "Apa Itu 'Grade of Service' (GoS)?", "id": "Ukuran Probabilitas Panggilan Diblokir." },
  { "en": "Singkatan GoS (Grade of Service)?", "id": "Grade of Service." },
  { "en": "Apa Itu 'Erlang'?", "id": "Satuan Untuk Mengukur Beban Trafik." },
  { "en": "Apa Itu 'Paging'?", "id": "Proses Mencari Lokasi Ponsel." },
  { "en": "Kapan 'Paging' Dilakukan?", "id": "Saat Ada Panggilan Masuk." },
  { "en": "Apa Itu 'Location Update'?", "id": "Ponsel Memberi Tahu Lokasinya Ke Jaringan." },
  { "en": "Apa Itu 'International Mobile Subscriber Identity' (IMSI)?", "id": "Nomor Identitas Unik Pelanggan." },
  { "en": "Singkatan IMSI (International Mobile Subscriber Identity)?", "id": "International Mobile Subscriber Identity." },
  { "en": "IMSI (International Mobile Subscriber Identity) Disimpan Di?", "id": "Kartu SIM." },
  { "en": "Apa Itu 'Temporary Mobile Subscriber Identity' (TMSI)?", "id": "Nomor Identitas Sementara Untuk Keamanan." },
  { "en": "Singkatan TMSI (Temporary Mobile Subscriber Identity)?", "id": "Temporary Mobile Subscriber Identity." },
  { "en": "Apa Itu 'Ad Hoc Network'?", "id": "Jaringan Nirkabel Tanpa Infrastruktur." },
  { "en": "Apa Itu 'Wireless Sensor Network' (WSN)?", "id": "Jaringan Sensor Nirkabel Terdistribusi." },
  { "en": "Singkatan WSN (Wireless Sensor Network)?", "id": "Wireless Sensor Network." },
  { "en": "Apa Itu 'Body Area Network' (BAN)?", "id": "Jaringan Nirkabel Di Sekitar Tubuh." },
  { "en": "Singkatan BAN (Body Area Network)?", "id": "Body Area Network." },
  { "en": "Aplikasi BAN (Body Area Network)?", "id": "Monitoring Kesehatan, Olahraga." },
  { "en": "Apa Itu 'Orthogonal Codes'?", "id": "Kode Yang Tidak Saling Mengganggu." },
  { "en": "CDMA (Code Division Multiple Access) Menggunakan Kode Apa?", "id": "Pseudo-Noise (PN) Codes." },
  { "en": "Apa Itu 'Near-Far Problem'?", "id": "Masalah Interferensi Di Sistem CDMA." },
  { "en": "Solusi Untuk 'Near-Far Problem'?", "id": "Power Control (Kontrol Daya)." },
  { "en": "Apa Itu 'Rake Receiver'?", "id": "Penerima Untuk Mengatasi Multipath Di CDMA." },
  { "en": "Apa Itu 'Core Network'?", "id": "Jaringan Inti Dari Sistem Seluler." },
  { "en": "Contoh Komponen 'Core Network'?", "id": "MSC, HLR, VLR." },
  { "en": "Apa Itu 'Public Switched Telephone Network' (PSTN)?", "id": "Jaringan Telepon Kabel Tradisional." },
  { "en": "Singkatan PSTN (Public Switched Telephone Network)?", "id": "Public Switched Telephone Network." },
  { "en": "Apa Itu 'Evolved Packet Core' (EPC)?", "id": "Arsitektur Jaringan Inti 4G LTE." },
  { "en": "Singkatan EPC (Evolved Packet Core)?", "id": "Evolved Packet Core." },
  { "en": "Komponen Utama EPC (Evolved Packet Core)?", "id": "MME, SGW, PGW, HSS." },
  { "en": "Apa Itu MME (Mobility Management Entity)?", "id": "Mengelola Mobilitas Dan Koneksi Pengguna." },
  { "en": "Singkatan MME (Mobility Management Entity)?", "id": "Mobility Management Entity." },
  { "en": "Apa Itu SGW (Serving Gateway)?", "id": "Merutekan Paket Data Di Dalam Jaringan." },
  { "en": "Singkatan SGW (Serving Gateway)?", "id": "Serving Gateway." },
  { "en": "Apa Itu PGW (Packet Data Network Gateway)?", "id": "Gerbang Ke Jaringan Eksternal (Internet)." },
  { "en": "Singkatan PGW (Packet Data Network Gateway)?", "id": "Packet Data Network Gateway." },
  { "en": "Apa Itu HSS (Home Subscriber Server)?", "id": "Database Terpusat Pengguna (Evolusi HLR)." },
  { "en": "Singkatan HSS (Home Subscriber Server)?", "id": "Home Subscriber Server." },
  { "en": "BTS (Base Transceiver Station) Pada 4G LTE Disebut?", "id": "eNodeB Atau E-UTRAN Node B." },
  { "en": "BTS (Base Transceiver Station) Pada 5G Disebut?", "id": "gNodeB." },
  { "en": "Jaringan Akses Radio 5G Disebut?", "id": "NG-RAN." },
  { "en": "Singkatan NG-RAN (Next-Generation Radio Access Network)?", "id": "Next-Generation Radio Access Network." },
  { "en": "Jaringan Inti 5G Disebut?", "id": "5GC (5G Core)." },
  { "en": "Apa Itu 'Channel Estimation'?", "id": "Proses Mengestimasi Kondisi Kanal Transmisi." },
  { "en": "Mengapa 'Channel Estimation' Penting?", "id": "Untuk Kompensasi Distorsi Kanal." },
  { "en": "Apa Itu 'Pilot Signal'?", "id": "Sinyal Referensi Untuk Estimasi Kanal." },
  { "en": "Apa Itu 'Equalizer'?", "id": "Sirkuit Untuk Memerangi 'Inter-Symbol Interference'." },
  { "en": "Apa Itu 'Coherence Time'?", "id": "Durasi Waktu Di Mana Kanal Stabil." },
  { "en": "Apa Itu 'Coherence Bandwidth'?", "id": "Rentang Frekuensi Di Mana Kanal Datar." },
  { "en": "Perbedaan FDMA Dan OFDMA?", "id": "OFDMA Memberi Sub-Carrier Ke Pengguna." },
  { "en": "Perbedaan FDD Dan TDD?", "id": "Dupleks Berbasis Frekuensi Vs. Waktu." },
  { "en": "Apa Itu 'Handover Margin'?", "id": "Cadangan Sinyal Untuk Memicu Handover." },
  { "en": "Apa Itu 'Cell Breathing'?", "id": "Perubahan Ukuran Sel Pada Jaringan CDMA." },
  { "en": "Apa Itu 'Pilot Pollution'?", "id": "Interferensi Akibat Sinyal Pilot Terlalu Banyak." },
  { "en": "Apa Itu 'Carrier Aggregation'?", "id": "Menggabungkan Beberapa Kanal Frekuensi." },
  { "en": "Tujuan 'Carrier Aggregation'?", "id": "Meningkatkan Kecepatan Data Maksimum." },
  { "en": "Apa Itu 'Licensed Spectrum'?", "id": "Spektrum Frekuensi Yang Membutuhkan Izin." },
  { "en": "Apa Itu 'Unlicensed Spectrum'?", "id": "Spektrum Frekuensi Yang Bebas Digunakan." },
  { "en": "Contoh 'Unlicensed Spectrum'?", "id": "Pita 2.4 GHz Dan 5 GHz Untuk Wi-Fi." },
  { "en": "Apa Itu 'Dynamic Spectrum Sharing' (DSS)?", "id": "Berbagi Spektrum Antara 4G Dan 5G." },
  { "en": "Singkatan DSS (Dynamic Spectrum Sharing)?", "id": "Dynamic Spectrum Sharing." },
  { "en": "Apa Itu 'Network Slicing'?", "id": "Membuat Beberapa Jaringan Virtual Di Atas Fisik." },
  { "en": "Teknologi Kunci Pada 5G Core?", "id": "'Network Slicing'." },
  { "en": "Apa Itu 'Software-Defined Networking' (SDN)?", "id": "Memisahkan Bidang Kontrol Dan Data." },
  { "en": "Singkatan SDN (Software-Defined Networking)?", "id": "Software-Defined Networking." },
  { "en": "Apa Itu 'Network Functions Virtualization' (NFV)?", "id": "Virtualisasi Fungsi Jaringan." },
  { "en": "Singkatan NFV (Network Functions Virtualization)?", "id": "Network Functions Virtualization." },
  { "en": "Apa Itu 'E-UTRA'?", "id": "Antarmuka Udara Untuk 4G LTE." },
  { "en": "Singkatan E-UTRA (Evolved UMTS Terrestrial Radio Access)?", "id": "Evolved UMTS Terrestrial Radio Access." },
  { "en": "Antarmuka Udara Untuk 5G Disebut?", "id": "NR (New Radio)." },
  { "en": "Singkatan NR (New Radio)?", "id": "New Radio." },
  { "en": "Apa Itu 'Admission Control'?", "id": "Proses Mengatur Akses Pengguna Ke Jaringan." },
  { "en": "Tujuan 'Admission Control'?", "id": "Mencegah Kemacetan Dan Menjaga QoS." },
  { "en": "Apa Itu 'Congestion Control'?", "id": "Mekanisme Untuk Mengatasi Kemacetan Jaringan." },
  { "en": "Apa Itu 'Load Balancing'?", "id": "Mendistribusikan Beban Trafik Secara Merata." },
  { "en": "Apa Itu 'Public Land Mobile Network' (PLMN)?", "id": "Jaringan Seluler Publik." },
  { "en": "Singkatan PLMN (Public Land Mobile Network)?", "id": "Public Land Mobile Network." },
  { "en": "Apa Itu 'IP Address'?", "id": "Alamat Unik Perangkat Di Jaringan IP." },
  { "en": "Singkatan IP (Internet Protocol)?", "id": "Internet Protocol." },
  { "en": "Versi IP (Internet Protocol) Yang Umum?", "id": "IPv4 Dan IPv6." },
  { "en": "Apa Itu 'Packet Data Protocol' (PDP) Context?", "id": "Sesi Data Di Jaringan GPRS/UMTS." },
  { "en": "Singkatan PDP (Packet Data Protocol)?", "id": "Packet Data Protocol." },
  { "en": "Apa Itu 'Access Point Name' (APN)?", "id": "Nama Gerbang Antara Jaringan Seluler Dan Internet." },
  { "en": "Singkatan APN (Access Point Name)?", "id": "Access Point Name." },
  { "en": "Apa Itu 'Tunneling Protocol'?", "id": "Membungkus Satu Protokol Di Dalam Lainnya." },
  { "en": "Contoh 'Tunneling Protocol'?", "id": "GTP, L2TP." },
  { "en": "Singkatan GTP (GPRS Tunneling Protocol)?", "id": "GPRS Tunneling Protocol." },
  { "en": "Apa Itu 'Voice over LTE' (VoLTE)?", "id": "Layanan Suara Di Atas Jaringan LTE." },
  { "en": "Singkatan VoLTE (Voice over LTE)?", "id": "Voice over LTE." },
  { "en": "Apa Itu 'IP Multimedia Subsystem' (IMS)?", "id": "Kerangka Kerja Untuk Layanan Berbasis IP." },
  { "en": "Singkatan IMS (IP Multimedia Subsystem)?", "id": "IP Multimedia Subsystem." },
  { "en": "VoLTE (Voice over LTE) Menggunakan Arsitektur?", "id": "IMS (IP Multimedia Subsystem)." },
  { "en": "Apa Itu 'System Information Block' (SIB)?", "id": "Informasi Sistem Yang Disiarkan Di Sel." },
  { "en": "Singkatan SIB (System Information Block)?", "id": "System Information Block." },
  { "en": "Apa Itu 'Paging Channel'?", "id": "Kanal Untuk Memanggil Ponsel." },
  { "en": "Apa Itu 'Random Access Channel' (RACH)?", "id": "Kanal Untuk Permintaan Akses Awal." },
  { "en": "Singkatan RACH (Random Access Channel)?", "id": "Random Access Channel." },
  { "en": "Apa Itu 'Timing Advance'?", "id": "Kompensasi Waktu Agar Sinyal Tiba Bersamaan." },
  { "en": "Apa Itu 'Ciphering'?", "id": "Proses Enkripsi Di Jaringan Seluler." },
  { "en": "Apa Itu 'Integrity Protection'?", "id": "Melindungi Pesan Dari Modifikasi." },
  { "en": "Apa Itu 'Authentication and Key Agreement' (AKA)?", "id": "Proses Keamanan Di Jaringan UMTS/LTE." },
  { "en": "Singkatan AKA (Authentication and Key Agreement)?", "id": "Authentication and Key Agreement." },
  { "en": "Apa Itu 'Evolved Packet System' (EPS)?", "id": "Arsitektur Jaringan 4G LTE Lengkap." },
  { "en": "Singkatan EPS (Evolved Packet System)?", "id": "Evolved Packet System." },
  { "en": "EPS (Evolved Packet System) Terdiri Dari?", "id": "E-UTRAN Dan EPC." },
  { "en": "Apa Itu 'Radio Resource Control' (RRC)?", "id": "Protokol Untuk Mengontrol Sumber Daya Radio." },
  { "en": "Singkatan RRC (Radio Resource Control)?", "id": "Radio Resource Control." },
  { "en": "Apa Itu 'Radio Link Control' (RLC)?", "id": "Protokol Untuk Transfer Data Andal." },
  { "en": "Singkatan RLC (Radio Link Control)?", "id": "Radio Link Control." },
  { "en": "Apa Itu 'Medium Access Control' (MAC)?", "id": "Sub-Lapisan Untuk Mengatur Akses Media." },
  { "en": "Singkatan MAC (Medium Access Control)?", "id": "Medium Access Control." },
  { "en": "Apa Itu 'Physical Layer' (PHY)?", "id": "Lapisan Terbawah Yang Berurusan Dengan Sinyal." },
  { "en": "Singkatan PHY (Physical Layer)?", "id": "Physical Layer." },
  { "en": "Apa Itu 'Modulation and Coding Scheme' (MCS)?", "id": "Kombinasi Modulasi Dan Laju Kode." },
  { "en": "Singkatan MCS (Modulation and Coding Scheme)?", "id": "Modulation and Coding Scheme." },
  { "en": "MCS (Modulation and Coding Scheme) Lebih Tinggi Berarti?", "id": "Kecepatan Data Lebih Tinggi." },
  { "en": "Apa Itu 'Adaptive Modulation and Coding' (AMC)?", "id": "Penyesuaian MCS Berdasarkan Kondisi Kanal." },
  { "en": "Singkatan AMC (Adaptive Modulation and Coding)?", "id": "Adaptive Modulation and Coding." },
  { "en": "Apa Itu 'Hybrid ARQ' (HARQ)?", "id": "Kombinasi FEC Dan ARQ." },
  { "en": "Singkatan ARQ (Automatic Repeat Request)?", "id": "Automatic Repeat Request." },
  { "en": "Singkatan HARQ (Hybrid Automatic Repeat Request)?", "id": "Hybrid Automatic Repeat Request." },
  { "en": "Apa Itu 'Service-Oriented Architecture' (SOA)?", "id": "Pendekatan Desain Perangkat Lunak." },
  { "en": "Singkatan SOA (Service-Oriented Architecture)?", "id": "Service-Oriented Architecture." },
  { "en": "Jaringan Inti 5G Menggunakan Arsitektur?", "id": "'Service-Based Architecture' (SBA)." },
  { "en": "Standar IEEE 802.11b Bekerja Di Frekuensi?", "id": "2.4 GHz." },
  { "en": "Standar IEEE 802.11g Menggunakan Modulasi?", "id": "OFDM (Orthogonal Frequency-Division Multiplexing)." },
  { "en": "Standar IEEE 802.11n Memperkenalkan Teknologi?", "id": "MIMO (Multiple-Input Multiple-Output)." },
  { "en": "Standar IEEE 802.11ac Bekerja Di Frekuensi?", "id": "Hanya 5 GHz." },
  { "en": "Nama Komersial Untuk 802.11ac?", "id": "Wi-Fi 5." },
  { "en": "Standar IEEE 802.11ax Memperkenalkan Teknologi?", "id": "OFDMA Dan MU-MIMO." },
  { "en": "Nama Komersial Untuk 802.11ax?", "id": "Wi-Fi 6." },
  { "en": "Singkatan MU-MIMO (Multi-User Multiple-Input Multiple-Output)?", "id": "Multi-User Multiple-Input Multiple-Output." },
  { "en": "Apa Itu 'Site Survey'?", "id": "Survei Lokasi Untuk Penempatan AP/BTS." },
  { "en": "Apa Itu 'Drive Test'?", "id": "Pengukuran Kualitas Sinyal Sambil Bergerak." },
  { "en": "Apa Itu 'Key Performance Indicator' (KPI)?", "id": "Metrik Untuk Mengukur Performa Jaringan." },
  { "en": "Singkatan KPI (Key Performance Indicator)?", "id": "Key Performance Indicator." },
  { "en": "Contoh KPI (Key Performance Indicator) Jaringan?", "id": "Call Drop Rate, Throughput." },
  { "en": "Apa Itu 'Call Drop Rate'?", "id": "Persentase Panggilan Yang Terputus." },
  { "en": "Gain Antena Isotropik?", "id": "1 (Atau 0 dBi)." },
  { "en": "Gain Antena Dipol Setengah Gelombang?", "id": "Sekitar 2.15 dBi." },
  { "en": "Perbedaan Wi-Fi Dan Seluler?", "id": "Jangkauan Dan Lisensi Spektrum." },
  { "en": "Perbedaan Bluetooth Dan Wi-Fi?", "id": "Jangkauan Dan Kecepatan Data." },
  { "en": "Apa Itu 'Power Spectral Density' (PSD)?", "id": "Distribusi Daya Sinyal Per Frekuensi." },
  { "en": "Singkatan PSD (Power Spectral Density)?", "id": "Power Spectral Density." },
  { "en": "Apa Itu 'Phase Noise'?", "id": "Fluktuasi Acak Pada Fasa Osilator." },
  { "en": "Efek 'Phase Noise'?", "id": "Mendegradasi Kualitas Sinyal Termodulasi." },
  { "en": "Apa Itu 'Frequency Synthesizer'?", "id": "Sirkuit Untuk Menghasilkan Berbagai Frekuensi." },
  { "en": "Komponen Utama 'Frequency Synthesizer'?", "id": "PLL (Phase-Locked Loop)." },
  { "en": "Apa Itu 'Voltage-Controlled Oscillator' (VCO)?", "id": "Osilator Yang Frekuensinya Dikontrol Tegangan." },
  { "en": "Singkatan VCO (Voltage-Controlled Oscillator)?", "id": "Voltage-Controlled Oscillator." },
  { "en": "Apa Itu 'Signal Fading'?", "id": "Sinonim Untuk Fading." },
  { "en": "Apa Itu 'Time-Varying Channel'?", "id": "Kanal Yang Karakteristiknya Berubah." },
  { "en": "Apa Itu 'Fading Margin'?", "id": "Cadangan Daya Untuk Mengatasi Fading." },
  { "en": "Apa Itu 'Diversity Combining'?", "id": "Teknik Menggabungkan Sinyal Dari Jalur Diversity." },
  { "en": "Contoh 'Diversity Combining'?", "id": "Selection, Maximal-Ratio, Equal-Gain." },
  { "en": "Apa Itu 'Maximal-Ratio Combining' (MRC)?", "id": "Metode Combining Optimal." },
  { "en": "Singkatan MRC (Maximal-Ratio Combining)?", "id": "Maximal-Ratio Combining." },
  { "en": "Apa Itu 'Digital Signal Processor' (DSP)?", "id": "Prosesor Khusus Untuk Pemrosesan Sinyal." },
  { "en": "Singkatan DSP (Digital Signal Processor)?", "id": "Digital Signal Processor." },
  { "en": "Apa Itu 'Downlink Power Control'?", "id": "Kontrol Daya Dari BTS Ke Ponsel." },
  { "en": "Apa Itu 'Uplink Power Control'?", "id": "Kontrol Daya Dari Ponsel Ke BTS." },
  { "en": "Tujuan 'Uplink Power Control'?", "id": "Mengurangi Interferensi Dan Menghemat Baterai." },
  { "en": "Apa Itu 'Cell Edge'?", "id": "Area Di Tepi Jangkauan Sel." },
  { "en": "Pengguna Di 'Cell Edge' Mengalami?", "id": "SNR Rendah Dan Interferensi Tinggi." },
  { "en": "Apa Itu 'Inter-Cell Interference Coordination' (ICIC)?", "id": "Koordinasi Untuk Mengurangi Interferensi Antar Sel." },
  { "en": "Singkatan ICIC (Inter-Cell Interference Coordination)?", "id": "Inter-Cell Interference Coordination." },
  { "en": "Apa Itu 'Physical Cell ID' (PCI)?", "id": "Identitas Fisik Sebuah Sel Di LTE." },
  { "en": "Singkatan PCI (Physical Cell ID)?", "id": "Physical Cell ID." },
  { "en": "Apa Itu 'Tracking Area'?", "id": "Sekelompok Sel Untuk Manajemen Lokasi." },
  { "en": "Apa Itu 'Tracking Area Update' (TAU)?", "id": "Proses Update Lokasi Ponsel." },
  { "en": "Singkatan TAU (Tracking Area Update)?", "id": "Tracking Area Update." },
  { "en": "Apa Itu 'Evolved UMTS Terrestrial Radio Access Network' (E-UTRAN)?", "id": "Jaringan Akses Radio Untuk 4G LTE." },
  { "en": "Singkatan E-UTRAN (Evolved UMTS Terrestrial Radio Access Network)?", "id": "Evolved UMTS Terrestrial Radio Access Network." },
  { "en": "E-UTRAN (Evolved UMTS Terrestrial Radio Access Network) Terdiri Dari?", "id": "Hanya eNodeB." },
  { "en": "Apa Itu 'Service-Based Architecture' (SBA)?", "id": "Arsitektur Jaringan Inti 5G." },
  { "en": "Singkatan SBA (Service-Based Architecture)?", "id": "Service-Based Architecture." },
  { "en": "Apa Itu 'Orthogonal Frequency-Division Multiplexing'?", "id": "Sinonim Untuk OFDM." },
  { "en": "Apa Itu 'Resource Block' (RB)?", "id": "Unit Alokasi Sumber Daya Di LTE/5G." },
  { "en": "Singkatan RB (Resource Block)?", "id": "Resource Block." },
  { "en": "Apa Itu 'Scheduler'?", "id": "Mengalokasikan Resource Block Ke Pengguna." },
  { "en": "Jenis 'Scheduler'?", "id": "Round Robin, Proportional Fair, Max C/I." },
  { "en": "Apa Itu 'Channel Quality Indicator' (CQI)?", "id": "Laporan Kualitas Kanal Dari Ponsel." },
  { "en": "Singkatan CQI (Channel Quality Indicator)?", "id": "Channel Quality Indicator." },
  { "en": "Apa Itu 'Rank Indicator' (RI)?", "id": "Laporan Untuk Sistem MIMO." },
  { "en": "Singkatan RI (Rank Indicator)?", "id": "Rank Indicator." },
  { "en": "Apa Itu 'Precoding Matrix Indicator' (PMI)?", "id": "Laporan Lainnya Untuk Sistem MIMO." },
  { "en": "Singkatan PMI (Precoding Matrix Indicator)?", "id": "Precoding Matrix Indicator." },
  { "en": "Apa Itu 'Reference Signal'?", "id": "Sinyal Pilot Di LTE/5G." },
  { "en": "Apa Itu 'Channel State Information' (CSI)?", "id": "Informasi Tentang Kondisi Kanal." },
  { "en": "Singkatan CSI (Channel State Information)?", "id": "Channel State Information." },
  { "en": "CSI (Channel State Information) Terdiri Dari?", "id": "CQI, PMI, Dan RI." },
  { "en": "Apa Itu 'Beam Management'?", "id": "Proses Mengelola Beam Di 5G mmWave." },
  { "en": "Apa Itu 'Initial Access'?", "id": "Proses Awal Ponsel Terhubung Ke Jaringan." },
  { "en": "Apa Itu 'Synchronization Signal Block' (SSB)?", "id": "Sinyal Untuk Sinkronisasi Awal Di 5G." },
  { "en": "Singkatan SSB (Synchronization Signal Block)?", "id": "Synchronization Signal Block." },
  { "en": "Apa Itu 'Master Information Block' (MIB)?", "id": "Informasi Sistem Paling Dasar." },
  { "en": "Singkatan MIB (Master Information Block)?", "id": "Master Information Block." },
  { "en": "Apa Itu 'System Information Block' (SIB)?", "id": "Informasi Sistem Yang Lebih Detail." },
  { "en": "Apa Itu 'Radio Resource Management' (RRM)?", "id": "Manajemen Sumber Daya Di Jaringan Akses." },
  { "en": "Singkatan RRM (Radio Resource Management)?", "id": "Radio Resource Management." },
  { "en": "Contoh Fungsi RRM (Radio Resource Management)?", "id": "Handover, Power Control, Admission Control." },
  { "en": "Apa Itu 'Self-Organizing Network' (SON)?", "id": "Jaringan Yang Bisa Mengoptimalkan Diri." },
  { "en": "Singkatan SON (Self-Organizing Network)?", "id": "Self-Organizing Network." },
  { "en": "Apa Itu 'Massive MIMO'?", "id": "MIMO Dengan Jumlah Antena Sangat Banyak." },
  { "en": "Teknologi Kunci Untuk 5G?", "id": "Massive MIMO, mmWave, Beamforming." },
  { "en": "Frekuensi 'Millimeter Wave' (mmWave)?", "id": "Di Atas 24 GHz." },
  { "en": "Tantangan Propagasi mmWave?", "id": "Path Loss Tinggi, Rentan Halangan." },
  { "en": "Apa Itu 'Shannon's Law'?", "id": "Sinonim Untuk Hukum Shannon-Hartley." },
  { "en": "Apa Itu 'Nyquist Rate'?", "id": "Laju Sampling Minimum." },
  { "en": "Apa Itu 'Aliasing'?", "id": "Error Akibat Sampling Terlalu Lambat." },
  { "en": "Apa Itu 'Guard Band'?", "id": "Pita Frekuensi Kosong Antar Kanal." },
  { "en": "Tujuan 'Guard Band'?", "id": "Mengurangi 'Adjacent Channel Interference'." },
  { "en": "Apa Itu 'Filter'?", "id": "Sirkuit Untuk Melewatkan Frekuensi Tertentu." },
  { "en": "Jenis Filter Berdasarkan Respon?", "id": "Low-pass, High-pass, Band-pass." },
  { "en": "Apa Itu 'Out-of-Band Emission'?", "id": "Emisi Yang Tidak Diinginkan Di Luar Kanal." },
  { "en": "Apa Itu 'Spectrum Mask'?", "id": "Batas Maksimum Emisi Di Luar Kanal." },
  { "en": "Apa Itu 'Adjacent Channel Leakage Ratio' (ACLR)?", "id": "Ukuran Kebocoran Daya Ke Kanal Sebelah." },
  { "en": "Singkatan ACLR (Adjacent Channel Leakage Ratio)?", "id": "Adjacent Channel Leakage Ratio." },
  { "en": "Apa Itu 'Error Vector Magnitude' (EVM)?", "id": "Ukuran Kualitas Sinyal Modulasi." },
  { "en": "Singkatan EVM (Error Vector Magnitude)?", "id": "Error Vector Magnitude." },
  { "en": "Fungsi Lapisan MAC (Medium Access Control)?", "id": "Penjadwalan Data Dan Koreksi HARQ." },
  { "en": "Apa Itu 'Logical Channel'?", "id": "Kanal Berdasarkan Jenis Informasi." },
  { "en": "Apa Itu 'Transport Channel'?", "id": "Kanal Berdasarkan Cara Data Ditransfer." },
  { "en": "Apa Itu 'Physical Channel'?", "id": "Kanal Fisik Aktual Di Antarmuka Udara." },
  { "en": "Apa Itu 'Hybrid ARQ' (HARQ)?", "id": "Mekanisme Retransmisi Cepat Di Lapisan Fisik." },
  { "en": "Singkatan HARQ (Hybrid Automatic Repeat Request)?", "id": "Hybrid Automatic Repeat Request." },
  { "en": "Apa Itu 'Authentication Center' (AuC)?", "id": "Komponen Jaringan Untuk Otentikasi SIM." },
  { "en": "Singkatan AuC (Authentication Center)?", "id": "Authentication Center." },
  { "en": "Apa Itu Kunci 'Ciphering' (Kc)?", "id": "Kunci Rahasia Untuk Enkripsi Suara/Data." },
  { "en": "Apa Itu 'False Base Station' Attack?", "id": "Serangan Menggunakan BTS (Base Transceiver Station) Palsu." },
  { "en": "Nama Lain 'False Base Station' Attack?", "id": "IMSI Catcher." },
  { "en": "Apa Itu 'Duplexer'?", "id": "Filter Untuk Memisahkan Sinyal Tx/Rx." },
  { "en": "Apa Itu 'Circulator'?", "id": "Perangkat Sirkulasi Sinyal Tiga Port." },
  { "en": "Apa Itu 'Isolator'?", "id": "Perangkat Yang Melewatkan Sinyal Satu Arah." },
  { "en": "Apa Itu 'Software-Defined Radio' (SDR)?", "id": "Radio Yang Fungsinya Didefinisikan Oleh Software." },
  { "en": "Singkatan SDR (Software-Defined Radio)?", "id": "Software-Defined Radio." },
  { "en": "Apa Itu 'Cognitive Radio'?", "id": "Radio Cerdas Yang Mencari Spektrum Kosong." },
  { "en": "Apa Itu 'Spectrum Sensing'?", "id": "Proses Mendeteksi Spektrum Yang Tidak Digunakan." },
  { "en": "Apa Itu 'Device-to-Device' (D2D) Communication?", "id": "Komunikasi Langsung Antar Perangkat." },
  { "en": "Singkatan D2D (Device-to-Device)?", "id": "Device-to-Device." },
  { "en": "Apa Itu 'Vehicle-to-Everything' (V2X) Communication?", "id": "Komunikasi Antara Kendaraan Dan Segalanya." },
  { "en": "Singkatan V2X (Vehicle-to-Everything)?", "id": "Vehicle-to-Everything." },
  { "en": "Aplikasi V2X (Vehicle-to-Everything)?", "id": "Mobil Otonom, Keamanan Lalu Lintas." },
  { "en": "Apa Itu 'Carrier-to-Interference Ratio' (C/I)?", "id": "Rasio Daya Carrier Terhadap Interferensi." },
  { "en": "Singkatan C/I (Carrier-to-Interference Ratio)?", "id": "Carrier-to-Interference Ratio." },
  { "en": "Apa Itu 'Uplink Interference'?", "id": "Interferensi Pada Jalur Uplink." },
  { "en": "Apa Itu 'Downlink Interference'?", "id": "Interferensi Pada Jalur Downlink." },
  { "en": "Apa Itu 'Scrambling Code'?", "id": "Kode Untuk Memisahkan Sel/Pengguna Di CDMA." },
  { "en": "Apa Itu 'Spreading Factor'?", "id": "Faktor Pelebaran Spektrum Di CDMA." },
  { "en": "Apa Itu 'Chip Rate'?", "id": "Laju Kode Pelebaran Di CDMA." },
  { "en": "Apa Itu 'Physical Random Access Channel' (PRACH)?", "id": "Kanal Fisik Untuk Akses Acak." },
  { "en": "Singkatan PRACH (Physical Random Access Channel)?", "id": "Physical Random Access Channel." },
  { "en": "Apa Itu 'Packet Loss'?", "id": "Paket Data Yang Gagal Tiba." },
  { "en": "Apa Itu 'Jitter'?", "id": "Variasi Pada Waktu Tiba Paket." },
  { "en": "Jitter Buruk Untuk Aplikasi Apa?", "id": "Voice over IP (VoIP), Video Call." },
  { "en": "Singkatan VoIP (Voice over IP)?", "id": "Voice over IP." },
  { "en": "Apa Itu 'Round Trip Time' (RTT)?", "id": "Waktu Sinyal Pergi Dan Kembali." },
  { "en": "Singkatan RTT (Round Trip Time)?", "id": "Round Trip Time." },
  { "en": "Perintah Jaringan Untuk Mengukur RTT?", "id": "Ping." },
  { "en": "Apa Itu 'Mobile IP'?", "id": "Protokol Untuk Menjaga Alamat IP Saat Bergerak." },
  { "en": "Apa Itu 'Home Agent'?", "id": "Router Di Jaringan Asal Mobile IP." },
  { "en": "Apa Itu 'Foreign Agent'?", "id": "Router Di Jaringan Yang Dikunjungi." },
  { "en": "Apa Itu 'Care-of Address'?", "id": "Alamat Sementara Saat Berada Di Jaringan Asing." },
  { "en": "Apa Itu 'Tunneling'?", "id": "Membungkus Paket Dalam Paket Lain." },
  { "en": "Apa Itu 'Wireless Ad Hoc Network'?", "id": "Jaringan Nirkabel Tanpa Titik Akses." },
  { "en": "Apa Itu 'Mobile Ad Hoc Network' (MANET)?", "id": "Jaringan Ad Hoc Yang Bergerak." },
  { "en": "Singkatan MANET (Mobile Ad Hoc Network)?", "id": "Mobile Ad Hoc Network." },
  { "en": "Apa Itu 'Vehicular Ad Hoc Network' (VANET)?", "id": "Jaringan Ad Hoc Untuk Kendaraan." },
  { "en": "Singkatan VANET (Vehicular Ad Hoc Network)?", "id": "Vehicular Ad Hoc Network." },
  { "en": "Apa Itu 'Orthogonal Variable Spreading Factor' (OVSF)?", "id": "Kode Kanal Di Jaringan WCDMA." },
  { "en": "Singkatan OVSF (Orthogonal Variable Spreading Factor)?", "id": "Orthogonal Variable Spreading Factor." },
  { "en": "Apa Itu 'Radio Network Controller' (RNC)?", "id": "Mengontrol Base Station Di Jaringan 3G." },
  { "en": "Singkatan RNC (Radio Network Controller)?", "id": "Radio Network Controller." },
  { "en": "Apa Itu 'Serving GPRS Support Node' (SGSN)?", "id": "Komponen Inti Jaringan GPRS/UMTS." },
  { "en": "Singkatan SGSN (Serving GPRS Support Node)?", "id": "Serving GPRS Support Node." },
  { "en": "Apa Itu 'Gateway GPRS Support Node' (GGSN)?", "id": "Gerbang Jaringan GPRS/UMTS." },
  { "en": "Singkatan GGSN (Gateway GPRS Support Node)?", "id": "Gateway GPRS Support Node." },
  { "en": "Apa Itu 'General Packet Radio Service' (GPRS)?", "id": "Layanan Data Paket Pada 2G." },
  { "en": "Singkatan GPRS (General Packet Radio Service)?", "id": "General Packet Radio Service." },
  { "en": "Apa Itu 'Enhanced Data rates for GSM Evolution' (EDGE)?", "id": "Peningkatan Kecepatan Data Dari GPRS." },
  { "en": "Singkatan EDGE (Enhanced Data rates for GSM Evolution)?", "id": "Enhanced Data rates for GSM Evolution." },
  { "en": "Apa Itu 'High Speed Packet Access' (HSPA)?", "id": "Keluarga Protokol Mobile Broadband 3G." },
  { "en": "Singkatan HSPA (High Speed Packet Access)?", "id": "High Speed Packet Access." },
  { "en": "Apa Itu 'Long Term Evolution-Advanced' (LTE-A)?", "id": "Evolusi Dari LTE." },
  { "en": "Singkatan LTE-A (Long Term Evolution-Advanced)?", "id": "Long Term Evolution-Advanced." },
  { "en": "Apa Itu 'Stand-Alone' (SA) 5G?", "id": "Jaringan 5G Dengan Jaringan Inti 5G." },
  { "en": "Singkatan SA (Stand-Alone)?", "id": "Stand-Alone." },
  { "en": "Apa Itu 'Non-Stand-Alone' (NSA) 5G?", "id": "Jaringan 5G Yang Menumpang Inti 4G." },
  { "en": "Singkatan NSA (Non-Stand-Alone)?", "id": "Non-Stand-Alone." },
  { "en": "Apa Itu 'Received Signal Strength Indicator' (RSSI)?", "id": "Ukuran Kekuatan Sinyal Yang Diterima." },
  { "en": "Singkatan RSSI (Received Signal Strength Indicator)?", "id": "Received Signal Strength Indicator." },
  { "en": "Satuan RSSI (Received Signal Strength Indicator)?", "id": "Biasanya dBm." },
  { "en": "Nilai dBm Yang Lebih Besar Berarti?", "id": "Sinyal Lebih Kuat." },
  { "en": "Apa Itu 'Signal-to-Interference-plus-Noise Ratio' (SINR)?", "id": "Rasio Sinyal Terhadap Interferensi Dan Noise." },
  { "en": "Singkatan SINR (Signal-to-Interference-plus-Noise Ratio)?", "id": "Signal-to-Interference-plus-Noise Ratio." },
  { "en": "Apa Itu 'Antenna Downtilt'?", "id": "Memiringkan Antena Ke Bawah." },
  { "en": "Tujuan 'Antenna Downtilt'?", "id": "Mengurangi Interferensi Ke Sel Tetangga." },
  { "en": "Jenis 'Downtilt'?", "id": "Mekanis Dan Elektrikal." },
  { "en": "Apa Itu 'Breathing' Sel?", "id": "Sinonim Untuk Cell Breathing." },
  { "en": "Apa Itu 'Call Setup Success Rate'?", "id": "Persentase Panggilan Yang Berhasil Terhubung." },
  { "en": "Apa Itu 'Channel Bandwidth'?", "id": "Lebar Kanal Frekuensi." },
  { "en": "Contoh 'Channel Bandwidth' LTE?", "id": "5, 10, 15, 20 MHz." },
  { "en": "Apa Itu 'Guard Interval'?", "id": "Interval Waktu Antar Simbol OFDM." },
  { "en": "Tujuan 'Guard Interval'?", "id": "Mencegah 'Inter-Symbol Interference' (ISI)." },
  { "en": "Apa Itu 'Sub-Carrier Spacing'?", "id": "Jarak Antar Sub-Carrier Di OFDM." },
  { "en": "Apa Itu 'Resource Grid'?", "id": "Representasi Waktu-Frekuensi Sumber Daya LTE/5G." },
  { "en": "Apa Itu 'Slot'?", "id": "Unit Penjadwalan Waktu Dasar." },
  { "en": "Apa Itu 'Frame'?", "id": "Struktur Waktu Berisi Beberapa Slot." },
  { "en": "Apa Itu 'Time Division Multiplexing' (TDM)?", "id": "Teknik Berbagi Kanal Berdasarkan Waktu." },
  { "en": "Singkatan TDM (Time Division Multiplexing)?", "id": "Time Division Multiplexing." },
  { "en": "Apa Itu 'Frequency Division Multiplexing' (FDM)?", "id": "Teknik Berbagi Kanal Berdasarkan Frekuensi." },
  { "en": "Singkatan FDM (Frequency Division Multiplexing)?", "id": "Frequency Division Multiplexing." },
  { "en": "Apa Itu 'Code Division Multiplexing' (CDM)?", "id": "Teknik Berbagi Kanal Berdasarkan Kode." },
  { "en": "Singkatan CDM (Code Division Multiplexing)?", "id": "Code Division Multiplexing." },
  { "en": "Apa Itu 'Amplitude'?", "id": "Besaran Atau Kekuatan Sinyal." },
  { "en": "Apa Itu 'Frequency'?", "id": "Jumlah Getaran Per Detik." },
  { "en": "Apa Itu 'Phase'?", "id": "Posisi Relatif Dalam Satu Siklus." },
  { "en": "Apa Itu 'Wavelength'?", "id": "Jarak Fisik Satu Siklus Gelombang." },
  { "en": "Hukum Apa Yang Mengatur 'Path Loss'?", "id": "Hukum Kuadrat Terbalik (Inverse Square Law)." },
  { "en": "Apa Itu 'Link Margin'?", "id": "Cadangan Daya Dalam Sebuah 'Link Budget'." },
  { "en": "Apa Itu Jaringan TETRA (Terrestrial Trunked Radio)?", "id": "Jaringan Radio Trunking Untuk Keamanan Publik." },
  { "en": "Singkatan TETRA (Terrestrial Trunked Radio)?", "id": "Terrestrial Trunked Radio." },
  { "en": "Contoh Operator Telepon Satelit?", "id": "Iridium, Inmarsat, Thuraya." },
  { "en": "Apa Itu 'Push-to-Talk' (PTT)?", "id": "Komunikasi Mirip Walkie-Talkie Di Ponsel." },
  { "en": "Singkatan PTT (Push-to-Talk)?", "id": "Push-to-Talk." },
  { "en": "Apa Itu 'Network Operations Center' (NOC)?", "id": "Pusat Pemantauan Dan Pengelolaan Jaringan." },
  { "en": "Singkatan NOC (Network Operations Center)?", "id": "Network Operations Center." },
  { "en": "Apa Itu 'Trouble Ticket'?", "id": "Laporan Resmi Mengenai Gangguan Jaringan." },
  { "en": "Apa Itu 'Root Cause Analysis' (RCA)?", "id": "Analisis Mencari Akar Penyebab Masalah." },
  { "en": "Singkatan RCA (Root Cause Analysis)?", "id": "Root Cause Analysis." },
  { "en": "Siapa Yang Mengembangkan Standar GSM/UMTS/LTE?", "id": "3GPP." },
  { "en": "Singkatan 3GPP (3rd Generation Partnership Project)?", "id": "3rd Generation Partnership Project." },
  { "en": "Siapa Yang Mengembangkan Standar Wi-Fi?", "id": "IEEE (Institute of Electrical and Electronics Engineers)." },
  { "en": "Singkatan IEEE (Institute of Electrical and Electronics Engineers)?", "id": "Institute of Electrical and Electronics Engineers." },
  { "en": "Apa Itu 'Service Level Agreement' (SLA)?", "id": "Perjanjian Tingkat Layanan." },
  { "en": "Singkatan SLA (Service Level Agreement)?", "id": "Service Level Agreement." },
  { "en": "Apa Itu 'Mean Time Between Failures' (MTBF)?", "id": "Waktu Rata-Rata Antar Kegagalan." },
  { "en": "Singkatan MTBF (Mean Time Between Failures)?", "id": "Mean Time Between Failures." },
  { "en": "Apa Itu 'Mean Time To Repair' (MTTR)?", "id": "Waktu Rata-Rata Untuk Perbaikan." },
  { "en": "Singkatan MTTR (Mean Time To Repair)?", "id": "Mean Time To Repair." },
  { "en": "Apa Itu 'Availability' (Ketersediaan)?", "id": "Persentase Waktu Sistem Beroperasi." },
  { "en": "Rumus 'Availability'?", "id": "MTBF / (MTBF + MTTR)." },
  { "en": "Apa Itu 'Redundancy'?", "id": "Memiliki Komponen Cadangan Untuk Keandalan." },
  { "en": "Apa Itu 'Geographic Redundancy'?", "id": "Redundansi Dengan Lokasi Geografis Berbeda." },
  { "en": "Apa Itu 'Carrier-to-Noise Ratio' (C/N)?", "id": "Rasio Daya Carrier Terhadap Daya Noise." },
  { "en": "Singkatan C/N (Carrier-to-Noise Ratio)?", "id": "Carrier-to-Noise Ratio." },
  { "en": "Apa Itu 'Received Signal Code Power' (RSCP)?", "id": "Ukuran Kekuatan Sinyal Di Jaringan 3G." },
  { "en": "Singkatan RSCP (Received Signal Code Power)?", "id": "Received Signal Code Power." },
  { "en": "Apa Itu 'Reference Signal Received Power' (RSRP)?", "id": "Ukuran Kekuatan Sinyal Referensi Di 4G." },
  { "en": "Singkatan RSRP (Reference Signal Received Power)?", "id": "Reference Signal Received Power." },
  { "en": "Apa Itu 'Reference Signal Received Quality' (RSRQ)?", "id": "Ukuran Kualitas Sinyal Referensi Di 4G." },
  { "en": "Singkatan RSRQ (Reference Signal Received Quality)?", "id": "Reference Signal Received Quality." },
  { "en": "Apa Itu 'Authentication'?", "id": "Proses Verifikasi Identitas." },
  { "en": "Apa Itu 'Authorization'?", "id": "Proses Pemberian Izin Akses." },
  { "en": "Apa Itu 'Accounting'?", "id": "Proses Pencatatan Penggunaan Sumber Daya." },
  { "en": "Tiga Komponen Keamanan Jaringan?", "id": "AAA (Authentication, Authorization, Accounting)." },
  { "en": "Singkatan AAA (Authentication, Authorization, and Accounting)?", "id": "Authentication, Authorization, and Accounting." },
  { "en": "Apa Itu 'Denial-of-Service' (DoS) Attack?", "id": "Serangan Untuk Melumpuhkan Layanan." },
  { "en": "Singkatan DoS (Denial-of-Service)?", "id": "Denial-of-Service." },
  { "en": "Apa Itu 'Distributed Denial-of-Service' (DDoS)?", "id": "Serangan DoS Dari Banyak Sumber." },
  { "en": "Singkatan DDoS (Distributed Denial-of-Service)?", "id": "Distributed Denial-of-Service." },
  { "en": "Apa Itu 'Firewall'?", "id": "Sistem Keamanan Jaringan." },
  { "en": "Apa Itu 'Intrusion Prevention System' (IPS)?", "id": "Sistem Pencegahan Intrusi." },
  { "en": "Singkatan IPS (Intrusion Prevention System)?", "id": "Intrusion Prevention System." },
  { "en": "Apa Itu 'Virtual Private Network' (VPN)?", "id": "Jaringan Pribadi Aman Di Atas Publik." },
  { "en": "Singkatan VPN (Virtual Private Network)?", "id": "Virtual Private Network." },
  { "en": "Apa Itu 'Time To Live' (TTL)?", "id": "Batas Waktu Hidup Sebuah Paket." },
  { "en": "Singkatan TTL (Time To Live)?", "id": "Time To Live." },
  { "en": "Apa Itu 'Packet Header'?", "id": "Bagian Awal Paket Berisi Informasi Kontrol." },
  { "en": "Apa Itu 'Payload'?", "id": "Bagian Inti Paket Yang Berisi Data." },
  { "en": "Apa Itu 'Frame Check Sequence' (FCS)?", "id": "Kode Deteksi Error Di Akhir Frame." },
  { "en": "Singkatan FCS (Frame Check Sequence)?", "id": "Frame Check Sequence." },
  { "en": "FCS (Frame Check Sequence) Umumnya Menggunakan?", "id": "CRC (Cyclic Redundancy Check)." },
  { "en": "Apa Itu 'Network Address Translation' (NAT)?", "id": "Menerjemahkan Alamat IP Privat Ke Publik." },
  { "en": "Singkatan NAT (Network Address Translation)?", "id": "Network Address Translation." },
  { "en": "Apa Itu 'Dynamic Host Configuration Protocol' (DHCP)?", "id": "Memberikan Alamat IP Secara Otomatis." },
  { "en": "Singkatan DHCP (Dynamic Host Configuration Protocol)?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Apa Itu 'Domain Name System' (DNS)?", "id": "Menerjemahkan Nama Domain Ke Alamat IP." },
  { "en": "Singkatan DNS (Domain Name System)?", "id": "Domain Name System." },
  { "en": "Apa Itu 'Quality of Experience' (QoE)?", "id": "Persepsi Kualitas Layanan Oleh Pengguna." },
  { "en": "Singkatan QoE (Quality of Experience)?", "id": "Quality of Experience." },
  { "en": "Perbedaan QoS Dan QoE?", "id": "Metrik Jaringan Vs. Persepsi Pengguna." },
  { "en": "Apa Itu 'Deep Packet Inspection' (DPI)?", "id": "Pemeriksaan Detail Isi Paket Data." },
  { "en": "Singkatan DPI (Deep Packet Inspection)?", "id": "Deep Packet Inspection." },
  { "en": "Apa Itu 'Lawful Interception'?", "id": "Penyadapan Resmi Oleh Penegak Hukum." },
  { "en": "Apa Itu 'Frequency Band'?", "id": "Rentang Frekuensi Tertentu." },
  { "en": "Contoh 'Frequency Band' 5G?", "id": "Sub-6 GHz Dan mmWave." },
  { "en": "Apa Itu 'Guard Band'?", "id": "Pita Frekuensi Kosong Antar Kanal." },
  { "en": "Apa Itu 'Channel Raster'?", "id": "Grid Frekuensi Kanal Yang Diizinkan." },
  { "en": "Apa Itu 'Spectrum Refarming'?", "id": "Mengalokasikan Ulang Spektrum Untuk Teknologi Baru." },
  { "en": "Apa Itu 'Digital Dividend'?", "id": "Spektrum Yang Tersedia Setelah Migrasi TV." },
  { "en": "Apa Itu 'White Space'?", "id": "Spektrum Siaran TV Yang Tidak Digunakan." },
  { "en": "Apa Itu 'Full Duplex'?", "id": "Komunikasi Dua Arah Bersamaan." },
  { "en": "Apa Itu 'Half Duplex'?", "id": "Komunikasi Dua Arah Bergantian." },
  { "en": "Apa Itu 'Simplex'?", "id": "Komunikasi Satu Arah Saja." },
  { "en": "Apa Itu 'Wireless Repeater'?", "id": "Menguatkan Dan Memancarkan Ulang Sinyal." },
  { "en": "Apa Itu 'Wireless Bridge'?", "id": "Menghubungkan Dua Segmen Jaringan Kabel." },
  { "en": "Apa Itu 'Wireless Mesh Network'?", "id": "Jaringan Di Mana Node Saling Terhubung." },
  { "en": "Apa Itu 'Routing Protocol'?", "id": "Protokol Untuk Menentukan Jalur Terbaik." },
  { "en": "Apa Itu 'Mobile Virtual Network Operator' (MVNO)?", "id": "Operator Tanpa Infrastruktur Jaringan Sendiri." },
  { "en": "Singkatan MVNO (Mobile Virtual Network Operator)?", "id": "Mobile Virtual Network Operator." },
  { "en": "Bagaimana MVNO (Mobile Virtual Network Operator) Bekerja?", "id": "Menyewa Kapasitas Dari Operator Jaringan." },
  { "en": "Apa Itu 'Service Provider'?", "id": "Penyedia Layanan." },
  { "en": "Apa Itu 'Network Provider'?", "id": "Penyedia Infrastruktur Jaringan." },
  { "en": "Apa Itu 'Neutral Host Network'?", "id": "Infrastruktur Yang Bisa Dibagi Banyak Operator." },
  { "en": "Apa Itu 'Radio Wave'?", "id": "Gelombang Elektromagnetik Di Pita Radio." },
  { "en": "Apa Itu 'Microwave'?", "id": "Gelombang Radio Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu 'Millimeter Wave' (mmWave)?", "id": "Gelombang Di Pita EHF." },
  { "en": "Apa Itu 'Infrared' (IR)?", "id": "Radiasi Di Bawah Frekuensi Cahaya Merah." },
  { "en": "Singkatan IR (Infrared)?", "id": "Infrared." },
  { "en": "Aplikasi IR (Infrared) Nirkabel?", "id": "Remote Control TV." },
  { "en": "Apa Itu 'Visible Light Communication' (VLC)?", "id": "Komunikasi Menggunakan Cahaya Tampak." },
  { "en": "Singkatan VLC (Visible Light Communication)?", "id": "Visible Light Communication." },
  { "en": "Nama Populer Untuk VLC (Visible Light Communication)?", "id": "Li-Fi." },
  { "en": "Apa Itu 'Wireless Body Area Network' (WBAN)?", "id": "Jaringan Nirkabel Di Dalam/Dekat Tubuh." },
  { "en": "Singkatan WBAN (Wireless Body Area Network)?", "id": "Wireless Body Area Network." },
  { "en": "Aplikasi WBAN (Wireless Body Area Network)?", "id": "Pemantauan Medis, Olahraga." },
  { "en": "Apa Itu 'Near-Field Communication' (NFC)?", "id": "Komunikasi Nirkabel Jarak Sangat Dekat." },
  { "en": "Singkatan NFC (Near-Field Communication)?", "id": "Near-Field Communication." },
  { "en": "Jarak Operasi NFC (Near-Field Communication)?", "id": "Beberapa Sentimeter." },
  { "en": "Aplikasi NFC (Near-Field Communication)?", "id": "Pembayaran Nirkontak, Pemasangan Cepat." },
  { "en": "Prinsip Kerja NFC (Near-Field Communication)?", "id": "Induksi Magnetik." },
  { "en": "Apa Itu 'Billing System'?", "id": "Sistem Perangkat Lunak Untuk Penagihan." },
  { "en": "Apa Itu 'Call Detail Record' (CDR)?", "id": "Rekaman Detail Dari Setiap Panggilan." },
  { "en": "Singkatan CDR (Call Detail Record)?", "id": "Call Detail Record." },
  { "en": "Apa Itu 'Provisioning'?", "id": "Proses Mengaktifkan Layanan Untuk Pelanggan." },
  { "en": "Siapa Yang Mengembangkan Standar Bluetooth?", "id": "Bluetooth SIG (Special Interest Group)." },
  { "en": "Siapa Yang Mengembangkan Standar Seluler Global?", "id": "ITU Dan 3GPP." },
  { "en": "Apa Itu 'Frequency Hopping Spread Spectrum' (FHSS)?", "id": "Teknik Melompat Antar Frekuensi." },
  { "en": "Singkatan FHSS (Frequency Hopping Spread Spectrum)?", "id": "Frequency Hopping Spread Spectrum." },
  { "en": "Bluetooth Menggunakan Teknik Apa?", "id": "FHSS (Frequency Hopping Spread Spectrum)." },
  { "en": "Apa Itu 'Direct-Sequence Spread Spectrum' (DSSS)?", "id": "Teknik Menebarkan Sinyal Dengan Kode." },
  { "en": "Singkatan DSSS (Direct-Sequence Spread Spectrum)?", "id": "Direct-Sequence Spread Spectrum." },
  { "en": "Wi-Fi Awal (802.11b) Menggunakan?", "id": "DSSS (Direct-Sequence Spread Spectrum)." },
  { "en": "Apa Itu 'Channel Bonding'?", "id": "Menggabungkan Beberapa Kanal Untuk Kecepatan Tinggi." },
  { "en": "Aplikasi 'Channel Bonding'?", "id": "Wi-Fi (Misalnya 40 MHz, 80 MHz)." },
  { "en": "Apa Itu 'Guard Interval'?", "id": "Interval Waktu Antar Simbol." },
  { "en": "Tujuan 'Guard Interval'?", "id": "Melawan Efek Multipath." },
  { "en": "Apa Itu 'Code Rate'?", "id": "Rasio Bit Informasi Terhadap Bit Total." },
  { "en": "'Code Rate' Rendah Berarti?", "id": "Proteksi Error Lebih Kuat." },
  { "en": "Apa Itu 'Puncturing'?", "id": "Menghapus Beberapa Bit Paritas." },
  { "en": "Tujuan 'Puncturing'?", "id": "Meningkatkan 'Code Rate'." },
  { "en": "Apa Itu 'Interleaving'?", "id": "Mengacak Urutan Bit Sebelum Transmisi." },
  { "en": "Tujuan 'Interleaving'?", "id": "Melawan 'Burst Error'." },
  { "en": "Apa Itu 'Burst Error'?", "id": "Error Yang Terjadi Berkelompok." },
  { "en": "Apa Itu 'Random Error'?", "id": "Error Yang Terjadi Secara Acak." },
  { "en": "Apa Itu 'Scrambler'?", "id": "Mengacak Data Untuk Menghindari Urutan Panjang." },
  { "en": "Tujuan 'Scrambler'?", "id": "Membantu 'Timing Recovery' Di Penerima." },
  { "en": "Apa Itu 'Automatic Gain Control' (AGC)?", "id": "Kontrol Penguatan Otomatis." },
  { "en": "Singkatan AGC (Automatic Gain Control)?", "id": "Automatic Gain Control." },
  { "en": "Fungsi AGC (Automatic Gain Control)?", "id": "Menjaga Level Sinyal Output Konstan." },
  { "en": "Apa Itu 'Dynamic Range'?", "id": "Rentang Antara Sinyal Terlemah Dan Terkuat." },
  { "en": "Apa Itu 'Link Adaptation'?", "id": "Menyesuaikan Parameter Transmisi (Misal: MCS)." },
  { "en": "Apa Itu 'Location-Based Service' (LBS)?", "id": "Layanan Berdasarkan Lokasi Pengguna." },
  { "en": "Singkatan LBS (Location-Based Service)?", "id": "Location-Based Service." },
  { "en": "Metode Penentuan Lokasi Selain GPS?", "id": "Cell ID, Wi-Fi Positioning." },
  { "en": "Apa Itu 'Cell ID'?", "id": "Identitas Unik Dari Sebuah Sel." },
  { "en": "Apa Itu 'Angle of Arrival' (AoA)?", "id": "Estimasi Arah Datang Sinyal." },
  { "en": "Singkatan AoA (Angle of Arrival)?", "id": "Angle of Arrival." },
  { "en": "Apa Itu 'Time of Arrival' (ToA)?", "id": "Estimasi Jarak Berdasarkan Waktu Tempuh." },
  { "en": "Singkatan ToA (Time of Arrival)?", "id": "Time of Arrival." },
  { "en": "Apa Itu 'Radio Propagation Model'?", "id": "Model Matematis Untuk Prediksi Propagasi." },
  { "en": "Contoh 'Propagation Model'?", "id": "Okumura-Hata, COST 231." },
  { "en": "Apa Itu 'Free-Space Path Loss' (FSPL)?", "id": "Pelemahan Sinyal Di Ruang Hampa." },
  { "en": "Singkatan FSPL (Free-Space Path Loss)?", "id": "Free-Space Path Loss." },
  { "en": "FSPL (Free-Space Path Loss) Sebanding Dengan?", "id": "Kuadrat Jarak Dan Frekuensi." },
  { "en": "Apa Itu 'Antenna Factor' (AF)?", "id": "Faktor Kalibrasi Antena Penerima." },
  { "en": "Singkatan AF (Antenna Factor)?", "id": "Antenna Factor." },
  { "en": "Apa Itu 'Friis Transmission Equation'?", "id": "Formula Untuk Menghitung Daya Terima." },
  { "en": "Apa Itu 'Noise Temperature'?", "id": "Representasi Noise Dalam Satuan Temperatur." },
  { "en": "Apa Itu 'System Noise Temperature'?", "id": "Temperatur Noise Total Sistem Penerima." },
  { "en": "Apa Itu 'G/T' (G Over T)?", "id": "Ukuran Kualitas Sistem Penerima Satelit." },
  { "en": "Apa Itu 'Effective Area' Antena?", "id": "Area Efektif Antena Menangkap Daya." },
  { "en": "Hubungan Gain Dan 'Effective Area'?", "id": "Berbanding Lurus." },
  { "en": "Apa Itu 'Polarization Loss'?", "id": "Kehilangan Daya Akibat 'Polarization Mismatch'." },
  { "en": "Apa Itu 'Scintillation'?", "id": "Fluktuasi Cepat Akibat Atmosfer." },
  { "en": "Apa Itu 'Tropospheric Ducting'?", "id": "Propagasi Terperangkap Di Lapisan Troposfer." },
  { "en": "Apa Itu 'Ionospheric Reflection'?", "id": "Pantulan Sinyal Oleh Lapisan Ionosfer." },
  { "en": "Ionosfer Memantulkan Frekuensi Apa?", "id": "HF (High Frequency)." },
  { "en": "Apa Itu 'Maximum Usable Frequency' (MUF)?", "id": "Frekuensi Maksimum Untuk Komunikasi Sky Wave." },
  { "en": "Singkatan MUF (Maximum Usable Frequency)?", "id": "Maximum Usable Frequency." },
  { "en": "Apa Itu 'Lowest Usable Frequency' (LUF)?", "id": "Frekuensi Terendah Untuk Komunikasi Sky Wave." },
  { "en": "Singkatan LUF (Lowest Usable Frequency)?", "id": "Lowest Usable Frequency." },
  { "en": "Apa Itu 'Critical Frequency'?", "id": "Frekuensi Maksimum Yang Dipantulkan Vertikal." },
  { "en": "Apa Itu 'Virtual Height'?", "id": "Tinggi Semu Dari Lapisan Ionosfer." },
  { "en": "Apa Itu 'Skip Zone'?", "id": "Area Tanpa Sinyal Antara 'Ground' Dan 'Sky Wave'." },
  { "en": "Apa Itu 'Fading'?", "id": "Fluktuasi Kekuatan Sinyal." },
  { "en": "Apa Itu 'Slow Fading'?", "id": "Fading Akibat 'Shadowing'." },
  { "en": "Apa Itu 'Fast Fading'?", "id": "Fading Akibat Multipath." },
  { "en": "Apa Itu 'Flat Fading'?", "id": "Fading Mempengaruhi Semua Frekuensi Sama." },
  { "en": "Apa Itu 'Frequency Selective Fading'?", "id": "Fading Mempengaruhi Frekuensi Tertentu." },
  { "en": "Apa Itu 'Digital Pre-Distortion' (DPD)?", "id": "Teknik Melawan Non-Linearitas Power Amplifier." },
  { "en": "Singkatan DPD (Digital Pre-Distortion)?", "id": "Digital Pre-Distortion." },
  { "en": "Apa Itu 'Peak-to-Average Power Ratio' (PAPR)?", "id": "Rasio Daya Puncak Terhadap Rata-Rata." },
  { "en": "Singkatan PAPR (Peak-to-Average Power Ratio)?", "id": "Peak-to-Average Power Ratio." },
  { "en": "Sinyal OFDM (Orthogonal Frequency-Division Multiplexing) Memiliki PAPR?", "id": "Tinggi." },
  { "en": "Apa Itu 'Crest Factor Reduction' (CFR)?", "id": "Teknik Mengurangi PAPR." },
  { "en": "Singkatan CFR (Crest Factor Reduction)?", "id": "Crest Factor Reduction." },
  { "en": "Apa Itu 'Collision' Dalam Jaringan?", "id": "Tabrakan Paket Saat Dua Perangkat Mengirim." },
  { "en": "Protokol CSMA/CD Mencegah Apa?", "id": "Collision." },
  { "en": "Singkatan CSMA/CD (Carrier Sense Multiple Access with Collision Detection)?", "id": "Carrier Sense Multiple Access with Collision Detection." },
  { "en": "Apa Itu CSMA/CA?", "id": "CSMA Dengan Penghindaran Tabrakan." },
  { "en": "Singkatan CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)?", "id": "Carrier Sense Multiple Access with Collision Avoidance." },
  { "en": "Wi-Fi Menggunakan CSMA Apa?", "id": "CSMA/CA." },
  { "en": "Apa Itu 'Hidden Node Problem'?", "id": "Node Tidak Bisa Mendengar Node Lain." },
  { "en": "Solusi Untuk 'Hidden Node Problem'?", "id": "Menggunakan RTS/CTS." },
  { "en": "Singkatan RTS/CTS (Request to Send/Clear to Send)?", "id": "Request to Send/Clear to Send." },
  { "en": "Apa Itu 'Access Control'?", "id": "Manajemen Siapa Yang Boleh Mengakses Jaringan." },
  { "en": "Apa Itu 'Mobility'?", "id": "Kemampuan Pengguna Berpindah Tanpa Memutus Koneksi." },
  { "en": "Apa Itu 'Session Management'?", "id": "Mengelola Sesi Koneksi Data Pengguna." },
  { "en": "Fungsi MME (Mobility Management Entity) Utama?", "id": "Tracking, Paging, Handover." },
  { "en": "Apa Itu 'Idle Mode'?", "id": "Kondisi Ponsel Terhubung Tapi Tak Aktif." },
  { "en": "Apa Itu 'Connected Mode'?", "id": "Kondisi Ponsel Aktif Mentransfer Data." },
  { "en": "Apa Itu 'User Plane'?", "id": "Jalur Untuk Trafik Data Pengguna." },
  { "en": "Apa Itu 'Control Plane'?", "id": "Jalur Untuk Sinyal Kontrol Jaringan." },
  { "en": "SGW (Serving Gateway) Berada Di Plane Mana?", "id": "User Plane." },
  { "en": "MME (Mobility Management Entity) Berada Di Plane Mana?", "id": "Control Plane." },
  { "en": "Apa Itu 'Authentication Vector'?", "id": "Kumpulan Parameter Untuk Otentikasi." },
  { "en": "Apa Itu 'Security Context'?", "id": "Kumpulan Kunci Keamanan Untuk Sesi." },
  { "en": "Apa Itu 'Confidentiality'?", "id": "Menjaga Kerahasiaan Data (Enkripsi)." },
  { "en": "Apa Itu 'Integrity'?", "id": "Menjaga Data Agar Tidak Diubah." },
  { "en": "Apa Itu 'Non-repudiation'?", "id": "Pencegahan Penyangkalan Pengiriman/Penerimaan." },
  { "en": "Apa Itu 'IP Security' (IPsec)?", "id": "Protokol Keamanan Di Lapisan Jaringan." },
  { "en": "Singkatan IPsec (IP Security)?", "id": "IP Security." },
  { "en": "Apa Itu 'Transport Layer Security' (TLS)?", "id": "Protokol Keamanan Di Lapisan Transport." },
  { "en": "Singkatan TLS (Transport Layer Security)?", "id": "Transport Layer Security." },
  { "en": "Pendahulu TLS (Transport Layer Security)?", "id": "SSL (Secure Sockets Layer)." },
  { "en": "Singkatan SSL (Secure Sockets Layer)?", "id": "Secure Sockets Layer." },
  { "en": "Apa Itu 'Broadcast Channel' (BCH)?", "id": "Kanal Untuk Menyiarkan Informasi Sel." },
  { "en": "Singkatan BCH (Broadcast Channel)?", "id": "Broadcast Channel." },
  { "en": "Apa Itu 'Paging Control Channel' (PCCH)?", "id": "Kanal Untuk Memanggil Ponsel." },
  { "en": "Singkatan PCCH (Paging Control Channel)?", "id": "Paging Control Channel." },
  { "en": "Apa Itu 'Common Control Channel' (CCCH)?", "id": "Kanal Kontrol Untuk Semua Pengguna." },
  { "en": "Singkatan CCCH (Common Control Channel)?", "id": "Common Control Channel." },
  { "en": "Apa Itu 'Dedicated Control Channel' (DCCH)?", "d": "Kanal Kontrol Untuk Satu Pengguna." },
  { "en": "Singkatan DCCH (Dedicated Control Channel)?", "id": "Dedicated Control Channel." },
  { "en": "Apa Itu 'Traffic Channel' (TCH)?", "id": "Kanal Untuk Membawa Data Suara/Pengguna." },
  { "en": "Singkatan TCH (Traffic Channel)?", "id": "Traffic Channel." },
  { "en": "Apa Itu 'Channel State Information' (CSI)?", "id": "Umpan Balik Kualitas Kanal." },
  { "en": "Apa Itu 'Sounding Reference Signal' (SRS)?", "id": "Sinyal Referensi Di Uplink 5G/LTE." },
  { "en": "Singkatan SRS (Sounding Reference Signal)?", "id": "Sounding Reference Signal." },
  { "en": "Tujuan SRS (Sounding Reference Signal)?", "id": "Estimasi Kualitas Kanal Uplink." },
  { "en": "Apa Itu 'Frequency Reuse Factor'?", "id": "Faktor Penggunaan Ulang Frekuensi." },
  { "en": "Nilai 'Frequency Reuse Factor' GSM?", "id": "Biasanya 3, 4, Atau 7." },
  { "en": "Nilai 'Frequency Reuse Factor' CDMA/LTE?", "id": "Satu." },
  { "en": "Apa Itu 'Soft Handover'?", "id": "Terhubung Ke Sel Baru Sebelum Melepas Lama." },
  { "en": "Teknologi Yang Menggunakan 'Soft Handover'?", "id": "CDMA, UMTS." },
  { "en": "Apa Itu 'Hard Handover'?", "id": "Melepas Sel Lama Sebelum Terhubung Baru." },
  { "en": "Nama Lain 'Hard Handover'?", "id": "Break-before-make." },
  { "en": "Teknologi Yang Menggunakan 'Hard Handover'?", "id": "GSM, LTE." },
  { "en": "Apa Itu 'Intersystem Handover'?", "id": "Handover Antara Teknologi Berbeda." },
  { "en": "Contoh 'Intersystem Handover'?", "id": "Dari Jaringan 4G Ke 3G." },
  { "en": "Apa Itu 'Uplink Synchronization'?", "id": "Sinkronisasi Sinyal Uplink Di BTS." },
  { "en": "Apa Itu 'Timing Advance'?", "id": "Mengatur Waktu Transmisi Ponsel." },
  { "en": "Apa Itu 'Power Headroom Report'?", "id": "Laporan Sisa Daya Pancar Ponsel." },
  { "en": "Apa Itu 'Buffer Status Report' (BSR)?", "id": "Laporan Jumlah Data Di Buffer Ponsel." },
  { "en": "Singkatan BSR (Buffer Status Report)?", "id": "Buffer Status Report." },
  { "en": "Apa Itu 'Discontinuous Reception' (DRX)?", "id": "Mode Tidur-Bangun Untuk Hemat Baterai." },
  { "en": "Singkatan DRX (Discontinuous Reception)?", "id": "Discontinuous Reception." },
  { "en": "Apa Itu 'Connected Mode DRX'?", "id": "DRX Saat Ponsel Dalam Kondisi Terhubung." },
  { "en": "Apa Itu 'Idle Mode DRX'?", "id": "DRX Saat Ponsel Dalam Kondisi Idle." },
  { "en": "Apa Itu 'Packet Data Convergence Protocol' (PDCP)?", "id": "Protokol Untuk Kompresi Header Dan Ciphering." },
  { "en": "Singkatan PDCP (Packet Data Convergence Protocol)?", "id": "Packet Data Convergence Protocol." },
  { "en": "Apa Itu 'Radio Link Control' (RLC)?", "id": "Protokol Untuk Segmentasi Dan Retransmisi." },
  { "en": "Singkatan RLC (Radio Link Control)?", "id": "Radio Link Control." },
  { "en": "Mode Operasi RLC (Radio Link Control)?", "id": "Transparent, Unacknowledged, Acknowledged." },
  { "en": "Apa Itu 'Automatic Repeat Request' (ARQ)?", "id": "Mekanisme Untuk Meminta Ulang Paket Rusak." },
  { "en": "Singkatan ARQ (Automatic Repeat Request)?", "id": "Automatic Repeat Request." },
  { "en": "Apa Itu 'Selective Repeat' ARQ?", "id": "Hanya Meminta Ulang Paket Yang Rusak." },
  { "en": "Apa Itu 'Go-Back-N' ARQ?", "id": "Meminta Ulang Paket Rusak Dan Sesudahnya." },
  { "en": "Apa Itu 'Stop-and-Wait' ARQ?", "id": "Mengirim Satu Paket, Menunggu ACK." },
  { "en": "Apa Itu 'Acknowledgement' (ACK)?", "id": "Pesan Konfirmasi Penerimaan Berhasil." },
  { "en": "Singkatan ACK (Acknowledgement)?", "id": "Acknowledgement." },
  { "en": "Apa Itu 'Negative Acknowledgement' (NACK)?", "id": "Pesan Konfirmasi Penerimaan Gagal." },
  { "en": "Singkatan NACK (Negative Acknowledgement)?", "id": "Negative Acknowledgement." },
  { "en": "Apa Itu 'Quality Factor' (Q) Antena?", "id": "Ukuran Reaktivitas Antena." },
  { "en": "Q (Quality Factor) Antena Tinggi Berarti?", "id": "Bandwidth Sempit." },
  { "en": "Apa Itu 'Bandwidth' Persentase?", "id": "Bandwidth Dibagi Frekuensi Tengah." },
  { "en": "Apa Itu 'Radiation Resistance'?", "id": "Resistansi Ekuivalen Dari Daya Teradiasi." },
  { "en": "Apa Itu 'Loss Resistance'?", "id": "Resistansi Dari Rugi-Rugi Di Antena." },
  { "en": "Efisiensi Antena Terkait Dengan Resistansi Apa?", "id": "Radiation Dan Loss Resistance." },
  { "en": "Apa Itu 'Beam Squint'?", "id": "Penyimpangan Arah Beam Akibat Frekuensi." },
  { "en": "Apa Itu 'Grating Lobe'?", "id": "'Main Lobe' Palsu Pada Antenna Array." },
  { "en": "Penyebab 'Grating Lobe'?", "id": "Jarak Antar Elemen Terlalu Besar." },
  { "en": "Apa Itu 'Tapering' Amplitudo?", "id": "Memberi Amplitudo Berbeda Pada Elemen Array." },
  { "en": "Tujuan 'Tapering' Amplitudo?", "id": "Mengurangi 'Sidelobe Level'." },
  { "en": "Apa Itu 'Physical Layer Security'?", "id": "Keamanan Yang Diimplementasikan Di Lapisan Fisik." },
  { "en": "Apa Itu 'Jamming'?", "id": "Interferensi Yang Disengaja." },
  { "en": "Apa Itu 'Eavesdropping'?", "id": "Aktivitas Penyadapan." },
  { "en": "Apa Itu 'Wireless Fidelity'?", "id": "Nama Asli Dari Wi-Fi." },
  { "en": "Aliansi Industri Wi-Fi?", "id": "Wi-Fi Alliance." },
  { "en": "Apa Itu 'Wi-Fi Direct'?", "id": "Menghubungkan Perangkat Wi-Fi Tanpa AP." },
  { "en": "Apa Itu 'Wi-Fi Protected Setup' (WPS)?", "id": "Metode Mudah Menghubungkan Perangkat." },
  { "en": "Singkatan WPS (Wi-Fi Protected Setup)?", "id": "Wi-Fi Protected Setup." },
  { "en": "Kelemahan WPS (Wi-Fi Protected Setup)?", "id": "Rentan Terhadap Serangan 'Brute Force'." },
  { "en": "Apa Itu 'Service Set'?", "id": "Sekelompok Perangkat Nirkabel." },
  { "en": "Apa Itu 'Basic Service Set' (BSS)?", "id": "Satu Titik Akses Dan Kliennya." },
  { "en": "Singkatan BSS (Basic Service Set)?", "id": "Basic Service Set." },
  { "en": "Apa Itu 'Extended Service Set' (ESS)?", "id": "Kumpulan BSS Yang Terhubung." },
  { "en": "Singkatan ESS (Extended Service Set)?", "id": "Extended Service Set." },
  { "en": "Apa Itu 'Association' Dalam Wi-Fi?", "id": "Proses Klien Terhubung Ke Access Point." },
  { "en": "Apa Itu 'Authentication' Dalam Wi-Fi?", "id": "Proses Verifikasi Identitas Klien." },
  { "en": "Jenis 'Authentication' Wi-Fi?", "id": "Open System Dan Shared Key." },
  { "en": "Apa Itu 'Wired Equivalent Privacy' (WEP)?", "id": "Standar Keamanan Wi-Fi Usang." },
  { "en": "Singkatan WEP (Wired Equivalent Privacy)?", "id": "Wired Equivalent Privacy." },
  { "en": "Apa Itu 'Wi-Fi Protected Access' (WPA)?", "id": "Standar Keamanan Pengganti WEP." },
  { "en": "Singkatan WPA (Wi-Fi Protected Access)?", "id": "Wi-Fi Protected Access." },
  { "en": "Versi WPA Yang Paling Aman Saat Ini?", "id": "WPA3." },
  { "en": "Apa Itu 'Advanced Encryption Standard' (AES)?", "id": "Algoritma Enkripsi Yang Kuat." },
  { "en": "Singkatan AES (Advanced Encryption Standard)?", "id": "Advanced Encryption Standard." },
  { "en": "WPA2 Dan WPA3 Menggunakan Enkripsi?", "id": "AES (Advanced Encryption Standard)." },
  { "en": "Apa Itu 'Beacon Frame'?", "id": "Frame Yang Disiarkan Oleh Access Point." },
  { "en": "Isi Dari 'Beacon Frame'?", "id": "SSID, Laju Data, Parameter Jaringan." },
  { "en": "Apa Itu 'Probing'?", "id": "Klien Mencari Jaringan Wi-Fi." },
  { "en": "Apa Itu 'Active Scanning'?", "id": "Klien Mengirim 'Probe Request'." },
  { "en": "Apa Itu 'Passive Scanning'?", "id": "Klien Mendengarkan 'Beacon Frame'." },
  { "en": "Apa Itu 'Roaming' Dalam Wi-Fi?", "id": "Perpindahan Klien Antar Titik Akses." },
  { "en": "Standar Untuk 'Fast Roaming' Wi-Fi?", "id": "IEEE 802.11r." },
  { "en": "Apa Itu 'Band Steering'?", "id": "Mengarahkan Klien Ke Pita Frekuensi Terbaik." },
  { "en": "Apa Itu 'Access Point Steering'?", "id": "Mengarahkan Klien Ke Titik Akses Terbaik." },
  { "en": "Apa Itu 'Power Save Mode'?", "id": "Mode Hemat Daya Pada Perangkat Wi-Fi." },
  { "en": "Apa Itu 'Wake-on-LAN' (WOL)?", "id": "Membangunkan Komputer Melalui Jaringan." },
  { "en": "Singkatan WOL (Wake-on-LAN)?", "id": "Wake-on-LAN." },
  { "en": "Apa Itu 'Throughput'?", "id": "Laju Transfer Data Aktual." },
  { "en": "Apa Itu 'Data Rate'?", "id": "Kecepatan Transmisi Teoritis." },
  { "en": "Mengapa 'Throughput' Lebih Rendah Dari 'Data Rate'?", "id": "Karena Overhead Protokol Dan Retransmisi." },
  { "en": "Apa Itu 'Overhead'?", "id": "Data Tambahan Yang Bukan Data Asli." },
  { "en": "Apa Itu 'Retransmission'?", "id": "Pengiriman Ulang Paket Yang Gagal." },
  { "en": "Apa Itu 'Packet Aggregation'?", "id": "Menggabungkan Beberapa Paket Menjadi Satu." },
  { "en": "Tujuan 'Packet Aggregation'?", "id": "Mengurangi Overhead Dan Meningkatkan Efisiensi." },
  { "en": "Apa Itu 'Channel Width'?", "id": "Lebar Kanal Frekuensi Yang Digunakan." },
  { "en": "Contoh 'Channel Width' Wi-Fi?", "id": "20, 40, 80, 160 MHz." },
  { "en": "Apa Itu 'Co-Channel Interference'?", "id": "Gangguan Dari Jaringan Di Kanal Sama." },
  { "en": "Apa Itu 'Adjacent Channel Interference'?", "id": "Gangguan Dari Jaringan Di Kanal Berdekatan." },
  { "en": "Apa Itu 'Signal Strength'?", "id": "Kekuatan Sinyal Yang Diterima." },
  { "en": "Satuan 'Signal Strength'?", "id": "dBm." },
  { "en": "Apa Itu 'Noise Floor'?", "id": "Tingkat Noise Latar Belakang." },
  { "en": "Nilai SNR (Signal-to-Noise Ratio) Diperoleh Dari?", "id": "Signal Strength Dikurangi Noise Floor." },
  { "en": "Apa Itu 'Code Rate'?", "id": "Rasio Bit Informasi Terhadap Bit Total." },
  { "en": "Apa Itu 'Convolutional Code'?", "id": "Jenis Kode Koreksi Error." },
  { "en": "Apa Itu 'Block Code'?", "id": "Jenis Kode Koreksi Error Lain." },
  { "en": "Apa Itu 'Viterbi Algorithm'?", "id": "Algoritma Untuk 'Decoding' Kode Konvolusional." },
  { "en": "Apa Itu 'Preamble'?", "id": "Bagian Awal Frame Untuk Sinkronisasi." },
  { "en": "Apa Itu 'Header'?", "id": "Bagian Frame Berisi Informasi Kontrol." },
  { "en": "Apa Itu 'Payload'?", "id": "Bagian Frame Berisi Data Pengguna." },
  { "en": "Apa Itu 'Trailer' Atau 'FCS'?", "id": "Bagian Akhir Frame Untuk Cek Error." },
  { "en": "Apa Itu 'Bit'?", "id": "Unit Data Terkecil (0 Atau 1)." },
  { "en": "Apa Itu 'Byte'?", "id": "Kumpulan Delapan Bit." },
  { "en": "Apa Itu 'Packet'?", "id": "Unit Data Di Lapisan Jaringan." },
  { "en": "Apa Itu 'Frame'?", "id": "Unit Data Di Lapisan Data Link." },
  { "en": "Apa Itu 'Segment'?", "id": "Unit Data Di Lapisan Transport." },
  { "en": "Apa Itu 'Uplink'?", "id": "Arah Transmisi Dari Klien Ke Jaringan." },
  { "en": "Apa Itu 'Downlink'?", "id": "Arah Transmisi Dari Jaringan Ke Klien." },
  { "en": "Apa Itu 'Symmetric Connection'?", "id": "Kecepatan Uplink Dan Downlink Sama." },
  { "en": "Apa Itu 'Asymmetric Connection'?", "id": "Kecepatan Uplink Dan Downlink Berbeda." },
  { "en": "Contoh Koneksi Asimetris?", "id": "ADSL, Jaringan Seluler." },
  { "en": "Singkatan ADSL (Asymmetric Digital Subscriber Line)?", "id": "Asymmetric Digital Subscriber Line." },
  { "en": "Apa Itu 'Network Latency'?", "id": "Sinonim Untuk Latency." },
  { "en": "Apa Itu 'Network Jitter'?", "id": "Sinonim Untuk Jitter." },
  { "en": "Apa Itu 'Network Throughput'?", "id": "Sinonim Untuk Throughput." },
  { "en": "Apa Itu 'Network Congestion'?", "id": "Kemacetan Di Jaringan." },
  { "en": "Apa Itu 'Bufferbloat'?", "id": "Latency Tinggi Akibat Buffer Berlebihan." },
  { "en": "Apa Itu 'Antenna'?", "id": "Komponen Untuk Memancarkan/Menerima Gelombang." },
  { "en": "Apa Itu 'Isotropic Antenna'?", "id": "Antena Titik Teoritis." },
  { "en": "Apa Itu 'Omnidirectional Antenna'?", "id": "Memancar Sama Rata Di Satu Bidang." },
  { "en": "Contoh Antena 'Omnidirectional'?", "id": "Antena Dipol Vertikal." },
  { "en": "Apa Itu 'Directional Antenna'?", "id": "Memancar Terfokus Ke Satu Arah." },
  { "en": "Contoh Antena 'Directional'?", "id": "Antena Yagi, Parabola." },
  { "en": "Apa Itu 'Antenna Gain'?", "id": "Ukuran Kemampuan Antena Memfokuskan Energi." },
  { "en": "Apa Itu 'Antenna Polarization'?", "id": "Orientasi Medan Listrik Yang Dipancarkan." },
  { "en": "Apa Itu 'Antenna Beamwidth'?", "id": "Lebar Sudut Pancaran Utama Antena." },
  { "en": "Apa Itu 'Electromagnetic Wave'?", "id": "Gelombang Yang Membawa Energi Nirkabel." },
  { "en": "Apa Itu 'Radio Wave'?", "id": "Gelombang Elektromagnetik Di Pita Frekuensi Radio." },
  { "en": "Apa Itu 'Frequency'?", "id": "Jumlah Siklus Gelombang Per Detik." },
  { "en": "Apa Itu 'Wavelength'?", "id": "Jarak Fisik Satu Siklus Gelombang." },
  { "en": "Apa Itu 'Amplitude'?", "id": "Kekuatan Atau Intensitas Gelombang." },
  { "en": "Apa Itu 'Phase'?", "id": "Posisi Relatif Gelombang Dalam Waktunya." },
  { "en": "Apa Itu 'Modulation'?", "id": "Proses Menumpangkan Informasi Ke Gelombang." },
  { "en": "Apa Itu 'Demodulation'?", "id": "Proses Mengambil Kembali Informasi." },
  { "en": "Apa Itu 'Fading'?", "id": "Fluktuasi Kekuatan Sinyal." },
  { "en": "Apa Itu 'Multipath'?", "id": "Sinyal Datang Melalui Banyak Jalur." },
  { "en": "Apa Itu 'Path Loss'?", "id": "Pelemahan Sinyal Akibat Jarak." },
  { "en": "Apa Itu 'Diffraction'?", "id": "Penyebaran Gelombang Mengelilingi Penghalang." },
  { "en": "Apa Itu 'Reflection'?", "id": "Pantulan Gelombang Dari Permukaan." },
  { "en": "Apa Itu 'Scattering'?", "id": "Hamburan Gelombang Oleh Objek Kecil." },
  { "en": "Apa Itu 'Refraction'?", "id": "Pembelokan Gelombang Saat Melintasi Medium." },
  { "en": "Apa Itu 'Line-of-Sight' (LOS)?", "id": "Jalur Lurus Antara Pemancar Dan Penerima." },
  { "en": "Apa Itu 'Non-Line-of-Sight' (NLOS)?", "id": "Kondisi Tanpa Jalur Lurus." },
  { "en": "Apa Itu 'Ground Wave'?", "id": "Gelombang Radio Yang Mengikuti Bumi." },
  { "en": "Apa Itu 'Sky Wave'?", "id": "Gelombang Yang Dipantulkan Oleh Ionosfer." },
  { "en": "Hubungan Antara 'Bandwidth' Dan 'Data Rate'?", "id": "'Data Rate' Maksimum Sebanding Dengan 'Bandwidth'." },
  { "en": "Apa Beda 'Authentication' Dan 'Authorization'?", "id": "Verifikasi Identitas Vs. Pemberian Hak Akses." },
  { "en": "Apa Beda 'Handoff' Dan 'Roaming'?", "id": "Perpindahan Sel Vs. Perpindahan Jaringan." },
  { "en": "Apa Itu 'Wireshark'?", "id": "Penganalisis Protokol Jaringan Populer." },
  { "en": "Apa Itu 'iPerf'?", "id": "Alat Untuk Mengukur 'Throughput' Jaringan." },
  { "en": "Bahasa Pemrograman Untuk Simulasi Nirkabel?", "id": "MATLAB, Python, NS-3." },
  { "en": "Siapa Penemu Modulasi FM?", "id": "Edwin Armstrong." },
  { "en": "Siapa Yang Mengajukan Konsep Jaringan Seluler?", "id": "Bell Labs Pada Tahun 1947." },
  { "en": "Apa Itu 'Path' Dalam Jaringan?", "id": "Jalur Yang Dilewati Paket Data." },
  { "en": "Apa Itu 'Routing Table'?", "id": "Tabel Yang Digunakan Router Untuk Jalur." },
  { "en": "Apa Itu 'Default Gateway'?", "id": "Gerbang Keluar Dari Jaringan Lokal." },
  { "en": "Apa Itu 'Subnet Mask'?", "id": "Memisahkan Alamat Jaringan Dan Host." },
  { "en": "Apa Itu 'Broadcast Address'?", "id": "Alamat Untuk Mengirim Ke Semua Host." },
  { "en": "Apa Itu 'Unicast'?", "id": "Pengiriman Dari Satu Ke Satu." },
  { "en": "Apa Itu 'Multicast'?", "id": "Pengiriman Dari Satu Ke Grup." },
  { "en": "Apa Itu 'Broadcast'?", "id": "Pengiriman Dari Satu Ke Semua." },
  { "en": "Apa Itu 'Anycast'?", "id": "Pengiriman Dari Satu Ke Terdekat." },
  { "en": "Apa Itu 'Time-to-Live' (TTL)?", "id": "Sinonim Untuk TTL." },
  { "en": "Apa Itu 'Packet Header'?", "id": "Sinonim Untuk 'Packet Header'." },
  { "en": "Apa Itu 'Packet Payload'?", "id": "Sinonim Untuk 'Payload'." },
  { "en": "Apa Itu 'Frame Check Sequence' (FCS)?", "id": "Sinonim Untuk FCS." },
  { "en": "Apa Itu 'Network Address Translation' (NAT)?", "id": "Sinonim Untuk NAT." },
  { "en": "Apa Itu 'Dynamic Host Configuration Protocol' (DHCP)?", "id": "Sinonim Untuk DHCP." },
  { "en": "Apa Itu 'Domain Name System' (DNS)?", "id": "Sinonim Untuk DNS." },
  { "en": "Apa Itu 'Quality of Service' (QoS)?", "id": "Sinonim Untuk QoS." },
  { "en": "Apa Itu 'Quality of Experience' (QoE)?", "id": "Sinonim Untuk QoE." },
  { "en": "Apa Itu 'Firewall'?", "id": "Sinonim Untuk 'Firewall'." },
  { "en": "Apa Itu 'VPN (Virtual Private Network)'?", "id": "Sinonim Untuk VPN." },
  { "en": "Apa Itu 'Uplink'?", "id": "Sinonim Untuk Uplink." },
  { "en": "Apa Itu 'Downlink'?", "id": "Sinonim Untuk Downlink." },
  { "en": "Apa Itu 'Handover'?", "id": "Sinonim Untuk Handoff." },
  { "en": "Apa Itu 'Roaming'?", "id": "Sinonim Untuk Roaming." },
  { "en": "Apa Itu 'Modulation'?", "id": "Sinonim Untuk Modulasi." },
  { "en": "Apa Itu 'Demodulation'?", "id": "Sinonim Untuk Demodulasi." },
  { "en": "Apa Itu 'Multiple Access'?", "id": "Sinonim Untuk 'Multiple Access'." },
  { "en": "Apa Itu 'Duplexing'?", "id": "Sinonim Untuk 'Duplexing'." },
  { "en": "Apa Itu 'Interference'?", "id": "Sinonim Untuk Interferensi." },
  { "en": "Apa Itu 'Fading'?", "id": "Sinonim Untuk Fading." },
  { "en": "Apa Itu 'Multipath'?", "id": "Sinonim Untuk Multipath." },
  { "en": "Apa Itu 'Diversity'?", "id": "Sinonim Untuk Diversity." },
  { "en": "Apa Itu 'Beamforming'?", "id": "Sinonim Untuk Beamforming." },
  { "en": "Apa Itu 'MIMO (Multiple-Input Multiple-Output)'?", "id": "Sinonim Untuk MIMO." },
  { "en": "Apa Itu 'Antenna Gain'?", "id": "Sinonim Untuk Gain Antena." },
  { "en": "Apa Itu 'Polarization'?", "id": "Sinonim Untuk Polarisasi." },
  { "en": "Apa Itu 'Propagation'?", "id": "Sinonim Untuk Propagasi." },
  { "en": "Apa Itu 'Path Loss'?", "id": "Sinonim Untuk Path Loss." },
  { "en": "Apa Itu 'Shadowing'?", "id": "Sinonim Untuk Shadowing." },
  { "en": "Apa Itu 'Diffraction'?", "id": "Sinonim Untuk Difraksi." },
  { "en": "Apa Itu 'Reflection'?", "id": "Sinonim Untuk Refleksi." },
  { "en": "Apa Itu 'Scattering'?", "id": "Sinonim Untuk Hamburan." },
  { "en": "Apa Itu 'Refraction'?", "id": "Sinonim Untuk Refraksi." },
  { "en": "Apa Itu 'Line-of-Sight' (LOS)?", "id": "Sinonim Untuk LOS." },
  { "en": "Apa Itu 'Base Station' (BS)?", "id": "Sinonim Untuk BS." },
  { "en": "Apa Itu 'Mobile Station' (MS)?", "id": "Sinonim Untuk MS." },
  { "en": "Apa Itu 'SNR (Signal-to-Noise Ratio)'?", "id": "Sinonim Untuk SNR." },
  { "en": "Apa Itu 'BER (Bit Error Rate)'?", "id": "Sinonim Untuk BER." },
  { "en": "Apa Itu 'Latency'?", "id": "Sinonim Untuk Latency." },
  { "en": "Apa Itu 'Jitter'?", "id": "Sinonim Untuk Jitter." },
  { "en": "Apa Itu 'Throughput'?", "id": "Sinonim Untuk Throughput." },
  { "en": "Apa Itu 'Channel'?", "id": "Sinonim Untuk Channel." },
  { "en": "Apa Itu 'Bandwidth'?", "id": "Sinonim Untuk Bandwidth." },
  { "en": "Apa Itu 'Spectrum'?", "id": "Sinonim Untuk Spektrum." },
  { "en": "Apa Itu 'Core Network'?", "id": "Sinonim Untuk Jaringan Inti." },
  { "en": "Apa Itu 'Access Network'?", "id": "Sinonim Untuk Jaringan Akses." },
  { "en": "Apa Itu 'Backhaul'?", "id": "Sinonim Untuk Backhaul." },
  { "en": "Apa Itu 'Last Mile'?", "id": "Sinonim Untuk Last Mile." },
  { "en": "Apa Itu 'Transceiver'?", "id": "Sinonim Untuk Transceiver." },
  { "en": "Apa Itu 'Antenna'?", "id": "Sinonim Untuk Antena." },
  { "en": "Apa Itu 'Equalizer'?", "id": "Sinonim Untuk Equalizer." },
  { "en": "Apa Itu 'Channel Coding'?", "id": "Sinonim Untuk Channel Coding." },
  { "en": "Apa Itu 'Source Coding'?", "id": "Sinonim Untuk Source Coding." },
  { "en": "Apa Itu 'Carrier Aggregation'?", "id": "Sinonim Untuk Carrier Aggregation." },
  { "en": "Apa Itu 'Network Slicing'?", "id": "Sinonim Untuk Network Slicing." },
  { "en": "Apa Itu 'Small Cell'?", "id": "Sinonim Untuk Small Cell." },
  { "en": "Apa Itu 'HetNet'?", "id": "Sinonim Untuk HetNet." },
  { "en": "Apa Itu 'VoLTE (Voice over LTE)'?", "id": "Sinonim Untuk VoLTE." },
  { "en": "Apa Itu 'Wi-Fi'?", "id": "Sinonim Untuk Wi-Fi." },
  { "en": "Apa Itu 'Bluetooth'?", "id": "Sinonim Untuk Bluetooth." },
  { "en": "Apa Itu 'IoT (Internet of Things)'?", "id": "Sinonim Untuk IoT." },
  { "en": "Apa Itu 'GPS (Global Positioning System)'?", "id": "Sinonim Untuk GPS." },
  { "en": "Apa Itu 'Satellite Communication'?", "id": "Sinonim Untuk Komunikasi Satelit." },
  { "en": "Apa Itu 'Cellular Communication'?", "id": "Sinonim Untuk Komunikasi Seluler." },
  { "en": "Apa Itu 'Wireless Communication'?", "id": "Sinonim Untuk Komunikasi Nirkabel." },
  { "en": "Apa Itu 'Radio Wave'?", "id": "Sinonim Untuk Gelombang Radio." },
  { "en": "Apa Itu 'Electromagnetic Wave'?", "id": "Sinonim Untuk Gelombang Elektromagnetik." },
  { "en": "Apa Itu 'Frequency'?", "id": "Sinonim Untuk Frekuensi." },
  { "en": "Apa Itu 'Wavelength'?", "id": "Sinonim Untuk Panjang Gelombang." },
  { "en": "Apa Itu 'Amplitude'?", "id": "Sinonim Untuk Amplitudo." },
  { "en": "Apa Itu 'Phase'?", "id": "Sinonim Untuk Fasa." },
  { "en": "Apa Itu '1G'?", "id": "Generasi Pertama Seluler (Analog)." },
  { "en": "Apa Itu '2G'?", "id": "Generasi Kedua Seluler (Digital)." },
  { "en": "Apa Itu '3G'?", "id": "Generasi Ketiga Seluler (Mobile Data)." },
  { "en": "Apa Itu '4G'?", "id": "Generasi Keempat Seluler (Broadband)." },
  { "en": "Apa Itu '5G'?", "id": "Generasi Kelima Seluler (Latensi Rendah)." },
  { "en": "Apa itu 'barrel shifter'?", "id": "Sirkuit untuk pergeseran bit variabel." },
  { "en": "Apa itu 'Wallace tree multiplier'?", "id": "Arsitektur multiplier digital kecepatan tinggi." },
  { "en": "Apa itu 'carry-select adder'?", "id": "Adder cepat yang menggunakan multiplexer." },
  { "en": "Apa itu 'carry-save adder'?", "id": "Adder yang menunda propagasi carry." },
  { "en": "Apa itu 'one-hot encoding'?", "id": "Representasi state dengan satu bit aktif." },
  { "en": "Keuntungan 'one-hot encoding'?", "id": "Logika dekode yang sederhana dan cepat." },
  { "en": "Apa itu 'gray code'?", "id": "Kode biner di mana transisi hanya mengubah satu bit." },
  { "en": "Tujuan 'gray code'?", "id": "Mengurangi error pada sistem sekuensial." },
  { "en": "Apa itu 'input offset voltage' op-amp?", "id": "Tegangan diferensial untuk membuat output nol." },
  { "en": "Penyebab 'input offset voltage'?", "id": "Mismatch pada pasangan transistor input." },
  { "en": "Apa itu 'input bias current' op-amp?", "id": "Arus DC kecil yang mengalir ke input." },
  { "en": "Apa itu 'input offset current'?", "id": "Selisih antara dua 'input bias current'." },
  { "en": "Singkatan PSRR (Power Supply Rejection Ratio)?", "id": "Power Supply Rejection Ratio." },
  { "en": "PSRR (Power Supply Rejection Ratio) mengukur?", "id": "Kemampuan menolak noise dari catu daya." },
  { "en": "Nilai PSRR (Power Supply Rejection Ratio) yang baik?", "id": "Sangat tinggi." },
  { "en": "Apa itu 'common-mode input range'?", "id": "Rentang tegangan input common-mode." },
  { "en": "Apa itu 'output voltage swing'?", "id": "Rentang tegangan output maksimum." },
  { "en": "Apa itu 'blind via' pada PCB?", "id": "Menghubungkan lapisan luar ke dalam." },
  { "en": "Apa itu 'buried via' pada PCB?", "id": "Menghubungkan dua lapisan dalam." },
  { "en": "Apa itu 'through-hole via'?", "id": "Via yang menembus semua lapisan." },
  { "en": "Apa itu 'backgrinding'?", "id": "Proses menipiskan wafer dari belakang." },
  { "en": "Tujuan 'backgrinding'?", "id": "Untuk aplikasi die stacking atau kemasan tipis." },
  { "en": "Garis resistansi konstan pada Smith Chart?", "id": "Berbentuk lingkaran." },
  { "en": "Garis reaktansi konstan pada Smith Chart?", "id": "Berbentuk busur lingkaran." },
  { "en": "Titik tengah Smith Chart merepresentasikan?", "id": "Impedansi yang cocok (matched)." },
  { "en": "Apa itu 'noise factor' (F)?", "id": "Rasio SNR input terhadap SNR output." },
  { "en": "Hubungan 'noise figure' (NF) dan 'noise factor' (F)?", "id": "NF adalah F dalam desibel (dB)." },
  { "en": "NF (Noise Figure) kaskade dipengaruhi paling besar oleh?", "id": "Stage pertama." },
  { "en": "Rumus ini dikenal sebagai?", "id": "Formula Friis." },
  { "en": "Apa itu 'phase margin'?", "id": "Ukuran stabilitas pada sistem umpan balik." },
  { "en": "Phase margin yang baik biasanya?", "id": "Di atas 45 derajat." },
  { "en": "Apa itu 'gain margin'?", "id": "Ukuran stabilitas lain pada sistem umpan balik." },
  { "en": "Apa itu 'serialization'?", "id": "Mengubah data paralel menjadi serial." },
  { "en": "Apa itu 'deserialization'?", "id": "Mengubah data serial menjadi paralel." },
  { "en": "Sirkuit untuk serialisasi/deserialisasi?", "id": "SerDes." },
  { "en": "Singkatan SerDes (Serializer/Deserializer)?", "id": "Serializer/Deserializer." },
  { "en": "Apa itu 'avalanche noise'?", "id": "Noise pada dioda avalanche." },
  { "en": "Apa itu 'burst noise' (popcorn noise)?", "id": "Transisi level DC yang acak dan tiba-tiba." },
  { "en": "Apa itu 'Barkhausen noise'?", "id": "Noise pada material feromagnetik." },
  { "en": "Apa itu 'Flicker noise'?", "id": "Sinonim untuk 1/f noise." },
  { "en": "Apa itu 'phase noise'?", "id": "Sinonim untuk noise fasa." },
  { "en": "Apa itu 'quantization noise'?", "id": "Sinonim untuk error kuantisasi." },
  { "en": "Apa itu 'aliasing noise'?", "id": "Noise akibat sampling di bawah laju Nyquist." },
  { "en": "Apa itu 'Miller capacitance'?", "id": "Kapasitansi efektif akibat Miller effect." },
  { "en": "Apa itu 'Gunn effect'?", "id": "Efek yang mendasari dioda Gunn." },
  { "en": "Apa itu 'Zener effect'?", "id": "Mekanisme breakdown pada dioda Zener." },
  { "en": "Apa itu 'avalanche effect'?", "id": "Mekanisme breakdown pada dioda avalanche." },
  { "en": "Apa itu 'photoconductive effect'?", "id": "Peningkatan konduktivitas akibat cahaya." },
  { "en": "Apa itu 'photovoltaic effect'?", "id": "Pembangkitan tegangan akibat cahaya." },
  { "en": "Apa itu 'photoelectric effect'?", "id": "Emisi elektron akibat foton." },
  { "en": "Apa itu 'Seebeck effect'?", "id": "Pembangkitan tegangan akibat perbedaan suhu." },
  { "en": "Prinsip dasar 'thermocouple'?", "id": "Seebeck effect." },
  { "en": "Apa itu 'Peltier effect'?", "id": "Pembangkitan perbedaan suhu akibat arus." },
  { "en": "Aplikasi 'Peltier effect'?", "id": "Pendingin termoelektrik." },
  { "en": "Apa itu 'Thomson effect'?", "id": "Efek termoelektrik lain." },
  { "en": "Apa itu 'piezoresistive effect'?", "id": "Perubahan resistivitas akibat stres mekanis." },
  { "en": "Prinsip dasar 'strain gauge' semikonduktor?", "id": "Piezoresistive effect." },
  { "en": "Apa itu 'integrated optics'?", "id": "Sinonim untuk 'photonic integrated circuit' (PIC)." },
  { "en": "Apa itu 'silicon photonics'?", "id": "Teknologi PIC berbasis silikon." },
  { "en": "Apa itu 'Mach-Zehnder modulator'?", "id": "Modulator optik kecepatan tinggi." },
  { "en": "Apa itu 'ring resonator'?", "id": "Komponen optik untuk filtering atau sensing." },
  { "en": "Apa itu 'vertical-cavity surface-emitting laser' (VCSEL)?", "id": "Jenis laser dioda semikonduktor." },
  { "en": "Singkatan VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Vertical-Cavity Surface-Emitting Laser." },
  { "en": "Keuntungan VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Mudah dites dan dibuat dalam array." },
  { "en": "Aplikasi VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Komunikasi data, sensor 3D (Face ID)." },
  { "en": "Apa itu 'quantum dot'?", "id": "Partikel nano semikonduktor." },
  { "en": "Sifat 'quantum dot' ditentukan oleh?", "id": "Ukurannya." },
  { "en": "Aplikasi 'quantum dot'?", "id": "Layar QLED, pencitraan biomedis." },
  { "en": "Singkatan QLED (Quantum Dot Light Emitting Diode)?", "id": "Quantum Dot Light Emitting Diode." },
  { "en": "Apa itu 'graphene'?", "id": "Lapisan tunggal atom karbon." },
  { "en": "Struktur 'graphene'?", "id": "Kisi heksagonal (sarang lebah)." },
  { "en": "Potensi 'graphene' dalam elektronika?", "id": "Transistor ultra-cepat." },
  { "en": "Apa itu 'carbon nanotube' (CNT)?", "id": "Lembaran graphene yang digulung." },
  { "en": "Singkatan CNT (Carbon Nanotube)?", "id": "Carbon Nanotube." },
  { "en": "Apa itu 'memristor'?", "id": "Elemen sirkuit pasif keempat." },
  { "en": "Properti 'memristor'?", "id": "Resistansinya bergantung pada sejarah arus." },
  { "en": "Potensi aplikasi 'memristor'?", "id": "Memori non-volatile, komputasi neuromorfik." },
  { "en": "Apa itu 'neuromorphic computing'?", "id": "Komputasi yang meniru arsitektur otak." },
  { "en": "Apa itu 'gate-all-around' (GAA) FET?", "id": "Arsitektur transistor penerus FinFET." },
  { "en": "Singkatan GAA (Gate-All-Around)?", "id": "Gate-All-Around." },
  { "en": "Keuntungan GAA (Gate-All-Around) FET?", "id": "Kontrol gerbang yang lebih baik." },
  { "en": "Apa itu 'wafer fabrication'?", "id": "Sinonim untuk proses fabrikasi wafer." },
  { "en": "Apa itu 'front-end-of-line' (FEOL)?", "id": "Tahap awal fabrikasi (pembuatan transistor)." },
  { "en": "Singkatan FEOL (Front-End-of-Line)?", "id": "Front-End-of-Line." },
  { "en": "Apa itu 'back-end-of-line' (BEOL)?", "id": "Tahap akhir fabrikasi (interconnect)." },
  { "en": "Singkatan BEOL (Back-End-of-Line)?", "id": "Back-End-of-Line." },
  { "en": "Apa itu 'Moore's Law'?", "id": "Observasi tentang peningkatan kepadatan transistor." },
  { "en": "Apa itu 'Dennard scaling'?", "id": "Aturan scaling untuk transistor MOSFET." },
  { "en": "Apa itu 'Rent's rule'?", "id": "Hubungan antara jumlah pin dan gerbang." },
  { "en": "Apa itu 'Amdahl's law'?", "id": "Batas peningkatan kecepatan dari paralelisasi." },
  { "en": "Apa itu 'Gantt chart'?", "id": "Diagram untuk penjadwalan proyek." },
  { "en": "Apa itu 'critical path method' (CPM)?", "id": "Metode manajemen proyek." },
  { "en": "Singkatan CPM (Critical Path Method)?", "id": "Critical Path Method." },
  { "en": "Vektor Poynting Adalah Perkalian Silang Dari?", "id": "Medan Listrik (E) Dan Magnet (H)." },
  { "en": "Apa Itu 'Wave Number' (Bilangan Gelombang)?", "id": "Dua Pi Dibagi Panjang Gelombang." },
  { "en": "Simbol 'Wave Number'?", "id": "k." },
  { "en": "Apa Itu 'Group Delay'?", "id": "Turunan Fasa Terhadap Frekuensi Angular." },
  { "en": "Apa Itu 'Vivaldi Antenna'?", "id": "Antena 'Tapered Slot' Broadband." },
  { "en": "Apa Itu 'Log-Periodic Dipole Array' (LPDA)?", "id": "Nama Lengkap Antena Log-Periodic." },
  { "en": "Singkatan LPDA (Log-Periodic Dipole Array)?", "id": "Log-Periodic Dipole Array." },
  { "en": "Apa Itu 'Polarizer'?", "id": "Komponen Untuk Mengubah Atau Memilih Polarisasi." },
  { "en": "Jenis 'Polarizer'?", "id": "Linear Dan Sirkular." },
  { "en": "Apa Itu 'Okumura-Hata Model'?", "id": "Model Propagasi Empiris Untuk Area Urban." },
  { "en": "Apa Itu 'Ray Tracing'?", "id": "Metode Memprediksi Propagasi Dengan Menelusuri Sinar." },
  { "en": "Apa Itu 'Parabolic Equation Model'?", "id": "Model Propagasi Untuk Fenomena 'Ducting'." },
  { "en": "Apa Itu 'Clutter' Dalam Radar?", "id": "Gema Tak Diinginkan Dari Lingkungan." },
  { "en": "Contoh 'Clutter'?", "id": "Hujan, Tanah, Laut." },
  { "en": "Apa Itu 'Doppler Shift'?", "id": "Pergeseran Frekuensi Akibat Kecepatan Relatif." },
  { "en": "Apa Itu 'Susceptibility' (Kerentanan) EMC?", "id": "Tingkat Di Mana Perangkat Terganggu EMI." },
  { "en": "Apa Itu 'Emission' (Emisi) EMC?", "id": "Tingkat Radiasi EMI Yang Dipancarkan Perangkat." },
  { "en": "Dua Jenis Emisi?", "id": "Conducted Dan Radiated." },
  { "en": "Apa Itu 'Conducted Emission'?", "id": "Noise Yang Merambat Melalui Kabel." },
  { "en": "Apa Itu 'Radiated Emission'?", "id": "Noise Yang Merambat Melalui Udara." },
  { "en": "Apa Itu 'TEMPEST'?", "id": "Standar Keamanan Untuk Menekan Emisi." },
  { "en": "Apa Itu 'Antenna Isolation'?", "id": "Ukuran Kebocoran Sinyal Antar Antena." },
  { "en": "Apa Itu 'Effective Isotropic Radiated Power' (EIRP)?", "id": "Daya Efektif Relatif Terhadap Isotropik." },
  { "en": "Apa Itu 'Effective Radiated Power' (ERP)?", "id": "Daya Efektif Relatif Terhadap Dipol." },
  { "en": "Perbedaan EIRP Dan ERP?", "id": "Referensi (Isotropik Vs. Dipol)." },
  { "en": "Apa Itu 'Capture Area' Antena?", "id": "Area Efektif Antena." },
  { "en": "Apa Itu 'Circularly Polarized' (CP) Antenna?", "id": "Antena Dengan Polarisasi Sirkular." },
  { "en": "Singkatan CP (Circularly Polarized)?", "id": "Circularly Polarized." },
  { "en": "Aplikasi CP (Circularly Polarized) Antenna?", "id": "GPS, Komunikasi Satelit." },
  { "en": "Apa Itu 'Slot-Balun'?", "id": "Jenis Balun Yang Terintegrasi." },
  { "en": "Apa Itu 'Ground Rod'?", "id": "Batang Logam Untuk Grounding." },
  { "en": "Apa Itu 'Lightning Arrester'?", "id": "Perangkat Proteksi Dari Sambaran Petir." },
  { "en": "Komponen Utama 'Lightning Arrester'?", "id": "MOV Atau Gas Discharge Tube." },
  { "en": "Singkatan MOV (Metal Oxide Varistor)?", "id": "Metal Oxide Varistor." },
  { "en": "Apa Itu 'Isotropic Source'?", "id": "Sumber Yang Memancar Sama Ke Segala Arah." },
  { "en": "Apa Itu 'Anisotropic Medium'?", "id": "Medium Yang Propertinya Bergantung Arah." },
  { "en": "Apa Itu 'Birefringence'?", "id": "Fenomena Pada Medium Anisotropik." },
  { "en": "Apa Itu 'Magnetron'?", "id": "Sumber Gelombang Mikro Daya Tinggi." },
  { "en": "Aplikasi 'Magnetron'?", "id": "Oven Microwave Dan Radar." },
  { "en": "Apa Itu 'Klystron'?", "id": "Tabung Vakum Penguat Gelombang Mikro." },
  { "en": "Apa Itu 'Traveling-Wave Tube' (TWT)?", "id": "Tabung Vakum Penguat Broadband." },
  { "en": "Singkatan TWT (Traveling-Wave Tube)?", "id": "Traveling-Wave Tube." },
  { "en": "Aplikasi TWT (Traveling-Wave Tube)?", "id": "Transponder Satelit." },
  { "en": "Apa Itu 'Solid-State Power Amplifier' (SSPA)?", "id": "Penguat Daya Berbasis Semikonduktor." },
  { "en": "Singkatan SSPA (Solid-State Power Amplifier)?", "id": "Solid-State Power Amplifier." },
  { "en": "Bahan SSPA (Solid-State Power Amplifier) Daya Tinggi?", "id": "GaN Atau GaAs." },
  { "en": "Singkatan GaN (Gallium Nitride)?", "id": "Gallium Nitride." },
  { "en": "Singkatan GaAs (Gallium Arsenide)?", "id": "Gallium Arsenide." },
  { "en": "Apa Itu 'Wave Polarization'?", "id": "Orientasi Medan Listrik Gelombang." },
  { "en": "Apa Itu 'Cross-Polarization Discrimination' (XPD)?", "id": "Ukuran Isolasi Antara Polarisasi." },
  { "en": "Singkatan XPD (Cross-Polarization Discrimination)?", "id": "Cross-Polarization Discrimination." },
  { "en": "Apa Itu 'Voltage-Controlled Oscillator' (VCO)?", "id": "Osilator Yang Frekuensinya Dikontrol Tegangan." },
  { "en": "Singkatan VCO (Voltage-Controlled Oscillator)?", "id": "Voltage-Controlled Oscillator." },
  { "en": "Apa Itu 'Phase-Locked Loop' (PLL)?", "id": "Sirkuit Untuk Sinkronisasi Fasa." },
  { "en": "Singkatan PLL (Phase-Locked Loop)?", "id": "Phase-Locked Loop." },
  { "en": "Aplikasi PLL (Phase-Locked Loop)?", "id": "Frequency Synthesizer." },
  { "en": "Apa Itu 'Superheterodyne Receiver'?", "id": "Arsitektur Penerima Radio Yang Umum." },
  { "en": "Prinsip 'Superheterodyne'?", "id": "Mengubah Frekuensi RF Ke Frekuensi IF." },
  { "en": "Apa Itu 'Image Frequency'?", "id": "Frekuensi Tak Diinginkan Pada Penerima." },
  { "en": "Apa Itu 'Direct-Conversion Receiver'?", "id": "Arsitektur Penerima Tanpa Frekuensi IF." },
  { "en": "Nama Lain 'Direct-Conversion Receiver'?", "id": "Zero-IF Atau Homodyne." },
  { "en": "Apa Itu 'Low-Noise Amplifier' (LNA)?", "id": "Penguat Pertama Pada Sistem Penerima." },
  { "en": "Singkatan LNA (Low-Noise Amplifier)?", "id": "Low-Noise Amplifier." },
  { "en": "Karakteristik Utama LNA (Low-Noise Amplifier)?", "id": "Noise Figure Sangat Rendah." },
  { "en": "Apa Itu 'Power Amplifier' (PA)?", "id": "Penguat Terakhir Pada Sistem Pemancar." },
  { "en": "Singkatan PA (Power Amplifier)?", "id": "Power Amplifier." },
  { "en": "Karakteristik Utama PA (Power Amplifier)?", "id": "Daya Output Tinggi Dan Efisien." },
  { "en": "Apa Itu 'Linearity' Penguat?", "id": "Kemampuan Menguatkan Tanpa Distorsi." },
  { "en": "Apa Itu '1 dB Compression Point' (P1dB)?", "id": "Ukuran Linearitas Penguat." },
  { "en": "Singkatan P1dB (1 dB compression point)?", "id": "1 dB compression point." },
  { "en": "Apa Itu 'Third-Order Intercept Point' (IP3)?", "id": "Ukuran Lain Dari Linearitas." },
  { "en": "Singkatan IP3 (Third-order intercept point)?", "id": "Third-order intercept point." },
  { "en": "Apa Itu 'Dynamic Range'?", "id": "Rentang Antara Sinyal Terlemah Dan Terkuat." },
  { "en": "Apa Itu 'Spurious-Free Dynamic Range' (SFDR)?", "id": "Rentang Dinamis Bebas Dari Sinyal Palsu." },
  { "en": "Singkatan SFDR (Spurious-Free Dynamic Range)?", "id": "Spurious-Free Dynamic Range." },
  { "en": "Apa Itu 'Noise Figure'?", "id": "Ukuran Noise Yang Ditambahkan Sistem." },
  { "en": "Apa Itu 'Noise Factor'?", "id": "Rasio SNR Input Terhadap SNR Output." },
  { "en": "Hubungan 'Noise Figure' Dan 'Noise Factor'?", "id": "'Noise Figure' Adalah 'Noise Factor' Dalam dB." },
  { "en": "Apa Itu 'Absorption Loss'?", "id": "Kehilangan Daya Akibat Penyerapan." },
  { "en": "Apa Itu 'Diffraction Loss'?", "id": "Kehilangan Daya Akibat Difraksi." },
  { "en": "Apa Itu 'Reflection Loss'?", "id": "Kehilangan Daya Saat Refleksi." },
  { "en": "Apa Itu 'Free Space Loss'?", "id": "Pelemahan Daya Di Ruang Bebas." },
  { "en": "Apa Itu 'Multipath Fading'?", "id": "Fading Akibat Interferensi Multipath." },
  { "en": "Apa Itu 'Shadow Fading'?", "id": "Fading Akibat Halangan Besar." },
  { "en": "Apa Itu 'Rain Fading'?", "id": "Fading Akibat Hujan." },
  { "en": "Apa Itu 'Doppler Fading'?", "id": "Fading Akibat Pergerakan." },
  { "en": "Apa Itu 'Rician Fading'?", "id": "Model Fading Dengan Komponen LOS." },
  { "en": "Apa Itu 'Rayleigh Fading'?", "id": "Model Fading Tanpa Komponen LOS." },
  { "en": "Apa Itu 'Beamforming'?", "id": "Teknik Mengarahkan Beam Antena." },
  { "en": "Apa Itu 'Beam Steering'?", "id": "Proses Mengarahkan Arah Beam." },
  { "en": "Apa Itu 'Null Steering'?", "id": "Proses Mengarahkan Null Pola Radiasi." },
  { "en": "Apa Itu 'Antenna Temperature'?", "id": "Temperatur Ekuivalen Dari Noise Antena." },
  { "en": "Apa Itu 'System Temperature'?", "id": "Temperatur Noise Ekuivalen Sistem Penerima." },
  { "en": "Arus Saturasi MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor) Sebanding Dengan?", "id": "Kuadrat Dari Tegangan Overdrive." },
  { "en": "Kapasitansi Deplesi Berbanding Terbalik Dengan?", "id": "Akar Kuadrat Dari Tegangan Bias." },
  { "en": "Daya Dinamis CMOS (Complementary Metal-Oxide-Semiconductor) Sebanding Dengan?", "id": "Frekuensi Clock Dan Kuadrat Tegangan." },
  { "en": "Hukum Moore Memprediksi Peningkatan Eksponensial Dari?", "id": "Kepadatan Transistor." },
  { "en": "Apa Itu 'Current Conveyor'?", "id": "Blok Bangunan Sirkuit Analog Fleksibel." },
  { "en": "Apa Itu 'Gyrator'?", "id": "Sirkuit Yang Mensimulasikan Sebuah Induktor." },
  { "en": "Komponen Untuk Membuat 'Gyrator'?", "id": "Op-amp, Kapasitor, Dan Resistor." },
  { "en": "Apa Itu 'Negative Impedance Converter' (NIC)?", "id": "Sirkuit Dengan Impedansi Input Negatif." },
  { "en": "Singkatan NIC (Negative Impedance Converter)?", "id": "Negative Impedance Converter." },
  { "en": "Apa Itu 'MicroLED'?", "id": "Teknologi Layar Menggunakan LED Skala Mikro." },
  { "en": "Keuntungan 'MicroLED' Dibanding OLED?", "id": "Kecerahan Lebih Tinggi, Tidak Burn-in." },
  { "en": "Apa Itu 'Well Proximity Effect'?", "id": "Variasi Karakteristik Transistor Dekat Tepi 'Well'." },
  { "en": "Apa Itu 'Shallow Trench Isolation' (STI)?", "id": "Metode Isolasi Antar Transistor Modern." },
  { "en": "Singkatan STI (Shallow Trench Isolation)?", "id": "Shallow Trench Isolation." },
  { "en": "Pendahulu STI (Shallow Trench Isolation)?", "id": "LOCOS." },
  { "en": "Singkatan LOCOS (Local Oxidation of Silicon)?", "id": "Local Oxidation of Silicon." },
  { "en": "Apa Itu 'Failure Analysis' (FA)?", "id": "Proses Investigasi Penyebab Kegagalan Chip." },
  { "en": "Singkatan FA (Failure Analysis)?", "id": "Failure Analysis." },
  { "en": "Teknik FA (Failure Analysis) Yang Umum Digunakan?", "id": "SEM, FIB, TEM, Decapsulation." },
  { "en": "Apa Itu 'Time to Market' (TTM)?", "id": "Waktu Dari Konsep Hingga Penjualan Produk." },
  { "en": "Singkatan TTM (Time to Market)?", "id": "Time to Market." },
  { "en": "Apa Itu 'Non-Recurring Engineering' (NRE) Cost?", "id": "Biaya Desain Awal Satu Kali." },
  { "en": "Singkatan NRE (Non-Recurring Engineering)?", "id": "Non-Recurring Engineering." },
  { "en": "Biaya NRE (Non-Recurring Engineering) Tinggi Untuk?", "id": "Desain ASIC." },
  { "en": "Apa Itu 'Semiconductor Industry Association' (SIA)?", "id": "Asosiasi Industri Semikonduktor." },
  { "en": "Singkatan SIA (Semiconductor Industry Association)?", "id": "Semiconductor Industry Association." },
  { "en": "Apa Itu 'International Technology Roadmap for Semiconductors' (ITRS)?", "id": "Peta Jalan Teknologi Semikonduktor Historis." },
  { "en": "Singkatan ITRS (International Technology Roadmap for Semiconductors)?", "id": "International Technology Roadmap for Semiconductors." },
  { "en": "Apa Itu 'Gilbert Cell'?", "id": "Topologi Sirkuit Untuk Mixer." },
  { "en": "Apa Itu 'Cascode'?", "id": "Topologi Untuk Meningkatkan Gain Dan Bandwidth." },
  { "en": "Apa Itu 'Darlington Pair'?", "id": "Topologi Untuk Penguatan Arus Super Tinggi." },
  { "en": "Apa Itu 'Push-Pull'?", "id": "Topologi Output Amplifier Class B/AB." },
  { "en": "Apa Itu 'Long-Tailed Pair'?", "id": "Inti Dari Penguat Diferensial." },
  { "en": "Apa Itu 'Constant-gm Biasing'?", "id": "Sirkuit Bias Yang Menjaga Transkonduktansi." },
  { "en": "Apa Itu 'Current Source'?", "id": "Sirkuit Yang Menyediakan Arus Konstan." },
  { "en": "Apa Itu 'Current Sink'?", "id": "Sirkuit Yang Menyerap Arus Konstan." },
  { "en": "Apa Itu 'Level Shifter'?", "id": "Mengubah Level Tegangan Logika." },
  { "en": "Apa Itu 'Bootstrap' Circuit?", "id": "Sirkuit Yang Menaikkan Tegangannya Sendiri." },
  { "en": "Apa Itu 'Charge Sharing'?", "id": "Masalah Pada 'Dynamic Logic'." },
  { "en": "Apa Itu 'Keeper' Transistor?", "id": "Transistor Lemah Untuk Menjaga State." },
  { "en": "Aplikasi 'Keeper' Transistor?", "id": "Logika Dinamik Dan Sel SRAM." },
  { "en": "Apa Itu 'Write Driver'?", "id": "Sirkuit Untuk Menulis Data Ke Memori." },
  { "en": "Apa Itu 'Column Decoder'?", "id": "Memilih Kolom Pada Array Memori." },
  { "en": "Apa Itu 'Row Decoder'?", "id": "Memilih Baris Pada Array Memori." },
  { "en": "Apa Itu 'Memory Redundancy'?", "id": "Baris/Kolom Cadangan Untuk Perbaikan Yield." },
  { "en": "Apa Itu 'Direct Memory Access'?", "id": "Sinonim Untuk DMA." },
  { "en": "Apa Itu 'Interrupt'?", "id": "Sinonim Untuk Interrupt." },
  { "en": "Apa Itu 'Polling'?", "id": "Sinonim Untuk Polling." },
  { "en": "Apa Itu 'Watchdog Timer'?", "id": "Sinonim Untuk WDT." },
  { "en": "Apa Itu 'Brown-Out Detection'?", "id": "Sinonim Untuk BOD." },
  { "en": "Apa Itu 'Instruction Set Architecture'?", "id": "Sinonim Untuk ISA." },
  { "en": "Apa Itu 'RISC (Reduced Instruction Set Computer)'?", "id": "Sinonim Untuk RISC." },
  { "en": "Apa Itu 'CISC (Complex Instruction Set Computer)'?", "id": "Sinonim Untuk CISC." },
  { "en": "Contoh Arsitektur RISC?", "id": "ARM, MIPS, RISC-V." },
  { "en": "Contoh Arsitektur CISC?", "id": "Intel x86." },
  { "en": "Apa Itu 'Microcode'?", "id": "Layer Terjemahan Instruksi Di CPU CISC." },
  { "en": "Apa Itu 'Firmware'?", "id": "Software Permanen Di Memori Non-Volatile." },
  { "en": "Contoh 'Firmware'?", "id": "BIOS Atau UEFI Komputer." },
  { "en": "Singkatan BIOS (Basic Input/Output System)?", "id": "Basic Input/Output System." },
  { "en": "Singkatan UEFI (Unified Extensible Firmware Interface)?", "id": "Unified Extensible Firmware Interface." },
  { "en": "Apa Itu 'Volatile Memory'?", "id": "Memori Yang Butuh Daya Untuk Simpan Data." },
  { "en": "Apa Itu 'Non-Volatile Memory' (NVM)?", "id": "Memori Yang Simpan Data Tanpa Daya." },
  { "en": "Singkatan NVM (Non-Volatile Memory)?", "id": "Non-Volatile Memory." },
  { "en": "Apa Itu 'Koomey's Law'?", "id": "Observasi Efisiensi Energi Komputasi." },
  { "en": "Apa Itu 'Reliability'?", "id": "Sinonim Untuk Keandalan." },
  { "en": "Apa Itu 'Availability'?", "id": "Sinonim Untuk Ketersediaan." },
  { "en": "Apa Itu 'Maintainability'?", "id": "Sinonim Untuk Maintainability." },
  { "en": "Apa Itu 'Safety'?", "id": "Aspek Keamanan Fungsional." },
  { "en": "Apa Itu 'Security'?", "id": "Aspek Keamanan Dari Serangan." },
  { "en": "Perbedaan 'Safety' Dan 'Security'?", "id": "Proteksi Dari Kegagalan Vs. Serangan." },
  { "en": "Apa Itu 'Fault'?", "id": "Penyebab Fisik Dari Sebuah Error." },
  { "en": "Apa Itu 'Error'?", "id": "State Sistem Yang Salah." },
  { "en": "Apa Itu 'Failure'?", "id": "Deviasi Perilaku Sistem Dari Spesifikasi." },
  { "en": "Apa Itu 'Fault Tolerance'?", "id": "Kemampuan Sistem Beroperasi Meski Ada 'Fault'." },
  { "en": "Metode 'Fault Tolerance'?", "id": "Redundansi (Hardware, Software, Waktu)." },
  { "en": "Apa Itu 'Hardware Redundancy'?", "id": "Menggunakan Komponen Hardware Cadangan." },
  { "en": "Contoh 'Hardware Redundancy'?", "id": "Triple-Modular Redundancy (TMR)." },
  { "en": "Singkatan TMR (Triple-Modular Redundancy)?", "id": "Triple-Modular Redundancy." },
  { "en": "Apa Itu 'Software Redundancy'?", "id": "Menggunakan Beberapa Versi Software." },
  { "en": "Apa Itu 'Information Redundancy'?", "id": "Menggunakan Kode Koreksi Error (ECC)." },
  { "en": "Apa Itu 'Time Redundancy'?", "id": "Mengulang Operasi Atau Transmisi." },
  { "en": "Apa Itu 'FMEA (Failure Mode and Effects Analysis)'?", "id": "Sinonim Untuk FMEA." },
  { "en": "Apa Itu 'FTA (Fault Tree Analysis)'?", "id": "Analisis Penyebab Kegagalan Top-Down." },
  { "en": "Singkatan FTA (Fault Tree Analysis)?", "id": "Fault Tree Analysis." },
  { "en": "Apa Itu 'Hazard Analysis'?", "id": "Analisis Untuk Mengidentifikasi Bahaya." },
  { "en": "Apa Itu 'Risk Assessment'?", "id": "Proses Menilai Risiko." },
  { "en": "Risiko Adalah Kombinasi Dari?", "id": "Probabilitas Dan Konsekuensi Kegagalan." },
  { "en": "Apa Itu 'Safety Integrity Level' (SIL)?", "id": "Level Keamanan Fungsional." },
  { "en": "Singkatan SIL (Safety Integrity Level)?", "id": "Safety Integrity Level." },
  { "en": "Level SIL (Safety Integrity Level) Tertinggi?", "id": "SIL 4 (Paling Kritis)." },
  { "en": "Standar 'Automotive Safety'?", "id": "ISO 26262." },
  { "en": "Standar 'Avionics Safety'?", "id": "DO-178C, DO-254." },
  { "en": "Apa Itu 'Gain Transfer Method'?", "id": "Metode Pengukuran Gain Antena." },
  { "en": "Apa Itu 'Three-Antenna Method'?", "id": "Metode Pengukuran Gain Absolut." },
  { "en": "Apa Itu 'Gain Compression'?", "id": "Penurunan Gain Pada Daya Input Tinggi." },
  { "en": "Titik 1dB Kompresi (P1dB) Adalah?", "id": "Daya Input Saat Gain Turun 1 dB." },
  { "en": "Apa Itu 'Dynamic Range'?", "id": "Rentang Antara Sinyal Terlemah Dan Terkuat." },
  { "en": "Apa Itu 'Spurious-Free Dynamic Range'?", "id": "Rentang Dinamis Bebas Dari Sinyal Palsu." },
  { "en": "Apa Itu 'Intermodulation Products'?", "id": "Produk Distorsi Non-Linear." },
  { "en": "Contoh 'Intermodulation Products'?", "id": "IMD3, IMD5." },
  { "en": "Apa Itu 'Noise Floor'?", "id": "Level Noise Dasar Dari Sistem." },
  { "en": "SNR (Signal-to-Noise Ratio) Didefinisikan Sebagai?", "id": "Rasio Daya Sinyal Terhadap Daya Noise." },
  { "en": "Apa Itu 'Carrier-to-Noise Ratio' (C/N)?", "id": "Rasio Daya Carrier Terhadap Daya Noise." },
  { "en": "Singkatan C/N (Carrier-to-Noise Ratio)?", "id": "Carrier-to-Noise Ratio." },
  { "en": "Apa Itu 'Noise Temperature'?", "id": "Representasi Noise Dalam Satuan Temperatur." },
  { "en": "Hubungan Antara 'Noise Figure' (NF) Dan 'Noise Temperature' (Te)?", "id": "NF = 1 + Te/T0." },
  { "en": "Nilai T0 (Temperatur Referensi)?", "id": "290 Kelvin." },
  { "en": "Apa Itu 'Friis Formula'?", "id": "Formula Untuk 'Noise Figure' Kaskade." },
  { "en": "Noise Figure Kaskade Ditentukan Oleh?", "id": "Stage Pertama." },
  { "en": "Apa Itu 'Boresight'?", "id": "Sumbu Referensi Mekanis Antena." },
  { "en": "Apa Itu 'Radiation Center'?", "id": "Titik Efektif Sumber Radiasi." },
  { "en": "Apa Itu 'Phase Center'?", "id": "Titik Efektif Sumber Fasa." },
  { "en": "Phase Center Penting Untuk Antena?", "id": "GPS Dan 'Feed Horn'." },
  { "en": "Hubungan Directivity Dan Beam Area?", "id": "Berbanding Terbalik." },
  { "en": "Antena Dengan Directivity Tinggi Memiliki Beam Area?", "id": "Sangat Kecil." },
  { "en": "Apa Itu 'Ohmic Loss' Pada Antena?", "id": "Kehilangan Daya Akibat Resistansi Konduktor." },
  { "en": "Apa Itu 'Dielectric Loss' Pada Antena?", "id": "Kehilangan Daya Pada Material Dielektrik." },
  { "en": "Efisiensi Antena Adalah 1 Dikurangi?", "id": "Semua Rugi-Rugi (Losses)." },
  { "en": "Apa Itu 'Loaded Q'?", "id": "Faktor Q Sirkuit Dengan Beban." },
  { "en": "Apa Itu 'Unloaded Q'?", "id": "Faktor Q Sirkuit Tanpa Beban." },
  { "en": "Apa Itu 'External Q'?", "id": "Faktor Q Yang Berhubungan Dengan Coupling." },
  { "en": "Apa Itu 'Critical Coupling'?", "id": "Coupling Untuk Transfer Daya Maksimum." },
  { "en": "Apa Itu 'Overcoupling'?", "id": "Coupling Yang Lebih Kuat Dari 'Critical'." },
  { "en": "Apa Itu 'Undercoupling'?", "id": "Coupling Yang Lebih Lemah Dari 'Critical'." },
  { "en": "Apa Itu 'Dominant Mode'?", "id": "Mode Dengan Frekuensi Cut-Off Terendah." },
  { "en": "Apa Itu 'Evanescent Mode'?", "id": "Mode Di Bawah Frekuensi Cut-Off." },
  { "en": "Sifat 'Evanescent Mode'?", "id": "Meluruh Secara Eksponensial, Tidak Merambat." },
  { "en": "Apa Itu 'Propagation Constant'?", "id": "Konstanta Propagasi Gelombang." },
  { "en": "Bagian Real 'Propagation Constant'?", "id": "Konstanta Atenuasi (Alpha)." },
  { "en": "Bagian Imajiner 'Propagation Constant'?", "id": "Konstanta Fasa (Beta)." },
  { "en": "Rumus 'Phase Velocity'?", "id": "Omega Dibagi Beta." },
  { "en": "Apa Itu 'Dispersion'?", "id": "Fenomena Di Mana 'Phase Velocity' Bergantung Frekuensi." },
  { "en": "Apa Itu 'Normal Dispersion'?", "id": "Kecepatan Turun Dengan Kenaikan Frekuensi." },
  { "en": "Apa Itu 'Anomalous Dispersion'?", "id": "Kecepatan Naik Dengan Kenaikan Frekuensi." },
  { "en": "Penyebab 'Multipath' Di Area Urban?", "id": "Pantulan Dari Gedung-Gedung." },
  { "en": "Tujuan Utama 'Diversity'?", "id": "Mengurangi Efek 'Fading'." },
  { "en": "Jenis 'Diversity' Yang Paling Umum?", "id": "Space Diversity (Menggunakan Beberapa Antena)." },
  { "en": "Apa Itu 'Polarimetric Radar'?", "id": "Radar Yang Menggunakan Polarisasi Berbeda." },
  { "en": "Aplikasi 'Polarimetric Radar'?", "id": "Klasifikasi Target, Meteorologi." },
  { "en": "Apa Itu 'Bistatic Radar'?", "id": "Radar Dengan Pemancar Dan Penerima Terpisah." },
  { "en": "Apa Itu 'Monostatic Radar'?", "id": "Radar Dengan Pemancar Dan Penerima Di Lokasi Sama." },
  { "en": "Apa Itu 'Passive Radar'?", "id": "Radar Yang Tidak Memiliki Pemancar Sendiri." },
  { "en": "Sumber Sinyal 'Passive Radar'?", "id": "Siaran TV, Radio FM, Sinyal Seluler." },
  { "en": "Apa Itu 'Noise Radar'?", "id": "Radar Yang Menggunakan Sinyal Acak." },
  { "en": "Apa Itu 'Ground-Penetrating Radar' (GPR)?", "id": "Radar Untuk Melihat Objek Di Bawah Tanah." },
  { "en": "Singkatan GPR (Ground-Penetrating Radar)?", "id": "Ground-Penetrating Radar." },
  { "en": "Aplikasi GPR (Ground-Penetrating Radar)?", "id": "Arkeologi, Deteksi Utilitas." },
  { "en": "Apa Itu 'Wave Polarization'?", "id": "Orientasi Medan Listrik Gelombang." },
  { "en": "Apa Itu 'Cross-Polarization Discrimination' (XPD)?", "id": "Ukuran Isolasi Antara Polarisasi." },
  { "en": "Singkatan XPD (Cross-Polarization Discrimination)?", "id": "Cross-Polarization Discrimination." },
  { "en": "Apa Itu 'Superheterodyne Receiver'?", "id": "Arsitektur Penerima Radio Yang Umum." },
  { "en": "Prinsip 'Superheterodyne'?", "id": "Mengubah Frekuensi RF Ke Frekuensi IF." },
  { "en": "Apa Itu 'Direct-Conversion Receiver'?", "id": "Arsitektur Penerima Tanpa Frekuensi IF." },
  { "en": "Nama Lain 'Direct-Conversion Receiver'?", "id": "Zero-IF Atau Homodyne." },
  { "en": "Apa Itu 'Linearity' Penguat?", "id": "Kemampuan Menguatkan Tanpa Distorsi." },
  { "en": "Apa Itu '1 dB Compression Point' (P1dB)?", "id": "Ukuran Linearitas Penguat." },
  { "en": "Apa Itu 'Third-Order Intercept Point' (IP3)?", "id": "Ukuran Lain Dari Linearitas." },
  { "en": "Apa Itu 'Absorption Loss'?", "id": "Kehilangan Daya Akibat Penyerapan." },
  { "en": "Apa Itu 'Diffraction Loss'?", "id": "Kehilangan Daya Akibat Difraksi." },
  { "en": "Apa Itu 'Reflection Loss'?", "id": "Kehilangan Daya Saat Refleksi." },
  { "en": "Apa Itu 'Free Space Loss'?", "id": "Pelemahan Daya Di Ruang Bebas." },
  { "en": "Apa Itu 'Multipath Fading'?", "id": "Fading Akibat Interferensi Multipath." },
  { "en": "Apa Itu 'Shadow Fading'?", "id": "Fading Akibat Halangan Besar." },
  { "en": "Apa Itu 'Rain Fading'?", "id": "Fading Akibat Hujan." },
  { "en": "Apa Itu 'Doppler Fading'?", "id": "Fading Akibat Pergerakan." },
  { "en": "Apa Itu 'Rician Fading'?", "id": "Model Fading Dengan Komponen LOS." },
  { "en": "Apa Itu 'Rayleigh Fading'?", "id": "Model Fading Tanpa Komponen LOS." },
  { "en": "Apa Itu 'Vector Potential'?", "id": "Konsep Matematis Dalam Elektromagnetisme." },
  { "en": "Apa Itu 'Boundary Conditions'?", "id": "Aturan Medan Di Perbatasan Medium." },
  { "en": "Apa Itu 'Green's Function'?", "id": "Metode Matematis Untuk Solusi." },
  { "en": "Apa Itu 'Method Of Images'?", "id": "Teori Untuk Menjelaskan Efek Ground Plane." },
  { "en": "Apa Itu 'Numerical Dispersion'?", "id": "Error Pada Simulasi FDTD." },
  { "en": "Apa Itu 'Perfectly Matched Layer' (PML)?", "id": "Batas Absorpsi Pada Simulasi EM." },
  { "en": "Singkatan PML (Perfectly Matched Layer)?", "id": "Perfectly Matched Layer." },
  { "en": "Apa Itu 'Radiation Hazard' (RADHAZ)?", "id": "Bahaya Radiasi Elektromagnetik." },
  { "en": "Singkatan RADHAZ (Radiation Hazard)?", "id": "Radiation Hazard." },
  { "en": "Apa Itu 'Element Factor'?", "id": "Pola Radiasi Satu Elemen Array." },
  { "en": "Apa Itu 'Array Factor'?", "id": "Pola Radiasi Akibat Susunan Array." },
  { "en": "Pola Radiasi Total Array Adalah?", "id": "Perkalian 'Element' Dan 'Array Factor'." },
  { "en": "Apa Itu 'Mutual Coupling'?", "id": "Interaksi Antar Elemen Dalam Array." },
  { "en": "Apa Itu 'Scattering Parameters' (S-Parameters)?", "id": "Parameter Untuk Menganalisis Jaringan RF." },
  { "en": "S11 Pada S-Parameters Adalah?", "id": "Koefisien Pantulan Input." },
  { "en": "S21 Pada S-Parameters Adalah?", "id": "Gain Transmisi Maju." },
  { "en": "Apa Itu 'Vector Voltmeter'?", "id": "Mengukur Magnitudo Dan Fasa Tegangan." },
  { "en": "Apa Itu 'Power Meter'?", "id": "Instrumen Untuk Mengukur Daya RF." },
  { "en": "Sensor Pada 'Power Meter'?", "id": "Thermocouple, Thermistor, Atau Dioda." },
  { "en": "Apa Itu 'Noise Source'?", "id": "Sumber Noise Terkalibrasi." },
  { "en": "Aplikasi 'Noise Source'?", "id": "Pengukuran 'Noise Figure'." },
  { "en": "Apa Perbedaan Utama BJT Dan FET?", "id": "Kontrol Arus Vs. Kontrol Tegangan." },
  { "en": "Mengapa CMOS (Complementary Metal-Oxide-Semiconductor) Lebih Dominan Dari Logika NMOS?", "id": "Konsumsi Daya Statis Jauh Lebih Rendah." },
  { "en": "Tujuan Utama 'Decoupling Capacitor'?", "id": "Menyediakan Arus Transien Frekuensi Tinggi." },
  { "en": "Apa Itu 'Process Corner'?", "id": "Variasi Ekstrem Parameter Proses Fabrikasi." },
  { "en": "Contoh 'Process Corner'?", "id": "Fast-Fast, Slow-Slow, Typical." },
  { "en": "Apa Itu 'Yield'?", "id": "Persentase Chip Fungsional Per Wafer." },
  { "en": "Penyebab Utama Rendahnya 'Yield'?", "id": "Cacat (Defect) Selama Fabrikasi." },
  { "en": "Apa Itu 'Hot-Plug'?", "id": "Menghubungkan Perangkat Tanpa Mematikan Daya." },
  { "en": "Apa Itu 'Latch-Up'?", "id": "Korsleting Parasitik Pada Sirkuit CMOS." },
  { "en": "Pemicu 'Latch-Up'?", "id": "Tegangan Berlebih Atau Radiasi." },
  { "en": "Pencegahan 'Latch-Up'?", "id": "Menggunakan 'Guard Ring'." },
  { "en": "Apa Itu 'Noise Margin'?", "id": "Toleransi Gerbang Logika Terhadap Noise." },
  { "en": "Apa Itu 'Fan-In'?", "id": "Jumlah Input Ke Sebuah Gerbang Logika." },
  { "en": "Apa Itu 'Fan-Out'?", "id": "Jumlah Input Yang Bisa Dikemudikan Output." },
  { "en": "Apa Itu 'Buffer'?", "id": "Gerbang Logika Untuk Meningkatkan Kemampuan Drive." },
  { "en": "Fungsi Logika 'Buffer'?", "id": "Output Sama Dengan Input." },
  { "en": "Apa Itu 'Transmission Gate'?", "id": "Saklar Analog Dua Arah CMOS." },
  { "en": "Apa Itu 'Pass-Transistor Logic'?", "id": "Gaya Desain Logika Menggunakan Pass Transistor." },
  { "en": "Apa Itu 'Dynamic Power Consumption'?", "id": "Konsumsi Daya Saat Sirkuit Beralih (Switching)." },
  { "en": "Apa Itu 'Static Power Consumption'?", "id": "Konsumsi Daya Akibat Arus Bocor." },
  { "en": "Apa Itu 'Leakage Current'?", "id": "Arus Yang Mengalir Saat Transistor Off." },
  { "en": "Apa Itu 'Subthreshold Leakage'?", "id": "Jenis Arus Bocor Utama." },
  { "en": "Apa Itu 'Gate Leakage'?", "id": "Arus Bocor Melalui Oksida Gerbang." },
  { "en": "Solusi Untuk 'Gate Leakage'?", "id": "Material Dielektrik 'High-k'." },
  { "en": "Apa Itu 'High-k Dielectric'?", "id": "Isolator Dengan Konstanta Dielektrik Tinggi." },
  { "en": "Apa Itu 'Metal Gate'?", "id": "Mengganti Gerbang Polisilikon Dengan Logam." },
  { "en": "Apa Itu 'Strained Silicon'?", "id": "Teknik Meregangkan Kisi Silikon." },
  { "en": "Tujuan 'Strained Silicon'?", "id": "Meningkatkan Mobilitas Pembawa Muatan." },
  { "en": "Apa Itu 'Silicon On Insulator' (SOI)?", "id": "Teknologi Wafer Dengan Lapisan Isolator." },
  { "en": "Singkatan SOI (Silicon On Insulator)?", "id": "Silicon On Insulator." },
  { "en": "Apa Itu 'FinFET'?", "id": "Arsitektur Transistor Tiga Dimensi." },
  { "en": "'Fin' Pada 'FinFET' Merujuk Pada?", "id": "Kanal Yang Berbentuk Seperti Sirip." },
  { "en": "Penerus Teknologi 'FinFET'?", "id": "GAA (Gate-All-Around)." },
  { "en": "Apa Itu 'Moore's Law Is Dead'?", "id": "Pendapat Bahwa Hukum Moore Melambat." },
  { "en": "Apa Itu 'More Than Moore'?", "id": "Integrasi Fungsi Non-Digital (Sensor, RF)." },
  { "en": "Apa Itu 'More Moore'?", "id": "Melanjutkan Pengecilan Skala Transistor." },
  { "en": "Apa Itu 'System-in-Package' (SiP)?", "id": "Beberapa Die Dalam Satu Kemasan." },
  { "en": "Singkatan SiP (System in Package)?", "id": "System in Package." },
  { "en": "Apa Itu 'Chiplet'?", "id": "Die Modular Kecil." },
  { "en": "Desain Berbasis 'Chiplet' Menggunakan?", "id": "Integrasi Heterogen." },
  { "en": "Apa Itu '3D IC'?", "id": "Menumpuk Beberapa Die Secara Vertikal." },
  { "en": "Koneksi Vertikal Pada '3D IC'?", "id": "TSV (Through-Silicon Via)." },
  { "en": "Singkatan TSV (Through-Silicon Via)?", "id": "Through-Silicon Via." },
  { "en": "Apa Itu 'Wafer-Level Packaging' (WLP)?", "id": "Packaging Dilakukan Di Tingkat Wafer." },
  { "en": "Singkatan WLP (Wafer-Level Packaging)?", "id": "Wafer-Level Packaging." },
  { "en": "Apa Itu 'Fan-Out WLP'?", "id": "Varian WLP Untuk Pin Lebih Banyak." },
  { "en": "Apa Itu 'System-Level Test' (SLT)?", "id": "Pengetesan Chip Di Lingkungan Sistem Nyata." },
  { "en": "Singkatan SLT (System-Level Test)?", "id": "System-Level Test." },
  { "en": "Apa Itu 'Semiconductor Device'?", "id": "Komponen Yang Menggunakan Bahan Semikonduktor." },
  { "en": "Apa Itu 'Solid-State Device'?", "id": "Perangkat Tanpa Bagian Bergerak." },
  { "en": "Apa Itu 'Electron Mobility'?", "id": "Ukuran Kemudahan Elektron Bergerak." },
  { "en": "Apa Itu 'Hole Mobility'?", "id": "Ukuran Kemudahan Hole Bergerak." },
  { "en": "Mana Yang Lebih Tinggi, Mobilitas Elektron Atau Hole?", "id": "Mobilitas Elektron." },
  { "en": "Apa Itu 'Recombination'?", "id": "Elektron Dan Hole Saling Meniadakan." },
  { "en": "Apa Itu 'Generation'?", "id": "Pembangkitan Pasangan Elektron-Hole." },
  { "en": "Apa Itu 'Drift Current'?", "id": "Arus Akibat Medan Listrik." },
  { "en": "Apa Itu 'Diffusion Current'?", "id": "Arus Akibat Gradien Konsentrasi." },
  { "en": "Persamaan Yang Menjelaskan Arus Dioda?", "id": "Persamaan Dioda Shockley." },
  { "en": "Apa Itu 'Forward Voltage Drop'?", "id": "Jatuh Tegangan Pada Dioda Bias Maju." },
  { "en": "Nilai 'Forward Voltage Drop' Dioda Silikon?", "id": "Sekitar 0.7 Volt." },
  { "en": "Apa Itu 'Reverse Recovery Time'?", "id": "Waktu Dioda Pulih Dari Kondisi On." },
  { "en": "Apa Itu 'Junction Temperature'?", "id": "Suhu Pada Sambungan P-N." },
  { "en": "Apa Itu 'Thermal Resistance'?", "id": "Ukuran Kesulitan Panas Mengalir." },
  { "en": "Apa Itu 'Datasheet'?", "id": "Dokumen Spesifikasi Teknis Komponen." },
  { "en": "Apa Itu 'Absolute Maximum Ratings'?", "id": "Batas Kondisi Yang Tidak Boleh Dilampaui." },
  { "en": "Apa Itu 'Recommended Operating Conditions'?", "id": "Kondisi Operasi Yang Direkomendasikan." },
  { "en": "Apa Itu 'Derating Curve'?", "id": "Grafik Penurunan Rating Terhadap Suhu." },
  { "en": "Apa Itu 'SPICE Model'?", "id": "Model Komponen Untuk Simulasi SPICE." },
  { "en": "Apa Itu 'Netlist'?", "id": "Deskripsi Konektivitas Sirkuit." },
  { "en": "Apa Itu 'Schematic'?", "id": "Diagram Sirkuit." },
  { "en": "Apa Itu 'Layout'?", "id": "Desain Fisik Sirkuit." },
  { "en": "Apa Itu 'Photomask'?", "id": "Pola Sirkuit Untuk Fotolitografi." },
  { "en": "Apa Itu 'Reticle'?", "id": "Sinonim Untuk 'Photomask'." },
  { "en": "Apa Itu 'Wafer'?", "id": "Kepingan Silikon Tipis." },
  { "en": "Apa Itu 'Die'?", "id": "Satu Chip Individu Di Atas Wafer." },
  { "en": "Apa Itu 'Dicing'?", "id": "Proses Memotong Wafer Menjadi Die." },
  { "en": "Apa Itu 'Packaging'?", "id": "Proses Mengemas Die." },
  { "en": "Apa Itu 'Wire Bonding'?", "id": "Menghubungkan Die Ke Pin Kemasan." },
  { "en": "Apa Itu 'Flip-Chip'?", "id": "Metode Pemasangan Die Terbalik." },
  { "en": "Apa Itu 'Underfill'?", "id": "Material Pengisi Celah 'Flip-Chip'." },
  { "en": "Apa Itu 'Substrate'?", "id": "Papan Interposer Dalam Kemasan." },
  { "en": "Apa Itu 'Lead Frame'?", "id": "Kerangka Logam Internal Kemasan." },
  { "en": "Apa Itu 'Heat Spreader'?", "id": "Komponen Untuk Menyebarkan Panas." },
  { "en": "Apa Itu 'Heat Sink'?", "id": "Komponen Eksternal Untuk Mendinginkan." },
  { "en": "Apa Itu 'Printed Circuit Board' (PCB)?", "id": "Papan Sirkuit Tercetak." },
  { "en": "Singkatan PCB (Printed Circuit Board)?", "id": "Printed Circuit Board." },
  { "en": "Apa Itu 'Surface-Mount Device' (SMD)?", "id": "Komponen Yang Dipasang Di Permukaan." },
  { "en": "Singkatan SMD (Surface-Mount Device)?", "id": "Surface-Mount Device." },
  { "en": "Apa Itu 'Through-Hole Component'?", "id": "Komponen Dengan Kaki Yang Menembus PCB." },
  { "en": "Apa Itu 'Reflow Soldering'?", "id": "Proses Solder Untuk Komponen SMD." },
  { "en": "Apa Itu 'Wave Soldering'?", "id": "Proses Solder Untuk Komponen 'Through-Hole'." },
  { "en": "Apa Itu 'Solder Paste'?", "id": "Pasta Solder Untuk Reflow." },
  { "en": "Apa Itu 'Flux'?", "id": "Bahan Kimia Untuk Membantu Penyolderan." },
  { "en": "Apa Itu 'Desoldering'?", "id": "Proses Melepas Komponen Yang Tersolder." },
  { "en": "Apa Itu 'Rework'?", "id": "Proses Perbaikan Pada PCB." }


        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
