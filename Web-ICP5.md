**Name:**

Sai Haneesh Tanneru

**Class ID:**

37

**In Class Programming (ICP):**

**To-do application:**

Develop a basic to-do listapplication using Angular (not AngularJS)elements which are discussed and used in Use Case

**Countdown Timer:**
Develop a basic countdown timerapplication using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementingdisplay of the months, days, hours, minutes, and seconds to a user entered event.If possible, combine both the To-do and Countdown Timer in a single application.

**Solution:**

I am trying to combine both todo application as well as countdown timer into one application using angular.

Initially we create  component using ng component generator .After that we use ngc serve.

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/0.PNG)

After creating todo component we have 4 different files and they are named as follows todos.component.css. todos.component.html, todos.component.ts and todos.component.spec.ts.The todos html file consists of the html code whereas the css file is used for styling.Todos.ts is a typescript file which will be used to describe the behaviour of the application.

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/1.PNG)

This will help us in creating a app for the the to do list. The todo list will have add feature as well as delete feature.

For the to do list we need to code in such a way that it will appear one after another when we click on add button and we need also have the luxury to delete specific tasks.

When we add the task it will be be a saved task and the array of the tasks will appear one after the other.

In the Countdown timer task we have coded it in such a way that it have both negative as well as positive clock. If we chose a previous day or the date is in the past then the clock will count have negative values and it will count backwards.

If the date is of a future day then the clock will be a postive clock and it will count backwards.

Todos.ts consists of application features such as save task, delete task,selecting the time.

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/2.PNG)

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/3.PNG)

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/4.PNG)

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/5.PNG)

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/6.PNG)


**OUTPUT:**

![](https://github.com/HANEESH-TANNERU/Web-Cloud-Mobile/blob/master/ICP5/Images/7.PNG)