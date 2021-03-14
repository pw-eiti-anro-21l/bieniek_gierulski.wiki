# Lab1 dokumentacja

W folderze “turtle_conroller” oprócz domyślnych plików konfiguracyjnych znajdują się umieszczone w odpowiednich pod folderach pliki:

* controller_launch.py
* controller.py
* key_capturer.py

### controller.py:
Implementacja węzła kontrolującego żółwia. Węzeł publikuje wiadomości typu Twist (Odpowiedzialne za określenie prędkości określonych ruchów) żółwia na temacie /turtle1/cmd_vel w ramach namespace’a “lab1”. Cały pakiet działa w ramach tego namespace’a.

### key_capturer.py
W pliku wykorzystując wbudowaną bibliotekę tkinter tworzone jest okno do przechwytywania wciśniętych z klawiatury przycisków. Na podstawie odczytów publikowana jest odpowiednia wiadomość na wyżej wspomnianym temacie. Okno do przechwytywania działa w ramach węzła controller.

### controller_launch.py
Launch file uruchamiający węzeł control z przypisaną nazwą control i węzeł “turtlesim_node” z pakietu turtlesim, z przypisaną nazwą sim.

***

# Instrukcja

1. Utworzyć katalog roboczy ros2 https://docs.ros.org/en/foxy/Tutorials/Configuring-ROS2-Environment.html

2. Przenieść pobrany katalog o nazwie “turtle_controller” do podkatalogu /src

3. W katalogu roboczym wywołać komendy:

`$ colcon build --packages-select turtle_controller`

`$ . install/setup.bash`

`$ ros2 launch turtle_controller controller_launch.py`

**Aby sterować żółwiem trzeba mieć focus na szarym okienku tkinter**

![](https://user-images.githubusercontent.com/69938154/111076604-42eee480-84ed-11eb-8523-fae405ceff71.png)

Za domyślne klawisze poruszania się żółwia przypisane są:

* **w** jazda do przodu ( nazwa parametru: “forward”)
* **s** do tyłu ( nazwa parametru: “backwards”)
* **a** skręt w lewo ( nazwa parametru: “left”)
* **d** skręt w prawo ( nazwa parametru: “right”)

Sterowanie można zmienić modyfikując parametry ros2 w launch file’u lub komendą:

`$ ros2 param set /lab1/control <nazwa_parametru> <nowa_wartość>`

**Dopuszczalne klawisze sterujące to tylko litery.**

***

## Schemat struktury

_Namespace: lab1_

Węzęł control publikuje wiadomości typu Twist na temacie /turtle1/cmd_vel. Z tego tematu pozycję pobiera węzęł sim (turtlesim_node) i przeprowadza symulację z wizualizacją.

![](https://user-images.githubusercontent.com/69938154/111075132-c6f19e00-84e6-11eb-9b62-8e4efb9b9a86.png)




