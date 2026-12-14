<img width="100" height="100" alt="Twinkle logo" src="https://upload.wikimedia.org/wikipedia/commons/4/47/Twinkle_logo.svg" align="right"/>

# Twinkle ![Linter](https://github.com/wikimedia-gadgets/twinkle/workflows/Linter/badge.svg)

Catatan: Ini adalah fork dari [AzaToth's Twinkle](https://github.com/azatoth/twinkle/), dan salinan dari [Twinkle rekan kontributor](https://github.com/kenrick95/twinkle-idwiki) untuk penggunaan Wikipedia Indonesia.

Twinkle adalah sebuah aplikasi JavaScript yang memberikan pengguna Wiki sebuah cara cepat melakukan tugas umum, seperti menominasi halaman dan membersihkan vandalisme.

Lihat [Wikipedia:Twinkle][] di Wikipedia Indonesia untuk informasi lanjutan.

[AzaToth][] adalah penulis asli dan pengurus dari alat ini, seperti halnya pustaka gawai `morebits.js`, yang membentuk dasar untuk kebanyakan skrip Wikipedia dan alat menyunting sebagai tambahan ke Twinkle.

## Bagaimana cara untuk melaporkan sebuah galat atau permintaan fitur

Jika anda tidak yakin dalam mengalami galat Twinkle, anda diharapkan untuk berbicara terlebih dahulu di [Pembicaraan Wikipedia:Twinkle][Wikipedia:Twinkle], penyunting lainnya akan membantumu.  Galat dapat diisi disini atau di [Pembicaraan Wikipedia:Twinkle][Pembicaraan wikipedia:Twinkle]. Untuk permintaan fitur sederhana atau perubahan (mis., sebuah templat dihapus atau dinamakan ulang) bukalah sebuah ''isu'' atau ''pull request'' disini, untuk perubahan signifikan, tolong diskusikan di [Pembicaraan Wikipedia:Twinkle][] dan halaman-halaman relevan lainnya terlebih dahulu untuk memastikan adanya konsensus mengenai perubahan tersebut dan untuk mendapatkan masukan dari komunitas yang lebih luas. Jika Anda yakin telah menemukan masalah keamanan, ikuti panduan di [SECURITY.md](./SECURITY.md).

Jika anda tetarik untuk berkontribusi, mengagumkan! Lihat [CONTRIBUTING.md](CONTRIBUTING.md) untuk memulai!

## Struktur dari repositori ini

* `morebits.js`: Pustaka utama yang digunakan Twinkle dan kebanyakan skrip lainnya. Berisi kode untuk berinteraksi dengan API MediaWiki, tampilan formulir dan dialog, membuat catatan status, dan melakukan hal-hal lainnya. Kebanyakan dari kode ini bukan hanya untuk Twinkle.
* `twinkle.js`: Kode khusus Twinkle umum, sebagian besar terkait dengan preferensi dan menampilkan Twinkle di UI. Yang penting, kode ini berisi serangkaian preferensi bawaan Twinkle.
* `modules`: Berisi modul Twinkle individual. Deskripsi untuk modul ini dapat ditemukan di komentar header atau di [Dokumentasi Twinkle][Dokumentasi Twinkle]. Modul `twinkleconfig.js` memberdayai [panel preferensi Twinkle][WP:TWPREFS].

[select2][select2] ditambahkan dibawah [lisensi MIT](https://github.com/select2/select2/blob/develop/LICENSE.md).

[Wikipedia:Twinkle]: https://id.wikipedia.org/wiki/Wikipedia:Twinkle
[AzaToth]: https://en.wikipedia.org/wiki/User:AzaToth
[Pembicaraan Wikipedia:Twinkle]: https://id.wikipedia.org/wiki/Pembicaraan_Wikipedia:Twinkle
[Dokumentasi Twinkle]: https://id.wikipedia.org/wiki/Wikipedia:Twinkle/doc
[WP:TWPREFS]: https://id.wikipedia.org/wiki/Wikipedia:Twinkle/Preferences
[select2]: https://github.com/select2/select2
