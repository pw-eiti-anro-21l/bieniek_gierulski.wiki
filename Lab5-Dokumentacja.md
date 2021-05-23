# Opis plików źródłowych
* converter.py - na podstawie tablicy DH w pliku dh.txt generuje plik data.yaml, z którego plik xacro pobiera parametry robota. Wywoływane w launch file'u podczas ładowania pliku do rviz.
* functions.py - zawiera funkcje pomocnicze wykorzystywane w innych plikach
* interpolator_point.py - plik z poprzedniego laboratorium. Definiuje serwis InterpolationPoint, interpolujący położenie dowolnego układu współrzędnych.
* interpolation_methods_point.py - plik z poprzedniego laboratorium. Zawiera funkcje obliczające kolejne położenia interpolowanego układu współrzędnych serwisem InterpolationPoint.
* interpolator.py - plik z poprzedniego laboratorium. Definiuje serwis Interpolation, interpolujący położenie złącz robota.
* interpolation_methods.py - plik z poprzedniego laboratorium. Zawiera funkcje obliczające kolejne położenia interpolowanych złącz serwisem Interpolation.
* oint.py - klient serwisu InterpolationPoint. Parametry wywołania: **{x} {y} {z} {roll} {pitch} {yaw} {time} {method: linear / cubic}**. Ten plik można też wywołać z parametrami **{shape: rectangle / elipse} {a} {b}**. Wtedy robot zacznie rysować określony kształt swoją końcówką. Parametry a i b to wymiary prostokąta lub długości osi elipsy.
* inv_kin.py - zawiera węzeł pobierający pozycję końcówki - interpolowanego układu współrzędnych. Metodą geometryczną oblicza możliwe rozwiązania zadania kinematyki odwrotnej i wybiera rozwiązanie najbliższe poprzedniemu położeniu jointów. Obliczone położenia jointów publikuje do rviza (temat joint_states).
* jint.py - klient serwisu Interpolation. Parametry wywołania: **{joint1_pos} {joint1_pos} {joint1_pos} {time} {method: linear / cubic}**
* marker_array_drawer.py - węzeł rozwiązujący kinematykę prostą i publikujący trajektorię ruchu końcówki robota na temacie trajectory.
* shapes_drawer.py - plik z klasami generującymi punkty elipsy lub prostokąta. Używane do testowania systemu
* rviz.launch.py - launch file uruchamiający rviza z wczytanym robotem.
* interpolators.launch.py - launch file uruchamiający wszystkie interpolatory i węzeł inv_kin
* no_kdl.py - plik z poprzedniego laboratorium do obliczania prostego zadania kinematyki.


# Instrukcja uruchomienia
1. Pobrać i zbudować pakiet w katalogu roboczym.
2. `. install/setup.bash` w każdym nowo otwartym terminalu.
3. `ros2 launch lab5 rviz.launch.py` w pierwszym teminalu.
4. `ros2 launch lab5 interpolators.launch.py` w kolejnym.
5. `ros2 run lab5 oint {parametry wywołania}` w kolejnym. - uruchamia interpolację

Warto dodać w rvizie do wizualizacji topic interpolator_point - interpolowaną pozycję końcówki robota oraz topic trajectory - trakejtoria ruchu końcówki robota.

# Struktura systemu komunikacji
![Screenshot from 2021-05-23 16-45-32](https://user-images.githubusercontent.com/69938154/119265294-75504880-bbe6-11eb-852f-12438e4e7a48.png)
/oint jest klientem serwisu /interpolator_point. Ten serwis subskrybuje /joint_states, aby w momencie wywołania wiedzieć gdzie aktualnie znajduje się końcówka robota i z tego punktu zacząć interpolację. Wynik tej interpolacji publikuje na temacie /interpolator_point. Ten topic jest wizualizowany w rviz. Topic /interpolator_point jest subskrybowany przez węzeł inv_kin. Ten węzeł oblicza kinematykę odwrotną i publikuje wynik na topicu /joint_states.

# Testy systemu

Rysowanie prostokąta o bokach 1 i 0.5.
![Screenshot from 2021-05-23 21-34-22](https://user-images.githubusercontent.com/80110151/119275601-4baf1580-bc16-11eb-92bc-851c4964c012.png)

Rysowanie elipsy o osiach 0.5 i 1.
![Screenshot from 2021-05-23 21-36-58](https://user-images.githubusercontent.com/80110151/119275602-4d78d900-bc16-11eb-9510-e2fa649a2575.png)

Ruch końcówki robota przy użyciu oint do pozycji x = 1, y = -1 , z = 1 a następnie do x = 1, y = 1 , z = 1 

![Screenshot from 2021-05-23 22-20-07](https://user-images.githubusercontent.com/80110151/119275671-aa748f00-bc16-11eb-9f8b-1eb393fde156.png)


Wykres przedstawiający pozycję x,y,z końcówki obliczaną przez węzeł no_kdl oraz interpolation_point.

![wykres](https://user-images.githubusercontent.com/80110151/119275738-f9babf80-bc16-11eb-8fc7-a6469bdf9f43.png)

Jak widać pozycje obliczane obiema metodami są identyczne.

Powiadomienie wyświetlane w konsoli, gdy zadane parametry nie są możliwe do osiągnięcia.


![Screenshot from 2021-05-23 22-21-19](https://user-images.githubusercontent.com/80110151/119275741-fc1d1980-bc16-11eb-8e0d-76561fae5a69.png)
