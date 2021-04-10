# Wymagania
* zainstalowany joint_state_publisher i joint_state_publisher_gui
* zainstalowane xacro

# Opis
### Pliki źródłowe
* **converter.py** - uniwersalny konwerter DH na RPY i inne parametry zgodne z urdf. Generuje plik yaml z parametrami.
* **r2d2.rviz** - plik ze szkieletem robota w rviz
* **r2dr.urdf.xacro.xml** - plik z zapisem robota w urdf z ruchomymi jointami, pobiera parametry z pliku yaml
* **r2d2_fixed.urdf.xacro.xml** - plik z zapisem robota w urdf z nieruchomymi jointami, pobiera parametry z pliku yaml
* **fixed_robot.launch.py** - launch file wizualizujący nieruchomego robota
* **robot_not_fixed.launch.py** i move_robot.launch.py - launch file do wizualizacji ruchomego robota

# Instrukcja uruchamiania
Plik yaml jest zamieszczony w ramach pakietu w folderze urdf. W celu zmiany tego pliku należy zmienić plik dh.txt w folderze urdf_move. Wzór pliku dh.txt:

a d alpha theta name

0 0.4 0 0 base    /// tutaj jest baza robota, podać tylko parametr d

0 v 0 0 elevator  /// v oznacza że dany parametr jest variable

0 0 0 v rotator

1 0 0 v rotator2

0.2 0 0 0 arm    /// tutaj jest końcówka robota

Domyślnie template robota w plikach .urdf jest przeznaczony do powyższych 5 linijek w notacji DH. Można dorobić więcej według używanego schematu.

1. Zmienić tabelę DH i ewentualnie pliku urdf.
2. Wywołać komendę `python3 converter.py` w folderze z tablicą dh i plikiem converter.py, żeby wygenerować plik yaml z parametrami
3. Przejść do katalogu roboczego i wywołać `colcon build --symlink-install --packages-select urdf_move` i `. install/setup.bash`
4. W celu wizualizacji nieruchomego robota `ros2 launch urdf_move fixed_robot.launch.py`
5. W celu wizualizacji ruchomego robota `ros2 launch urdf_move robot_not_fixed.launch.py` i w drugim terminalu `ros2 launch urdf_move move_robot.launch.py`

# Schemat struktury w urdf
![untitled](https://user-images.githubusercontent.com/69938154/114283788-e4654980-9a4b-11eb-9729-ba3fecb7ecad.png)
![Screenshot from 2021-04-10 22-49-04](https://user-images.githubusercontent.com/69938154/114284273-01e7e280-9a4f-11eb-8566-88c498778f14.png)

# Struktura systemu komunikacji

Wizualizacja robota - robot_state_publisher

Poruszanie stawami - joint_state_publisher

![Screenshot from 2021-04-10 22-36-43](https://user-images.githubusercontent.com/69938154/114284003-3fe40700-9a4d-11eb-9f59-bfc45771caec.png)

# Testy
Do testów użyta została komenda ros2 topic echo do podsłuchu parametrów tematów joint_states oraz tf. Poniżej przedstawiono 3 zrzuty ekranu pokazujące wartości elementów tematów i ich zmianę spowodowaną manipulacją pozycją jointów poruszanych za pomocą joint_state_publisher_gui

![Screenshot from 2021-04-11 00-51-21](https://user-images.githubusercontent.com/80110151/114286870-e1298800-9a62-11eb-956b-7478c72cb83d.png)

![Screenshot from 2021-04-11 00-51-25](https://user-images.githubusercontent.com/80110151/114286897-05856480-9a63-11eb-90c1-2e73bc698ebe.png)


![Screenshot from 2021-04-11 00-51-38](https://user-images.githubusercontent.com/80110151/114286899-07e7be80-9a63-11eb-800a-cfde81c4d259.png)
