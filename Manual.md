# How to Play (player)
## Indonesia 
1. Pastikan VR terpasang dengan baik. Cari tempat duduk yang rapi dan nyaman. 
2. Tekan tombol play di Unity Editor untuk memulai permainan, tunggu beberapa waktu untuk menuju ke main menu. 
3. Pada main menu terdapat beberapa pilihan, diantaranya adalah: Setting, Play, atau Stage selection. Untuk sementara hanya dapat memilih play. 
4. Saat memasuki game scene di stage Classroom, pertama anda akan mendengarkan instruksi yang diberikan. Kemudian akan keluar UI yang menanyakan apakah anda ingin mengulangi instruksi atau melanjutkan ke sorting buku. 
5. Masukkan buku sesuai dengan suara instruksi. Semakin cepat dan fokus untuk memasukkan buku sesuai instruksi, maka permainan semakin cepat selesai. Permainan selesai saat pemain sudah memasukkan buku sesuai dengan target untuk setiap bin. 
## English 
1. Make sure VR gears are assembled precisely and nicely. Sit neatly and comfortably. 
2. Press Play button in Unity Editor to start the game, wait for a while to go to main menu. 
3. In main menu, there a choices, which are: Setting, Play, or Stage Selection. For now, only Play is working. 
4. When entering the game scene in Classroom, first you will hear an instruction to sort the books. Then, a UI will be poped-out asking you either to repeat the instruction or start sorting the book. 
5. Sort spawned books based on the instruction voice. The game is over when the player complete the quest from the instruction to sort the books on the requested bins. 

# How to Edit Parameters (developer) 
## Color
* You can change the list of colors that will be used to determine the book's color on `BookSpawnController` gameobject, on the script `BookSpawn`, on variable `ColorsOfBook` list as shown by the image below. <Image> 
* Use text `(string)` in Indonesia to fill the list. For example: "Merah, Hijau, Biru". Please be notified that changing the element need you to change the book templates and the `ShapesOfBook` list. <Image> 
## Shape
* You can change the list of shapes that will be used to determine the book's shape on `BookSpawnController` gameobject, on the script `BookSpawn`, on variable `ShapesOfBook` list. <Image> 
* Use `sprites` to fill the list. For example "Persegi.png, Lingkaran.png, Segitiga.png". Please be notified that changing the element of the list make you change the book template and the `ColorsOfBook` list. <Image> 
## Number of Book Target 
* You can change the number of books the player need to completely sort on `GameplayController` gameobject, on the script `GameplayController`, on variable `MaxCorrectRight` and `MaxCorrectLeft`. <Image>
* The recommended target is 3 books for each bin. <Image>
## Voice 
* You may change the instruction voices on the `BookSpawnController`gameobject, on script `Instruction`, on variable `InstrcutionVoices`, `VoicesOfColor`, `VoicesOfShape`, `VoicesOfTargetLocation`. <Image> 
## Ambient 
* You may change the ambient sounds on the `AmbientController`gameobject, on script `AmbientController`, on variable `Clips`. <Image>

# SQL Database
* Please note that each table on the SQL database represents only one player's data.
## Table 
## Store 
## Read 
## Export 