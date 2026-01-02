# Cara Deploy ke Netlify

Website ini adalah website statis (HTML/CSS/JS), jadi cara paling mudah untuk deploy adalah menggunakan fitur **Drag & Drop** Netlify.

## Langkah-langkah:

1. **Siapkan Folder**
   Pastikan folder `TUGAS 11` berisi file berikut:
   - `index.html`
   - `styles.css`
   - `script.js`
   - (Opsional) Folder gambar jika ada (saat ini belum ada gambar eksternal yang dipakai)

2. **Update Link Download**
   - Buka file `index.html` menggunakan text editor (Notepad / VS Code).
   - Cari baris ini:
     ```html
     <a href="#" class="btn-primary" ...
     ```
   - Ganti tanda pagar `#` dengan link Google Drive asli kamu.
   - Contoh:
     ```html
     <a href="https://drive.google.com/file/d/1TsczB2jTWIDljMTYrEMz6M1PFo14sxR5/view?usp=sharing" ...
     ```
   - Save file.

3. **Upload ke Netlify**
   - Buka browser dan pergi ke [app.netlify.com](https://app.netlify.com/).
   - Login / Sign up (bisa pakai GitHub/Email).
   - Di dashboard, cari area bertuliskan **"Want to deploy of your project without connecting to git? Drag and drop your site output folder here"**.
   - Tarik (drag) satu folder `TUGAS 11` ini ke area tersebut.
   - Tunggu beberapa detik hingga status berubah menjadi "Published".

4. **Selesai!**
   - Netlify akan memberikan link website (misal: `random-name-123.netlify.app`).
   - Kamu bisa ubah nama subdomain di "Site Settings" -> "Change site name".

## Tips
- Pastikan di folder tersebut tidak ada file `.git` jika error, tapi untuk drag & drop biasanya aman.
- Jika ada update, cukup drag & drop folder yang sudah diedit lagi ke menu "Deploys" di dashboard project Netlify kamu.
