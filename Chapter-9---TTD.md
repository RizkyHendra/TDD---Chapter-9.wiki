
### Technical Design Document [Game Incremental]
***
### Content version history

| Time                                      | Ver Author                    | Changes/improvement
-------------------------------------------------------------------------
| 05 – 10 – 2021  | 0.0 | Rizky Hendra Saputra	| Initial Document
---------------------------------------------------------------------------
| 07 - 10 - 2021  | 0.1 | Rizky Hendra Saputra    | Update Skill Boost Yellow Bird
----------------------------------------------------------------------------------
| 07 - 10 - 2021  | 0.2 | Rizky Hendra Saputra    | Update Skill Boom Earth Bird
-------------------------------------------------------------------------------------
| 07 - 10 - 2021  | 0.3 | Rizky Hendra Saputra    | Penambahasan Stage 1 - 3
--------------------------------------------------------------------------------------
| 08 - 10 - 2021  | 0.4 | Rizky Hendra Saputra    | Penambahan Musik dan Tampilan Mulai Game
----------------------------------------------------------------------------------------------

### 1. Introduction

Game Incremental merupakan sebuah game tap-tap game yang dimana player harus men tap-tap coin untuk bias mendapatkan coin dengan cepat namun coin tersebut bias di dapatkan secara Cuma-Cuma dengan menunggu per sekian detik untuk mendapatkan coin secara gratis. 

1.1. Purpose & Objective
Game Incremental ditargetkan untuk pemain yang sulit meluangkan waktunya untuk bermain game, terutama dengan game berjenis idle yang dapat dimainkan di sela waktu yang sangat sempit.
Target utama dalam game ini adalah untuk mendapatkan coin sebanyak-banyaknya untuk membuka achivment sesuai gold yang dibutuhkan.

1.2. Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut :
• Game idle yang akan berjalan di belakang layer
• Auto generate coin per sekian detik
• Membuka achivment dengan coin yang di butuhkan

### 2. Technical Overview

2.1. Target System Requirements
### Platform/OS: Android 4.1 API Level 16 RAM: 512MB 

2.2. Tools Used
### | Users	| Tool	| Use |
--------------------------
| Prog | Unity | Ver 2018.3.3f1 |
------------------------------
| Prog | Andoid Sdk | Jdk 2020.3 |
---------------------------------------

2.3. Engines & Middleware
di game ini dibuat menggunakan unity 2d game engine.

2.4. File Format
--------------------------------------
| File type | Extension | Description | 
--------------------------------------------
| Depedency | Meta | Tools | 
----------------------------------------
| Assets | .png | Image use in game |
----------------------------------------
| Code | .cs | Game Script |
-------------------------------------------

### 2.5	Technical Code
### 2.5.1	Technical specification
| Type	| Description |
----------------------------
| Platform  = Android Mobile |
--------------------------------
| Programming Language = C# |
-----------------------------------

### 3. Technical Feature

3.1. Fitur Tap-tap dan auto genetaye coin setiap per second
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Pada game, object coint harus di tap-tap agar mendapatkan coin yang lebih cepat sehingga dapat membuka achivment dengan cepat, ketika dimainkan

3.1.1	Impelementation 1 – Sprite Renderer
Di game object coin akan di berikan component sprite renderer. Komponen ini untuk dan mengontrol tampilannya secara visual dalam sebuah Scene untuk proyek 2D dan 3D.   
Source : https://docs.unity3d.com/Manual/class-SpriteRenderer.html

3.1.2	Solution 2
Membuat script yang akan membuat setiap coin di tap-tap akan menghasil kan coint sesuai jumplah uprade yang di upgrade di setiap achivment yang sudah di unlock.

3.1.3	Selected Implementation
Komponen Sprite Renderer merender Sprite dan mengontrol tampilannya secara visual dalam sebuah Scene untuk proyek 2D dan 3D.
Solusi yang dipilih dan alasannya

3.2	Auto Collect Coin Per sekian detik
Penjelasan fitur dan problem yang dihadapi, dan solusinya

3.2.1	Implementation 1 – Text
Component Text dati unity bias digunakan untuk membantu menampilkan kata-kata atau angka secara langsung di tampikan atau bisa dilakukan untuk memmunculkan sesuatu data yang dibuthkan dan di munculkan di component text dengan menggunakan di codingnya

3.2.2	Solution 2
Game object ini membantu untuk mengetahui sudah berapa auto collect coin yang akan didapatkan per sekian detik.

3.2.3	Selected Implementation
Inisiasi game object dengan image sangat digunakan untuk menggambarkan jumlah coin yang auto collect dengan bersifat terus menerus saat game dimainkan

### 4. Technical Design
4.1. Class Diagram
![Diagram](https://github.com/RizkyHendra/TDD---Chapter-9/blob/main/Untitled%20Diagram.drawio.png)

4.2	Activity Diagram
![Activity](https://github.com/RizkyHendra/TDD---Chapter-9/blob/main/CLASS%20DAN%20FLOW.drawio(1).png)

5  Reusable Codes 
Dokumentasikan seluruh reusable code dalam project bila ada. 
 
5.1 Object Pools module 
5.1.1 Description 
Modul ini digunakan untuk mengimplementasikan konsep object pooling. Misalkan object pooling untuk 
game object meteor pada Space Shooter tutorial Unity. Modul ini dapat menginisiasi objek sejumlah N 
(bergantung pada nilai yang dimasukkan oleh developer), kemudian menentukan apakah pools akan 
terus bertambah jika objek yang dibutuhkan melebihi jumlah objek yang terdapat dalam pools. Setelah 
objek selesai digunakan, maka objek akan dikembalikan ke dalam pools agar dapat digunakan untuk 
kebutuhan yang mendatang. 
 
Modul ini terdiri dari sebuah class bernama ObjectPools.cs. 

6. Referensi Project ada di  https://github.com/RizkyHendraSaputra/Firebase.git di brach local dan cloud


 
