# Instagram Profile Clone - Pure TailwindCSS

Proyek ini adalah clone sederhana halaman profil Instagram yang dibangun **murni dengan TailwindCSS** (tanpa Bootstrap).  
Fitur-fitur utama:
- Responsive layout (mobile-first).
- Dark mode toggle.
- Grid feed foto dengan hover overlay (like & comment count).
- Bagian profil dengan foto, bio, followers, following.
- Highlight stories horizontal scroll.
- Navigasi tab (Posts, Reels, Tagged).


---

## 📱 Responsiveness
Layout dibuat mobile-first dengan Tailwind breakpoints:
- **Mobile (default)**: feed satu kolom.
- **Tablet (md)**: feed dua kolom.
- **Desktop (lg)**: feed empat kolom.
- Gap antar grid menyesuaikan untuk tetap hemat ruang di layar kecil.

---

##  Desain
1. **Header Profil**
   - Foto profil dengan gradient border seperti Instagram story.
   - Username, tombol Follow & Message ditampilkan fleksibel (full width di mobile, horizontal di desktop).
   - Statistik (`posts`, `followers`, `following`) ditampilkan **inline di desktop** dan **stack di mobile**.

2. **Highlight Stories**
   - Menggunakan flex + overflow-x-auto sehingga bisa discroll horizontal di mobile.
   - Lingkaran foto dengan border abu-abu (dark mode: border gelap).

3. **Tabs Menu**
   - Tiga tab: Posts, Reels, Tagged.
   - Tab aktif diberi border-top hitam (atau putih di dark mode).

4. **Feed Foto**
   - Menggunakan grid dengan `grid-cols-1 md:grid-cols-2 lg:grid-cols-4`.
   - Setiap foto aspect-square, dengan efek hover overlay (menampilkan jumlah like & komentar).

5. **Dark Mode**
   - Menggunakan konfigurasi `darkMode: 'class'`.
   - Toggle button untuk switch antara Light & Dark mode.

---

## Jawaban Pertanyaan Desain

### 1. **Kenapa memilih `grid-cols`/`gap` di tiap breakpoint?**
- **Mobile (`grid-cols-1`)**: memberi pengalaman scroll vertikal penuh, fokus pada 1 foto per baris.
- **Tablet (`md:grid-cols-2`)**: dua kolom lebih efisien memanfaatkan layar tanpa membuat foto terlalu kecil.
- **Desktop (`lg:grid-cols-4`)**: empat kolom membuat feed mirip Instagram web asli, optimal di layar lebar.
- **Gap kecil (`gap-1`)**: supaya feed tetap rapat seperti Instagram asli.

### 2. **Bagaimana memanfaatkan utility responsive Tailwind di mobile?**
- Menggunakan prefix Tailwind seperti `md:` dan `lg:`:
  - `hidden md:flex` → menyembunyikan statistik desktop di mobile, dan sebaliknya.
  - `w-full md:w-auto` → tombol full width di mobile, jadi horizontal di desktop.
  - `grid-cols-1 md:grid-cols-2 lg:grid-cols-4` → grid foto adaptif.
- Dengan utilitas ini, tidak perlu CSS custom, cukup mengandalkan utility responsive bawaan.

### 3. **Trade-off utility classes vs component CSS sendiri**
- **Utility classes (Tailwind)**:
  - Cepat prototyping.
  -  Konsisten & mudah maintain.
  -  HTML jadi panjang dan penuh class.
- **Component CSS sendiri**:
  -  HTML lebih bersih.
  -  Mudah digunakan ulang untuk banyak halaman.
  -  Harus maintain CSS terpisah, lebih lambat untuk iterasi desain.

Kombinasi keduanya biasanya paling efektif: utility classes untuk layout cepat, dan extract component bila ada pola yang sering dipakai.