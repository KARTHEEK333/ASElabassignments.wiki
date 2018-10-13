## **Team Id: 7-2**
**Student_name1 : SIREESHA KEESARA**

**ClassId : 27**

**Student_name2 : KARTHEEK KATTA**

**ClassId : 25**

**Video Link: https://youtu.be/J051bWg8XyQ**

## AIM

### PART1

->To create an android application with sign up and login activitie and using  Firebase for the Real Time storage.

->To have a home activity which should consists of any machine learning APIs.

->To use any of the smart phone hardware features like Sensors/Camera/Media/Connectivity/Maps etc.


## **PART 1** 

###**Login Page** 

A login html page is created with two input fields email and password and two buttons register and login. It uses Email authentication of firebase.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/login%20html.PNG)

If the User is not registered he will enter the email address and password and click register upon which listener calls createUserWithEmailAddressAndPassword method which creates and store the data in the firebase using databasereference.setValue. If the user is already exsisting it throws a message saying registration failed.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/login%20java.PNG)

###**Home Page** 

A home html page is created where user will be able to give a speech using google mike and two buttons one to analyze the text and another to signout.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/home%20html.PNG)

Upon clicking Analyze text it will analyze the attitude of the writer is positive ,negative or neutral and displays and upon clicking signout its navigates to the login page.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/home%20java.PNG)

### **Output**
**Login Page Output**

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/Screenshot_2018-10-12-22-54-32-076_com.example.sireesha.labassignment2.png)

**Home Page Output**
Dispalys the home page with the logged user name.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/Screenshot_2018-10-12-22-55-44-609_com.example.sireesha.labassignment2.png)

Speech to text Output.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/Screenshot_2018-10-12-22-56-01-821_com.example.sireesha.labassignment2.png)

Sentiment Analysis of the entered text.

![](https://github.com/KARTHEEK333/ASElabassignments/blob/master/lab%202/documentationAndroid/lab2/Screenshot_2018-10-12-22-56-09-360_com.example.sireesha.labassignment2.png)

### PART2

->To create an Ionic application with a main page which should be a mashup of at least two web services.

->To write at least 3-unit test cases related to the application and to use atleast one  cordova plugin.






