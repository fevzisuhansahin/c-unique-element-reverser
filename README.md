# C ile Dizideki Benzersiz Elemanları Bulup Ters Çevirme
*(Find and Reverse Unique Elements in an Array with C)*

---

### Açıklama / Description

**🇹🇷 Türkçe:**
Bu proje, kullanıcı tarafından girilen bir tam sayı dizisindeki tekrar etmeyen (benzersiz) elemanları tespit eden ve bu benzersiz elemanlardan oluşan yeni diziyi tersine çevirerek ekrana yazdıran bir C konsol uygulamasıdır. Program, temel C dil bilgisi, dizi manipülasyonu ve döngü kontrolü üzerine pratik yapmak için idealdir.

**🇬🇧 English:**
This project is a C console application that identifies the non-repeating (unique) elements in an integer array provided by the user. It then creates a new array consisting of these unique elements, reverses it, and prints the result to the screen. The program is ideal for practicing fundamental C language skills, array manipulation, and loop control.

---

### Kullanılan Teknolojiler / Technologies Used

*   **C** (Programlama Dili)
*   `stdio.h` (C Standart Girdi/Çıktı Kütüphanesi)

---

### Kurulum ve Çalıştırma / Installation and Usage

Projeyi yerel makinenizde derlemek ve çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

1.  **Depoyu klonlayın:**
    ```bash
    git clone https://github.com/fevzisuhansahin/c-unique-element-reverser.git
    ```

2.  **Proje dizinine gidin:**
    ```bash
    cd c-unique-element-reverser
    ```

3.  **Kodu derleyin (GCC veya uyumlu bir C derleyicisi ile):**
    ```bash
    gcc main.c -o unique_reverser
    ```

4.  **Programı çalıştırın:**
    ```bash
    ./unique_reverser
    ```

5.  **Program sizden dizinin boyutunu ve elemanlarını isteyecektir. Örnek bir çalışma:**
    ```
    Dizinin boyutunu giriniz: 7
    1. elemani giriniz: 10
    2. elemani giriniz: 20
    3. elemani giriniz: 10
    4. elemani giriniz: 30
    5. elemani giriniz: 40
    6. elemani giriniz: 20
    7. elemani giriniz: 30
    Benzersiz eleman dizisinin ters hali: 
    40302010
    ```

---

### Öğrenilenler & Amaç / What I Learned & Purpose

Bu proje, C dilinde temel algoritmaları ve veri yapılarını anlamak amacıyla yazılmıştır. Projenin ana öğrenme hedefleri şunlardır:

*   Değişken Boyutlu Dizi (Variable Length Array - VLA) kullanımını öğrenme.
*   Kullanıcıdan alınan verilerle bir diziyi dinamik olarak doldurma.
*   İç içe döngüler kullanarak bir dizide tekrar eden elemanları bulma ve filtreleme mantığını kavrama.
*   İki işaretçi (index) kullanarak bir diziyi yerinde (in-place) ters çevirme algoritmasını uygulama.
*   Dizi elemanlarını ve sayaç değişkenlerini (`counter`) doğru bir şekilde yönetme becerisi kazanma.
