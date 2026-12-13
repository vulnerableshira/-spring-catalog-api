# Jawaban Pertanyaan JWT

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT (JSON Web Token) dapat digunakan untuk autentikasi tanpa server harus menyimpan data session untuk setiap pengguna. Setelah pengguna berhasil login, server membuat token yang berisi informasi atau klaim pengguna dan menandatanganinya menggunakan secret key. Client kemudian mengirim token tersebut pada request berikutnya, biasanya melalui header `Authorization: Bearer <token>`.

Pendekatan ini memudahkan pengembangan REST API yang bersifat stateless dan dapat digunakan oleh berbagai client, seperti web, mobile, atau aplikasi lain. Namun, JWT tidak selalu lebih baik dalam semua kondisi. Session-based authentication lebih mudah untuk mencabut session secara langsung, sedangkan JWT memerlukan mekanisme tambahan seperti token blacklist atau masa berlaku token yang singkat jika token harus segera dinonaktifkan.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key digunakan untuk menandatangani dan memverifikasi JWT. Jika secret key ditulis langsung di `application.properties`, nilainya berisiko ikut tersimpan dalam repository Git dan dapat dilihat oleh orang lain yang memiliki akses ke repository tersebut.

Dengan menyimpan secret key di environment variable, konfigurasi sensitif dipisahkan dari source code. Setiap lingkungan, seperti komputer pengembangan, pengujian, dan server produksi, dapat menggunakan secret key masing-masing tanpa mengubah kode aplikasi.

Contoh konfigurasi di `application.properties`:

```properties
app.jwt.secret=${JWT_SECRET}
```

Aplikasi mengambil nilai sebenarnya dari environment variable bernama `JWT_SECRET`. File konfigurasi boleh berisi nama variabelnya, tetapi nilai secret key jangan di-commit ke GitHub.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

`JwtAuthenticationFilter` perlu berjalan lebih dahulu agar aplikasi dapat memeriksa token JWT yang dikirim client sebelum proses autentikasi standar Spring Security dijalankan.

Filter ini membaca header `Authorization`, mengambil token Bearer, memvalidasi tanda tangan dan masa berlaku token, lalu mengisi `SecurityContext` dengan informasi autentikasi pengguna jika token valid.

Dengan menempatkannya sebelum `UsernamePasswordAuthenticationFilter`, informasi autentikasi dari JWT sudah tersedia ketika filter-filter Spring Security berikutnya memeriksa hak akses endpoint. Jika token tidak ada atau tidak valid, request tidak mendapatkan autentikasi dari JWT dan akan diproses sesuai aturan keamanan yang dikonfigurasi.

## Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

Endpoint `/api/auth/**`, seperti login, harus dapat diakses tanpa token karena pengguna belum memiliki token sebelum melakukan login. Jika endpoint login diwajibkan menggunakan autentikasi, pengguna baru tidak akan memiliki cara untuk memperoleh token.

Sebaliknya, endpoint `/api/products/**` pada latihan ini dilindungi agar hanya pengguna yang sudah berhasil login dan mengirim JWT yang valid yang dapat mengakses data produk. Aturan ini membantu mencegah akses tanpa izin.

Jadi, endpoint autentikasi digunakan untuk memperoleh token, sedangkan endpoint produk membutuhkan token tersebut untuk membuktikan identitas pengguna.

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Logout di frontend biasanya hanya menghapus token dari penyimpanan browser, misalnya `localStorage` atau `sessionStorage`, lalu mengubah tampilan aplikasi ke halaman login. Tindakan tersebut tidak otomatis menghapus atau membatalkan token yang sudah diterbitkan oleh server.

JWT umumnya diverifikasi berdasarkan tanda tangan dan waktu kedaluwarsa (`exp`). Selama token belum kedaluwarsa dan tanda tangannya masih valid, server tetap dapat menerimanya jika token tersebut dikirim kembali, meskipun pengguna sudah menekan tombol logout di frontend.

Agar token dapat segera tidak berlaku sebelum masa kedaluwarsanya, aplikasi perlu menerapkan mekanisme tambahan, misalnya token blacklist/revocation di server, atau menggunakan access token berumur pendek yang dipasangkan dengan refresh token yang dapat dicabut. Untuk latihan ini, logout frontend saja tidak sama dengan pencabutan token di server.
