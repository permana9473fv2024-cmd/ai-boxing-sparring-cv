# AI Boxing Sparring Arena (Computer Vision)

Aplikasi web *boxing reflex & sparring game* berbasis **Computer Vision** yang berjalan langsung di browser menggunakan **MediaPipe Hand Landmarker**, **HTML5 Canvas**, **Web Audio API**, dan **PeerJS (WebRTC)**.

## Live Demo
- GitHub Pages: `https://permana9473fv2024-cmd.github.io/ai-boxing-sparring-cv/`

## Fitur Utama
1. **1P vs AI:**
   - Pilihan tingkat kesulitan: **Santai**, **Sparring**, dan **Pro**.
   - Lawan AI dilengkapi *footwork* (pergerakan dalam ring), *feint* (tipuan), serangan *hook* dengan *gauge* waktu menghindar, *counter hit*, serta penyimpanan *Best Score* lokal (`localStorage`).
2. **2P Bergantian:**
   - Dua pemain bermain bergantian (45 detik per giliran) dan sistem membandingkan skor akhir.
3. **2P Online (Room):**
   - Terhubung antar perangkat menggunakan kode *room* 6 karakter via PeerJS.
4. **Telemetri CV Real-Time:**
   - Menampilkan **FPS**, **kecepatan ayunan tangan (`px/f`)**, dan **tangan terdeteksi**.

## Cara Menjalankan Secara Lokal
1. Masuk ke folder proyek di terminal:
   ```bash
   cd D:\Boxing<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/94e91e9b-7cb2-4efb-8c10-a8ffdca94c96" />
