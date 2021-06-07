## Cel projektu
Celem projektu było wyznaczenie położenia stawów manipulatora pozwalającego na osiągnięcie danej pozycji przez jego końcówkę.

## Instrukcja obsługi
Na początku konfigurujemy środowisko komendami:
* `colcon build --symlink-install --packages-select anro5_interface`
* `colcon build --symlink-install --packages-select anro5`
oraz w każdym oknie terminalu używamy komendy:
* `. install/setup.bash`

Aby włączyć Rviz'a używamy komendy:
* `ros2 launch anro5 anro5.launch.py`

W kolejnym oknie terminalu uruchamiamy węzeł ikin rozwiązujący kinematykę odwrotną oraz service oint:
* `ros2 launch anro5 oint.launch.py`

W ostatnim oknie terminalu zadajemy z węzła ocmd ruch końcówki po prostokącie lub elipsie
* `ros2 run anro5 oint_client a b t m`, gdzie:
> * a - bok prostokąta / półoś elipsy
> * b - bok prostokąta / półoś elipsy
> * t - czas interpolacji
> * m - kształt do narysowania: 'rectangle' albo 'ellipse'
