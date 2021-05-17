# Opis plików źródłowych
* converter.py - na podstawie tablicy DH w pliku dh.txt generuje plik data.yaml, z którego plik xacro pobiera parametry robota. Wywoływane w launch file'u podczas ładowania pliku do rviz.
* functions.py - zawiera funkcje pomocnicze wykorzystywane w innych plikach
* interpolator_point.py - plik z poprzedniego laboratorium. Definiuje serwis InterpolationPoint, interpolujący położenie dowolnego układu współrzędnych.
* interpolation_methods_point.py - plik z poprzedniego laboratorium. Zawiera funkcje obliczające kolejne położenia interpolowanego układu współrzędnych serwisem InterpolationPoint.
* oint.py - klient serwisu InterpolationPoint. Parametry wywołania: **{x} {y} {z} {roll} {pitch} {yaw} {time} {method: linear / cubic}**
* inv_kin.py - zawiera węzeł pobierający pozycję końcówki - interpolowanego układu współrzędnych. Metodą geometryczną oblicza możliwe rozwiązania zadania kinematyki odwrotnej i wybiera rozwiązanie najbliższe poprzedniemu położeniu jointów. Obliczone położenia jointów publikuje do rviza (temat joint_states).
* rviz.launch.py - launch file uruchamiający rviza z wczytanym robotem.

# Instrukcja uruchomienia
1. Pobrać i zbudować pakiet w katalogu roboczym.
2. `. install/setup.bash` w każdym nowo otwartym terminalu.
3. `ros2 launch lab5 rviz.launch.py` w pierwszym teminalu.
4. `ros2 run lab5 interpolator_point` w kolejnym.
5. `ros2 run lab5 inv_kin` w kolejnym.
6. `ros2 run lab5 oint {parametry wywołania}` w kolejnym. - uruchamia interpolację

Warto dodać w rvizie do wizualizacji topic interpolator_point - interpolowaną pozycję końcówki robota.

# Struktura systemu komunikacji

# Testy systemu