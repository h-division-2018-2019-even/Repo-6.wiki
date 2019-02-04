# Need statement 
## Seed sowing bot

 Planting is the most important process in agriculture. It is a very exhausting and slow process that requires a lot of human effort. Here we propose the design and manufacture of a fully automatic seed sowing bot that automates this task.Also the unskilled farmer can be easily operated automatic seed sowing system.In this project we are focused on seed sowing processes and a attempt to solve the problem.
### clients : guide
### designers:

Question such as|This question will help the designer to|catagory
-|-|-
1.How many types of seed you’re expecting you will be sowing using the bot ?|minimum Three types of seed.|clients objective
2.Who should be able to operate this bot ?|Even an illiterate person should be able to operate this (it should be user-friendly)|clients objective
3.Type of crop you want to grow?|minimum three types (especially Rice).|clients objective
4.What size is bot expected to be?|The bot is expected to be of 1ft height & 30*20cm dimension|constraints
5.wieght of the bot?|upto 2 kg|constraints
6.Would the machine is expected to facilitate the drop of fertilizer?|For of now no|function
7.How much the bot can cost ?|less than 4000 rupees|constraints
8.What  should be the capacity of the seed container|100 grams|constraints
9.What indication it is expected to give ?|It should indicate with the beep when it reaches the dead end.|function
10.Should give a signal when the seed gets finished in the container?|Yes, it should give a signal|function
11. What are the other task is the bot expected to do other than seed sowing ?|Identify the range.|function
Where is  the bot is expected to move on ?|On the hardened soil & farm.|function

### The information through the basic survey & customers interaction & arrive at requirements 
**Observation & from Litsurvey**|**Requirements** 
-|-
1.user-friendly.|the an illiterate person should be able to use it
2.upto 500 gms.|the capacity of the container should be a lot.


### 1.1	identify the clients objectives .
step1:purpose the list of design objective.

S.NO|OBJECTIVES 
01|interactive seed sowing bot.
-|-
02|user-friendly.
-|-
03|accuracy 
-|-
04|remote range 
-|-
05|capacity

06|cost efficient


### 1.2   Prioritize the identified design objectives
**pair-wise camparison  chart PCC**


Objectives| User-friendly | Range | Capacity | accuracy | Cost efficient | Total
-|-|-|-|-|-|-
Userfriendly | xxxx | 0 | 0 | 0 | 0 | 0
range| 1 | xxxx | 0 | 0 | 0 | 1
capacity | 1 | 1 | xxxx | 0 | 0 | 2
accuracy|1|1|1|xxxx|1|4
cost efficient|1|1|1|0|xxxx|3


### Rank the objectives.
1.accuracy
2.cost efficient 
3.capacity
4.range
5.user-friendly

### Identify the objectives

* Minimum Three types of seed are expected to sow, 
* 
* User-friendly 

### Problem definition version 1.1
The bot should be easy to use i.e. the bot can be operated by an illiterate person also. it should be able to move on the hardened soil. It should be capable to sow the diff types of seeds & it should able to send signal when the seed gets emptied in the container. It should be under the given cost & of the desired height weight & size. 

### Identify the constraints 

* Illiterate person (it should be user friendly)
* seed container 100 grams
* budget 4000 rupees only.
* weight2-2.5 kg.
* 30*20cm in dimension & 1 feet height.
### Problem definition 1.2 

The capacity of the seed container should be 100 grams. Type of crop grown is rice; the budget for the bot is 4000 rupees. The bot is expected to be of 1ft height & 30*20cm dimensions & up to 2 kg weight. It should indicate with the beep when it reaches the dead end.

### Identify the function 
* It should beep when it reaches the dead end 
* move on Hardened soil & farm.
* It should indicate when the container gets emptied


 ### Problem definition version 1.3 

The data input is provided to the microcontroller, which is mounted in the machine to processes the input data. Depending on the pitch, the machine then moves through the distance specified in the pitch. The distance can be calculated using rotary encoders. When the machine covers the respective distance the machine stops to sow the seed. When the machine stops the microcontroller signals the seed sowing mechanism to sow the seed at a specified pitch.
This bot can be added with other sensors such as soil pH sensors and temperature and humidity sensors which are other factors in farming. The vehicle can be added with a mechanism to remove the weeds.












