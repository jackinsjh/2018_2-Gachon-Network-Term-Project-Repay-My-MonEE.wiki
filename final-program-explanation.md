## Description of "Nae Don AiGapNi?" 
![description](https://user-images.githubusercontent.com/43871679/49723182-a4d69900-fca9-11e8-933b-15996e1654cc.PNG)  
저희는 지루하고 안정적인 일상에서 벗어나, 돈 때문에 힘겹게 살아가는 색다른 경험과, 컴퓨터 네트워크에 관한 지식을 익힐 기회를 제공해 드리기 위해 게임 '내 돈 아이갚니?'를 개발하게 되었습니다. 당신은 약간의 대출을 받은 상태로 현금을 가지고, 계속 생활비로 돈이 나가는 상황에서 생존을 위해 힘겹게 살아가야 하는 세상으로 가게 될 것입니다. 일을 해서 돈을 벌고(현실에서의 컴퓨터 네트워크 관련 지식을 뽐내는 데도 큰 도움이 될 것입니다!), 힘겹게 번 돈으로 도박장에서 일확천금을 노려 보고, 배고픔, 절망, 사채업자에게 쫓겨 가며 안정적인 삶을 위한 투쟁을 시작하세요!
The main character of this game is a poor guy, lent much money from a savage loan shark, Zhang Chen. you must quickly repay the loan to Zhang Chen, who is getting angrier and angrier as time passes. And to pay for your character's daily expenditure, you can make money buy working on a company, or go to a casino to try to strike it rich. Your goal is to repay all the debt and make much money by doing those things.

## Development goal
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

## Key Features
![features](https://user-images.githubusercontent.com/43871679/49724253-37783780-fcac-11e8-9159-199171ef41b2.PNG)  
* 회원가입, 로그인을 통해서 게임 진행 정보를 보존 가능합니다.
* 당신은 약간의 대출을 받은 상태로 약간의 현금으로 게임을 시작하게 됩니다. 당신에게는 허기, 현금, 정신건강 등의 각종 지표가 있습니다.
* 매일 생활비가 나가게 되니, 가만히 있으면 결국 굶게 될 겁니다. 돈을 벌어 오세요!
* 회사에서는 당신에게 컴퓨터 네트워크에 관한 직무 연수를 시키는군요. 열심히 네트워크 관련 지식을 공부하며 일을 하면 안정적으로 돈을 벌 수 있습니다! 그리고 현실에서도 네트워크 관련 지식을 뽐낼 수 있습니다!
* 도박장에 가서 블랙잭을 플레이해서 일하며 열심히 번 돈을 기반으로 일확천금을 노려 보세요!
* 돈이 없으시다구요? 걱정 마세요! 대출의 문은 당신에게 언제나 열려 있습니다! 당신이 감당할 수 있다면요.
* GUI 기반 게임 구현을 통해 더 실감나는 가상 라이프를 즐길 수 있습니다.
* 이 외에도 개발 일정이 허락한다면 더 다양한 일들을 추가할 예정입니다!

## 주요 특징
* 네트워크 관련 공부를 하며 네트워크에 대한 지식을 쌓고, 게임에서의 돈까지 벌 수 있습니다.
* 열심히 일했다면 보상이 따라야겠죠. 열심히 일해 번 돈으로 짜릿하게 도박장에서 일확천금을 노려 보세요!
* 매일 생활비가 지출되므로, 생존을 위해 돈을 버는 스릴을 즐길 수 있습니다.

## 프로그램의 구조와 진행
1. 그래픽 리소스와 프로그램의 클라이언트 부분은 클라이언트에 위치하고, 각종 요청에 대한 중앙 처리를 하는 프로그램의 서버 부분은 서버 컴퓨터에 위치하게 됩니다.
2. 클라이언트가 서버에 접속하면, 아이디와 비밀번호를 입력해 로그인을 합니다.
3. 로그인 정보를 바탕으로 캐릭터의 정보를 서버에서 불러와 게임을 하던 부분을 로드합니다.
4. 게임 시간 기준, 매 일마다 하나의 행동(도박장, 일, 대출 등)을 할 수 있고, 클라이언트가 행동 선택을 하면 서버가 그에 응답을 하고 캐릭터의 파라미터 변동 시 정보를 최신화합니다. 그리고 서버가 다음으로 클라이언트가 선택해야 하는(베팅, 대출 금액 선택 등)것에 대해 다시 질의를 하고, 클라이언트가 다시 선택을 하는, 서로 질의를 주고받는 것을 반복하며 게임이 진행되게 됩니다.

## 사용될 기술
* 자바 프로그래밍 언어
* 자바 관련 네트워크 라이브러리  
* 자바 관련 GUI 그래픽 툴과 라이브러리(JFrame, Swing 고려 중)

## 각 구성원의 역할
* 손재호 : 프로젝트의 스케줄/작업 경과 관리, 깃허브 페이지 관리, 게임의 알고리즘과 프로그램 구현, final proposal, final report
* 권순완 : 게임의 GUI화, 그래픽 리소스의 활용, final presentation
* 박기성 : 게임의 알고리즘과 프로그램 구현, first proposal ppt 제작
* 배태원 : 게임의 알고리즘과 프로그램 구현, first proposal 발표

## 타임라인
* 10/27~11/4 블랙잭 게임 모듈의 제작과 게임의 프로토타입 버전 제작
* 11/5~11/18 블랙잭 이식과 게임의 본격적인 구현
* 11/19~12/2 게임의 GUI 화 작업
* 12/3~12/10 최종 발표 준비와 게임의 개선 작업
* 12/11 최종 발표

## 예상 문제점
* 서버에 사용자 정보를 저장하는 방식
* 서버와 클라이언트 간 통신 규약의 지속적인 개선이 필요
* 게임의 GUI화와 기반 CLI 프로그래밍의 충돌
