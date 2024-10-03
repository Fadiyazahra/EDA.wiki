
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

**5. Menemukan null values**
![image](https://github.com/user-attachments/assets/fa3a2dc9-dccd-4bdf-99d1-b4b06ad1a314)

**6. Replace semua null values**
![image](https://github.com/user-attachments/assets/4bc0d845-91e0-4040-90ec-32074e8da57e)


**7. Mengetahui tipe data dari dataset yang sedang diekplorasi untuk mempermudah proses**
![image](https://github.com/user-attachments/assets/cd182b3e-0f67-43b6-9f34-9a809c1615d0)

**8. Filter data**
![image](https://github.com/user-attachments/assets/2c0fd47b-2dc2-40f3-ba6d-2c5acc4d8e6f)
Filter data berdasarkan Key A pada data spotify

**9. Create a box plot**
![image](https://github.com/user-attachments/assets/435b58af-b601-4c2d-9cec-7ab4b395b7c5)

**10. Correlation**
![Screenshot 2024-10-03 231408](https://github.com/user-attachments/assets/8eb39a13-6709-4ed7-9a28-fd129d507956)
Warna yang lebih merah menunjukkan korelasi positif yang lebih kuat.
Warna yang lebih biru menunjukkan korelasi negatif yang lebih kuat.
Warna putih atau dekat putih menunjukkan tidak ada korelasi atau korelasi yang sangat lemah.
Disini terlihat bahwa ada korelasi yang kuat antara variabel 'danceability' dan 'energy'. Ini menunjukkan bahwa lagu-lagu yang mudah untuk diajak menari cenderung memiliki energi yang tinggi. Selain itu, terdapat korelasi negatif yang signifikan antara 'acousticness' dan 'energy', yang mengindikasikan bahwa lagu akustik cenderung memiliki energi yang lebih rendah. Hasil ini sejalan dengan intuisi kita tentang karakteristik musik populer."



        

