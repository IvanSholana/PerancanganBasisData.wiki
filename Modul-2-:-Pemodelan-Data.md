# Definisi Pemodelan Data
Model data adalah sebuah struktur yang mendasari basis data berupa alat konseptual yang mendeskripsikan data, hubungan antar data, dan batasan-batasan dari data. Pemodelan data digunakan karena memiliki beberapa manfaat seperti : 
1. Mengurangi kesalahan dalam pengembangan perangkat lunak.
2. Efisiensi kecepatan dalam mendesain dan membuat basis data.
3. Mencipatakan konsistensi dalam dokumentasi data dan seluruh sistemnya.
4. Mempermudah pemahaman terhadap database.
Secara umum, pemodelan data terbagi menjadi 3 kelompok yaitu `Object-Based Data Model`, `Record-Based Data Model`, dan `Pyhsical Data Model`.

![](https://i0.wp.com/why-change.com/wp-content/uploads/2020/11/concept-model.png?resize=800%2C420&ssl=1)

# Object-Based Data Model
Object based data model merupakan pemodelan data yang memiliki konsep-konsep objek di dalamnya seperti `entitas`, `atribut`, dan `relasi` atau hubungan antar entitas. Selain itu juga terdapat penggunaan konsep `encapsulasi` atau suatu objek seakan berupa sebuah kapsul berisikan komponen data sehingga satu objek akan terpisah satu sama lain. Pada Object based data model, terbagi kembali menjadi 3 jenis data model yaitu `Entity Relationship Model` , `Semantic Data Model`, dan `Binary Model`
* ## Entity Relationship Model
`ER Model` merupakan model data yang mendeskripsikan data berdasarkan `entity`, `atribut` dan `relationship`
* Entity merupakan sebuah keberadaan sesuatu secara fisik atau konseptual yang berada di dunia nyata. Contoh `Entity` secara fisik dapat berupa mahluk atau benda, dan contoh `Entity` secara konseptual dapat berupa sebuah pekerjaan, kursus, atau mata pelajaran.
* Atribut merupakan sebuah properti atau ciri yang dimiliki dan mendiskripsikan sebuah `entity`. Atribut memiliki beberapa tipa yang terdiri dari : 
1. Composite Atribute, merupakan atribut yang dapat dibagi menjadi beberapa atribut atau terdiri dari beberapa atribut. Contohnya adalah atribut nama yang dapat memiliki atribut nama depan, nama belakang, dan nama tengah.
2. Simple Atribute, merupakan atribut yang tidak dapat dibadi lagi. Contoh simple atribut adalah umur.
3. Single Valued Atribute, merupakan atribut yang hanya dapat memiliki satu buah nilai atau _value_. Contoh single value atribute adalah umur.
4. Multi Valued Atribute, merupakan atribut yang dapat memiliki lebih dari satu nilai atau _value_. Contoh multi valued atribute adalah gelar.
5. Derived Atribute. merupakan atribut yang nilai atau _valuenya_ dapat diambil dari atribut lain. Contoh dari derived atribute adalah umur yang dapat diambil nilainya dari atribut tanggal lahir.
6. Stored Atribute, merupakan atribut asal dari nilai milik derived valued atribute.
7. Complex Atribute  