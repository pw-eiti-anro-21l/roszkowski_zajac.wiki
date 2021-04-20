## Ustawienie Manipulatora
Na podstawie tablicy DH(Macierz_MD-G.json) podawanej w ustalonej przez nas konwencji, tj. w listach z parametrami fizyki linków w formacie .json, plik 'dh_to_rpy.py' tworzy plik urdf w formacie .yaml ze wszystkimi parametrami gotowymi do prezentacji robota. Przy liczeninu parametrów 'xyz' oraz 'rpy' dla każdego z jointów, program zapisuje także paramtry 'length' i 'xyz' dla każdego z linków.

Korzystając z 'xacro', w pliku **'robot_arm.urdf.xacro.xml' **ustawiamy pozycje manipulatora pobierając ją z .yaml. W podanym wcześniej pliku ustawiamy stawy jako 'fixed', wiec jest to statyczna reprezentacja naszego manipulatora. 

W pliku urdf możemy ustawić następujące wartości dla:

Łączników:
* nazwa łącznika
* masa
* parametry inercji
* promień
* nazwa materiału
* kolor
* parametry kolizji

Stawów:
* nazwa stawu
* typ stawu
* dziecko
* rodzic
* oś obrotu
* parametry ograniczeń

[[images/Screenshot from 2021-04-20 09-40-05.png]]

## Stawy ruchome:
W pliku **'robot_arm_move.urdf.xacro.xml'** pierwsze trzy stawy (base-link1, link1-link2, link2-link3) ruszają się dzięki zastosowaniu 'revolute' zamiast 'fixed', wybraniu osi obrotu np.'<axis xyz="1 0 0" />' oraz limitów ruchu stawu np.'<limit lower="-2.10" upper="2.10" effort="10" velocity="10"/>'.
Do ruszania stawami przydaje nam się rozszerzenie joint_state_publisher_gui, które zapisaliśmy w pliku 'rviz.launch.py'.

## Uruchomienie programu
Przed uruchomieniem symulatora trzeba przygotować środowisko:
* `pip3 install transformations`
* `sudo apt install ros-foxy-xacro`
* `sudo apt install ros-foxy-joint-state-publisher`
* `sudo apt install ros-foxy-joint-state-publisher-gui`

A następnie wczytać nasz system połączeń:
* `colcon build --symlink-install --packages-select anro2`
* `. install/setup.bash`

**Dla stawów nieruchomych program włączamy komendą:**
* `ros2 launch anro2 demo.launch.py`

[[images/Screenshot from 2021-04-20 09-37-35.png]]

**Dla stawów nieruchomych należy włączyć 2 równoległe okna terminalu:**
* `ros2 launch anro2 rviz.launch.py`
* `ros2 launch anro2 demo_move.launch.py`

[[images/Screenshot from 2021-04-20 09-39-24.png]]