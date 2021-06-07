## Cel projektu
Celem projektu była interpolacja ruchu robota na podstawie zadanych położeń stawów (część 1) oraz na podstawie zadanej pozycji w przestrzeni kartezjańskiej (część 2).
## Instrukcja obsługi
Na początku konfigurujemy środowisko komendami:
* `colcon build --symlink-install --packages-select anro4_interface`
* `colcon build --symlink-install --packages-select anro4`

W każdym nowootwartym oknie terminalu używamy komendy:
* `. install/setup.bash`

Aby włączyć Rviz'a używamy komendy:
* `ros2 launch anro4 anro4.launch.py`

**Część Pierwsza**
Program uruchamiamy w terminale przy użyciu komendy:
* `ros2 launch anro4 jint.launch.py `
Włączamy tym samym plik launch, którym uruchamiany jest węzeł jint oraz model robota, robot_state_publisher oraz joint_state_publisher. Następnie   uruchamiamy węzeł klienta, który wysyła żądania do serwera jint komendą:
* `ros2 run anro4 interpolation_client 'a b c t m'`, gdzie:
> * a - kąt pierwszego stawu
> * b - kąt drugiego stawu
> * c - kąt trzeciego stawu
> * t - czas interpolacji
> * m - metoda interpolacji: 'linear' albo 'trapezoid'

Wartości a b c objęte są limitami:
> * a od -6.28 do 6.28
> * b od -2.10 do 2.10
> * c od -1.43 do 4.39
Jeśli podana wartość wykroczy poza te limity, ustawiona zostanie wartość najbliższego jej limitu.

**Część Druga**
Program uruchamiamy w terminale przy użyciu komendy:
* `ros2 launch zadanie4 oint.launch.py`
Włączamy tym samym plik launch, którym uruchamiany jest węzeł oint oraz rviz bez modelu robota, robot_state_publisher oraz joint_state_publisher. Następnie   uruchamiamy węzeł klienta, który wysyła żądania do serwera oint komendą:
* `ros2 run anro4 op_client 'x y z r p ya t m v'`, gdzie:
> * x - wartość x położenia
> * y - wartość y położenia
> * z - wartość z położenia
> * r - wartość obrotu 'roll'
> * p - wartość obrotu 'pitch'
> * ya - wartość obrotu 'yaw'
> * t - czas interpolacji
> * m - metoda interpolacji: 'linear' albo 'trapezoid'
> * v - wersja zadania: ext - z obrotami roll, pitch, yaw oraz std - bez obrotów

## Działanie programu
**Część Pierwsza**
Struktura programu składa się z węzła jcmd oraz wezła jint, które komunikują się w strukturze klient - serwer. Klient wysyła do serwera zadane współrzędne pozycji końcowej końcówki, czas oraz metodę interpolacji. W odpowiedzi na rozkaz, serwer jint interpoluje ruch końcówki manipulatora i publikuje jej położenie na temacie. Po zakończonej interpolacji serwer wysyła wiadomość do klienta informującą o zakończeniu działania.Struktura przesyłanych informacji jest następująca:

`float64 position_joint1`

`float64 position_joint2`

`float64 position_joint3`

`float64 interpolation_time`

`string method`

`---`

`string server_feedback`

Powyższa struktura przesyłanej od klienta wiadomości zdefiniowana jest w pliku Interpolation.srv. Znajduje się on w oddzielnym pakiecie - anro4_interface w folderze srv.

**Część Druga**
Część druga:

Struktura programu składa się z węzła ocmd oraz wezła oint, które komunikują się w strukturze klient - serwer. Klient wysyła do serwera zadane współrzędne pozycji oraz orientacji końcowej końcówki, czas oraz metodę interpolacji oraz wersję zadania (podstawową/rozszerzoną). W odpowiedzi na rozkaz, serwer jint interpoluje ruch układu i publikuje jej położenie na temacie. Po zakończonej interpolacji serwer wysyła wiadomość do klienta informującą o zakończeniu działania. Struktura przesyłanych informacji jest następująca:

`float64 x_goal`

`float64 y_goal`

`float64 z_goal`

`float64 roll_goal`

`float64 pitch_goal`

`float64 yaw_goal`

`float64 interpolation_time`

`string method`

`string version`

`---`

`string server_feedback`
Powyższa struktura przesyłanej od klienta wiadomości zdefiniowana jest w pliku OpInterpolation.srv. Znajduje się on w oddzielnym pakiecie - anro4_interface w folderze srv.

**Interpolacja liniowa**
Aby wyznaczyć kolejne pozycje interpolacji liniowej należy znać pozycję początkową i końcową i ilość dostępnych kroków interpolacji (ilość kroków = czas / długość kroku). Ponieważ w każdym kroku chcemy, aby pozycja końcówki robota albo układu współrzędnych zmieniała się o tyle samo w każdym kroku, wystarczy podzielić potrzebny do pokonania dystans i w każdym kroku publikować pozycję o krok dalszą

**Interpolacja trapezowa**
Bardziej złożoną interpolacją jest interpolacja trapezowa - wpływaliśmy w niej na szybkość zmiany pozycji:
1. Prędkość rosła liniowo przez pierwsze 20% ruchu
2. Prędkość była stała przez kolejne 60% ruchu
3. Prędkość malała liniowo przez ostatnie 20% ruchu

Ruch robota przy interpolacji trapezowej jes płynniejszy i nie występuje w nim 'szarpnięcie'.

jint
![jint](https://user-images.githubusercontent.com/53496279/117657344-be8daa80-b199-11eb-849c-a06e7d731d9a.png)

oint
![oint](https://user-images.githubusercontent.com/53496279/117657430-d36a3e00-b199-11eb-88e9-1be05b9dd29b.png)