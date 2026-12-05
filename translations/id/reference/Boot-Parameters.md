---
updated: 2026-12-04
---

# Parameter boot

## Cara menggunakan parameter boot

Edit baris perintah kernel di menu boot untuk mengubah satu kali boot. Pisahkan parameter dengan spasi. Setelah sistem dimulai, `cat /proc/cmdline` menunjukkan parameter yang diteruskan bootloader.

Baris yang sama mengontrol beberapa tahap. **initramfs** menemukan sistem, memilih modul, dan mengaktifkan penyimpanan persisten. **`minios-boot`** menerapkan kebijakan penyimpanan awal setelah root live dirakit. **`live-config`** mengonfigurasi sistem yang berjalan, termasuk akun dan jaringan kabel. Contohnya, `ip=` memberi tahu initramfs untuk menggunakan jaringan guna *memuat MiniOS*; gunakan `network-method=` untuk mengonfigurasi Ethernet *setelah MiniOS dimuat*. Menempatkan `from=` atau `perchdir=` di `LIVE_CONFIG_CMDLINE` sudah terlambat untuk mengubah sumber boot atau sesi.

### Syslinux

- Tekan <kbd>Esc</kbd> selama proses boot MiniOS untuk membuka menu boot.
- Tekan <kbd>Tab</kbd> untuk mengedit opsi boot.
- Masukkan parameter, lalu tekan <kbd>Enter</kbd> untuk memulai boot.

### GRUB

- Tekan <kbd>E</kbd> pada menu GRUB.
- Edit parameter boot di bagian akhir baris perintah.
- Tekan <kbd>F10</kbd> untuk boot dengan pengaturan baru.

## Parameter boot

Kolom aplikasi membedakan parameter yang biasanya diterima setiap kali boot dari pengaturan akun yang ditujukan untuk penyiapan awal. Dengan persistensi, komponen live-config biasanya hanya berjalan sekali; lihat [live-config](/reference/configuration/live-config).

Tabel ini merupakan referensi singkat. Prioritas sumber dan `from=` yang diterima dijelaskan di [Penemuan sistem Initrd](/reference/boot-process/System-Discovery), pemfilteran modul di [Pemuatan modul Initrd](/reference/boot-process/Module-Loading), pemilihan persistensi di [Persistensi Initrd](/reference/boot-process/Persistence-Internals), dan kombinasi yang didukung di [Mode boot](/using-minios/Boot-Modes).

### Live boot, sumber, dan persistensi

| Parameter | Aplikasi | Deskripsi | Contoh |
|---|---|---|---|
| `boot=live` | Live boot | Sertakan ini dalam entri boot kustom. Modul Dracut MiniOS menggunakannya untuk memilih root live, dan MiniOS `live-config` menggunakannya untuk mengaktifkan konfigurasi live. Ini tidak meminta persistensi. | `boot=live` |
| `from` | Setiap boot | Memuat data MiniOS dari direktori, jalur perangkat yang didukung, atau ISO. UUID, PARTUUID, dan format perangkat by-id tidak diuraikan. **`http://` saja** URL lebih diutamakan daripada `ip=` dan memulai [boot jaringan](/reference/boot-process/Network-Boot) melalui httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Pencarian lokal tanpa `from=` atau koneksi jaringan | Menunjukkan UUID sistem berkas dari perangkat boot yang diutamakan. MiniOS mencarinya menggunakan `blkid -U`, dengan mencoba pemetaan Ventoy yang aktif terlebih dahulu, lalu perangkat yang diutamakan, kemudian kandidat biasa. Ini bukan jalur UUID `from=` yang digunakan untuk pencarian. | `bootuuid=1234-ABCD` |
| `load` | Setiap boot | Mempertahankan kandidat `.sb` yang jalurnya cocok dengan ekspresi reguler extended yang tidak berjangkar; koma menjadi alternatif, dan rentang numerik naik menyeluruh memiliki perluasan khusus. Juga memfilter `toram=trim`. Ini dapat mengecualikan modul inti atau kernel dan menyebabkan sistem tidak dapat di-boot. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | Setiap boot | Mengecualikan kandidat yang jalurnya cocok dengan ekspresi reguler extended yang tidak berjangkar, termasuk dari `toram=trim`; diterapkan setelah `load` dan dapat mengecualikan modul inti atau kernel. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | Setiap boot | Menetapkan ekstensi bundle. Default: `sb`. Koordinasi kernel tetap menggunakan nama `.sb` literal, sehingga ekstensi kustom tidak dapat berkoordinasi dengan modul `01-kernel`. | `bext=mymod` |
| `timing` | Setiap boot | Mengaktifkan output waktu startup. | `timing` |
| `union` | Setiap boot | Memilih sistem berkas union. | `union=aufs`<br>`union=overlayfs` |
| `ip` | Setiap boot | Alamat statis untuk pengambilan data jaringan awal. Format: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (port HTTP PXE default **7529**). Nilai `from=http://...` literal lebih diutamakan daripada `ip=` dan menggunakan kolom alamatnya; jika tidak, nilai `ip=` apa pun yang tidak kosong akan memaksa pengunduhan data PXE dan melewati media lokal. Ini bukan konfigurasi NetworkManager untuk sesi. Lihat [Boot jaringan](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | Setiap boot | Ukuran cache httpfs dalam MiB untuk boot jaringan ISO HTTP (`from=http://…`). Lihat [Boot jaringan](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | Setiap boot | Membuka shell debug di akhir tahap initramfs. | `rd.break` |
| `perchdir` | Setiap boot | Memilih sesi persistensi bernomor atau suatu tindakan. `resume` membuka sesi kompatibel default; `setup` memilih backend penyimpanan secara interaktif, lalu membuat sesi bernomor baru; `new` langsung membuat sesi baru menggunakan pengaturan `perchmode`, enkripsi, kompresi, dan ukuran yang diminta atau default; `ask` menampilkan sesi tersimpan dan otomatis memulai penyiapan jika belum ada sesi. Pemilih numerik yang tidak ada dapat menggunakan default metadata; pemilih tersebut tidak memesan atau membuat nomor itu. Perangkat/lokasi atau `askdisk` memilih lokasi persistensi lain. Gunakan akhiran yang dipisahkan titik dua untuk jalur khusus. Tanpa parameter persistensi, MiniOS memulai sistem dalam keadaan bersih. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | Setiap boot | Ukuran kontainer logis untuk `dynfilefs`, `dynblk`, `vmdk`, dan `raw`; ini tidak berlaku untuk `native` atau `squashfs`. Angka tanpa satuan atau nilai `M`/`MB` dialokasikan dalam MiB; `G`/`GB` dan `T`/`TB` dikonversi menjadi 1000 dan 1.000.000 MiB. Tanpa ukuran eksplisit, sesi DynFileFS, DynBlk, dan VMDK yang dibuat oleh initrd menggunakan hingga 16 GiB dan mengurangi nilai default tersebut jika ruang pendukung yang tersisa setelah `perchreserve` lebih sedikit. Pemeriksaan kapasitas backend tetap berlaku. DynBlk memeriksa batas backend yang terpasang menggunakan `dynblk limits --format dynblk` (atau `--format vmdk` untuk VMDK); tidak ada batas maksimum terpisah sebesar 512 GiB. DynFileFS dan DynBlk mengalokasikan payload sesuai kebutuhan. Permintaan Raw dibatasi hingga 1.000.000 MiB dan oleh ruang yang tersedia setelah `perchreserve`; Raw dibatasi hingga 4000 MiB pada FAT32, baik dienkripsi maupun tidak. Kontainer Raw baru secara default berukuran 4000 MiB. Manajer Sesi MiniOS menetapkan ukuran default kontainer DynFileFS yang dibuat secara manual sebesar 4000 MiB dan DynBlk/VMDK sebesar 16 GiB. Lihat [Persistensi initrd](/reference/boot-process/Persistence-Internals) untuk perilaku memori dan penyimpanan backend. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | Setiap boot | Margin alokasi dan ambang peringatan ruang rendah dalam MiB. Nilai ini dikurangi saat menentukan ukuran kontainer baru atau yang diperbesar, tetapi bukan kuota saat runtime dan tidak mencegah penulisan berikutnya memenuhi perangkat. Default: 256; maksimum: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | Setiap boot | Mode penyimpanan persistensi.<br>`native` (default): direktori pada sistem berkas POSIX yang dapat ditulisi.<br>`dynfilefs`: kontainer FUSE yang dapat diperluas dengan format 600, termasuk pada FAT32, NTFS, atau exFAT.<br>`dynblk`: perangkat blok kernel format-1 terpisah yang didukung oleh berkas `volumeNNN.db` tipis; nomor `/dev/dynblkN` aktual dialokasikan secara dinamis dan beberapa volume dapat digunakan bersamaan.<br>`vmdk`: berkas `volume.vmdk` / `volume-sNNN.vmdk` sparse terpisah standar yang diekspos oleh driver DynBlk; tanpa kompresi. Memerlukan kemampuan initrd berversi `vmdk-session-v1`.<br>`raw`: image ext4 berukuran tetap.<br>`squashfs`: snapshot terkompresi yang diekstrak ke lapisan atas yang didukung oleh RAM. Penyiapan initrd hanya membuat metadata generasi nol; sistem yang berjalan membuat snapshot pertama sesuai kebutuhan atau saat dimatikan. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Hanya saat dibuat | Lapisan enkripsi opsional untuk `raw`, `dynfilefs`, `dynblk`, atau `vmdk` sesi baru. `perchencrypt=luks` memerlukan kemampuan initramfs berversi. Sesi yang sudah ada menentukan enkripsi hanya dari `luks-layer-v1`Sesi yang sudah ada menentukan enkripsi hanya dari `session_encryption[N]`, sehingga parameter ini tidak menafsirkan ulang atau mengonversinya. | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Hanya saat dibuat | Memilih kompresi backend DynBlk untuk sesi DynBlk yang baru dibuat: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, atau `842`. Codec kernel yang dipilih harus tersedia. Saat `perchencrypt=luks` membungkus DynBlk, MiniOS memaksa kompresi DynBlk ke `none`. VMDK tidak mendukung kompresi: boot mengabaikan codec non-`none` dengan peringatan. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | Setiap boot | Mengaktifkan jalur resume persistensi lama. Tidak seperti `perchdir=resume`, fitur ini tidak otomatis membuat pengganti yang kompatibel jika tidak ada sesi default yang dapat digunakan. | `perch` |
| `toram` | Setiap boot | Mengontrol penyalinan MiniOS **data sistem** ke RAM. `toram`kosong`full`; `trim` menyalin konfigurasi yang diperlukan dan kumpulan modul yang dipilih, tanpa menyertakan data sumber yang tidak terkait. Penyalinan persistensi dikontrol secara terpisah melalui `perchtoram`. Jika persistensi diminta dan `perchtoram` tidak ditentukan, mode `toram` apa pun akan menetapkan penyalinan persistensi ke `trim`. Hapus media hanya setelah memastikan bahwa sumber asli, loop, pemetaan, dan penyimpanan persistensi yang diperlukan telah dilepas dengan benar. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | Setiap boot dengan persistensi | `off` mempertahankan penyimpanan asli; `trim` menyalin sesi Raw, DynFileFS, DynBlk, VMDK, atau SquashFS yang dipilih; `full` menyalin semua kontainer/snapshot yang didukung beserta metadata yang sesuai. Default: `trim` dengan sistem `toram`, jika tidak `off`. Opsi ini tidak meminta persistensi dengan sendirinya. Data native tidak disalin: permintaan RAM native yang berhasil akan memulai kontainer kosong baru, kecuali saat reset, yang menonaktifkan penyalinan. Perubahan RAM harus disimpan ke penyimpanan asli yang dapat ditulis atau sebagai sesi baru. Diabaikan jika backend Plugin Persistensi Ventoy dipilih. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Untuk pembuatan native pada FAT32/NTFS/exFAT atau jika probe POSIX gagal, initrd memilih DynBlk jika tersedia dan diizinkan oleh Secure Boot; jika tidak, initrd memilih DynFileFS. Fallback ini tidak mengubah mode penyimpanan sesi yang sudah ada. Jika backend Persistence Plugin Ventoy dipilih, permintaan persistence menggunakan satu image ext4 tersebut, bukan sesi bernomor;`perchdir` pilihan sesi diabaikan. Lihat [Detail internal persistence](/reference/boot-process/Persistence-Internals).

Saat mount normal, helper DynFileFS saat ini otomatis mengonversi format 400 atau 500 menjadi 600 secara langsung jika ukuran split lama berupa bilangan genap MiB. Split dengan ukuran MiB ganjil ditolak tanpa perubahan. Tidak ada parameter boot untuk memilih format lama atau mengaktifkan konversi.

### Konsol, perangkat, dan layanan

| Parameter | Aplikasi | Deskripsi | Contoh |
|---|---|---|---|
| `text` | Setiap boot | Memulai dalam mode konsol teks. | `text` |
| `automount` | Setiap boot | Mengaktifkan pemasangan otomatis perangkat penyimpanan. | `automount` |
| `noautomount` | Peristiwa perangkat setelah startup | Membuat `minios-automount` mengabaikan peristiwa perangkat, bahkan ketika `automount` juga tersedia. Ini tidak menonaktifkan semua pemasangan: initramfs secara terpisah mencari teks `automount` (juga tersedia di `noautomount`) saat membuat `/etc/fstab`. | `noautomount` |
| `debug` | Setiap boot | Mengaktifkan diagnostik startup tambahan. | `debug` |
| `nozram` | Setiap boot | Menonaktifkan swap zram. | `nozram` |
| `zramsize` | Setiap boot | Menentukan ukuran swap zram dalam MiB. Jika tidak dicantumkan, MiniOS menghitungnya dari total RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | Setiap boot | Memilih `lzo`, `lzo-rle`, `lz4`, `lz4hc`, atau `zstd`; ketersediaannya bergantung pada kernel yang sedang berjalan. Jika tidak dicantumkan, nilai default kernel akan digunakan. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | Setiap boot | Menentukan target systemd default. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | Setiap boot | Mengaktifkan layanan systemd yang ditentukan saat boot. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | Setiap boot | Menonaktifkan layanan systemd yang ditentukan saat boot. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | Setiap boot | Menonaktifkan perubahan resolusi layar otomatis di mesin virtual. Resolusi default XFCE adalah 1280x800. | `novirtres` |
| `virtres` | Setiap boot | Menentukan resolusi layar XFCE di mesin virtual. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Konfigurasi aktif setelah root dirakit

Opsi ini digunakan oleh `live-config`. Tabel menggunakan nama singkat; [referensi konfigurasi aktif](/reference/configuration/live-config)menyediakan ejaan `live-config.`, variabel konfigurasi, dan kondisi khusus untuk tiap komponen. Mengirimkan opsi lagi tidak selalu menjalankan ulang komponen yang sudah selesai dalam sesi persisten.

| Parameter | Penerapan | Deskripsi | Contoh |
|---|---|---|---|
| `components` | Setiap boot | Hanya menjalankan komponen konfigurasi aktif yang tercantum, sesuai urutan komponen. | `components=hostname,user-setup,sudo` |
| `nocomponents` | Setiap boot | Menjalankan semua komponen konfigurasi aktif kecuali yang tercantum. | `nocomponents=anacron,apport` |
| `hostname` | Setiap boot | Mengatur hostname sistem. | `hostname=minios` |
| `username` | Penyiapan awal | Mengatur nama pengguna yang dibuat untuk login otomatis. | `username=live` |
| `user-default-groups` | Penyiapan awal | Mengatur grup default untuk pengguna yang dibuat. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Penyiapan awal | Mengatur nama lengkap pengguna yang dibuat. | `user-fullname="MiniOS Live User"` |
| `root-password` | Penyiapan awal | Mengatur password root dalam teks biasa. | `root-password=toor` |
| `root-password-crypted` | Penyiapan awal | Mengatur password root sebagai hash crypt. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Penyiapan awal | Mengatur password pengguna dalam teks biasa. | `user-password=live` |
| `user-password-crypted` | Penyiapan awal | Mengatur password pengguna sebagai hash crypt. | `user-password-crypted=$y$j9T$...` |
| `locales` | Setiap boot | Mengatur satu atau beberapa lokal sistem. | `locales=en_US.UTF-8` |
| `timezone` | Setiap boot | Mengatur zona waktu sistem. | `timezone=Europe/Berlin` |
| `keyboard-model` | Setiap boot | Mengatur model keyboard. | `keyboard-model=pc105` |
| `keyboard-layouts` | Setiap boot | Mengatur tata letak keyboard yang dipisahkan dengan koma. | `keyboard-layouts=us,de` |
| `keyboard-variants` | Setiap boot | Mengatur varian keyboard yang dipisahkan dengan koma dan sesuai dengan tata letaknya. | `keyboard-variants=,dvorak` |
| `keyboard-options` | Setiap boot | Mengatur opsi keyboard. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Penyiapan awal | Mencegah live-config memberikan hak istimewa sudo dan PolicyKit. | `noroot` |
| `noautologin` | Setiap boot | Mencegah live-config menyiapkan login otomatis di konsol dan antarmuka grafis; konfigurasi persisten yang sudah ada tidak dihapus. | `noautologin` |
| `nottyautologin` | Setiap boot | Hanya mencegah penyiapan login otomatis di konsol; konfigurasi persisten yang sudah ada tidak dihapus. | `nottyautologin` |
| `nox11autologin` | Setiap boot | Hanya mencegah penyiapan login otomatis di antarmuka grafis; konfigurasi persisten yang sudah ada tidak dihapus. | `nox11autologin` |
| `xorg-driver` | Setiap boot | Memilih driver Xorg alih-alih mendeteksinya secara otomatis. | `xorg-driver=nouveau` |
| `xorg-resolution` | Setiap boot | Mengatur resolusi Xorg alih-alih mendeteksinya secara otomatis. | `xorg-resolution=1920x1080` |
| `module-mode` | Setiap boot | Memilih `simple` atau `merged` [integrasi modul](/reference/configuration/live-config#module-integration-and-package-state). Mode `merged` juga menyegarkan pengguna dan cache. | `module-mode=merged` |
| `link-user-dirs` | Setiap boot | Menghubungkan direktori pengguna yang dikelola ke media MiniOS yang dapat ditulisi. Opsi ini tidak dapat digunakan bersamaan dengan `bind-user-dirs` dan tidak tersedia dalam mode `toram` apa pun atau saat sesi persistensi aktif dienkripsi dengan LUKS. Status enkripsi aktif ditentukan dari sesi yang berjalan, bukan dari permintaan pembuatan `perchencrypt` . | `link-user-dirs` |
| `bind-user-dirs` | Setiap boot | Melakukan bind mount direktori pengguna yang dikelola dari media MiniOS yang dapat ditulisi. Opsi ini memiliki pembatasan yang sama terkait `toram` dan enkripsi sesi aktif seperti `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | Setiap boot | Menentukan lokasi relatif terhadap media yang digunakan oleh `link-user-dirs` atau `bind-user-dirs`. Default: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | Setiap boot | Mengambil dan menjalankan hook dari sistem berkas, media live, atau URL yang didukung wget. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Pertimbangan keamanan

Baris perintah kernel berupa teks biasa dan biasanya terlihat di konfigurasi bootloader, `/proc/cmdline`, dan diagnostik. Jangan masukkan rahasia yang dapat digunakan kembali ke dalam `root-password=` atau `user-password=`. Utamakan parameter `*-crypted` yang sesuai, tetapi tetap perlakukan hash kata sandi yang terekspos sebagai informasi sensitif.

Hook dijalankan sebagai kode boot dengan hak istimewa. Sebuah `http://` hook tidak memiliki enkripsi transport maupun autentikasi server, sehingga siapa pun yang dapat mengubah jalur jaringan bisa menggantinya. Gunakan hanya konten dan mekanisme pengiriman yang tepercaya; jangan gunakan hook HTTP tanpa autentikasi untuk proses startup yang sensitif terhadap keamanan.

Lihat `man 7 bootparam` untuk parameter kernel Linux umum.

Untuk informasi terperinci tentang parameter live-config, lihat [live-config](/reference/configuration/live-config).

Untuk memuat MiniOS melalui jaringan (PXE dan HTTP ISO), lihat [Boot jaringan](/reference/boot-process/Network-Boot).

## Parameter cache dan log sesi persistence

| Parameter | Aplikasi | Deskripsi | Contoh |
|---|---|---|---|
| `log-storage` atau `live-config.log-storage` | Setiap boot dengan persistence tervalidasi | `persistent` (default) atau `volatile`. Dalam mode volatil, journald menggunakan hingga 32 MiB dan `/var/log` biasa menggunakan tmpfs 32 MiB. Diagnostik boot disimpan secara terpisah; dengan persistence tahan lama, diagnostik tetap tersimpan di media. Jika filesystem log RAM penuh, data tidak akan melimpah ke perangkat USB. | `log-storage=volatile` |
| `apt-cache` atau `live-config.apt-cache` | Setiap boot dengan persistence tervalidasi | `persistent` (default) atau `volatile` untuk `/var/cache/apt/archives`. Ukuran tmpfs adalah 256 MiB jika tersedia setidaknya 1 GiB, atau 512 MiB jika tersedia setidaknya 2 GiB. Swap selain zRAM menonaktifkannya; unduhan besar dapat memenuhinya. Daftar repositori dan status dpkg tetap berada di lapisan sesi. | `apt-cache=volatile` |
| `browser-cache` atau `live-config.browser-cache` | Setiap boot dengan persistence tervalidasi | `persistent` (default) atau `volatile`. Jika tersedia setidaknya 1 GiB dan tidak ada swap selain zRAM, direktori cache browser pengguna live standar menggunakan tmpfs bersama berukuran 512 MiB. Kebijakan Firefox terkelola menonaktifkan caching disk jika tidak ada berkas kebijakan lain. Profil dan cache lain yang tidak terkait tetap berada di lapisan sesi. | `browser-cache=volatile` |

Tiga parameter kebijakan penyimpanan diuraikan oleh `minios-boot` sebelum sistem init normal, **bukan** oleh pemilih persistence awal. Parameter tersebut tidak mengaktifkan `perch`. Agar dapat digunakan, aktivasi pada penyimpanan tahan lama atau sesi RAM yang dapat ditulisi dengan informasi `ram-origin` terlindungi harus berhasil; parameter ini tidak membuat perubahan RAM menjadi tahan lama tanpa menyimpannya. Initrd yang kompatibel mengiklankan `perch-storage-v1` di `/run/initramfs/etc/minios-initramfs-storage`. Configurator dan `config.conf` menyediakan pilihan yang sama; lihat [Performa](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) untuk batasan, prioritas, dan catatan terkait pemasangan browser.
