# Wymagania
* zainstalowany joint_state_publisher,joint_state_publisher_gui,PyKDL
* zainstalowane xacro

# Opis
### Pliki źródłowe
* **converter.py** - uniwersalny konwerter DH na RPY i inne parametry zgodne z urdf. Generuje plik yaml z parametrami.
* **r2d2.rviz** - plik ze szkieletem robota w rviz
* **r2dr.urdf.xacro.xml** - plik z zapisem robota w urdf z ruchomymi jointami, pobiera parametry z pliku yaml
* **rviz.launch.py** - launch file uruchamiający rviz , okienko joint_state_publisher_guioraz wizualizujący robota
* **non_kdl.launch.py** - launch file uruchamiający węzeł rozwiązujący prostą kinematykę bez użycia kdl
* **kdl.launch.py** - launch file uruchamiający węzeł rozwiązujący prostą kinematykę z użyciem kdl

# Instrukcja uruchamiania
Plik yaml jest zamieszczony w ramach pakietu w folderze urdf. W celu zmiany tego pliku należy zmienić plik dh.txt w folderze lab3_essential. Wzór pliku dh.txt:

a d alpha theta name

0 0.4 0 0 base    /// tutaj jest baza robota, podać tylko parametr d

0 v 0 0 elevator  /// v oznacza że dany parametr jest variable

0 0 0 v rotator

1 0 0 v rotator2

0.2 0 0 0 arm    /// tutaj jest końcówka robota

Domyślnie template robota w plikach .urdf jest przeznaczony do powyższych 5 linijek w notacji DH. Można dorobić więcej według używanego schematu.

1. Zmienić tabelę DH i ewentualnie pliku urdf.
2. Wywołać komendę `python3 converter.py` w folderze z tablicą dh i plikiem converter.py, żeby wygenerować plik yaml z parametrami
3. Przejść do katalogu roboczego i wywołać `colcon build --symlink-install --packages-select lab3_essential` i `. install/setup.bash`
4. W celu wizualizacji ruchomego robota `ros2 launch lab3_essential rviz.launch.py` i w drugim terminalu `ros2 launch lab3_essential kdl.launch.py` oraz w trzecim terminalu `ros2 launch lab3_essential non_kdl.launch.py`

# Schemat struktury w urdf
![untitled](https://user-images.githubusercontent.com/69938154/114283788-e4654980-9a4b-11eb-9729-ba3fecb7ecad.png)
![Screenshot from 2021-04-10 22-49-04](https://user-images.githubusercontent.com/69938154/114284273-01e7e280-9a4f-11eb-8566-88c498778f14.png)

# Struktura systemu komunikacji

Wizualizacja robota - robot_state_publisher

Poruszanie stawami - joint_state_publisher

Śledzenie położenia końcówki bez użycia kdl - non_kdl

Śledzenie położenia końcówki z użyciem kdl - kdl_fk

![Screenshot from 2021-04-22 22-38-40](https://user-images.githubusercontent.com/80110151/115782912-824a0400-a3bc-11eb-945a-cb41e2b6717f.png)

# Testy
Do testów użyte zostało narzędzie rqt_plot . Zmianie parametrów w joint_state_publisher_gui towarzyszy ruch robota zasygnalizowany skokiem wartości parametrów co widać na poniższych obrazach:

![Screenshot from 2021-04-22 23-24-04](https://user-images.githubusercontent.com/80110151/115787461-8547f300-a3c2-11eb-9936-794104c8de2e.png)
![Screenshot from 2021-04-22 23-24-17](https://user-images.githubusercontent.com/80110151/115787467-87aa4d00-a3c2-11eb-9f6c-58af01487fcd.png)
![Screenshot from 2021-04-22 23-24-38](https://user-images.githubusercontent.com/80110151/115787474-88db7a00-a3c2-11eb-855e-ac453ce36227.png)

![lab3](https://user-images.githubusercontent.com/69938154/116067736-bd348c00-a689-11eb-933a-941174d6f1b4.png)

Jak przedstawiają wykresy przy zmianie parametrów  w joint_state_publisher_gui śledzenie końcówki z użyciem kdl oraz bez użycia kdl ma taką samą skuteczność . Wskazuje na to także ustawienie strzałek przyłączonych do końcówki robota . Pokrywają się one . Zielona sygnalizuje obliczenia z użyciem kdl a czerwona bez użycia kdl.