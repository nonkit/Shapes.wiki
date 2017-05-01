# Mouse Debug Code

You can use mouse debug code if you set debug = "True".

While debug, you can see such as following information in title.

* Shapes X.X set DU - Mouse Down and Up handler set
* Shapes X.X set D R - Mouse Down handler set / Flag released is "True"
* Shapes X.X set MU C - Mouse Move and Up handler set / Flag clicked is "True"
* Shapes X.X released 120,250 DU R - Mouse released / Mouse Down and Up handler set / Flag released is "True"
* Shapes X.X released 431,33 DU MR - Mouse released / Mouse Down and Up handler set / Flag moved and released is "True"
* Shapes X.X released 423,163 DU CMR -Mouse released / Mouse Down and Up handler set / Flag clicked, moved and released is "True"

Shapes X.X \<smrc\> \<dmu\> \<cmr\><br>
**\<smrc\>**<br>
set - Mouse_SetHandler called<br>
moved x,y - Mouse_OnMove called<br>
released x,y - Mouse_OnUp called<br>
clicked x,y -  Mouse_OnDown called<br>
**\<dmu\>**<br>
D - Mouse Down handler set<br>
M - Mouse Move handler set<br>
U - Mouse Up handler set<br>
**\<cmr\>**<br>
C - flag clicked is "True"<br>
M - flag moved is "True"<br>
R - flag released is "True"<br>
____