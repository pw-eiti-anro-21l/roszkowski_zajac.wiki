Cala praca znajduje sie w folderze 'changed_keys_ANROlab1'. W nim mozemy znalezc typowe pliki konfiguracyjne srodowisko oraz 2 pliki dostosowujace je do zadania:
* movement_publisher.py
* change_launch.py

**movement_publisher.py**

Rozbudowany plik zawierajacy implementacje wezla kontrolujacego zolwia, ktory publikuje wiadomosci typu Twist na temacie /turtle1/cmd_vel. Dodatkowo wykorzystujac biblioteke curses.

**change_aunch.py**

Jest to Launchfile uruchamiajamiajacy wezel 'turtlesim_node' oraz 'control'.


***
**Instrukcja**

Zolwiem sterujemy za pomoca 4 klawiszy: 
* **u** -jazda w przod 
* **i** -jazda w tyl
* **j** -skrecanie w prawo
* **h** -skrecanie w lewo

1. Nalezy pobrac 'change_keys_anrolab1' i umiescic je w lokalizacji dev_ws/src

2. W katalogu skonfigurowac srodowisko komenda:

`colcon build --packages-select changed_keys_anrolab1`

3. Do wlaczenia turtle_sima trzeba teraz wpisac 2 komendy do zainicjowala 'launchera':

`. install/setup.bash`

`ros2 launch changed_keys_anrolab1 change_launch.py`

Po kliknieciu na nowo powstaly terminal jestesmy w stanie sterowac zolwiem:

[[images/Screenshot from 2021-03-22 09-54-06.png]]


Struktura:

[[images/Screenshot from 2021-03-22 10-02-52.png]]

