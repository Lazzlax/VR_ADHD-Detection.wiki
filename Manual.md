# How to Play (player)
![Player Setup](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/Andrean.jpg)
## Indonesia 
1. Pastikan VR terpasang dengan baik. Cari tempat duduk yang rapi dan nyaman. 
2. Tekan tombol play di Unity Editor untuk memulai permainan, tunggu beberapa waktu untuk menuju ke main menu. 
3. Pada main menu terdapat beberapa pilihan, diantaranya adalah: Setting, Play, atau Stage selection. Untuk sementara hanya dapat memilih play. 
4. Saat memasuki game scene di stage Classroom, pertama anda akan mendengarkan instruksi yang diberikan. Kemudian akan keluar UI yang menanyakan apakah anda ingin mengulangi instruksi atau melanjutkan ke sorting buku. 
5. Masukkan buku sesuai dengan suara instruksi. Semakin cepat dan fokus untuk memasukkan buku sesuai instruksi, maka permainan semakin cepat selesai. Permainan selesai saat pemain sudah memasukkan buku sesuai dengan target untuk setiap bin. 
6. Video tutorial cara bermain dapat dilihat [disini](https://www.youtube.com/watch?v=XiNYrXFM9Rc)

[![How To Play](http://img.youtube.com/vi/XiNYrXFM9Rc/0.jpg)](http://www.youtube.com/watch?v=XiNYrXFM9Rc "How To Play")
![Main Menu](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/Main%20Menu.png)

## English 
1. Make sure VR gears are assembled precisely and nicely. Sit neatly and comfortably. 
2. Press Play button in Unity Editor to start the game, wait for a while to go to main menu. 
3. In main menu, there a choices, which are: Setting, Play, or Stage Selection. For now, only Play is working. 
4. When entering the game scene in Classroom, first you will hear an instruction to sort the books. Then, a UI will be poped-out asking you either to repeat the instruction or start sorting the book. 
5. Sort spawned books based on the instruction voice. The game is over when the player complete the quest from the instruction to sort the books on the requested bins. 
6. Tutorial video How To Play is already at [here](https://www.youtube.com/watch?v=XiNYrXFM9Rc)

![GameOver](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/Game%20Over.png)


# How to Edit Parameters (developer) 

## Color
* You can change the list of colors that will be used to determine the book's color on `BookSpawnController` gameobject, on the script `BookSpawn`, on variable `ColorsOfBook` list as shown by the image below. 
* Use text `(string)` in Indonesia to fill the list. For example: "Merah, Hijau, Biru". Please be notified that changing the element need you to change the book templates and the `ShapesOfBook` list. 
* Tutorial video to change the list of colors is already at [here](https://www.youtube.com/watch?v=BngflCmjbio)

![BookSpawn](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/BookSpawn.png) 

## Shape
* You can change the list of shapes that will be used to determine the book's shape on `BookSpawnController` gameobject, on the script `BookSpawn`, on variable `ShapesOfBook` list. <Image> 
* Use `sprites` to fill the list. For example "Persegi.png, Lingkaran.png, Segitiga.png". Please be notified that changing the element of the list make you change the book template and the `ColorsOfBook` list. 
* Tutorial video to change the list of shapes is already at [here](https://www.youtube.com/watch?v=jVbWhbViseY)

![BookSpawn](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/BookSpawn.png)

## Number of TargetBook  
* You can change the number of books the player need to completely sort on `GameplayController` gameobject, on the script `GameplayController`, on variable `MaxCorrectRight` and `MaxCorrectLeft`. <Image>
* The recommended target is 3 books for each bin. 
* Tutorial video to change the value of `MaxCorrectRight` and `MaxCorrectLeft` is already at [here](https://www.youtube.com/watch?v=WNgBvxzrXEo)

![TargetBook](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/TargetBook.png)

## Voice 
* You may change the instruction voices on the `BookSpawnController`gameobject, on script `Instruction`, on variable `InstrcutionVoices`, `VoicesOfColor`, `VoicesOfShape`, `VoicesOfTargetLocation`.
* Tutorial video to change the audio instruction of colors is already at [here](https://www.youtube.com/watch?v=9GXM8HCqTUg)
* Tutorial video to change the audio instruction of shapes is already at [here](https://www.youtube.com/watch?v=mMhbTKiy61U)

![Voices](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/Voices.png)

## Ambient 
* You may change the ambient sounds on the `AmbientController`gameobject, on script `AmbientController`, on variable `Clips`. 
* Tutorial video to change the ambient sounds is already at [here](https://www.youtube.com/watch?v=V47Dqq3x87c)

![AmbientController](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/AmbientController.png)

# SQL Database

* Please note that each columns on the SQL database represents only one player's data.
* Please make sure the software version to used at [[Project Descriptions]].
* Create new **database** in `phpmyadmin` and name it `datacenter`.
* Then create new **table** in that database and name it `playerdata`.
* Go to `C:\xampp\htdocs`, create new folder and name it `PlayerDataCenter`.

## PlayerData Table
| Parameter | Datatype |
| --- | --- |
| id_player | Integer `AutoIncrement` |
| total_Time | Float |
| total_BookCorrRight | Integer |
| total_BookCorrLeft | Integer |
| total_BookCorrFront| Integer |
| total_BookInCorr | Integer |
| total_TimeHoldBook | Float |
| total_TimeLookDesk | Float |
| total_TimeLookNonDesk | Float |
| total_InstructionRepeat | Integer |

## Scripts
* Create script with `php` language in folder `PlayerDataCenter` and name it `connection.php`.

```php
<?php
	$server = "localhost";	// Define the which server.
	$username = "root";	// Define the username.
	$password = "";		// Define the password.
	$db = "datacenter";	// Define the Database.
	
	$connect = new mysqli($server, $username, $password, $db); // Create connection into phpmyadmin.
?>
```


* And then create a script to insert data from Unity into MySql and name it `datainsert.php`.
* This script name must be same with `URL` on script [DataControl.cs](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Script/DataControl.cs).

```php
<?php
	include('connection.php'); // To send data with address from the connection.
	
	$tot_Time = $_POST['addTot_Time'];	                        // Form field for total time.
	$tot_BookCorrRight	= $_POST['addTot_BookCorrRight'];	// Form field for total correctly book from right bin.
	$tot_BookCorrLeft	= $_POST['addTot_BookCorrLeft'];	// Form field for total correctly book from left bin.
	$tot_BookCorrFront	= $_POST['addTot_BookCorrFront'];	// Form field for total correctly book from front bin.
	$tot_BookInCorr		= $_POST['addTot_BookInCorr'];		// Form field for total incorrectly book from each bin.
	$tot_TimeHoldBook	= $_POST['addTot_TimeHoldBook'];	// Form field for total time when player holding each book.
	$tot_TimeLookDesk	= $_POST['addTot_TimeLookDesk'];	// Form field for total time when player look at desk.
	$tot_TimeLookNonDesk	= $_POST['addTot_TimeLookNonDesk'];	// form field for total time when player not look at desk.
	$tot_InstructionRepeat	= $_POST['addTot_InstructionRepeat'];	// form field for total player repeat the instruction.
	
	$sql = "INSERT INTO playerdata (total_Time, total_BookCorrRight, total_BookCorrLeft, total_BookCorrFront, total_BookInCorr, total_TimeHoldBook, total_TimeLookDesk, total_TimeLookNonDesk, total_InstructionRepeat) 
	VALUES ('$tot_Time','$tot_BookCorrRight','$tot_BookCorrLeft','$tot_BookCorrFront','$tot_BookInCorr','$tot_TimeHoldBook','$tot_TimeLookDesk','$tot_TimeLookNonDesk','$tot_InstructionRepeat')";
	$result = mysqli_query($connect, $sql);
?>
```
* Make sure that variable inside `$_POST` is same with form field on script [DataControl.cs](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Script/DataControl.cs). 
* The scripts above and the `sql` database is included at folder [PlayerDataCenter](https://github.com/Lazzlax/VR_ADHD-Detection/tree/master/Assets/Wiki/PlayerDataCenter).
* Tutorial video to database setting is already at [here](https://www.youtube.com/watch?v=7bEKln0SkWg)

![SQL Database](https://github.com/Lazzlax/VR_ADHD-Detection/blob/master/Assets/Wiki/SQL%20Database.png)
