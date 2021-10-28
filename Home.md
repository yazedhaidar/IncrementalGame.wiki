# Techincal Design Documen 
**[Incremental Game]**


# Content Version history

|Time| Ver |author| changes
|---------------------------------------------------------------------------------------------------------------------------------------|--|--|---------------------------------------------------------------------------------------------------------------------------------------|
|  05-10-2020                                                                                                                                 |  0.0|[Yazed](https://github.com/yazedhaidar/)  |Initial Document
| 07 - 10 - 2021 |0.1 |[Yazed](https://github.com/yazedhaidar/) |Introduction & Technical Content
|  07 - 10 - 2021 |0.2|[Yazed](https://github.com/yazedhaidar/) |Pembuatan Game Save Lokal
|  07 - 10 - 2021 |0.3|[Yazed](https://github.com/yazedhaidar/) |Pembuatan Game Save Cloud



## Table of Content



Template Version history

[Content version history](#content-version-history)

[Table of Content](#table-of-content)

1. [Introduction](#1-introduction)

2. [Technical Overview](#2-technical-overview)

	2.1 [Target System Requirements](#21-target-system-requirements)

	2.2 [Tools Used](#22-tools-used)

	2.3 [Engines & Middleware](#23-engines-and-middleware)

	2.4 [\[File Format\]](#24-file-format)

	2.5 [Technical Code](#25-technical-code)

3. [Technical Feature](#3-technical-feature)

	3.1 [Auto Collect System](#31-auto-collect-system)

	3.2 [Tap to collect gold](#32-tap-to-collect-gold)

	3.3 [Upgrade Level Game](#33-upgrade-level-game)

	3.4 [Unlock Resources](#34-unlock-resources)

	3.5 [Achievement](#35-achievement)

	3.6  [Local Save](#36-local-save)

	3.7 [Cloud Save](#37-cloud-save)

4. [Technical Design](#4-technical-design)

	4.1[Class Diagram](#41-class-diagram)

	4.2[Activity Diagram](#42-activity-diagram)

5. [Administrative Data](#5-administrative-data)

	5.1 [Firebase](#51-firebase)

6. [Other Notes](#6-other-notes)

## 1. Introduction
Incremental Game merupakan game dimana player bertujuan menghasilkan gold untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya.

### 	1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama untuk pemain yang membutuhkan hiburan di sela sela aktifitas para pemain.
Target utama game ini adalah menghasilkan gold untuk mengupgrade setiap resource untuk memajukan progress

### 1.2 Project Scope
Pada game ini diimplementasikan fitur-fitur berikut

 - Auto collect sytem
 - Tap to Collect Gold
 - Upgrade Level game
 - Unlock Resources
 - Achievement
 - Save/Load local and cloud

## 2. Technical  Overview

### 2.1 Target System Requirements
**Platform/OS**: Android 4.1 API level 16

**RAM**: 512
### 2.2 Tools Used
| User |Tool  |Use  |
|--|--|--|
| Prog | Unity |ver 2018.3.6f1	 |
| Prog | Open JDK|jdk_v1.8.0 and jre_v1.8.0 |
| Prog | Android SDK |Android API level 28	 |


### 2.3 Engines and Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine.

### 2.4 File Format
|  |  |  |
|--|--|--|
| Assets | .png	| Image used in game|
| Code Scripts | .cs	| Game Scripts|


### 2.5 Technical Code
#### 2.5.1 Technical Code
|  |  |
|--|--|
|Platform  |Andorid Mobile  |
|Programming Language | C# |


## 3. Technical Feature
### 	3.1 Auto Collect System

Penjelasan fitur dan problem yang dihadapi, dan solusinya_
Pada game ketika Ketika dimulai gold yang dimiliki player akan terus bertambah tiap detiknya
#### 3.1.1 Implementatation 1 – UI text Game object
Membuat game object UI text pada canvas untuk menampilkan informasi gold dan informasi auto collect/second
#### 3.1.2 Implementatation 2 – Game Manager Script
Membuat Script GamaManager untuk mengeksekusi fungsi _auto-collect_ setiap detik. Fungsi berisi menghitung jumlah gold lalu ditambahkan pada totalgold property pada game manager
#### 3.1.3 Selected Implementation
UI Canvas game object pada unity digunakan untuk menampilkan ui lalu untuk menampilkan gold dan auto collect digunakanlah game object ui text . text tersebut lalu diatur dalam script game manager

### 	3.2 Tap to collect gold
Player dapat _men-tap_ ikon koin pada layer untuk mendapatkan gold lebih banyak. Gold yang didapat dari tiap _tap_ banyaknya adalah total _output gold_ untuk tiap _resource_ udah di unlock. _Output_ resource dihitung dengan rumus Base

#### 3.2.1 Implementatation 1 – Tap Area Game Object
 Membuat _game object_ Tap Area yang mencakup semua area yang dapat di _tap_ oleh _player_ untuk mendapatkan _gold_
#### 3.2.2 Implementatation 2 – Tap Area Script
Membuat Script TapArea yang berisi _event listener_  OnPointerDown yang berfungsi untuk membuat tap area game object dapat di klik dengan mouse
#### 3.2.3 Selected Implementation
Dengan menggunakan Tap Area maka _player_ tidak harus _tap_ koin dengan sangat akurat, dengan begitu player dapat _tap_ dimana saja asal didalam Tap Area tersebut.

### 	3.3 Upgrade Level Game
Setiap _resource_ dapat diupgrade _level_-nya sehingga _gold_ yang didapatkan dari _resource_ itu lebih banyak
#### 3.3.1 Implementatation 1 – upgrade cost code
Menambahkan fungsi upgradecost pada script untuk menampilkan ui text upgrade dan Tingkat _level_ disimpan di dalam _property_ pada kelas masing-masing _resource_ dengan _access private_. Setiap _button_ "Upgrade" diklik maka _level_ dinaikkan satu.
#### 3.3.2 Selected Implementation
fungsi upgrade cost digunakan untuk menampilkan ui text dan _private property digunakan_ sehingga _level_ tidak dapat diubah oleh kelas lain.
### 	3.4 Unlock Resources
_Resource_ dalam game ini ada 4 macam yaitu:
-   Student
-   Internship
-   Junior Employee
-   Senior Employee

Dimana semua _resource_ dapat di-_unlock_ kecuali _resource_ pertama, yaitu "Student". _Resource_ dapat di-_unlock_ sesuai dengan harga _unlock_-nya.
#### 3.4.1 Implementatation 1 – upgrade cost code
Setiap **_resource unlock cost_** merupakan _game object_ sehingga Ketika aktif maka resource tersebut akan ter unlock
#### 3.4.2 Selected Implementation
Active/deactive game object digunakan pada fitur unlock resource agar mudah pengerjaanya

### 	3.5 Achievement
Player Mendapatkan achievemenyt baru setiap unlock resource
#### 3.5.1 Implementatation 1 – Singleton pada Achievement Class
Buat singleton untuk _meng-handle_ ketika _player unlock resource_ baru.
#### 3.5.2 Selected Implementation
Untuk meng-_handle_ _achievement_ hanya diperlukan satu _instance_ saja, oleh karena itu gunakan singleton.
### 	3.6  Local Save
Semua _progress player_ akan disimpan di sebuah _file save game_, sehingga ketika _game_ keluar _progress_ tidak di-_reset_.
#### 3.6.1 Implementatation 1 – PlayerPrefs
`PlayerPrefs` pada unity dapat digunakan untuk menyimpan _save game_.
#### 3.6.2 Implementatation 2 – File
Buat _file save game_ secara manual sehingga dapat dienkripsi dengan metode apapun.
#### 3.6.3 Selected Implementation
_Save game_ akan menggunakan `PlayerPrefs`, karena merupakan bawaan Unity sehingga lebih mudah pengerjaanya.

### 	3.7 Cloud Save
Semua _progress player_ akan disimpan di sebuah _file save game_, lalu save tersebut akan dikirimkan ke cloud
#### 3.7.1 Implementatation 1 – Firebase
_File save game_ akan dikirim ke Storage Firebase. Implementasi ini memerlukan `Firebase Unity SDK`.
#### 3.7.2 Selected Implementation
_File save game_ akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi _mobile_.

## 4. Technical Design
### 4.1 Class Diagram
![class diagram gambar](https://user-images.githubusercontent.com/88135665/136650316-06146582-3a74-4985-8e64-b5b4ca6a53e1.jpg)
### 4.2 Activity Diagram
![Activityrevi](https://user-images.githubusercontent.com/88135665/139221488-b00a2c08-afc9-4e97-a4e0-02cbce1cc430.jpg)

## 5. Administrative Data
### 5.1 Firebase



## 6. Other Notes
Dokumen TDD ini digunakan untuk menyelesaikan tugas DiLo Game Academy.

```
