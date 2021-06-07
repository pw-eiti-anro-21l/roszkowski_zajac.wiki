## Cel projektu
Celem projektu było wyznaczenie położenia stawów manipulatora pozwalającego na osiągnięcie danej pozycji przez jego końcówkę. Wynikiem jest możliwość rysowania końcówką manipulatora kształtu (prostokąta lub elipsy) o wymiarach podanych w konsoli.

## Instrukcja obsługi
Na początku konfigurujemy środowisko komendami:
* `colcon build --symlink-install --packages-select anro5_interface`
* `colcon build --symlink-install --packages-select anro5`

W każdym nowootwartym oknie terminalu używamy komendy:
* `. install/setup.bash`

Aby włączyć Rviz'a używamy komendy:
* `ros2 launch anro5 anro5.launch.py`

W kolejnym oknie terminalu uruchamiamy węzeł ikin rozwiązujący kinematykę odwrotną oraz service oint:
* `ros2 launch anro5 oint.launch.py`

Po uruchomieniu tej komendy można włączyć wyświetlanie się markera wyznaczającego drogę pokonaną przez końcówkę manipulatora. W oknie Rviz, należy kliknąć na przycisk _Add_ w lewym dolnym rogu, a następnie przejść do zakładki _By topic_, a z niej wybrać _MarkerArray_ 


W ostatnim oknie terminalu zadajemy z węzła ocmd ruch końcówki po prostokącie lub elipsie
* `ros2 run anro5 oint_client a b t m`, gdzie:
> * a - bok prostokąta / półoś elipsy
> * b - bok prostokąta / półoś elipsy
> * t - czas interpolacji
> * m - kształt do narysowania: 'rectangle' albo 'ellipse'

## Ruch po prostokącie
Wymiary prostokąta podane w konsoli to dwie liczby typu float: a i b.
Końcówka manipulatora porusza się po osiach x i z oddalając się od pozycji początkowej o +/-a lub +/-b.

## Ruch po elipsie
Do zadania pozycji końcówki wykorzystane zostały równania elipsy:
> * pos_x = current_position[1] + a*cos(2*pi*step/steps)
> * pos_z = current_position[2] + b*sin(2*pi*step/steps)

