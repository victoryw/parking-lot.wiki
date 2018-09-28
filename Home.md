Welcome to the parking-lot wiki!
思路：TDD + Simple Design + 重构 + 面向对象的设计原则（要注意接受不完美，成本收益！）+ 设计模式（要注意，要正式揭示意图）
沟通方式：让学员当一回BA来询问痛点，提供业务解决方案
Tasking: 让学员
重构发生在什么时候
时间？
顺序？


# Part-1
## 业务
- 构造一个场景：我是一个停车场的老板，来委托人保开发一个停车场系统。
- 痛点：着急上线；一个停车场，来了个人取车，我也搞不清楚他要提哪辆车？只能让他自己去找，还好没出事；我以后想做一个剩余车位的牌子(现在还不用做这个牌子，我知道多少空位就好)；收费我有另外的系统，不用这个系统管
- 现实中的停车场主要业务都有什么？停车、取车、收费

## Tasking
given parking lot has enough rooms, when park a vehicle, then should successfully
given parking lot has been full, when park a vehicle, then should failed

given parking lot has enough rooms, when park a vehicle, then should get a ticket.
given parking lot has parked the vehicles, when take the vehicle with its ticket, then should get the right vehicle.
given parking lot has parked the vehicles, when take the vehicle with error ticket, then should failed.
given parking lot has no parked, when take the  vehicle with error ticket, then should failed.
 
given parking lot has no vehicle parked, when get the available rooms,  should show the total room as all of the rooms
given parking lot has some vehicles parked, when get the available rooms, should show the total rooms number minus parked the vehicles number.   

## 简单设计检验  
意图：停满
 
## Part-2
### 业务
— 顺序停发 —— 一个排满下一个
- 顺序 —— 怎么排序？老板把所有的停车场排好序一起教给我的，按照老板给我的顺序 
- unhappy path? 所有停车场都挺满了
- 额外的需求：知道小弟的停车场还有空位么
### Tasking
* given the parking boy has some parking lot that any is not full, when the boy park the vehicle, then should be succss.
* given the parking boy has some parking lots that are full, when boy park the vehicle, then should be throw exp
* given the parking boy has two parking lots with 1 rooms，when he/she park the vehicle, then first parking lot is full and the second is empty
* given the parking boy has two parking lots with 1 rooms, the first is full, and the second is empty, when he/she park the vehicle, then first parking lot is full and the second is full. 

* given the parking boy has two parking lots with 1 rooms,  when boy park one Vehicle, then the boy should know the his own parking lot is not full
* given the parking boy has two parking lots with 1 rooms,  when boy park two Vehicle, then the boy should know the his own parking lot is not full

* given the parking boy, when boy park the car,when the boy could pick the parked vehicle with ticket
* given the invalid ticket, when the boy could pick vehicle by this ticket, then should be null
* given the ticket has used, when the boy could pick vehicle by this ticket, then should be null 
消除重复——测试里的重复？

# Part-3
## 设计
策略—— 尽可能揭示意图
里氏替换——partking Boy 的继承
## 简单设计
### 通过所有测试
### 尽可能揭示意图 --- 隐含的意图，满
### 尽可能少的元素 ---元素
### 尽可能消除重复