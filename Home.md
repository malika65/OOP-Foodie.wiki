Welcome to the OOP-Foodie wiki!
Name : Foodie 
Author : Malika Satimbaeva 
Group : COM-18 

Introduction :  
This project is based on the popular fast food chain McDonald’s. In their eatery they have big screen with menu . People can make order and pay for it very easy , without connecting with waiters or talking with staff. Also they can pay with cards , so it is very comfortably and doesn’t take too much time.  
What do you need: IntelliJ IDEA , Scene Builder , MySQL. 
What problems do project solve : 
1.Convenient and understandable interface
2.Person don’t need to talk with waiter
3.You know when exactly you order will come
4.The ability to use as an application for a café
5.No need to stand in line

Explanation : 
First of all , if this project will be used like application for café , we need to connect IntelliJ IDEA with MySQL database. For this , you need to click on the right of the IntelliJ a part with database and add there MySQL.
To make a connection between IntelliJ IDEA and MySQL you need to write the following code:

 ![](https://i.imgur.com/goCn0ZS.png)
After write some code to create database and table, which will store all information . In our case it is username , surname, email  and password.
![](https://i.imgur.com/zRWcxfq.png)
![](https://i.imgur.com/hPzWqf6.png)
This is how your table will look :
![](https://i.imgur.com/ykeMaEO.png)
Secondly , create JavaFX new project in IntelliJ IDEA .There are controller and main class.
Thirdly , Create new file in Scene Builder .
If you don’t have an account , click  “Register” button which open another page with another controller.
First page looks like that:
![](https://i.imgur.com/azkW6EZ.png)
There you can write information about you and save it. It is saved in the table. After click “back “ button and return to the first page. So you can login.![](https://i.imgur.com/KD020tg.png)
There are two scrollPanes  and three buttons.
First scrollPane have menu contests , second have submenus.
![](https://i.imgur.com/DNUXEPh.png) 
“My order” button open a pane , which have TextArea . If you click a dish it will be add to this area.
There are button “ Calculate the amount” ,which calculate amount of your order. “+” button add the dish , index of which you write in textField. “-“ button delete the dish , index of which you write in textField.
If you click “Make order” all information will be recorded in txt file. 
![](https://i.imgur.com/eApEIH7.png)
Explanation of code : In the first part you will use your connection with MySQL. Create an object of connection class, write SQL query as string and with executeQuery method check if there is this user in the table. 
![](https://i.imgur.com/byDjvO8.png)
There are a methods , which switch from one submenu to another through making panes visible or not.
![](https://i.imgur.com/4wiwGDZ.png)
REFERENCE
Connect IntelliJ to MySQL :
https://stackoverflow.com/questions/38660104/how-to-connect-intellij-with-local-mysql
https://www.jetbrains.com/help/idea/connecting-to-a-data base.html


 