## Description of "Nae Don AiGapNi?" 
![description](https://user-images.githubusercontent.com/43871679/49723182-a4d69900-fca9-11e8-933b-15996e1654cc.PNG)  
The main character of this game is a poor guy, lent much money from a savage loan shark, Zhang Chen. you must quickly repay the loan to Zhang Chen, who is getting angrier and angrier as time passes. And to pay for your character's daily expenditure, you can make money buy working on a company, or go to a casino to try to strike it rich. Your goal is to repay all the debt and make much money by doing those things.

## Development Goal
![goal](https://user-images.githubusercontent.com/43871679/49723428-1e6e8700-fcaa-11e8-8338-04791e29750a.PNG)  
We made this game so that you can learn some knowledge of computer networks and have fun at the same time.
When you work in the company, you have to solve some quizzes related to computer networks. If you answer correctly, you can get some money, however, if you fail, then an explanation appears and you cannot get money for that one...sadly.
And by making another choice of getting money, the blackjack game, we made this game instructional and fun.

## Developers
* Shon Jae Ho 201533649 sohnjaeho@naver.com
* Park Gee Sung 201533642 96sean@naver.com
* Bae Tae Won 201533647 gerrard1283@naver.com
* Kwan Sun Wan 201735807 phsons@naver.com

## Structure and Process
![structure](https://user-images.githubusercontent.com/43871679/49723541-62fa2280-fcaa-11e8-8cca-b9eaf0793b96.PNG)  
There are 3 classes on our program, GameClient, BlackJack, GameServer. On client's side, there should be GameClient and BlackJack, and on server's side, there should be GameServer.
* GameClient : The main class which proceed the game on the user's side.  
At first, the user enters the server's IP, then logs in or signs up. After that, proceed the game. When communication between client and server is needed when changing/refering user parameters or saving game, the GameClient sends the request by the pre-defined protocol and get the answer from server.
* BlackJack : The Blackjack class is called when a game client plays a blackjack game, and it plays a blackjack game and returns the results of the game back.
* GameServer : GameServer class does many kinds of things with user information.
First, the ID and password of all users who joined the server are saved in ID_PW_List.dat file. The cash, loan amount, and parameters of each user are also saved as dat files on server's side. And the server reads or edits them if necessary.
And when you run a server, the thread that manages the server connection of new clients creates new sockets and threads every time a new client arrives, that thread handles the client's requests. They also checks if login is valid, and a number of requests such as updating, querying, saving, etc. will be processed by threads assembled by this server class.

## Progress of the game
![progress](https://user-images.githubusercontent.com/43871679/49737788-0ceca580-fcd1-11e8-8705-78171687796d.png)  
1. The user logs in, if he doesn't have an account, then he can sign up and make a new account
2. The user logged in, the user starts with 5000 thousands won cash and debt, 100 of Zhang Chen's patience, and 100 of satiety parameter
3. The user can choose where to go everyday. Spending a day is continuously repeated.
* If you go to the casino, then you can play a blackjack game there. you may earn some money or lose some money according to your betting amount and game result.
* If you go to the bank, you can repay to or borrow some money from Zhang Chen.
* If you go to the company, you will solve some quizzes. If your answer is wrong, then the program will display some explanations. You can earn some money depending on the number of correct answers.
4. When a day ends--
* You spend 50 thousand won for your daily expenditure. If you cannot pay for it, then your satiety parameter will decrease by 10.
* If you have any remaining loan, then Zhang Chen's patience will decrease by 5 every day.
* If your satiety parameter drops below 0, then game overs - you died of hunger.
* If Zhang Chen's patience drops below 0, then game overs - angry Zhang Chen hurt you.
* You can choose if you would save your game

## Key Features
![features](https://user-images.githubusercontent.com/43871679/49724253-37783780-fcac-11e8-9159-199171ef41b2.PNG)  
* Through sign-up and login, the server stores game progress information by account. So users, on any PC, if they know their ID and password and can access the server computer, can call up their information and play games from anywhere.
* By combining work with blackjack games, we've created a sense of gambling that actually makes you feel like you're working hard and you're spending your money on it, and that's what makes the game.
* We created this program to help you build your network knowledge by solving network-related quizzes and viewing explanations in the context of work.
* One server creates multiple threads, and the program was built to handle multiple clients simultaneously. This allows the server side to manage user information and more easily, and allows multiple users to play games on one server at the same time.
* We've implemented GUI elements, which allow users to experience more visually as they play the game.
* This game only stores information on the server, so users cannot arbitrarily manipulate their own information, parameters, etc. If you later add the ability to commercialize this type of game, or interact online with other users, it would be a big advantage in the operation of this game.

## Used Technologies
![tec](https://user-images.githubusercontent.com/43871679/49724754-680ca100-fcad-11e8-9ff8-e2b62e68dbe6.PNG)  
* Java Programming Language
* Java Socket Library 
* Swing for GUI implementation

## Roles of Each Member
* Shon Jae Ho : Development of the program body/network, program integration
* Kwan Sun Wan : GUI implementation, program integration
* Park Gee Sung : Blackjack game development, GUI resource creation
* Bae Tae Won : Blackjack game development, GUI resource creation