## Jenis Branch
Pada repo ini kita memiliki 4 jenis branch.

1. Master

    Branch ini digunakan untuk production / release. Branch ini berisi code yang telah melalui tahap pengembangan, testing dan telah di setujui oleh Product Manager.

2. Development

    Branch development awalnya dibuat dari branch master. Branch ini digunakan untuk proses pengembangan aplikasi. Branch ini merupakan branch terupdate pada sebuah repo.

3. Topic

    Branch topic dibuat dari branch development. Branch ini digunakan untuk mengerjakan feature atau bug. Sehingga penamaan branch ini memliki pola. 

    Pola yang akan digunakan yaitu:

    ````
    tipe_topic/nama_task
    ````

    Contoh: Kita akan mengerjakan sebuah task dengan nama Login page. Login page ini merupakan sebuah feature. Maka, nama branch topic yang kita buat adalah feature/login_page.

4. Hotfix

    Branch ini dibuat dari branch master. Branch ini digunakan untuk mengerjakan isu yang berhubungan dengan Release Candidate (RC). Format nama yang digunakan adalah 
    
    ````
    Hotfix-Nomor_Release
    ````