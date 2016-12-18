### 1. Aturan Penomoran

Aturan penomoran menggunakan kode seperti berikut
   ```
   AT_[versi]_[type][perubahan ke-]. 
   ```
Contoh: **AT_V1_Stable1**

Ket : 

Keyword | Description
------------ | -------------
versi | Penulisannya dengan menggabungkan singkatan versi (V) dan nomor (dari 1). sebagai contoh : V1. [versi] akan berubah ketika ada major change.
type | Merujuk pada tahapan rilis
perubahan ke- | Menggunakan angka (dari 1). Berubah ketika minor change.

### 2.  Tahapan rilis
Dalam tahap peningkatan versi/ sebelum rilis ada 2 tahapan yaitu Beta dan Stable

Keyword | Description
------------ | -------------
Beta | Pada tahapan ini, aplikasi yang dibangun masih dalam proses perbaikan/sudah perbaikan namun belum tahap pengujian
Stable | Pada tahapan ini, aplikasi yang dibangun sudah sesuai use case/requirement dan telah diuji

### 3.  Penamaaan

Penamaan disetiap rilis(versi yang berbeda) menggunakan nama **makanan/kue khas Minangkabau**.

### 4.  Standard Changelog
Perubahan release berisi detail changelog, format changelog sbb:
 1. Aspek yang diubah, misalnya : tampilan, security, database, dll
 2. Detail dari aspek yang diubah.

#### Contoh

```
    View :

    - update responsive profil page
    ket: untuk fix bug tidak dibuat dalam sub aspek yang diubah
```