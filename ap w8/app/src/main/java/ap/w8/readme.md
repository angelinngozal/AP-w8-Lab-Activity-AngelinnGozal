1. Kenapa Payable itu Interface?
Secara teknis, Employee dan Invoice adalah dua struktur data yang berbeda, maka dari itu kita menggunakan Interface karena kita butuh cara untuk menyatukan mereka dalam satu List yang sama di kelas Main.
jika Invoice "dipaksa" untuk masuk ke dalam Employee dengan menggunakan inheritance misalnya, struktur kodenya menjadi salah. Ini disebabkan karena Invoice bukan bagian dari kategori karyawan. Jadi, Interface digunakan untuk memberikan tipe data umum tanpa memperdulikan asal-usul kelasnya.

2. Kenapa Employee itu Abstract Class:
Kita menggunakan Abstract Class karena terdapat logika yang sama (nama dan ID) yang bisa dipakai bersama oleh SalariedEmployee dan HourlyEmployee. Hal ini dilakukan dengan tujuan efisiensi (menulis variabel name dan id cukup satu kali di Employee, lalu subclass tinggal pakai (extends)) dan proteksi (agar objek employee tidak dapat dibuat secara langsung kaena data karyawan harus spesifik(per bulan atau per jam))


3. Kenapa getPaymentAmount ada di Interface:
Supaya kita bisa melakukan Polymorphism. Di dalam Main, kita punya List Payable. Saat kita memanggil item.getPaymentAmount(), java secara otomatis menjalankan logika yang berbeda tergantung objeknya:
- Di Invoice, dia menjalankan perkalian kuantitas dan harga.
- Di SalariedEmployee, dia langsung mengambil nilai gaji tetap.
- Di HourlyEmployee, dia menghitung upah dikali jam kerja.
Tanpa menaruh metode ini di Interface, kita harus mengecek satu-satu tipe objeknya pakai if (item instanceof ...) yang bikin kode jadi panjang dan kaku.
