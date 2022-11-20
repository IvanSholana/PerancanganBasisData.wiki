# Query Language
`Query language` adalah bahasa/perintah yang digunakan oleh user sebagai request kepada `DBMS` untuk mengambil data yang diinginkan dari database dan menyediakannya kepada user. Selain itu `Query Language` juga digunakan untuk melakukan 4 operasi utama dalam DBMS yaitu `CRUD (Create, Read, Update, dan Delete)`. Terdapat 2 jenis Query Language, yaitu `Procedural Query` dan `Non Procedural Query`. 
# Procedural Query
`Procedural Query Language` merupakan query language yang mana user menuliskan data apa yang diinginkan dan bagaimana cara mendapatkannya. Contoh ilustrasi dari `Procedural Query Languange` adalah _dirimu meminta teh kepada seseorang. Pada saat meminta dirimu juga menjelaskan cara membuat sebuah teh, dari merebut air hingga membawa teh tersebut ke dirimu_. Contoh dari `Procedural Query Language` adalah `Aljabar Relasional`.
## Aljarbar Relasional
* **Selection Operator (σ)**

  `Selection Operator` merupakan operator unary yang digunakan untuk menampilkan data yang diinginkan. Berikut merupakan penulisan dari Selection Operator (σ) :
   `σ<selection_condition>(R)`. Contoh penggunaan dari selection operator adalah sebagai berikut :
   
    | NIM |NAMA LENGKAP|IPK|  
  | -- | ---------- |---|
  | 1 | IVAN SHOLANA | 4.0 |
  | 2 | SOEHARTO |  4.0 |
  | 3 | JOKO WIDODO |  3.9 |
  | 4 | MEGA WATI |  2.0 |

  Kita ingin menampilkan keseluruhan data dengan IPK 4 dan NIM lebih dari 1 pada relasi di atas dengan nama relasi **MAHASISWA**. Maka dengan begitu penulisan selection operator untuk menghasilkan hasil tersebut adalah sebagai berikut : 
  `σ<NIM > 1 and IPK = 4.0>(MAHASISWA)` dengan menggunakan syntax berikut, maka akan dihasilkan relasi baru sebagai berikut : 

   | NIM |NAMA LENGKAP|IPK|  
  | -- | ---------- |---|
  | 2 | SOEHARTO |  4.0 |

* **Projection Operator (π)**

    `Projection Operator` adalah operator yang digunakan untuk menampilkan list dari atribut/kolom yang diinginkan dari sebuah tabel/relationn. Berikut merupakan syntax dari `Projection Operator` : 
    `π<attribute list>(R)`. Contoh dari penggunaan `Projection Operator` adalah sebagai berikut : 

  | NIM |NAMA LENGKAP|IPK|  
  | -- | ---------- |---|
  | 1 | IVAN SHOLANA | 4.0 |
  | 2 | SOEHARTO |  4.0 |
  | 3 | JOKO WIDODO |  3.9 |
  | 4 | MEGA WATI |  2.0 |

  Kita ingin menampilkan 2 dari 3 atribut pada relasi **MAHASISWA** di atas, yaitu **NIM** dan **NAMA LENGKAP**. Untuk melakukan hal demikian, maka penulisan dari `Projection Operator` adalah sebagai berikut : `π<NIM,NAMA LENGKAP>(MAHASISWA)`. Dengan demikian, maka hasil dari syntax tersebut adalah relasi baru berikut : 

  | NIM |NAMA LENGKAP|  
  | -- | ---------- |
  | 1 | IVAN SHOLANA |
  | 2 | SOEHARTO | 
  | 3 | JOKO WIDODO | 
  | 4 | MEGA WATI |  

* **Union Operator (U)** 
    
    `Union Operator` adalah operator yang digunakan untuk membentuk dan menampilkan sautu relasi baru yang merupakan hasil penggabungan 2 atau lebih relasi. Pada operator ini terdapat syarat yang harus dipenuhi, yaitu jumlah atribut atau degreenya harus sama dan domain dari atribut tersebut juga harus sama. Selain itu, `union operator` ini juga memiliki sifat menghilangkan redudansi data pada relasi baru. Contoh dari penggunaan `Union Operator` adalah sebagai berikut : 

  | A | B |  
  | -- | -- |
  | a | b |
  | e | f | 
  | a | d |   

  | A | B |  
  | -- | -- |
  | c | d |
  | a | d | 
  | e | f |

  Dengan menggunakan `R1 U R2`, maka relasi baru yang akan dihasilkan adalah sebagai berikut :   

  | A | B |  
  | -- | -- |
  | a | b |
  | e | f | 
  | a | d |
  | c | d |

  Pada relasi baru yang terbentuk, dapat dilihat tuple dengan nilai e dan f mengalami redudansi atau terdapat pada R1 dan R2, sehingga pada relasi baru tuple tersebut hanya ditampilkan sekali atau redudansinya dihilangkan.

## Kalkulus Relasional
