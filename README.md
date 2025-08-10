# CAPSTONE MODULE 3
file Jupyter Notebook capstone project module 3 - Armand Marcell - JCDSOL-21
# Data Source
Data disediakan dari Purwadhika, data csv yang digunakan adalah: data_saudi_used_cars.csv
# Data Description
Dataset ini merupakan data yang diambil dari syarah.com, data ini merupakan data - data mobil bekas yang dijual di platform tersebut. 

Data ini memiliki 11 kolom yaitu: 
- Type           
- Region        
- Make           
- Gear_Type      
- Origin         
- Options        
- Year           
- Engine_Size    
- Mileage        
- Negotiable     
- Price          

# Problem and Goals
Baik konsumen maupun penjual, ketika ingin membeli / menjual mobil bekas tentu tidak ingin di "ripoff" atau ditipu. Sehingga tumbuh kebutuhan untuk dengan mudah mendapatkan harga rekomendasi tanpa bias/subjektifitas yang mendapatkan informasi hanya dari melihat data. Dalam project ini, saya mendapatkan dataset berisi jenis - jenis mobil bekas berserta harganya lalu membuat sebuah machine learning model untuk memprediksi harga berdasarkan feature tertentu

# Machine Learning
Metode machine learning yang digunakan adalah random forest regressor, karena:
- Fitur - Fitur yang terpilih adalah campuran kategorikal (Make, Gear_Type, Options) dan numerikal (Year, Engine_Size, Mileage) sehingga RFR dipilih karena bisa menghandle kategorikal dan numerikal secara bersamaan
- RFR mampu menangkap relasi non-linear secara alami
- RFR mengambil hasil median dari banyak decision trees sehingga lebih mampu meng-handle noise/outlier.

Fitur yang digunakan adalah semua kolom kecuali kolom (Type, Region, Origin).

- Type --> Tidak digunakan karena kolom Type diisi berdasarkan kolom "Make" (Kolom "Make" sendiri merupakan fitur yang terpakai dalam model).
- Region & Origin --> Tidak digunakan karena dinilai (secara pribadi) asal dari mobil nya tidak berpengaruh terhadap harga (dinilai lebih baik untuk melihat spesifikasi dari mobil nya sendiri).

