Na potrzeby laboratorium 3 tworzyliśmy nowy pakiet **`anro3`** na podstawie pakietu z laboratorium 2 i rozszerzyliśmy go.

## Nowe pliki
Utworzone zostały dwa nowe pliki- `nonkdl_dkin.py` oraz `kdl_dkin.py` 

### nonkdl_dkin.py
* węzeł rozwiązujący prostą kinematykę manipulatora metodą analityczną (bez użycia KDL)
* parametry wczytywane są bezpośrednio z macierzy DH (plik Macierz_MD-G.json)
* węzeł subskrybuje temat /joint_states, publikowany przez węzeł /joint_state_publisher_gui, który podaje mu położenia zadane w złączach 
* pozycja narzędzia (końcówki) manipulatora publikowana jest na temacie /pose_stamped_nonkdl i wizualizowana w Rviz

### kdl_dkin.py
* węzeł rozwiązujący prostą kinematykę z użyciem KDL
* parametry wczytywane są z pliku urdf_wyniki.yaml, opisanego w dokumentacji laboratorium 2
* podobnie jak w pliku nonkdl_dkin.py, węzeł subskrybuje temat /joint_states
* pozycja końcówki publikowana jest na temacie /pose_stamped_kdl i wizualizowana w Rviz


***

## Uruchomienie programu
Przed uruchomieniem symulatora trzeba przygotować środowisko:
* `pip3 install mathutils`
* `sudo apt-get install python3-pykdl`

### Uruchomienie wizualizacji:
* `colcon build --symlink-install --packages-select anro3`
* `. install/setup.bash`
* `ros2 launch anro3 anro3.launch.py`

### W celu uruchomienia węzłów publikujących pozycję końcówki:
(w oddzielnych terminalach)
* bez kdl:
`ros2 run anro3 nonkdl`
* z kdl: 
`ros2 run anro3 kdl`

***

## Grafy węzłów
* `nonkdl_dkin.py`:

![rqt_nonkdl](https://user-images.githubusercontent.com/53496279/116017491-02cc6700-a640-11eb-86c4-fdd4aff3dcd6.png)


* `kdl_dkin.py`:

![rqt_kdl](https://user-images.githubusercontent.com/53496279/116019085-b7b45300-a643-11eb-8691-814242f602b5.png)

* `nonkdl_dkin.py` i `kdl_dkin.py` jednocześnie:

![rqt_nonkdl_kdl](https://user-images.githubusercontent.com/53496279/116019127-cc90e680-a643-11eb-81ef-b265971b3cfd.png)

***

## Wizualizacja
Aby ułatwić rozróżnienie osi wyznaczonych przez nowe pliki, zostały one pogrubione i nieznacznie przesunięte
* `nonkdl_dkin.py`:

![rviz_nonkdl](https://user-images.githubusercontent.com/53496279/116017577-47580280-a640-11eb-833f-298320be370a.png)

* `kdl_dkin.py`:

// zdj grafu z kdl

* `nonkdl_dkin.py` i `kdl_dkin.py` jednocześnie:

// zdj puszczone jednocześnie


