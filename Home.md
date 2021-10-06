Technical Design Document
 [Incremental Game]





















 
Content version history

Time	Ver	Author	Changes/improvement
05-10-2020	0.0	Yazed	Initial Document
			
			


 
Table of Content
Template Version history1
Content version history2
Table of Content3
1Introduction4
2Technical Overview4
2.1Target System Requirements4
2.2Tools Used4
2.3Engines & Middleware5
2.4File Format5
2.5Technical Code5
3Technical Feature5
3.1 Auto Collect System
3.2 Tap to collect gold
3.3 Upgrade Level Game
3.4 Unlock Resources
3.5 Achievement
3.6  Local Save
3.7 Cloud Save
4Technical Design6
4.1System Architecture6
4.2Class Diagram7
4.3Database Diagram8
5Administrative Data8
5.1 Firebase
7Other Notes9
￼
 
1	Introduction
Incremental Game merupakan game dimana player bertujuan menghasilkan gold untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya.

1.1	Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama untuk pemain yang membutuhkan hiburan di sela sela aktifitas para pemain.
Target utama game ini adalah menghasilkan gold untuk mengupgrade setiap resource untuk memajukan progress.

1.2	Project Scope
Pada game ini diimplementasikan fitur-fitur berikut
•	Auto collect sytem
•	Tap to Collect Gold
•	Upgrade Level game
•	Unlock Resources
•	Achievement
•	Save/Load local and cloud


2	Technical Overview
2.1	Target System Requirements
Platform/OS: Android 4.1 API level 16
RAM: 512
2.2	Tools Used
Users	Tool	Use
Prog	Unity	Ver 2018.3.6f1
Prog	Firebase SDK	Firebase Unity SDK
Prog	Android SDK	Android API Level 28

2.3	Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. 





2.4	File Format
File type	Extension	Description
Assets	.png	Image used in game
Code Scripts	.cs	Game Script

2.5	Technical Code
2.5.1	Technical specification
Type	Description
Platform	Android Mobile
Programming Language	C#

 

3	Technical Feature
3.1	Auto Collect
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Pada game ketika Ketika dimulai gold yang dimiliki player akan terus bertambah tiap detiknya
3.1.1	Implementatation 1 – UI text Game object
Membuat game object UI text pada canvas untuk menampilkan informasi gold dan informasi auto collect/second
3.1.2	Implementation 2 – Game Manager Script
Membuat Script GamaManager untuk mengeksekusi fungsi auto-collect setiap detik. Fungsi berisi menghitung jumlah gold lalu ditambahkan pada totalgold property pada game manager
3.1.3	Selected Implementatio
UI Canvas game object pada unity digunakan untuk menampilkan ui lalu untuk menampilkan gold dan auto collect digunakanlah game object ui text . text tersebut lalu diatur dalam script game manager


3.2	Tap to Collect Gold
Player dapat men-tap ikon koin pada layer untuk mendapatkan gold lebih banyak. Gold yang didapat dari tiap tap banyaknya adalah total output gold untuk tiap resource udah di unlock. Output resource dihitung dengan rumus Base

3.2.1	Implementation 1 – Tap area game object
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.
3.2.2	Implementation 2 – Tap Area Script
Membuat Script TapArea yang berisi event listener OnPointerDown yang berfungsi untuk membuat tap area game object dapat di klik dengan mouse
3.2.3	Selected Implementation
Dengan menggunakan Tap Area maka player tidak harus tap koin dengan sangat akurat, dengan begitu player dapat tap dimana saja asal didalam Tap Area tersebut.




3.3	Upgrade Level
Setiap resource dapat diupgrade level-nya sehingga gold yang didapatkan dari resource itu lebih banyak
3.3.1	Solution 1
Menambahkan fungsi  upgradecost pada script untuk menampilkan ui text upgrade dan Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.

3.3.2	Selected Implementation
fungsi upgrade cost digunakan untuk menampilkan ui text dan private property digunakan  sehingga level tidak dapat diubah oleh kelas lain.


3.4	Unlock Resources
Resource dalam game ini ada 4 macam yaitu:
•	Student
•	Internship
•	Junior Employee
•	Senior Employee
Dimana semua resource dapat di-unlock kecuali resource pertama, yaitu "Student". Resource dapat di-unlock sesuai dengan harga unlock-nya.

3.4.1	Implementation 1 – Active/Deactivate Game Object
Setiap resource unlock cost  merupakan game object sehingga Ketika aktif maka resource tersebut akan ter unlock

3.4.2	Selected Implementation
Active/deactive game object digunakan pada fitur unlock resource agar mudah pengerjaanya


3.5	Achievement
Player Mendapatkan achievemenyt baru setiap unlock resource


3.5.1	Implementation 1 – Singleton pada Achievement Class
Buat singleton untuk meng-handle ketika player unlock resource baru.
3.5.2	Selected Implementation
Untuk meng-handle achievement hanya diperlukan satu instance saja, oleh karena itu gunakan singleton.


3.6	Local Save 
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.

3.6.1	Implementation 1- PlayerPrefs
PlayerPrefs pada unity dapat digunakan untuk menyimpan save game.
3.6.2	Implementation 2 - File 
Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.
3.6.3	Selected Implementation
Save game akan menggunakan PlayerPrefs, karena merupakan bawaan Unity sehingga lebih mudah pengerjaanya.

3.7	Cloud Save
Semua progress player akan disimpan di sebuah file save game, lalu save tersebut akan dikirimkan ke cloud

3.7.1	Implementation 1 - Firebase
File save game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.
3.7.2	Selected Implementation
File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi mobile.










4	Technical Design
4.1	Class Diagram

 










4.2	Activity Diagram

 
5	Administrative Data
5.1	Firebase


6	Other Notes
Dokumen TDD ini digunakan untuk menyelesaikan tugas DiLo Game Academy.  

