# myportofolio_mobile
Nama : Zhafira Richas

NPM : 2506540941

Kelas : PBP C

[![CI](https://github.com/ZhafiraRichas/myportofolio_mobile/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/ZhafiraRichas/myportofolio_mobile/actions/workflows/main.yml)

## Pertanyaan Reflektif
### TUGAS 7
1. __Jelaskan apa yang dimaksud dengan widget tree pada Flutter dan bagaimana hubungan induk-anak (parent-child) bekerja antar-widget!__

    Widget Tree adalah struktur hierarki berbentuk pohon yang merepresentasikan seluruh elemen User interface dalam aplikasi Flutter. Di Flutter, hampir segalanya adalah widget (mulai dari teks, tombol, gambar, hingga tata letak seperti padding dan baris).

2. __Sebutkan semua widget yang kamu gunakan dalam proyek ini dan jelaskan fungsinya masing-masing!__

    MaterialApp: Menyediakan struktur dasar aplikasi berbasis Material Design, termasuk pengaturan tema global, rute navigasi, dan lokalisasi.

    Scaffold: Menyediakan kerangka tata letak visual standar untuk sebuah halaman layar, seperti area AppBar, body, serta dukungan untuk memunculkan SnackBar.

    AppBar: Menampilkan bilah navigasi di bagian paling atas halaman yang berisi judul aplikasi (MyPortfolio).
    Text: Menampilkan tulisan di layar dengan gaya tertentu (ukuran, ketebalan, warna).

    Padding: Memberikan jarak  di sekeliling widget child-nya agar tampilan tidak menempel langsung ke tepi layar atau elemen lain.
    
    Column: Menyusun daftar widget children secara vertikal.
    
    Row: Menyusun daftar widget children secara horizontal.
    
    InfoCard (Custom StatelessWidget): Widget buatan sendiri yang membungkus Card untuk menampilkan informasi profil (NPM, Name, Class) secara rapi.
    
    Card: Menampilkan wadah berbentuk kotak dengan sudut membulat dan efek bayangan (elevation) untuk mengelompokkan informasi.
    
    Container: Widget serbaguna yang digunakan di sini untuk mengatur lebar kartu profil secara proporsional serta memberikan padding.
    
    SizedBox: Membuat kotak kosong dengan ukuran tetap untuk memberikan jarak antar-widget.
    
    Center: Memosisikan widget child tepat di tengah ruang yang tersedia pada parent-nya.
    
    GridView (GridView.
    count): Menampilkan daftar widget dalam tata letak kisi (grid) 2 dimensi dengan jumlah kolom tetap (3 kolom).
    
    ItemCard (Custom StatelessWidget): Widget buatan sendiri yang merepresentasikan setiap kartu tombol menu di dalam GridView.
    
    Material: Memberikan permukaan visual berbahan Material Design,termasuk warna latar belakang tombol dan sudut melengkung borderRadius.

    InkWell: Membuat area widget menjadi interaktif sehingga dapat merespons sentuhan pengguna (onTap)
    SnackBar: Menampilkan pesan pemberitahuan singkat di bagian bawah layar saat tombol menu ditekan.
    
    Icon: Menampilkan ikon grafis (seperti Icons.folder, Icons.add_circle, dan Icons.logout)

3. __Apa fungsi dari widget MaterialApp? Jelaskan mengapa widget ini umumnya digunakan sebagai root widget pada aplikasi Flutter!__

    Fungsinya, widget pembungkus tingkat atas yang mengonfigurasi berbagai kebutuhan esensial aplikasi bergaya Material Design, seperti sistem navigasi, tema warna dan, judul aplikasi pada task switcher OS, serta dukungan bahasa/lokalisasi.
    Umumnya digunakan sebagai root widget, karena widget-widget turunan di dalam Flutter membutuhkan informasi konfigurasi global dari MaterialApp agar dapat berfungsi dan merender tampilannya dengan benar. Dengan meletakkan MaterialApp sebagai root, seluruh halaman dan komponen di bawahnya otomatis memiliki akses terhadap tema, navigasi, arah teks, serta komponen Material Design tanpa harus mengaturnya berulang kali di setiap halaman.

4. __Jelaskan perbedaan antara StatelessWidget dan StatefulWidget! Kapan kita sebaiknya memilih StatelessWidget dan kapan harus menggunakan StatefulWidget?__

    StatelessWidget : Immutable, pembaruan UI Hanya dirender ulang jika konfigurasi dari parent-nya berubah, dan performa lebih ringan dan hemat memori karena tidak menyimpan status internal.
    Gunakan StatelessWidget ketika tampilan komponen hanya bergantung pada data awal yang dikirimkan melalui konstruktor dan tidak perlu berubah akibat interaksi pengguna di dalam widget itu sendiri.

    StatefulWidget : Mutable, dapat merender ulang dirinya sendiri kapan saja dengan memanggil fungsi setState(), dan sedikit lebih kompleks karena mengelola lifecycle objek State.
    Gunakan StatefulWidget ketika tampilan UI harus berubah secara dinamis sebagai respons terhadap interaksi pengguna atau aliran data.

5. __Apa itu BuildContext dan mengapa penting di Flutter? Bagaimana penggunaannya di dalam metode build?__

    BuildContext adalah objek yang merepresentasikan lokasi atau alamat spesifik sebuah widget di dalam Widget Tree. Setiap widget memiliki objek BuildContext-nya sendiri. Karena struktur aplikasi Flutter berbentuk pohon yang sangat dalam, sebuah widget membutuhkan BuildContext untuk berkomunikasi dengan widget lain di atasnya (ancestor) dan mencari informasi yang berada di posisi lebih tinggi pada pohon tersebut.Penggunaannya di dalam metode build dengan parameter context digunakan untuk:

    Mengambil Tema Global : Theme.of(context).colorScheme.primary menelusuri Widget Tree ke atas untuk menemukan ThemeData dari MaterialApp dan mengambil warna utamanya.   
    Membaca Ukuran Layar Perangkat: MediaQuery.of(context).size.width mencari widget MediaQuery di atasnya guna mendapatkan lebar layar perangkat agar lebar InfoCard dapat dibagi secara proporsional.   
    Menampilkan UI Overlay: ScaffoldMessenger.of(context) mencari Scaffold terdekat di atas ItemCard agar aplikasi tahu di mana SnackBar harus dimunculkan

6. __Jelaskan konsep hot reload di Flutter dan apa perbedaannya dengan hot restart! Kapan kita tidak bisa hanya mengandalkan hot reload dan harus melakukan hot restart atau full restart?__

    Hot reload bekerja dengan cara memasukan source code yang baru diubah ke dalam mesin virtual Dart (Dart Virtual Machine / VM) yang sedang berjalan. Setelah VM memperbarui kelas dan fungsi yang diubah, Flutter secara otomatis rebuild Widget Tree sehingga perubahan UI langsung terlihat dalam hitungan milidetik tanpa kehilangan state aplikasi saat ini.

    Hot Reload: Mempertahankan state aplikasi, misalnya posisi halaman saat ini atau teks yang sudah diketik di formulir dan tidak menjalankan ulang fungsi main().
    Hot Restart: Menghancurkan seluruh state aplikasi, compile ulang kode Dart dari awal, dan menjalankan kembali fungsi main() sehingga aplikasi kembali ke layar awal.

    Harus melakukan Hot reload ketika:
    Mengubah struktur kelas secara signifikan (misalnya mengubah StatelessWidget menjadi StatefulWidget atau sebaliknya).
    Mengubah inisialisasi variabel global, variabel static, atau kode di dalam fungsi main() dan initState().
    Mengubah tipe data pada enum atau kelas generik.
    
    Harus melakukan Full Restart  ketika:
    Menambahkan atau memperbarui plugin / pustaka pihak ketiga di file pubspec.yaml yang melibatkan kode native (Android/iOS).
    Mengubah file konfigurasi native (seperti AndroidManifest.xml, build.gradle, atau Info.plist).
    Menambahkan aset baru (seperti gambar atau font) di folder proyek yang baru didaftarkan pada pubspec.yaml.

### TUGAS 8
1. __Jelaskan perbedaan antara Navigator.push(), Navigator.pushReplacement(), dan Navigator.pop(). Metode apa yang digunakan untuk membuka formulir dari kartu aksi? Jelaskan juga bagaimana opsi Home di drawer membawa pengguna kembali ke halaman utama.__
Ketiga metode ini mengatur tumpukan halaman (navigation stack) di Flutter dengan cara yang berbeda:Navigator.push() menumpuk halaman baru di atas halaman yang sedang terbuka, sehingga halaman sebelumnya tetap tersimpan di bawahnya dan pengguna bisa kembali menggunakan tombol back.Navigator.pushReplacement() menggantikan halaman yang sedang aktif dengan halaman baru dan menghapus halaman lama dari tumpukan, sehingga pengguna tidak bisa kembali ke halaman sebelumnya lewat tombol back.Navigator.pop() menutup halaman paling atas yang sedang dibuka dan mengembalikan pengguna ke satu halaman sebelumnya.   Untuk membuka formulir dari kartu aksi di halaman utama, metode yang digunakan adalah Navigator.push() agar pengguna bisa kembali ke beranda menggunakan tombol back bawaan perangkat. Sementara itu, opsi Home di dalam drawer menggunakan Navigator.pushReplacement() menuju halaman utama (MyHomePage), sehingga halaman formulir digantikan langsung oleh beranda tanpa menumpuk riwayat navigasi secara berlebihan.

2. __Bagaimana susunan Scaffold, AppBar, dan Drawer membantu menjaga struktur halaman tetap konsisten? Berikan satu contoh penggunaan warna tema portofolio di lebih dari satu halaman.__
Scaffold berfungsi sebagai kerangka dasar setiap layar yang mengatur tata letak bagian atas, konten utama, dan menu samping secara seragam. AppBar menjaga tampilan judul dan tombol navigasi atas agar selalu berada di posisi yang sama pada tiap halaman, sedangkan Drawer (LeftDrawer) dibuat sebagai satu komponen terpisah yang dipakai ulang di seluruh layar sehingga daftar menu navigasinya selalu identik di mana pun pengguna berada. Contoh penerapan warna tema di lebih dari satu halaman adalah penggunaan Theme.of(context).colorScheme.primary pada latar belakang AppBar di halaman utama (MyHomePage), halaman daftar (EducationListScreen/ExperienceListScreen), serta pada DrawerHeader dan tombol simpan (ElevatedButton).

3. __Mengapa tata letak tersebut dipilih untuk formulir? Jelaskan peran widget pengatur jarak dan widget penggulir ketika ruang layar terbatas.__
Tata letak vertikal menggunakan Column dipilih karena membuat alur pengisian data terasa alami dari atas ke bawah dan nyaman dibaca pada layar ponsel yang memanjang. Saat ruang layar terbatas atau ketika papan ketik virtual muncul menutupi bagian bawah layar, widget pengatur jarak seperti Padding dan SizedBox memberi ruang antar kolom input agar tampilan tidak berdempetan dan pengguna tidak salah menekan kolom. Di sisi lain, widget penggulir seperti SingleChildScrollView memungkinkan seluruh isi formulir digeser ke atas maupun ke bawah, sehingga semua kolom input dan tombol Save tetap dapat dijangkau tanpa terpotong error overflow.

4. __Apa peran GlobalKey<FormState>, validator, dan validate() saat tombol Simpan ditekan? Berikan satu contoh nilai yang ditolak oleh validasi dan jelaskan mengapa memilih jenis input atau papan ketik saja belum cukup.__
GlobalKey<FormState> berperan sebagai pengenal unik yang menghubungkan tombol Simpan dengan status seluruh kolom di dalam widget Form. Saat tombol Simpan ditekan, metode validate() dipanggil untuk menjalankan fungsi validator milik setiap input secara serentak; jika semuanya mengembalikan null, data dinyatakan valid dan siap diproses, sedangkan jika ada yang mengembalikan pesan kesalahan, proses penyimpanan dibatalkan dan pesan error langsung ditampilkan di bawah kolom bermasalah. Sebagai contoh, validasi akan menolak input berupa spasi kosong saja ("   ") pada kolom judul atau teks non-tautan ("bukan-url") pada kolom URL thumbnail. Mengatur jenis papan ketik saja tidak cukup karena pengguna tetap bisa menempelkan (paste) teks sembarangan, mengetik spasi kosong, atau mengosongkan kolom wajib, sehingga pemeriksaan logika di dalam validator tetap diperlukan.

### TUGAS 9
1. __Mengapa kita menggunakan @JsonSerializable(fieldRename: FieldRename.snake) dan @JsonKey(includeToJson: false) alih-alih mengirim objek Map<String, dynamic> mentah langsung dari widget? Jelaskan satu bug yang dicegah atau dapat dicegah oleh pendekatan ini pada model bagianmu.__
Mengirim objek Map<String, dynamic> secara manual langsung dari widget sangat rentan terhadap salah ketik nama key, perbedaan tipe data, serta membuat kode tampilan (UI) tercampur dengan logika serialisasi data. Dengan @JsonSerializable(fieldRename: FieldRename.snake), variabel camelCase di Dart otomatis dipetakan ke format snake_case milik API Django tanpa perlu menulis pemetaan manual berulang kali, sementara @JsonKey(includeToJson: false) memastikan field yang dibuat otomatis oleh server (seperti id dan started_at) tidak ikut dikirim saat membuat data baru lewat POST. Pada model Education atau Experience, pendekatan ini mencegah bug gagal simpan atau data terabaikan akibat perbedaan penamaan atribut seperti startedAt dan endedAt di Flutter dengan started_at dan ended_at di serializer DRF, sekaligus mencegah terkirimnya nilai id: null yang merupakan UUID read-only buatan server.

2. __Mengapa Future yang diteruskan ke FutureBuilder harus diinisialisasi di dalam initState() alih-alih langsung di dalam build(), dan mengapa ApiClient sebaiknya melempar ApiException daripada mengembalikan null pada respons HTTP non-2xx?__
Di Flutter, metode build() dapat dijalankan berulang kali setiap kali tampilan layar diperbarui (misalnya saat animasi berjalan, layar diputar, atau terjadi setState). Jika Future diinisialisasi langsung di dalam build(), aplikasi akan terus-menerus mengirim permintaan HTTP ke server setiap kali widget dibangun ulang. Dengan menginisialisasinya di dalam initState(), pemanggilan API hanya dijalankan satu kali saat halaman pertama kali dibuka (dan hanya diulang ketika pengguna menarik layar untuk refresh atau menekan tombol Retry). Sementara itu, ApiClient sebaiknya melempar ApiException ketimbang mengembalikan null saat menerima respons HTTP non-2xx agar lapisan UI mengetahui penyebab pasti kegagalannya lewat statusCode. Dengan begitu, aplikasi bisa membedakan antara daftar data yang memang kosong, gangguan koneksi (yang memunculkan tombol Retry), maupun status 401 Unauthorized yang mengharuskan sesi dihapus dan pengguna diminta login ulang.   

3. __Bandingkan SessionAuthentication milik Django (dari Tutorial 04/07) dengan TokenAuthentication milik DRF (dari Tutorial 10). Mengapa myportfolio_mobile menggunakan TokenAuthentication sementara SessionAuthentication tetap diaktifkan pada backend Django?__
SessionAuthentication menyimpan status login pengguna di sisi server dan mengandalkan cookie peramban beserta token CSRF pada setiap permintaan, sehingga cocok untuk aplikasi web yang berjalan di browser. Sebaliknya, TokenAuthentication bersifat stateless: setelah login berhasil melalui /api/v1/auth/token/, server memberikan satu string token unik yang disimpan aplikasi dan dikirim lewat header Authorization: Token <key> pada setiap operasi tulis. Aplikasi myportfolio_mobile menggunakan TokenAuthentication karena klien mobile tidak mengelola cookie dan mekanisme CSRF selayaknya peramban web, serta lebih praktis menyisipkan header autentikasi secara eksplisit pada setiap permintaan HTTP. Di sisi lain, SessionAuthentication tetap diaktifkan di backend Django agar aplikasi web portofolio dan halaman Django Admin tetap dapat diakses melalui browser seperti biasa.

4. __Jelaskan peran job build (very_good_workflows) dan build_apk dalam pipeline .github/workflows/main.yaml milikmu (termasuk pemeriksaan apa saja yang dijalankan very_good_workflows di balik layar). Mengapa berkas *.g.dart dimasukkan ke .gitignore meskipun CI membutuhkannya untuk menganalisis dan membangun aplikasi?__
Dalam pipeline .github/workflows/main.yaml, job build yang menggunakan very_good_workflows berperan sebagai pemeriksaan kualitas otomatis (Continuous Integration). Di balik layar, job ini menjalankan build_runner untuk menghasilkan file serialisasi JSON, memeriksa konsistensi format kode (dart format), melakukan analisis statis untuk mendeteksi potensi error (flutter analyze), serta menjalankan pengujian otomatis beserta pengecekan cakupan kode (code coverage). Setelah job build sukses, job build_apk berjalan untuk mengompilasi aplikasi menjadi berkas APK versi rilis (app-release.apk) yang sudah terhubung dengan API_BASE_URL produksi dan mengunggahnya sebagai artefak yang bisa diunduh di GitHub Actions. Meskipun CI membutuhkan berkas *.g.dart saat proses analisis dan kompilasi, berkas tersebut tetap dimasukkan ke .gitignore karena merupakan kode hasil generasi otomatis dari build_runner. Mengecualikannya dari Git menjaga riwayat commit tetap bersih dari ratusan baris kode mesin dan mencegah konflik penggabungan (merge conflict), karena CI maupun pengembang lain selalu dapat menghasilkan ulang berkas yang sama persis lewat perintah dart run build_runner build.

## AI Disclosure
### Tugas 7
    Untuk penggunaan gen ai pada tugas ini, saya menggunakan Gemini. Penggunaan ai hanya untuk memahami agar bisa menjawab beberapa pertanyaan reflektif.

### Tugas 8
    Untuk penggunaan gen ai pada tugas ini, saya menggunakan Gemini. Penggunaan ai bertujuan untuk diskusi bagaimana fix beberapa error yang saya temukan dan untuk memahami agar bisa menjawab beberapa pertanyaan reflektif.

### Tugas 9
    Untuk penggunaan gen ai pada tugas ini, saya menggunakan Gemini. Penggunaan ai bertujuan untuk diskusi bagaimana fix beberapa error yang saya temukan dan untuk memahami agar bisa menjawab beberapa pertanyaan reflektif.




