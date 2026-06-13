<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PDAM ALOR - Sistem Billing Proteksi Finansial & KTP</title>
    <style>
        /* --- RESET & RESPONSIVE LAYOUT --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background: #f0f4f8;
            min-height: 100vh;
            color: #1e293b;
            padding-bottom: 30px;
        }
        
        /* --- NAVBAR RESPONSIVE --- */
        header {
            background-color: #0284c7;
            color: white;
            padding: 1rem 5%;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        header h1 { font-size: 1.3rem; font-weight: bold; }
        header nav {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
        }
        header nav a {
            color: white;
            text-decoration: none;
            font-size: 0.85rem;
            font-weight: 500;
            padding: 6px 12px;
            background-color: rgba(255, 255, 255, 0.15);
            border-radius: 20px;
        }
        header nav a:hover { background-color: rgba(255, 255, 255, 0.3); }

        @media (min-width: 600px) {
            header { flex-direction: row; justify-content: space-between; }
            header h1 { font-size: 1.5rem; }
            header nav a { font-size: 0.9rem; }
        }

        /* --- STYLING CONTAINER & CARD --- */
        .container {
            width: 100%;
            max-width: 650px;
            margin: 20px auto;
            padding: 0 12px;
        }
        .card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            display: none;
        }
        .active { display: block; animation: fadeIn 0.2s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        h2 { color: #0369a1; margin-bottom: 5px; text-align: center; font-size: 1.4rem; }
        .subtitle { font-size: 0.85rem; color: #64748b; text-align: center; margin-bottom: 20px; }
        h3 { color: #0f172a; margin: 20px 0 8px 0; font-size: 1.1rem; border-left: 4px solid #0284c7; padding-left: 8px; }

        /* --- COMPONENTS & FORM --- */
        .form-group { margin-bottom: 14px; }
        label { display: block; margin-bottom: 4px; font-weight: 600; font-size: 0.85rem; color: #334155; }
        input, select, textarea {
            width: 100%; padding: 12px; border: 1px solid #cbd5e1; border-radius: 6px; font-size: 0.95rem; background-color: #f8fafc;
        }
        input:focus, select:focus, textarea:focus { outline: 2px solid #38bdf8; background-color: #fff; }
        
        .btn {
            background-color: #0284c7; color: white; padding: 12px; border: none; border-radius: 6px;
            cursor: pointer; font-size: 0.95rem; font-weight: 600; width: 100%; text-align: center; display: inline-block;
        }
        .btn:hover { background-color: #0369a1; }
        .btn-success { background-color: #16a34a; }
        .btn-danger { background-color: #dc2626; }
        .btn-warning { background-color: #f97316; }

        /* --- DISPLAY BILLING (INFO BOX) --- */
        .info-box {
            background-color: #f8fafc; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px; margin-top: 10px;
        }
        .info-row { display: flex; justify-content: space-between; padding: 6px 0; border-bottom: 1px dashed #e2e8f0; font-size: 0.95rem; }
        .info-row:last-child { border-bottom: none; }
        .status-tag { padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 0.8rem; }
        .tag-belum { background-color: #fee2e2; color: #dc2626; }
        .tag-lunas { background-color: #dcfce7; color: #16a34a; }

        /* --- METODE PEMBAYARAN BANK & LOGO STYLE --- */
        .bank-box {
            background: #fff; border: 2px solid #e2e8f0; border-radius: 8px; padding: 15px; margin-bottom: 12px; cursor: pointer; transition: 0.2s;
        }
        .bank-box:hover { border-color: #0284c7; background-color: #f0f9ff; }
        .bank-title { font-weight: bold; font-size: 1rem; color: #0369a1; display: flex; align-items: center; justify-content: space-between; }
        
        .logo-bank { padding: 4px 8px; border-radius: 4px; font-size: 0.75rem; font-weight: bold; color: white; }
        .logo-bri { background-color: #0056a3; }
        .logo-bni { background-color: #e55300; }
        .logo-dana { background-color: #108ee9; }
        .logo-ovo { background-color: #4c2a86; }

        .va-code { font-family: monospace; font-size: 1.2rem; color: #0f172a; background: #e2e8f0; padding: 6px; text-align: center; border-radius: 4px; margin-top: 8px; display: block; }
        .instruksi-list { margin-top: 10px; padding-left: 15px; font-size: 0.8rem; color: #475569; line-height: 1.4rem; }

        /* --- RESPONSIVE TABLE FOR ADMIN --- */
        .table-responsive { width: 100%; overflow-x: auto; margin-top: 10px; }
        .admin-table { width: 100%; border-collapse: collapse; font-size: 0.85rem; min-width: 650px; }
        .admin-table th, .admin-table td { border: 1px solid #cbd5e1; padding: 10px; text-align: left; vertical-align: middle; }
        .admin-table th { background-color: #f1f5f9; }
        .ktp-thumbnail { width: 70px; height: 45px; object-fit: cover; border-radius: 4px; border: 1px solid #cbd5e1; cursor: pointer; }
    </style>
</head>
<body>

    <header>
        <h1>💧 PDAM ALOR</h1>
        <nav>
            <a href="#" onclick="bukaHalaman('daftarPage')">Pendaftaran</a>
            <a href="#" onclick="bukaHalaman('loginPage')">Login</a>
            <a href="#" onclick="bukaHalaman('loginAdminPage')">Portal Admin</a>
        </nav>
    </header>

    <div class="container">

        <div id="daftarPage" class="card active">
            <h2>Pendaftaran Akun Baru</h2>
            <p class="subtitle">Buat akun pencatatan meteran air digital resmi</p>
            <div class="form-group"><label>Nomor Meteran Air Baru:</label><input type="text" id="regMeteran" placeholder="Contoh: ALOR-0015"></div>
            <div class="form-group"><label>Nama Lengkap:</label><input type="text" id="regNama" placeholder="Nama sesuai KTP"></div>
            <div class="form-group"><label>Upload Foto KTP Asli:</label><input type="file" id="regKtp" accept="image/*"></div>
            <div class="form-group"><label>Sandi Akun:</label><input type="password" id="regSandi" placeholder="Sandi login"></div>
            <button class="btn" onclick="prosesPendaftaran()">Daftar Instan</button>
        </div>

        <div id="loginPage" class="card">
            <h2>Login Pelanggan</h2>
            <p class="subtitle">Masuk untuk mengecek data tagihan Anda</p>
            <div class="form-group"><label>Nomor Meteran Air:</label><input type="text" id="loginMeteran" placeholder="Masukkan No. Meteran"></div>
            <div class="form-group"><label>Sandi Akun:</label><input type="password" id="loginSandi" placeholder="Masukkan Sandi"></div>
            <button class="btn btn-success" onclick="prosesLoginPelanggan()">Masuk Aplikasi</button>
        </div>

        <div id="dashboardPelanggan" class="card">
            <h2>Informasi Rekening Air Anda</h2>
            <p class="subtitle">Data tagihan dikunci secara aman oleh sistem otoritas</p>
            
            <div class="info-box">
                <div class="info-row"><span>Nama Pelanggan</span><strong id="dashNama">---</strong></div>
                <div class="info-row"><span>No. Meteran Air</span><strong id="dashMeteran">---</strong></div>
                <div class="info-row"><span>Volume Air Digunakan</span><strong id="dashVolume">0 m³</strong></div>
                <div class="info-row"><span>Jangka Waktu / Batas Batas</span><strong id="dashTenggat" style="color: #b45309;">---</strong></div>
                <div class="info-row"><span>Total Tagihan Air</span><strong id="dashTagihan" style="color: #0284c7;">---</strong></div>
                <div class="info-row"><span>Status Kelunasan</span><span id="dashStatus" class="status-tag">---</span></div>
            </div>

            <div id="areaPembayaran" style="display: block;">
                <h3>Pilihan Metode Pembayaran Online</h3>
                <p style="font-size: 0.8rem; color:#64748b; margin-bottom: 12px;">Pilih salah satu metode perbankan seluler atau e-money resmi di bawah ini:</p>
                
                <div class="bank-box" onclick="pilihMetode('BRI')">
                    <div class="bank-title"><span><span class="logo-bank logo-bri">BRI</span> Mobile Banking (BRIVA)</span><span>KODE: 20031</span></div>
                    <div id="boxBri" style="display:none; margin-top: 10px; border-top: 1px solid #e2e8f0; padding-top: 10px;">
                        <span class="va-code" id="codeBri">20031XXXXXXXXX</span>
                        <ol class="instruksi-list">
                            <li>Buka aplikasi <strong>BRImo</strong> di HP Anda, lakukan login.</li>
                            <li>Pilih menu <strong>Tagihan</strong>, lalu klik ikon <strong>BRIVA</strong>.</li>
                            <li>Masukkan nomor Virtual Account di atas, rincian tagihan akan otomatis muncul.</li>
                            <li>Masukkan PIN BRImo Anda untuk merampungkan proses transfer.</li>
                        </ol>
                    </div>
                </div>

                <div class="bank-box" onclick="pilihMetode('BNI')">
                    <div class="bank-title"><span><span class="logo-bank logo-bni">BNI</span> Mobile Banking</span><span>KODE: 8802</span></div>
                    <div id="boxBni" style="display:none; margin-top: 10px; border-top: 1px solid #e2e8f0; padding-top: 10px;">
                        <span class="va-code" id="codeBni">8802XXXXXXXXX</span>
                        <ol class="instruksi-list">
                            <li>Buka aplikasi <strong>BNI Mobile Banking</strong>.</li>
                            <li>Pilih menu <strong>Transfer</strong> -> <strong>Virtual Account Billing</strong>.</li>
                            <li>Masukkan nomor kode di atas, lalu konfirmasi dengan sandi transaksi Anda.</li>
                        </ol>
                    </div>
                </div>

                <div class="bank-box" onclick="pilihMetode('DANA')">
                    <div class="bank-title"><span><span class="logo-bank logo-dana">DANA</span> Dompet Digital</span><span>KODE AKUN: 0813</span></div>
                    <div id="boxDana" style="display:none; margin-top: 10px; border-top: 1px solid #e2e8f0; padding-top: 10px;">
                        <span class="va-code" id="codeDana">0813XXXXXXXXX</span>
                        <ol class="instruksi-list">
                            <li>Buka aplikasi <strong>DANA</strong> di HP Anda.</li>
                            <li>Pilih menu <strong>Kirim</strong> -> <strong>Kirim ke Teman / Rekening Bank</strong>.</li>
                            <li>Masukkan nomor akun DANA Perusahaan di atas, tulis nominal sesuai tagihan Anda.</li>
                        </ol>
                    </div>
                </div>

                <div class="bank-box" onclick="pilihMetode('OVO')">
                    <div class="bank-title"><span><span class="logo-bank logo-ovo">OVO</span> Dompet Digital</span><span>KODE AKUN: 0821</span></div>
                    <div id="boxOvo" style="display:none; margin-top: 10px; border-top: 1px solid #e2e8f0; padding-top: 10px;">
                        <span class="va-code" id="codeOvo">0821XXXXXXXXX</span>
                        <ol class="instruksi-list">
                            <li>Buka aplikasi <strong>OVO</strong>.</li>
                            <li>Pilih menu <strong>Transfer</strong> -> <strong>Ke Sesama OVO</strong>.</li>
                            <li>Ketik nomor akun OVO PDAM di atas, masukkan nilai uang, klik transfer.</li>
                        </ol>
                    </div>
                </div>

                <div style="background-color: #fffbeb; border: 1px solid #fef3c7; padding: 12px; border-radius: 6px; font-size: 0.8rem; color: #b45309; margin-top: 15px;">
                    ⚠️ <strong>Informasi Keamanan:</strong> Fitur pelunasan instan dikunci. Status tagihan di atas akan berubah secara otomatis dalam waktu maksimal 1x24 jam setelah Admin memverifikasi mutasi dana masuk di komputer pusat.
                </div>
            </div>

            <button class="btn btn-danger" style="margin-top: 20px;" onclick="bukaHalaman('loginPage')">Logout</button>
        </div>

        <div id="loginAdminPage" class="card">
            <h2>Otoritas Manajemen</h2>
            <p class="subtitle">Verifikasi khusus petugas / admin PDAM Alor</p>
            <div class="form-group"><label>Username Petugas:</label><input type="text" id="adminUser"></div>
            <div class="form-group"><label>Sandi Keamanan:</label><input type="password" id="adminPass"></div>
            <button class="btn" onclick="prosesLoginAdmin()">Masuk Panel Otoritas</button>
        </div>

        <div id="panelAdmin" class="card" style="max-width: 100%;">
            <h2>Manajemen Billing Center & Validasi KTP</h2>
            <p class="subtitle">Halaman Khusus Petugas PDAM ALOR</p>
            
            <div style="background: #f8fafc; padding:15px; border-radius:8px; margin-bottom:20px; border:1px solid #cbd5e1;">
                <h3>Form Edit Data & Konfirmasi Kelunasan</h3>
                <div class="form-group">
                    <label>Pilih Nomor Meteran Sasaran:</label>
                    <select id="admTargetMeteran" onchange="isiFormEditAdmin()"></select>
                </div>
                <div class="form-group">
                    <label>Volume Air (m³):</label>
                    <input type="text" id="admUbahVolume">
                </div>
                <div class="form-group">
                    <label>Nilai Tagihan Baru (Rp):</label>
                    <input type="text" id="admUbahTagihan">
                </div>
                <div class="form-group">
                    <label>Jangka Waktu / Batas Tenggat:</label>
                    <input type="text" id="admUbahTenggat">
                </div>
                <div class="form-group">
                    <label>Set Status Kelunasan:</label>
                    <select id="admUbahStatus">
                        <option value="Belum Dibayar">Belum Dibayar</option>
                        <option value="LUNAS">LUNAS</option>
                    </select>
                </div>
                <button class="btn btn-warning" onclick="simpanPerubahanAdmin()">Update Data Sekarang</button>
            </div>

            <h3>Daftar Dokumen KTP & Status Finansial Warga</h3>
            <div class="form-group">
                <input type="text" id="cariPelanggan" placeholder="🔍 Cari Nomor Meteran atau Nama..." onkeyup="filterTabelAdmin()">
            </div>
            
            <div class="table-responsive">
                <table class="admin-table">
                    <thead>
                        <tr>
                            <th>Foto KTP</th>
                            <th>No. Meteran</th>
                            <th>Nama</th>
                            <th>Volume</th>
                            <th>Jangka Waktu</th>
                            <th>Tagihan</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody id="tabelMasterAdmin"></tbody>
                </table>
            </div>

            <button class="btn btn-danger" style="margin-top: 25px;" onclick="bukaHalaman('loginPage')">Keluar Sistem Admin</button>
        </div>

    </div>

    <script src="script.js"></script>
</body>
</html># pdam-Alor
