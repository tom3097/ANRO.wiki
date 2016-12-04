# Krotki opis

Etap ten polegal na zmodyfikowaniu pakietu z laboratorium 3 w taki sposob, aby mozna bylo podawac koncowa pozycje robota (wartosci theta1, theta2, d3) oraz czas po jakim ma ona zostac osiagnieta. Korzystajac z interpolacji trzeba bylo zwizualizowac w RVIZ ruch robota.

Pliki zrodlowe

src/MovePublisher.cpp

Wezel publikujacy, pozwala na wysylanie komunikatow z pozycja koncowa robota oraz czasem po jakim ma ona zostac osiagnieta.

src/InterpolTraject.cpp

Wezel interpolujacy polozenie robota oraz rysujacy trajektorie ruchu.

launch/traj_inter_launch.launch

Plik uruchomieniowy.

msg/JointStateInter.msg

Plik z definicja wiadomosci uzywanej do komunikacji pomiedzy wezlami MovePublisher a InterpolTraject.

Schemat

![Lab4Graph](https://github.com/tom3097/ANRO/blob/master/urdf_robot/static/lab4graph.png)

Uruchamianie

W celu uruchomienia nalezy wpisac w terminalu:

<code>roslaunch urdf_robot traj_inter_launch.launch</code>

<code>rosrun urdf_robot MovePublisher THETA1 THETA2 D3 DURATION</code>

Gdzie:
* THETA1 - nowa wartosc theta dla jointa numer 1
* THETA2 - nowa wartosc theta dla jointa numer 2
* D3 - nowa wartosc d dla jointa numer 3