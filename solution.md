---
date: 2025-10-06
time: 08:24
aliases: "why i choose system design task in technojam : idk either"
source:
status: "started"
links: 
- technojam
type: "system design"
---
links:[[technojam]],[[system design]] 

# **Technojam-Audition-Task** 
# The Challenge
Your school wants to replace their old paper-based library system with a simple digital solution. Think through how students, teachers, and librarians would use this system.
## The Scenario
The school library has 10,000 books, 2,000 students, and 100 teachers. Currently, everything is tracked on paper cards, leading to lost books, long queues, and frustrated users. Design a system that makes everyone's life easier.
# the solution 
a website that also mobile responsive because web app is by default is portable, so it can be unified tech solution for there library need that will help student, teacher, librarians and admins
## defining the users and there needs
### students
- borrowing book 
- checking book availability
- checking when to return the books and late notifications 
- reserving seats in study tables (optional)
### teachers
- reserving book for class ( same as borrowing)
- checking availability of book
- request a book (if it is not in inventory teacher can ask system to buy and keep it in library )
- donate their books (own and purchased by them)
### librarians
- managing inventory (listing ,delisting or unavailable due some other issue like, physical damage  )
- fulfilling the book request of teachers and student(a teacher request to adding book will be taken serious )
- have some power for disciplinary action like suspension from library access 
- performing queries (borrowing and depositing book ) offline for student if then cant do it by there own
### admins
- dashboard to show statics of books
- power to perform all action that can a other user do 
- permission to manipulate data (but with permission to higher authority issuing no misuse of power)
- able to share static with other in many format(pdf, xlsx , sheets)
- updating the website and doing improvement and bug fix 
## a top level diagram for our tech-architecture (very rough and simple )

![it is a client server architecture](assets/1_top.svg) it is a client server architecture

## let now briefly talk about each component isolated
### feature required 
1. search the book > check availability 
2. borrow a book 
3. return a book or renew it 
	1. getting notify early to return avoiding fine
	2. renew it or accept it if it not late 
	3. ensuring fine for late return
4. statics dashboard (only for admin and deans )
5. reserve a book (teacher only)
6. reservation in reading space(for all )
7. donate a book
8. request a book 
9. credit score (a very option i will explain it to very bottom)
10. each book will have qr and rfid to scan and get it information
### clients
client can be :
- browser 
- apps(linux, windows,andriod,ios) this optional things
we will put effort to make a website and for apps for specific client can be achieve using packing our webapp with light weight browser that can be achieve very easy by frame works like Tauri and electron
so website is very important let design that our website 

#### website
this main place which can be seen and experience by user so we need to be very conscious about design keep 
*ui/ux design*

 
1. first page : login page  where you got fill username and password also role which will decide what feature you will get and what not this page can we also use in signup
 ![this is design for login/signup page](assets/2_login.svg)

2. second page almost same : ^ contain neatly tiled big rectangular button to be pressed and chosen by user what action he what to do also some action will be never showen to user which is decided by there role
 ![this is design for homepage page](assets/3_homepage.svg)

3. this page will for searching and checking availability of book 
 ![this is design for searching pagefrom there you can get idea whether books available or not ](assets/10_searchbox.svg)
4. this page is like cart for to track book you have and you can perform return and renew and this step can a flow will be discuss in  security section 
 ![this is design for login/signup page](assets/4_bookrack.svg) 
5. this is page of notification center more about that we will talk in up coming sections
 ![this is design for notification center page](assets/5_notify.svg) 
 6. this profile page of user so they see there profile and some other information related to them
 ![this is design for login/signup page](assets/6_profile.svg)
 
## working and flow of feature 
there we will discuss about what the path and flow behind achieve each feature there we discuss very important features flow like
1. *==searching books==*	login and sign up page --> fill detail and hit the login --> then verify the otp and get in --> landed on homepage--> click on "search books button" --> redirected to "book search page " --> fill the keyword and hit search or enter --> scroll down the result and check what he want 
![this is a visual flow of searching books](assets/7_steps1.svg)
2. *==borrowing books==*
	 login and sign up page --> fill detail and hit the login --> then verify the otp and get in --> landed on homepage--> click on "search books button" --> redirected to "book search page " --> fill the keyword and hit search or enter --> scroll down the result and check what he want-->choose the books you like then there button "add" for each book --> then go to your book bags --> in section "books you want" --> there you will the books you added in search page --> if you want all book press select all or you can choose --> then press borrow all--> then you ask you scan the qr of books --> after that this action will verify by otp --> now you can take this home 
	 ![this a visual flow of borrowing a book](assets/8_steps2.svg)
3. *==checking availability==*
	login and sign up page --> fill detail and hit the login --> then verify the otp and get in --> landed on homepage--> click on "search books button" --> redirected to "book search page " --> fill the keyword and hit search or enter --> scroll down the result and check what he want--> carefully look on color for boundry of books in search page if it says it availability 
	 ![this is manual to know which color say what about availibity of a book](assets/9_colorsignals.svg)
4. *==returning or renewing a book==*
	login and sign up page --> fill detail and hit the login --> then verify the otp and get in --> landed on homepage-->go to book bags--> go into section --> book you have --> then slect book you want to return --> then verify the otp and --> then your request will be resigrater --> take book physically to library and he will process and complete your request there
5. *==login and signup==*
	 open the app or go to the website called "library.gu.ac.in" and you get a interface of login and 'it will ask you to signup if you are new to website then --> enter your email id and put your role and create a password and add a number for 2FA verifications now you have a account now you can sign in   
6. *==your book rack==* 
	 this is like your cart to manage the books you like added then you borrow them as group and also same section you can find your current on going borrow and renew date or submitting date so that you can access this by there
	 *steps*:login and sign up page --> fill detail and hit the login --> then verify the otp and get in --> landed on homepage-->now on top left corner you get icon like "cart" or similar to book rack press that: -->now you are at your book rack page --> there you will found two sections-->
	 1. your book bags : it is like a cart + Wishlist where you can add book for borrow and also add into wish-list to borrow it later 
	 2. your book rack : this you current holdings book you have and books you to renew or return 
7. *==profile page==* 
		this section for showing user detail and also some addition information's
8. *==notification page==* 
		this page is where you can find all you notification which send by system and also reminder related to books 
		and notification also can send to user using push notification and email "both in critical case"   
## database feature and structure
this section we will talk about how we handle and store the data of 10,000 book, 1000 student and 100 teachers in very briefly so let start there abundant of option for database but we will go with sql based because need some advance feature like complex relation, transactional ability and  Atomicity, Consistency, Isolation, and Durability (ACID). so that my choice is sql DBMS 
### tables and structure 
we want to treat each and object very accurately which can be achieve by using transactional DBMS system that supports. sql most famous choices are postrsql,mysql and oracle but our final final choice will be postresql
1. USER :A table contain organize detail of user(student, teacher, libraryian ) and column that table contains are _"id ","name", "role", "gender", "age", "department", "holdings"_.
2. TITLES: A tables that will contain information of book as inventory and it many will use to show search result to user and checking availability and since there is not only one book of same titles like for example: "c the programming lang " will x no book of same title in library this tables will have column like _"title_id ","name", "genre", "quantity", "latest_copy", "author", "ISBN", "summary"_.
3. BOOK : this is a table important to track each and every copy of book with pin point accuracy so this table is for we treat a each book as unique entity yes two book can share the same "title_id" but there book_id will be unique at any case and so this table columns are _"book_id ","titles_id(FK)", "status"_.
4. LOAN/transactions : btw this is most important table so far this table will contain the recording who is given which unique book and when This table may contains column _"loan_id ","action", "from(fk to user, deafult lib)", "to/beneficiary  ", "date", "time", "fine", "status"_ 
note: this one of most important component of our project so far because the whole motive of switching to a digital library system is to organize data and tracking the each and every book accurately so there is still chance to improve but still it is book

## can be problematic and it's solutions

#### student not submitting book
*==problem:==*   some student don't submit book by any cause may them forget the "dates" or they cant come to submit what ever reason there still is a way to solve these kind of common issue 
*==solution:==*  push notification and email notification can remind them about deadline to return the books
*==problem:==* some student just take the book with intention to never ever return it the unlimited solution of that is
*==solution:==*  after reminding they twice or trice and send will get a printed notice to there mail and also to there teacher and they will be never also to library if on search found that they did on purpose to steal the book if they have real problem they will released with a nominal fine amount 
#### late in returning the books
if student get late in returning books and they accept the mistake in that case if this is first case we give them a warning and no fine
next time if same group get late so we will take that will considered as offense and should be liable to fine   
#### try to just borrow a lot book unnecessarily
some time student just try to over borrow book when they are new to to library when they don't there limit of how much they can read also this may be season problem but still it can create a shortage of book to committed reader of book(who are really needy student ) so this can imitate by "applying a limit to no of book you can keep for first years new student   
#### student try to steal book(autonomous stealing preventing system)-(optional feature)
this is a extreme case when some one try to get the book out of library without borrowing them and want keep it (in short trying to steal the possession of library ) it can prevent by few step like baggage checking at entry and exit point and also we can make app that will scan the qr on book and it show the name of current holder which can be verify by id card student have ! 
## security and loophole
#### security loophole can student try to return damaged books 
in return process there is extra layer of you only generate a request to return book but while time of taking book in it will be evaluated by a staff ensuring book are fine. then completing you return request
#### so login security
so who are accessing our app it matter so 2FA for all mandatory
*==staff==*: for there if they login one once and verify otp so there session will be active for 9 hours which enough so they can do there work just by verifying once a day
*==student==*: they can have login they will have ability keep login for as many time they want but for each crucial step they have to verify otp step like +=> returning a book request , borrowing a book request , paying fine/challan online 
## credit score (a optional feature)
it is a credit based system which depend on many thing like how many book do you issue in a period of time and how regularly you are returning the book without late so we raise there credit making them eligible to some extra feature like : late fee waver, so high limit of book them can, have reservation of reading hall through app
# resource i used to learn 
just to learn and put a stepping stone i used this video 
[a video by freecode camp explaining fundamental of system design](https://www.youtube.com/watch?v=m8Icp_Cid5o)
[video explain about which DBMS to use](https://youtu.be/cODCpXtPHbQ?si=yeW17cAu3zO3gxa2)