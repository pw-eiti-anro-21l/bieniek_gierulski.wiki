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
Do testów użyte zostało narzędzie rqt_plot . Zmianie parametrów w joint_state_publisher_gui toważyszy ruch robota zasygnalizowany skokiem wartości parametrów co widać na poniższym obrazie:

![image](https://user-images.githubusercontent.com/80110151/115432023-3ce3d600-a206-11eb-8433-83a87b755895.png)