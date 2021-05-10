# Pliki źródłowe w pakiecie lab4_service:
* Interpolation.srv - definiuje serwis do interpolacji pozycji końcówki robota
* InterpolationPoint.srv - definiuje serwis do interpolacji dowolnego układu współrzędnych

# Pliki źródłowe w pakiecie lab4:
* interpolator.py - serwis przyjmujący zadane pozycje jointów i realizujący interpolację liniową lub wielomianem trzeciego stopnia, publikuje nowe pozycje jointów na topicu joint_states
* interpolation_methods.py - funkcje pomocnicze do interpolator.py
* no_kdl.py - na podstawie pozycji jointów oblicza pozycję końcówki i publikuje ją na topicu non_kdl. Publikuje również MarkerArray na topicu trajectory - jest to trajektoria ruchu końcówki.
* jint.py - klient serwisu Interpolation. Parametry wywołania: (joint1_position joint2_position joint3_position time method). Method = 'linear' lub 'cubic'
* interpolator_point.py - plik analogiczny do interpolator.py. Interpoluje pozycję dowolnego układu współrzędnych, a nie końcówki robota.
* interpolation_methods_point.py - plik analogiczny do interpolation_methods.py. Interpoluje pozycję dowolnego układy współrzędnych, a nie końcówki robota.
* oint.py - klient serwisu InterpolationPoint. Parametry wywołania: (x y z roll pitch yaw time method)
* draw_marker_array.py - publikuje MarkerArray na topicu trajectory_point - jest to tor ruchu interpolowanego układu współrzędnych.

# Instrukcja uruchomienia interpolacji końcówki robota
1. przejść do katalogu roboczego
2. zbudować oba pakiety
3. `. install/setup.bash` w każdym nowym terminalu
4. `ros2 launch lab4 rviz.launch.py` w pierwszym terminalu
5. `ros2 run lab4 interpolator` w drugim
6. `ros2 run lab4 no_kdl` w trzecim
6. wywołanie serwisu `ros2 run lab4 jint <joint1> <joint2> <joint3> <czas> <metoda: 'linear'/'cubic'>`

Dobrze jest dodać w rvizie odpowiednie topici do wizualizacji - 'trajectory' i 'non_kdl'


# Instrukcja uruchomienia interpolacji dowolnego układu współrzędnych
1. przejść do katalogu roboczego
2. zbudować oba pakiety
3. `. install/setup.bash` w każdym nowym terminalu
4. `ros2 launch lab4 point.launch.py` w pierwszym terminalu
5. `ros2 run lab4 interpolator_Point` w drugim
6. `ros2 run lab4 marker_array_drawer` w trzecim
6. wywołanie serwisu `ros2 run lab4 oint <joint1> <x> <y> <z> <roll> <pitch> <yaw> <czas> <metoda: 'linear'/'cubic'>`

Dobrze jest dodać w rvizie odpowiednie topici do wizualizacji - 'interpolator_point' i 'trajectory_point' 


# Struktura systemu komunikacji - interpolator końcówki
![Screenshot from 2021-05-10 01-51-16](https://user-images.githubusercontent.com/69938154/117591015-843cf280-b132-11eb-8df4-7dc4f258ed61.png)
Wywoływany jest serwis interpolator przez klienta. Ten serwis publikuje położenia jointów na joint_states. No_kdl czyta położenia jointów, oblicza pozycję końcówki i publikuje ją na trajectory.


# Struktura systemu komunikacji - interpolator układu współrzędnych
![Screenshot from 2021-05-10 01-19-09](https://user-images.githubusercontent.com/69938154/117591005-6c656e80-b132-11eb-9871-671431f58dc4.png)
Wywoływany jest serwis interpolator_point. Publikuje pozycję układu współrzędnych na interpolator_point i trajektorię na trajectory_point.


# Testy dla interpolacji układu

Widok układu dla wywołania: 0.5 1 1.5 0.5 1 1.5 10 (x y z roll pitch yaw time)

![cubic_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584455-79239b80-b10d-11eb-889d-cf8086b501f2.png)

Orientacje dla wywołania: 0.5 1 1.5 0.5 1 1.5 10 "cubic"
![rpy_cubic_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584442-5a250980-b10d-11eb-83bf-ed482c1edd3a.png)

Orientacje dla wywołania: 0.5 1 1.5 0.5 1 1.5 10 "linear"
![rpy_linear_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584538-d4558e00-b10d-11eb-972d-65ef96d64c5a.png)

Położenie dla wywołania: 0.5 1 1.5 0.5 1 1.5 10 "cubic"
![xyz_cubic_0 5_1_1 5_0 5_1_1](https://user-images.githubusercontent.com/80110151/117584557-f0f1c600-b10d-11eb-9606-1b6a8fb886ed.png)

Położenia dla wywołania: 0.5 1 1.5 0.5 1 1.5 10 "linear"
![linear_xyz_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584448-66a96200-b10d-11eb-9929-c50188bdbd19.png)

# Testy interpolacji końcówki

![Screenshot from 2021-05-10 00-22-57](https://user-images.githubusercontent.com/80110151/117588819-45a13b00-b126-11eb-928d-98ab19e97686.png)

Położenia jointów dla wywołania: 0.5 3.14 1.57 10 'linear' (joint1 joint2 joint3 method)
![Screenshot from 2021-05-10 00-25-01](https://user-images.githubusercontent.com/80110151/117588820-46d26800-b126-11eb-93aa-a3197b59dc12.png)

Położenia jointów dla wywołania: 0.5 3.14 1.57 10 'cubic'
![cubic](https://user-images.githubusercontent.com/80110151/117588821-48039500-b126-11eb-804d-3c17beabea02.png)