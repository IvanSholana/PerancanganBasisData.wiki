# Definisi Pemodelan Data
Model data adalah sebuah struktur yang mendasari basis data berupa alat konseptual yang mendeskripsikan data, hubungan antar data, dan batasan-batasan dari data. Pemodelan data digunakan karena memiliki beberapa manfaat seperti : 
1. Mengurangi kesalahan dalam pengembangan perangkat lunak.
2. Efisiensi kecepatan dalam mendesain dan membuat basis data.
3. Mencipatakan konsistensi dalam dokumentasi data dan seluruh sistemnya.
4. Mempermudah pemahaman terhadap database.
Secara umum, pemodelan data terbagi menjadi 3 kelompok yaitu `Object-Based Data Model`, `Record-Based Data Model`, dan `Pyhsical Data Model`.

![](https://i0.wp.com/why-change.com/wp-content/uploads/2020/11/concept-model.png?resize=800%2C420&ssl=1)

# Object-Based Data Model
Object based data model merupakan pemodelan data yang memiliki konsep-konsep objek di dalamnya seperti `entitas`, `atribut`, dan `relasi` atau hubungan antar entitas. Selain itu juga terdapat penggunaan konsep `encapsulasi` atau suatu objek seakan berupa sebuah kapsul berisikan komponen data sehingga satu objek akan terpisah satu sama lain. Pada Object based data model, terbagi kembali menjadi 3 jenis data model yaitu `Entity Relationship Model` , `Semantic Data Model`, dan `Object Oriented Data Model`
* ## Entity Relationship Model
     `ER Model` merupakan model data yang mendeskripsikan data berdasarkan `entity`, `atribut` dan `relationship`
     * Entity merupakan sebuah keberadaan sesuatu secara fisik atau konseptual yang berada di dunia nyata. Contoh `Entity` secara fisik dapat berupa mahluk atau benda, dan contoh `Entity` secara konseptual dapat berupa sebuah pekerjaan, kursus, atau mata pelajaran.
     * Atribut merupakan sebuah properti atau ciri yang dimiliki dan mendiskripsikan sebuah `entity`. Atribut memiliki beberapa tipa yang terdiri dari : 
       1. `Composite Atribute`, merupakan atribut yang dapat dibagi menjadi beberapa atribut atau terdiri dari beberapa atribut. Contohnya adalah atribut nama yang dapat memiliki atribut nama depan, nama belakang, dan nama tengah.
       2. `Simple Atribute`, merupakan atribut yang tidak dapat dibadi lagi. Contoh simple atribut adalah umur.
       3. `Single Valued Atribute`, merupakan atribut yang hanya dapat memiliki satu buah nilai atau _value_. Contoh single value atribute adalah umur.
       4. `Multi Valued Atribute`, merupakan atribut yang dapat memiliki lebih dari satu nilai atau _value_. Contoh multi valued atribute adalah gelar.
       5. `Derived Atribute`, merupakan atribut yang nilai atau _valuenya_ dapat diambil dari atribut lain. Contoh dari derived atribute adalah umur yang nilainya dapat diambil dari atribut tanggal lahir.
       6. `Stored Atribute`, merupakan atribut asal dari nilai milik derived valued atribute.
       7. `Complex Atribute`, merupakan atribut yang memiliki multi valued atribut yang dilambangkan dengan tanda `{}` dan composite atribut yang dilambangkan dengan `()`. Contoh : `{CollageDegree(Collage, Year, Degree, Field)}`.
       8. `Key Atribute`, merupakan atribut yang memiliki nilai yang uniqe dan bertugas untuk membedakan satu data dengan data yang lain.
* ## Semantic Data Model
     `Semantic Data Model` merupakan pemodelan data yang mirip dengan `ER Model`, namun dalam relasinya ditambahkan penjelasan mengenai keterhubungan yang terjadi antara `entity` dengan `entity` lainnya.

     ![](https://study.com/cimages/multimages/16/0e671e99-7522-4ad4-80ee-14b3c0d0c2ac_semantic_model_example.png)

* ## Object Oriented Data Model
     `Object Oriented Data Model` adalah pemodelan data yang berorientasikan terhadap objek untuk merepresentasikan struktur model datanya. Oleh karena itu, dalam pemodelannya `object oriented data model` menggunakan `object`, `atribut`, `class`, dan `method` dalam struktur model datanya. Selain itu, juga terdapat konsep/metode seperti `encapsulation` dan `inheritence`.

     ![](https://media.geeksforgeeks.org/wp-content/uploads/20201224205618/oo.png)

# Record Based Data Model
Pemodelan data yang menggunakan `record` atau baris kolom untuk menjelaskan hubungan antar datanya. Dalam `record based data model` terdapat beberapa tipe pemodelannya, yaitu : 
* ## Model Hirarki 
     Dalam pemodelan data menggunakan model hirarki, digunakan pemodelan hubugan antar data secara bertingkat dalam bentuk pohon atau `tree` dan tiap-tiap datanya digambarkan dalam bentuk `node`. Dalam model hierarki `node` dengan kedudukan tertinggi disebut dengan `root` dan `node` yang lebih tinggi dari `node` lainnya dan masih ada keterhubungan disebut `parrent` sedangkan yang lebih rendah disebut `child`. Dalam pemodelan hirarki relation yang dapat terjadi hanyalah `one-to-one` dan `one-to-many` sehingga dengan metode ini dapat terjadi _redudancy_ data.

   ![](https://media.geeksforgeeks.org/wp-content/uploads/20210628203735/gfg-660x293.PNG)

* ## Model Jaringan 
     Dalam pemodelan ini mirip dengan `model hirarki` namun menyelesaikan permasalahan _redudancy_ data yang terjadi karena menerapkan metode relasi `many-to-many`.

   ![](https://media.geeksforgeeks.org/wp-content/uploads/20200727113000/network.png)

* ## Model Relasional 
     Model data ini merepresentasikan data dalam kumpulan tabel. Tabel di dalam relasional model disebut juga dengan `relation`, sehingga model relasional merepresentasikan data dalam bentuk kumpulan relasi. Tiap tabel terdiri dari baris dan kolom. Kolom disebut dengan `atributes` dan baris disebut dengan `tuple`. Selain itu juga terdapat istilah `domain` yaitu rentang nilai yang dapat digunakan untuk sebuah atribut dan entity. 
- Contoh dari `domain` adalah : Untuk menyusun sebuah nama maka domainnya adalah seluruh character alfabet yang memungkinkan untuk menyusun string dari nama.
  
     Kemudian juga terdapat `atomic value` yaitu nilai yang tidak dapat dibagi lagi, `atomic value` mirip dengan `simple atribute`. Kemudian adalah `relation schema` yang merupakan deskripsi dari `relation` atau tabel, dinotasikan dengan `R` untuk nama dari `relation schema` dan `(A1,A2,....An)` untuk list dari atributnya dan terdapat juga istilah `degree` atau jumlah dari atribut suatu relation. 
- Contoh Relation Schema : `Student(Name,NIM,IPK)`, memiliki `degree 6`.

  Istilah lain yang terdapat di dalam relational data model adalah `kardinasilatas` atau jumlah dari `tuple` pada sebuah `relation`. Contoh dari `kardinalitas` adalah sebagai berikut :

  | NO |NAMA LENGKAP|
  | -- | ---------- |
  | 1 | IVAN SHOLANA |
  | 2 | SOEHARTO |
  | 3 | JOKO WIDODO |
  | 4 | MEGA WATI |

  Pada `relation` di atas nilai dari `kardinalitas` adalah **4** karena jumlah dari `tuple` adalah 4. Terdapat juga istilah `Relation of Schema` atau kumpulan relation dan schema dari sebuah `relational database`. Berikut merupakan contoh dari Relational Database secara keseluruhan : 

  ![](https://marcusvieiratech.files.wordpress.com/2019/05/screenshot-2019-05-28-at-23.23.05.png)
## ER Diagram (Entity Relationship Diagram)
ER Diagram merupakan diagram yang digunakan untuk melakukan pemodelan data dalam metode Entity Relationship Model. Dalam diagram ini, unsur-unsur penyusun pemodelan data disimbolkan menggunakan bentuk bangun dasar sebagai berikut : 
1. Entintas, merupakan segala sesuatu yang datanya dapat disimpan yang terdiri dari bentuk fisik atau sebuah konsep. Dalam ERD entitas disimbolkan dengan bentuk persegi panjang. Entitas secara tingkatan terbagi menajadi 2 yaitu : `entity super type` yang merupakan perent dari `entity sub type` yang merupakan child. Kemudian, secara sifat entity juga terbagi menjadi `entitas reguler` yang keberadaannya tidak bergantung pada entitas lain, sebaliknya `entitas dependen` memiliki ketergantungan dengan entitas lain. 
   
   ![](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/erd-symbols/Entity.PNG)

2. Atribut, merupakan keterangan atau ciri yang mendekripsikan sebuah entitas. Atribut merupaka bagian yang disimpan di dalam sebuah entitas. Pada ERD, atribut disimbolkan dengan `elips`. 
    
   ![](https://www.conceptdraw.com/How-To-Guide/picture/erd-symbols-and-meanings/ERD-Symbols-Attribute.png)

3. Relationship, merupakan hubungan antar satu atau lebih entitas. Pada ERD, `relationshop` disimbolkan dengan bentuk belah ketupat.
 
   ![](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/erd-symbols/RelationshipShape.PNG)
   
   Pada ERD, relationship terbagi menjadi beberapa macam yaitu antara lain
   1. One-to-One, hubungan antar entity dengan satu entity hanya dapat terhubung dengan satu entity lain. Contoh : Satu orang hanya dapat memiliki satu pasport.
      
      ![](https://i0.wp.com/tutorialwing.com/wp-content/uploads/2018/12/tutorialwing-dbms-one-one-er-connectivity.png?resize=732%2C193&ssl=1)  
 
   2. One-to-Many dan Many-to-One, hubungan antar entity dengan satu entity dapat terhubung dengan banyak entity lain, namun entity lain tersebut hanya dapat terhubung dengan satu entity saja. Contoh : Satu dosen dapat mengajar banyak mata kuliah, namun satu mata kuliah hanya dapat diajar oleh satu dosen.

      ![](https://pinhome-blog-assets-public.s3.amazonaws.com/2021/11/erd-one-to-many.jpg)

   3. Many-to-Many, hubungan antar entity yang mana antar entity dapat terhubung lebih dari satu entity. Contoh : Satu jenis barang dapat dipesan oleh banyak customer dan customer dapat memesan banyak jenis barang.
     
      ![](https://pinhome-blog-assets-public.s3.amazonaws.com/2021/11/erd-many-to-many.jpg)

Berikut merupakan contoh diagram ERD secara lengkap : 

![](https://www.learncomputerscienceonline.com/wp-content/uploads/2020/11/Entity-Relationship-Diagram-.jpg)