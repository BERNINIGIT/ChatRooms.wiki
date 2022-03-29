Welcome to the ChatRooms wiki!

TechStack:

Front-End:
React, SignalR

Back-End:
RabbitMQ
SignalR, MediatR
NET 5, Net Core 3.1
SQL Server

Unit Testing:
xUnit, Moq

How to:

Run the project:
1. Ensure you have Node.js installed.
2. Ensure you have SQL Server Express installed. The project uses a local server instance to run ASP.NET Identity.
3. Run **update-database** command to apply migrations scripts into new SQL tables for ASP.NET Identity. In Visual Studio go to **Tools** -> **NuGet Packge Manager** -> **Package Manager Console**. In **Package Manager Console** set **Default Project** to **ChatRooms**, in input PM> run **update-database** command.
4. The solution consists in 2 executable projects. To run them both at the same time, right-click any of those projects, go to **Debug** -> **Start New Instance**, do the same for both. You could see some prompts asking to trust the certificates, click on yes and continue.
* ChatRooms: The main screen where you can start chatting.
* ChatRooms.ChatBot: Self-hosted app that gets quotes for users in the chat.

Use the project:
1. Only registered and logged users can use the chat. So go to **Register** menu, fill out **Email**, **Password** and **Confirm password** fields and click on **Register**.
![image](https://user-images.githubusercontent.com/33702030/160704431-8bc29a06-0fa7-4bfa-9c44-ea550df2626b.png)
Click on **Click here to confirm your account **afterwards.
![image](https://user-images.githubusercontent.com/33702030/160704716-7a9e21fa-f085-419d-8584-d5324464d9dc.png)

2. Login to the screen. Click on **Login** menu. In **Log In** screen provide **Email** and **Password** and click on **Log in**.
![image](https://user-images.githubusercontent.com/33702030/160704974-67f82319-27f6-4689-92ad-c5238a27c516.png)
3. Now in the main screen you can see a **Message** input. Enter some text and click on **Submit**. You should see your message appearing below.
4. Open a new inPrivate window in your browser, enter this address: https://localhost:44388/, and repeat steps 1-3. Now you should see the message reflected in both screens.
![image](https://user-images.githubusercontent.com/33702030/160706443-bcde6a1e-74dc-48a5-9152-67c643efb0cd.png)

5. In any of the chatting screens enter **/stock=aapl.us**. Now a **Stock Bot** user should throw the message: **AAPL.US quote is $[some number] per share** reflected in both chatting screens. Try replacing **aapl.us** with some other quote id.
![image](https://user-images.githubusercontent.com/33702030/160707026-95b1f3bb-a498-4f71-b96b-88adfcf97402.png)


Future features:
* Allow users to send messages in more than one chat room.
