# Pliki źródłowe w pakiecie lab4_service:
* Interpolation.srv - definiuje serwis do interpolacji pozycji końcówki robota
* InterpolationPoint.srv - definiuje serwis do interpolacji dowolnego układu współrzędnych

# Pliki źródłowe w pakiecie lab4:
* interpolator.py - serwis przyjmujący zadane pozycje jointów i realizujący interpolację liniową lub wielomianem trzeciego stopnia, publikuje nowe pozycje jointów na topicu joint_states
* interpolation_methods.py - funkcje pomocnicze do interpolator.py
* no_kdl.py - na podstawie pozycji jointów oblicza pozycję końcówki i publikuje ją na topicu non_kdl. Publikuje również MarkerArray na topicu trajectory - jest to trajektoria ruchu końcówki.
* jint.py - klient serwisu Interpolation. Parametry wywołania: <joint1_position> <joint2_position> <joint3_position> <time> <method>
* interpolator_point.py - plik analogiczny do interpolator.py. Interpoluje pozycję dowolnego układy współrzędnych, a nie końcówki robota.
* interpolation_methods_point.py - plik analogiczny do interpolation_methods.py. Interpoluje pozycję dowolnego układy współrzędnych, a nie końcówki robota.
* oint.py - klient serwisu InterpolationPoint. Parametry wywołania: <x> <y> <z> <roll> <pitch> <yaw> <time> <method>
* draw_marker_array.py - publikuje MarkerArray na topicu trajectory_point - jest to tor ruchu interpolowanego układu współrzędnych.



jint sstr:
![Screenshot from 2021-05-09 22-58-51](https://user-images.githubusercontent.com/69938154/117586720-2ef4e700-b11a-11eb-8b2a-c9df99a10be8.png)

OINT:
struktura:

![Screenshot from 2021-05-09 23-04-54](https://user-images.githubusercontent.com/69938154/117586914-7def4c00-b11b-11eb-90a1-25bf1d5e4d44.png)


rviz dla : 0.5 1 1.5 0.5 1 1.5 10 

![cubic_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584455-79239b80-b10d-11eb-889d-cf8086b501f2.png)

rpy dla : 0.5 1 1.5 0.5 1 1.5 10 "cubic"

![rpy_cubic_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584442-5a250980-b10d-11eb-83bf-ed482c1edd3a.png)

rpy dla : 0.5 1 1.5 0.5 1 1.5 10 "linear"

![rpy_linear_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584538-d4558e00-b10d-11eb-972d-65ef96d64c5a.png)

xyz dla : 0.5 1 1.5 0.5 1 1.5 10 "cubic"

![xyz_cubic_0 5_1_1 5_0 5_1_1](https://user-images.githubusercontent.com/80110151/117584557-f0f1c600-b10d-11eb-9606-1b6a8fb886ed.png)

xyz dla : 0.5 1 1.5 0.5 1 1.5 10 "linear"

![linear_xyz_0 5_1_1 5](https://user-images.githubusercontent.com/80110151/117584448-66a96200-b10d-11eb-9929-c50188bdbd19.png)


![Screenshot from 2021-05-10 00-22-57](https://user-images.githubusercontent.com/80110151/117588819-45a13b00-b126-11eb-928d-98ab19e97686.png)

linear dla : 0.5 3.14 1.57 10

![Screenshot from 2021-05-10 00-25-01](https://user-images.githubusercontent.com/80110151/117588820-46d26800-b126-11eb-93aa-a3197b59dc12.png)

cubic dla : 0.5 3.14 1.57 10

![cubic](https://user-images.githubusercontent.com/80110151/117588821-48039500-b126-11eb-804d-3c17beabea02.png)