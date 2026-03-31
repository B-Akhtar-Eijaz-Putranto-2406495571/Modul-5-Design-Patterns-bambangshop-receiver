# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [✓] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [✓] Commit: `Create Notification model struct.`
    -   [✓] Commit: `Create SubscriberRequest model struct.`
    -   [✓] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [✓] Commit: `Implement add function in Notification repository.`
    -   [✓] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [✓] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [✓] Commit: `Create Notification service struct skeleton.`
    -   [✓] Commit: `Implement subscribe function in Notification service.`
    -   [✓] Commit: `Implement subscribe function in Notification controller.`
    -   [✓] Commit: `Implement unsubscribe function in Notification service.`
    -   [✓] Commit: `Implement unsubscribe function in Notification controller.`
    -   [✓] Commit: `Implement receive_notification function in Notification service.`
    -   [✓] Commit: `Implement receive function in Notification controller.`
    -   [✓] Commit: `Implement list_messages function in Notification service.`
    -   [✓] Commit: `Implement list function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1
1. RwLock diperlukan untuk kasus ini karena kita ingin memungkinkan beberapa thread untuk membaca data secara bersamaan tanpa saling mengunci satu sama lain, sementara hanya satu thread yang dapat menulis data pada suatu waktu. Jika kita menggunakan Mutex saja, maka setiap operasi baca atau tulis akan mengunci seluruh data, yang dapat menyebabkan bottleneck dan mengurangi performa aplikasi, terutama jika ada banyak operasi baca yang terjadi secara bersamaan. Dengan RwLock, kita dapat meningkatkan efisiensi aplikasi dengan memungkinkan banyak thread untuk membaca data secara bersamaan, sementara tetap menjaga konsistensi data saat ada operasi tulis.

2. Rust tidak membebaskan mutasi variabel statis seperti Java karena Rust memiliki model kepemilikan dan borrowing yang ketat untuk memastikan keamanan memori. Variabel statis di Rust harus diinisialisasi pada waktu kompilasi, dan mereka tidak dapat diubah setelah inisialisasi. Ini berarti bahwa variabel statis harus memiliki nilai yang tetap selama runtime, yang memungkinkan Rust untuk menjamin keamanan memori tanpa perlu mekanisme penguncian tambahan seperti yang digunakan dalam Java. Dengan menggunakan lazy_static, kita dapat menginisialisasi variabel statis dengan nilai yang hanya diketahui pada waktu runtime, sambil tetap menjaga keamanan memori dan konsistensi data.

#### Reflection Subscriber-2
1. Saya belum mengeksplorasi bagian kode diluar tutorial karena saya ingin fokus dulu ke pemahaman dan penyelesaian konsep yang diajarkan di modul ini, yaitu Observer Pattern. Karena saya masih dalam proses adaptasi dengan syntax Rust dan konsep asynchronous programming, sepe, saya memutuskan untuk memprioritaskan penyelesaian alur komunikasi dasar antara Publisher dan Subscriber agar berjalan dengan baik dan tanpa error terlebih dahulu.

2. Observer pattern dapat penambahan subscribers karena mengimplementasikan loose coupling, di mana Publisher hanya perlu mendata endpoint URL dari setiap klien tanpa perlu memodifikasi kode utama saat mendaftarkan subscriber baru, sehingga menjalankan banyak instance Receiver di berbagai port menjadi sangat praktis. Namun sebaliknya, memperbanyak lebih dari satu instance dari Main app tidak akan mudah dengan desain saat ini karena daftar subscriber masih disimpan secara lokal. Jika ada beberapa instance Main app yang berjalan bersamaan, masing-masing akan memiliki memori penyimpanan yang tidak tersinkronisasi, sehingga subscriber yang mendaftar pada instance A mungkin tidak akan menerima notifikasi dari event yang dipicu di instance B.

3. Saya telah mengeksplorasi pembuatan Tests dan peningkatan dokumentasi pada koleksi Postman, dan keduanya bermanfaat untuk pengerjaan tutorial maupun Group Project. Penggunaan Tests melalui scripts otomatis di Postman sangat membantu dalam mengotomatisasi pengujian API, seperti memvalidasi status code HTTP dan kebenaran format data JSON secara konsisten tanpa perlu melakukan pengecekan manual berulang kali. Di sisi lain, dokumentasi koleksi yang lengkap—mencakup parameter request, deskripsi tipe payload, dan contoh respons—sangat krusial untuk kelancaran kolaborasi tim.