
# Exploratory Data Analysis (EDA)

**Exploratory Data Analysis** adalah proses untuk memahami data dengan menggunakan metode statistik, grafik, dan visualisasi data.

Teknik EDA dibagi menjadi dua, yaitu:
1. Secara graphical/visual --> lebih dominan
digunakan
2. Teknik kuantitatif --> metode analisis yang
menggunakan angka dan statistik untuk memahami
karakteristik dan hubungan dalam data# 

EDA melibatkan visualisasi data, perhitungan statistik deskriptif, dan identifikasi pola serta anomali.
Tujuan utama EDA adalah untuk mendapatkan pemahaman yang mendalam tentang data sebelum melakukan analisis lebih lanjut seperti pemodelan atau pengambilan keputusan.

**Langkah-langkah Umum dalam EDA:**

1. Pemahaman Data: Memahami konteks bisnis, sumber data, dan variabel yang ada.

2. Pembersihan Data: Mengatasi data yang hilang, duplikat, atau tidak konsisten.

3. Visualisasi Data: Menggunakan berbagai jenis grafik untuk memvisualisasikan distribusi data, hubungan antar variabel, dan tren.

4. Statistik Deskriptif: Menghitung ukuran-ukuran seperti mean, median, modus, standar deviasi, dan korelasi.

5. Identifikasi Pola dan Anomali: Mencari pola yang menarik, tren, atau nilai ekstrim yang tidak biasa.

# Langkah-langkah EDA

**1. Load Data**
![Screenshot 2024-10-03 191242](https://github.com/user-attachments/assets/f394a736-86a8-42fe-8334-9a840211664d)
Menampilkan data, disini menggunakan data spotify yang paling banyak diputar

**2. Basic information about the dataset**
![Screenshot 2024-10-03 203552](https://github.com/user-attachments/assets/2db172e8-162c-415a-a19d-492126ee5e5a)
fungsi data.head() untuk menampilkan bagian 5 data teratas 

![image](https://github.com/user-attachments/assets/66e1494d-93d5-48b2-ba04-fced4a5dac4a)
fungsi data.tail() untuk menampilkan bagian 5 data terbawah

**3. Cek nilai duplikat, nilai unik**
![Screenshot 2024-10-03 204542](https://github.com/user-attachments/assets/e9ef304e-7ac3-4e76-81b7-dc7d143231c9)
Mengecek nilai duplikat

![image](https://github.com/user-attachments/assets/6d78e849-6563-424d-8703-e189f126cff6)
Nilai Unik

**4. Visualisasikan jumlah nilai unik**
![image](https://github.com/user-attachments/assets/8a2437db-7f95-41b5-a91e-4ca971231c9f)
Setiap kolom memiliki jumlah nilai unik yang berbeda-beda, menunjukkan keragaman dalam karakteristik data.

Kolom dengan nilai unik tertinggi:

* "track_name" memiliki jumlah nilai unik tertinggi (sekitar 800), menunjukkan keberagaman lagu dalam dataset.

* "artist_name" juga memiliki jumlah nilai unik yang tinggi (sekitar 750), mengindikasikan banyaknya artis berbeda dalam data.

* "released_year", "released_month", dan "released_day" memiliki jumlah nilai unik yang relatif rendah

Kolom "in_spotify_playlists", "in_apple_playlists", dll., memiliki jumlah nilai unik yang bervariasi, menunjukkan perbedaan dalam popularitas lagu di berbagai platform.

Dataset ini sangat kaya dan beragam, mencakup berbagai aspek lagu mulai dari informasi dasar (judul, artis) hingga metrik popularitas dan karakteristik audio. Variasi dalam jumlah nilai unik menunjukkan potensi untuk analisis yang mendalam tentang tren musik, popularitas, dan karakteristik audio di berbagai platform dan waktu.

**5. Menemukan null values**
![image](https://github.com/user-attachments/assets/bac6ce21-7efe-4c5b-b679-cfca6a841b06)


**6. Replace semua null values**
![image](https://github.com/user-attachments/assets/4bc0d845-91e0-4040-90ec-32074e8da57e)


**7. Mengetahui tipe data dari dataset yang sedang diekplorasi untuk mempermudah proses**
![image](https://github.com/user-attachments/assets/cd182b3e-0f67-43b6-9f34-9a809c1615d0)

**8. Filter data**
![image](https://github.com/user-attachments/assets/2c0fd47b-2dc2-40f3-ba6d-2c5acc4d8e6f)
Filter data berdasarkan Key A pada data spotify
Fungsi tersebut digunakan untuk menyaring dataset musik berdasarkan kriteria tertentu

**9. Create a box plot**
![image](https://github.com/user-attachments/assets/435b58af-b601-4c2d-9cec-7ab4b395b7c5)
Untuk variabel "durasi lagu" dan "danceability"
Untuk  durasi lagu yang sebagian besar lagu memiliki durasi antara 3-4 menit, dengan beberapa lagu yang jauh lebih panjang (outlier).

Untuk daceability, Nilai danceability cenderung terpusat di sekitar nilai tengah, menunjukkan bahwa sebagian besar lagu memiliki tingkat danceability yang sedang.

Terdapat variasi yang signifikan antar variabel. Beberapa variabel seperti 'in_spotify_playlists' dan 'in_apple_playlists' menunjukkan rentang nilai yang sangat luas, mengindikasikan perbedaan besar dalam popularitas lagu-lagu di platform streaming.

Banyak variabel menunjukkan distribusi yang tidak normal atau asimetris. Misalnya, 'speechiness_%' dan 'instrumentalness_%' memiliki median yang rendah dengan banyak outlier di atas, menunjukkan bahwa sebagian besar lagu memiliki nilai rendah untuk fitur-fitur ini, tetapi ada beberapa lagu dengan nilai sangat tinggi.

Hampir semua variabel memiliki outlier, yang ditunjukkan oleh titik-titik di luar whisker. Ini menandakan adanya lagu-lagu atau artis dengan karakteristik yang sangat berbeda dari mayoritas dalam dataset.

Variabel 'released_year' menunjukkan bahwa dataset mencakup rentang waktu yang luas, dengan mayoritas lagu dirilis antara tahun 1960-2020, namun ada beberapa outlier dari era sebelumnya.

Variabel seperti 'danceability_%', 'energy_%', dan 'valence_%' memiliki distribusi yang relatif merata, menunjukkan keragaman dalam karakteristik musikal lagu-lagu dalam dataset.

'bpm' (beats per minute) menunjukkan distribusi yang relatif normal, dengan mayoritas lagu berada dalam rentang tempo tertentu.
Dataset ini mencakup koleksi lagu yang beragam dari berbagai era, dengan variasi besar dalam karakteristik musikal dan popularitas.

**10. Correlation**
![Screenshot 2024-10-03 231408](https://github.com/user-attachments/assets/8eb39a13-6709-4ed7-9a28-fd129d507956)
Warna yang lebih merah menunjukkan korelasi positif yang lebih kuat.

Warna yang lebih biru menunjukkan korelasi negatif yang lebih kuat.

Warna putih atau dekat putih menunjukkan tidak ada korelasi atau korelasi yang sangat lemah.

Disini terlihat bahwa ada korelasi yang kuat antara variabel 'danceability' dan 'energy'. Ini menunjukkan bahwa lagu-lagu yang mudah untuk diajak menari cenderung memiliki energi yang tinggi. Selain itu, terdapat korelasi negatif yang signifikan antara 'acousticness' dan 'energy', yang mengindikasikan bahwa lagu akustik cenderung memiliki energi yang lebih rendah. Hasil ini sejalan dengan intuisi kita tentang karakteristik musik populer."



        

