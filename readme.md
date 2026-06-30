# 创建型设计模式

- 创建型设计模式--“创建”说明该类别里面的设计模式就是用来创建对象的，也就是在不同的场景下我们应该选用什么样的方式来创建对象。

- es6知识补充：在es6里类的原型里的方法是不能当做构造函数的，即不能new来实例化

  ```javascript
  class Goudan {
      constructor() {
          new this["say"](); // 不可以，报错
      }
      say() {}
  }
  ```

- es6里原型里只能写方法

## 1. 单例模式

- 单例模式即一个构造函数不管new多少次，得到的都是同一个对象

```javascript
// 最简单的方式实现单例饿汉式
var single = {
    aa : function(){},
    bb : function(){}
}
// 或闭包的方式饿汉式
var single = (function() {
    var NUM = 10;
    return {
        aa : function(){},
        bb : function(){}
    }
})()

// es5懒汉式(闭包)
var Single = (function() {
    var ins = null
    return function(name, age) { // 参数放在里面
        if(!ins) {
            this.name = name
            this.age = age
            ins = this
        }
        return ins
    }
})()
var a = new Single("阿飞", 18)
var b = new Single()
console.log(a === b) // true

// es6
let Single = (function() {
    let ins = null
    return class {
        constructor() {
            if (!ins) {
                ins = this
            }
            return ins
        }
        aa() {}
        bb() {}
    }
})()
let a = new Single()
let b = new Single()
console.log(a === b) // true
```

## 2. 工厂模式

工厂模式即将多个同一类别的事物放在一个类里，即对外只暴露这个类（一个工厂提供一个创建对象的公共接口），根据传入的参数确定要实例化那个事物（类）

- 简单工厂模式

  ```javascript
  // 餐馆
  let Shop = (function() {
      // 卖牛排
      class Steak {
          constructor() {
              this.price = 30
              this.time = 20
          } 
      }
      // 卖面条
      class Noodles {
          constructor() {
              this.price = 10
              this.time = 10
          }
      }
      // 卖烧烤
      class Grill {
          constructor() {
              this.price = 25
              this.time = 36
          }
      }
      return function(name) {
          let o = null
          switch(name) {
              case "Steak" : 
                  o = new Steak()
                  break
              case "Grill" : 
                  o = new Grill()
                  break
              case "Noodles" :
                  o = new Noodles
                  break
          }
      	return o
      }
  })()
  let customer1 = new Shop("Steak"); // 点了一份牛排
  let customer2 = new Shop("Grill"); // 点了一份烧烤
  let customer3 = new Shop("Noodles"); // 点了一份面条
  ```

- 工厂方法模式

  ```javascript
  class Shop {
      constructor(name) {
          this[name]()
      }
      Steak() {
          this.price = 30
          this.time = 23
      }
      Grill() {
          this.price = 25
          this.time = 11
      }
      Noodles() {
          this.price = 5
          this.time = 10
      }
  }
  console.log(new Shop("Noodles"))
  console.log(new Shop("Steak"))
  console.log(new Shop("Grill"))
  ```

- 抽象工厂模式

  - 仅仅作为父类给子类继承用，作用是同意API接口，或者说是用来规避错误；

## 3. 建造者模式

- 建造者模式：可以将一个复杂对象的==构建==与其==表示==相分离，使得同样的创建过程根据传入的参数的不同可以创建不同的表示。表示部分可以独立的进行维护和修改，而不受构建部分的约束。也可以说是将创建对象的过程与对这个对象的属性的处理过程（处理过程非常复杂）分离开
- 建造者模式主要用于分步骤构建一个复杂的对象的情景，在这其中“分步骤”是一个稳定的算法。
- 流程：客户提出需求 -> 指挥者根据用户需求，指挥建造者去完成需求的各个部分 -> 建造者完成响应的部分

```javascript
// 就像建房子 建造者 - 施工团队
let Builder = (function() {
    // 表示部分
    // 成员01 -- 决定厅室
    function Rooms(member) {
        if (member <= 0) {
            throw new Error("入住人数错误！")
        }
        this.rooms = member >= 3 ? 3 : 2;
    }
    // 成员01 -- 决定面积
    function FloorSpace(budget) {
        if (typeof budget !== "number") || Number.isNaN(budget) || (budget < 0) {
            throw new Error("预算过低或错误！")
        }
        this.budget = budget / 2
    }
    // 成员03 -- 决定风格
    function Style(style) {
        this.style = style || "常规风格"
    }
    
    // 构建部分
    // return出一个“指挥者”，即构建，上面的是表示
    return class {
        // 住几人，预算多少（万），风格
        constructor(member, budget, style) {
            Rooms.call(this,member)
            FloorSpace.call(this,budget)
            Style.call(this,style)
        }
    }
})()
let house1 = new Builder(1, 100, "小清新") // 客户1需求
let house2 = new Builder(4, 200, "欧美") // 客户2需求
```



## 4. 原型模式

- 原型模式即通过原型实现类的继承

```javascript
// es6
class A {
    constructor() {
        // Code...
    }
    x() {}
    // Code...
}
// 子类B 继承自A
class B extends A {
    constructor() {
        super() // 继承父类的私有属性和原型
        // 新增私有属性...
    }
    // 新增原型属性...
}

// es5
function A() {
    // Code...
}
// 子类B继承自A
function B() {
    A.call(this); // 继承父类的私有属性
    // 子类新增的属性...
    // Code
}
// 继承父类的原型
function F() {}
F.prototype = A.prototype
B.prototype = new F()
```

# 结构性设计模式

- 结构性设计模式 -- 关注于如何将类或对象组合成更大的结构，以便在使用时更简化。

## 1. 外观模式

- 外观模式：为一组复杂的子接口提供一个更高级的统一接口，以便更方便的去实现子接口的功能。JavaScript最常见的外观模式就是对各种API的统一的兼容处理

  ```javascript
  //如下即外观模式示例
  let box = document.getElementById("box")
  let oWrap = document.getElementById("wrap")
  
  function addEvent(ele, evName, evEn) {
      function fn(e) {
          e = e || window.event
          evFn.call(ele, e)
      }
      if (document.addEventListener) {
          ele.addEventListener(evName, fn, false)
      } else {
          ele.attachEvent("on"+evName, fn)
      }
  }
  
  addEvent(box, "click", function(){})
  addEvent(oWrap, "mousemove", function(){})
  
  // 示例2 -- JavaScript的兼容部分确实比较多，所以我们可以将众多兼容操作综合起来，这样就通过外观模式封装了一个小型的库；一般外观模式用来做兼容处理
  
  ```

  

## 2. 适配器模式

- 适配器模式：将一个类的接口转换成另外一个接口，以满足用户需求，解决接口不一样而产生的兼容问题。
- 比如iPhone耳机接口不适合需要搞个转换器来接耳机这种，这个转换线，就是一个典型的适配器

## 3. 代理模式

- 某人代表他人做事就是代理
- 为啥使用代理？
  - 被代理的对象不想直接被访问
  - 被代理对象某些能力不足需要找个人帮他做，比如打官司找律师
- es6中Proxy作用
  - 对某个对象进行访问控制和增加功能

## 4. 装饰者模式

- 在不改变原对象的原本结构的情况下进行功能添加

- 装饰对象和原对象具有相同的接口，我们可以以使用原对象相同的方式使用装饰对象

- 装饰对象包含原对象的引用，即装饰对象是原对象经过包装后的对象

- 代码示例

  ```javascript
  // 定义需求单类
  class DemandList {
    constructor(version, listObj) {
      // version 版本
      this.version = version;
      // listObj 需求列表
      for (let [key, val] of Object.entries(listObj)){
        this[key] = val;
      }
    }
  }
  
  // 装饰器 -- 当前version后续添加了需求 通过装饰器来为当前版本需求实例添加需求；与直接改需求单实例的参数的好处就是，可以详细的记录添加了几次，每次的具体内容是什么；
  function decrator(handleObj) {
    for(let [key, val] of Object.entries(handleObj)) {
      this[key] = val;     
    }
  
    return this;
  }
  
  // 实例化一个需求单实例
  let demand = new DemandList('1.0', {
    demand1: '需求1内容',
    demand2: '需求2内容',
    // ...
  });
  
  // 通过装饰器为demand实例添加需求
  demand = decrator.call(demand, {
    demandAdd1: '内容1',
    demandAdd2: '内容2',
    // ...
  });
  ```

  

## 5. 桥接模式

- 将抽象部分与它的实现部分分离，使它们都可以独立的变化

- 优点

  - 方法的复用性
  - 方法功能单一性
  - 提升了功能的可维护度、可扩展性

- 缺点

  - 增加了代码量，可能会拉低性能

- 代码示例

  ```javascript
  Array.prototype.each = function(fn) {
      this.forEach((v, i) => {
          fn.call(v);
      });
  }
  
  let arr = [
      {
          name: 'a',
          age: 12,
      },
      {
          name: 'b',
          age: 13,
      },
      {
          name:'c',
          age: 14,
      },
  ];
  arr.each(function() {
      console.log(this.name, this.age);
  });
  ```


## 6. 组合模式

- 定义：将对象组合成树形结构以表示部分-整体的层次结构，组合模式使得用户对单个对象和组合对象的使用具有一致性；

- 理解：当某个整体可以分成很多个小部分时，把这些小部分单独拿出来然后组合成整体，即组合模式；类似DOM结构一样；

- 代码示例

  ```javascript
  // 客人来点菜了
  
  // 定义一个抽象类，规定子类都需要有什么
  class Abstract {
      constructor() {
          
      }
      
      add() {
          throw new Error('add方法必须重写');
      }
      
      print() {
          throw new Error('print方法必须重写');
      }
  }
  
  // 最终菜单
  class Menu extends Abstract {
      constructor(order) {
          super();
          this.order = order;
          this.list = [];
      }
  
      // 用于添加子菜单
      add(...rest) {
          // 添加进list里的item是Category的实例
          rest.forEach((item) => {
              this.list.push(item);
          });
      }
  
      print() {
          console.group(`第${this.order}号桌点的菜单如下：`);
          this.list.forEach((item) => {
              item.print();
          });
          return this;
      }
  }
  
  class Category extends Abstract {
      constructor(name) {
          super();
          this.name = name;
          this.list = [];
      }
  
      add(...rest) {
          // 添加进list里的item是Item的实例
          rest.forEach((item) => {
              this.list.push(item);
          });
          return this;
      }
  
      print() {
          console.group(`${this.name}：`);
          this.list.forEach((item) => {
              item.print();
          });
      }
  }
  
  class Item extends Abstract {
      constructor(name, num) {
          super();
          this.name = name;
          this.num = num;
      }
      
      add() {}
  
      print() {
        console.log(`${this.name}，数量：${this.num}`);
      }
  }
  
  const menu1 = new Menu('18');
  menu1.add(
      new Category('主食').add(
          new Item('包子', 10),
          new Item('大米饭', 2),
      ),
      new Category('主菜').add(
          new Item('红烧肉', 1),
          new Item('香辣肉丝', 1),
      ),
      new Category('饮料').add(
          new Item('冰红茶', 1),
      ),
  );
  menu1.print();
  ```
  

## 7. 享元模式

- 定义

  通过共享大量细粒度的对象，避免拥有相同内容造成额外的开销

- 可以说享元模式就是一种代码优化的策略，将相同部分的代码提炼出来或采用其它形式优化掉；享元模式往往和单例模式一起搭配使用

- 代码示例

  ```javascript
  let ClassInfo = (function(){
      let ins = {};
      class singleTea {
          constructor(tId, tName, tClass) {
              if (ins[tId]) {
                  return ins[tId];
              }
  
              this.tId = tId;
              this.tName = tName;
              this.tClass = tClass;
              ins[tId] = this;
          }
      }
  
      return class {
          constructor(time, tId, tName, tClass) {
              this.time = time;
              this.teacher = new singleTea(tId, tName, tClass);
          }
  
          print() {
              console.log(`今天${this.time}由编号为${this.teacher.tId}的${this.teacher.tName}老师给大家上${this.teacher.tClass}课`);
          }
      }
  })();
  
  let class1 = new ClassInfo('2:45', '001', '李四', '数学');
  let class2 = new ClassInfo('3:45', '003', '张三', '英语');
  let class3 = new ClassInfo('4:45', '003', '张三', '英语');
  let class4 = new ClassInfo('5:45', '001', '李四', '数学');
  class1.print();
  class2.print();
  class3.print();
  class4.print();
  ```

# 行为型设计模式

## 1. 模板方法模式

- 定义

  定义一个操作中的算法的骨架，而将一些步骤延迟到子类中。模板方法使得子类可以不改变一个算法的结构即可重定义改算法的某些特定步骤。

- 比如西游记里菩萨定好的81难，就是一个顶层的逻辑骨架。

- 优点：1. 封装不变部分，扩展可变部分。2. 提取公共代码，便于维护。3. 行为由父类控制，子类实现。

- 缺点：每一个不同的实现都需要一个子类来实现，导致类的个数增加，使得系统更加庞大。

- 代码示例

  ```javascript
  // 以经典的泡茶喝泡咖啡示例
  class Drinks {
      constructor() {
  
      }
  
      exe() {
          this.firstStep();
          this.secondStep();
          this.thirdStep();
          this.fourthStep();
      }
  
      firstStep() {
          console.log('烧开水');
      }
  
      secondStep() {
          throw new Error('子类需重写secondStep方法');
      }
  
      thirdStep() {
          console.log('倒入杯子');
      }
  
      fourthStep() {
          throw new Error('子类需重写fourthStep方法');
      }
  }
  
  class Tea extends Drinks {
      constructor() {
          super();
      }
  
      secondStep() {
          console.log('浸泡茶叶');
      }
  
      fourthStep() {
          console.log('加柠檬');
      }
  }
  
  class Coffee extends Drinks {
      constructor() {
          super();
      }
  
      secondStep() {
          console.log('冲泡咖啡');
      }
  
      fourthStep() {
          console.log('加糖');
      }
  }
  
  const tea = new Tea();
  const coffee = new Coffee();
  tea.exe();
  coffee.exe();
  ```


## 2. 观察者模式

- 观察者模式又叫发布-订阅模式，定义了一种一对多的关系，让多个观察者对象同时监听某一对象，当该对象发生改变时，多个观察者对象也做出相应的改变。

- 理解：就像是关注了一个游戏主播，当这个主播发布开播信息时，所有关注的人都会收到消息，并观看（观察者）；

- 时间绑定的机制，就是一种观察者模式，事件触发的时候（发布消息）就执行对应的事件函数（订阅者）；

- 代码示例

  ```javascript
  // 以直播关注与开播为例
  class Observer {
      constructor() {
          this.queue = {};
      }
  
      // 订阅
      subscribe({ id, zhubo, res }) {
          if (!this.queue[zhubo]) {
              this.queue[zhubo] = {};
          }
  
          this.queue[zhubo][id] = res;
          console.log('订阅成功！');
      }
  
      // 发布
      trigger(key) {
          let arrFn = this.queue[key];
          if (!arrFn) return;
          for (let fn of Object.values(arrFn)) {
              fn();
          }
      }
  
      // 取消订阅
      unSubscribe(id, zhubo) {
          let obj = this.queue[zhubo];
          if (!obj) return;
          delete this.queue[zhubo][id];
      }
  }
  
  let obs = new Observer();
  // dream关注了(订阅)主播'goudan'
  obs.subscribe({
      id: 'dream',
      zhubo: 'goudan',
      res: function() {
          console.log('dream: 狗蛋开播了，马上来！')
      }
  });
  // dachui关注了(订阅)主播'goudan'
  obs.subscribe({
      id: 'dachui',
      zhubo: 'goudan',
      res: function() {
          console.log('dachui: 秀儿开播了，马上来！');
      }
  });
  // dachui取消关注
  obs.unSubscribe('dachui', 'goudan')
  // 主播发布 即将开播
  obs.trigger('goudan');
  ```


## 3. 状态模式

- 定义

  当对象内部状态发生改变时，它的行为也对应的发生改变，使之看起来像是改变了这个对象。

- 当需求有多种状态，并在某些条件下会从一种状态变成另一种状态，使用状态模式就很合适。

- 对于该模式，有专门的模块`javascript-state-machine`供我们使用

- 安装

  `npm install javascript-state-machine -S`

- 资源地址：` https://github.com/jakesgordon/javascript-state-machine `；

## 4. 策略模式

- 概念

  策略模式定义了一系列的算法，并将每一个算法封装起来，而且使他们可以相互替换，且具有一定的独立性，不会随客户端变化而变化。

- 感觉运动框架Tween.js就利用了策略模式，里面各种对时间或运动曲线算法，最终只是为了外界提供一个运动方式；

- 代码示例

  ```javascript
  // 比如顾客来买鞋，vip用户给打8折，超级会员打5折，普通用户原价；
  let Strategy = (function() {
      let allType = {
          vip: function(price) {
              return price * 0.8;
          },
          superVip: function(price) {
              return price * 0.5;
          },
          ordinary: function(price) {
              return price;
          }
      }
  
      return function(type, price) {
          return allType[type] && allType[type](price);
      }
  })();
  ```


## 5.命令模式

- 概念

  将请求与实现解耦并封装成独立对象，从而是不同的请求对客户端的实现参数化

- 发起者

  发出调用命令即可，具体如何执行，谁执行并不需要清楚

- 接受者

  有对应的接口处理不同的命令，至于命令是什么，谁发出的，不用关心

- 命令对象

  上面的发起者和接受者分开了，二者之间需要个连接桥梁，这就是命令对象。命令对象接受发送者的调用，然后调用接受者的相应接口。

## 6.职责链模式

- 概念

  职责链模式：是指多个对象都有机会处理请求，从而避免请求的发送者和接受者之间的耦合关系。将这些对象连成一条链，并沿着这条链传递请求，知道有一个对象处理它为止。

- 比如js里的作用域链、原型链，都是沿着链找知道找到为止，而职责链就是要构建这样一个结构，一层一层的传递请求直到处理了为止。

- 代码示例

  ```javascript
  const a = (val) => {
    if (val <= 500) {
      console.log('a处理');
    } else {
      return 'next';
    }
  }
  
  const b = val => {
    if (val <= 1000) {
      console.log('b处理');
    } else {
      return 'next';
    }
  }
  
  const c = val => {
    if (val <= 1500) {
      console.log('c处理');
    } else {
      return 'next';
    }
  }
  
  const d = val => {
    if (val <= 2000) {
      console.log('d处理');
    } else {
      return 'next';
    }
  }
  
  class Makabaka {
    constructor () {
      this.shunxu = [];
      this.length = 0;
    }
  
    setShunxu(...rest) {
      this.shunxu = rest
    }
  
    request(val, index = 0) {
      if (!this.shunxu[index]) {
        console.log('方法不存在');
        return;
      }
  
      const returnVal = this.shunxu[index](val);
      if (returnVal === 'next') {
        this.request(val, ++index);
      }
    }
  }
  
  const obj = new Makabaka();
  obj.setShunxu(a, b, c, d);
  obj.request(600) // b处理
  obj.request(400) // a处理
  obj.request(1100) // c处理
  obj.request(1800) // d处理
  obj.request(100, 3) // 越级处理 让d来处理
  obj.request(1000, 0) // 还是b处理
  
  // 这样使用职责链处理层层的if判断，很大程度的降低了代码的耦合度，后续如有新增条件，只需定义该条件的方法，顺序调用setShunxu来修改即可；
  ```

  

## 7.访问者模式

- 概念

  在不改变对象的前提下，定义作用于对象的新操作

- 在js里通过call、apply、bind来实现访问者模式非常简单；

- 比如

  ```javascript
  let a = {
    addAtr(name, age) {
      this.name = name;
      this.age = age;
    }
  }
  
  a.addAtr('dream', 24);
  let b = {};
  // 现在想让b也通过a的addAtr方法来为自己增加属性，只是借助a的方法，而自己不需要有；此时用call等就可以实现访问者模式
  a.addAtr.call(b, 'bala', 20);
  
  // 再比如数组的方法push也可以通过call来给类数组使用,尽管push是定义在Array的原型下
  function fn () {
    Array.prototype.push.call(arguments, 'aaa');
  }
  ```


## 8.中介者模式

- 中介者模式：通过中介者对象封装一系列对象之间的交互，使对象之间不再相互作用，降低他们之间的耦合度。

- 就像房产中介一样，有很多人需要买房租房，有很多人需要买房或者出租，还有的人需要卖方然后买个更大的房。这时候如果买家卖家之间相互沟通，不仅费时费力，而且还不一定找到最满意最合适的。房屋中介的作用就体现出来了。中介者模式就是解决多个对象之间相互交互的问题。只需要访问同一个中介，就可以解决所有的问题，把多对复杂的问题变成了一对多相对简单的问题。

- 示例

  ```javascript
  // 模拟多人战队赛游戏
  class Player {
    constructor(name, team) {
      /**
       * name 玩家游戏昵称
       * team 玩家所在战队
       * state 玩家生存状态
       */
      this.name = name;
      this.team = team;
      this.isDead = false;
      new PlayerDirector().addPlayer(this);
    }
  
    win() {
      console.log(`${this.name}胜利`);
    }
  
    lose() {
      console.log(`${this.name}失败`);
    }
  
    exit() {
      console.log(`${this.name}退出游戏`);
      new PlayerDirector().removePlayer(this);
    }
  
    die() {
      this.isDead = true;
      console.log(`${this.name}死亡`);
      new PlayerDirector().playerDead(this);
    }
  }
  
  // 中介
  const PlayerDirector = (function() {
    // 单例
    let ins = null;
    return class {
      constructor() {
        if (ins) return ins;
        ins = this;
        // 所有的战队
        this.teams = {};
      }
  
      addPlayer(player) {
        // 玩家要参加的队伍名
        const { team } = player;
        // 如果玩家要参加的队伍不存在就新成立一个队伍
        this.teams[team] = this.teams[team] || [];
        // 将玩家添加到队伍
        this.teams[team].push(player);
      }
  
      removePlayer(player) {
        // 玩家所在战队
        const { team } = player;
        // 该战队所有玩家
        const allPlayers = this.teams[team] || [];
        // 将该玩家过滤掉
        this.teams[team] = allPlayers.filter(item => item !== player);
      }
  
      changeTeam(player, newTeam) {
        // 从原队伍中删除
        this.removePlayer(player);
        // 改变玩家队伍
        player.team = newTeam;
        // 添加到新队伍
        this.addPlayer(player);
      }
  
      playerDead(player) {
        const { team } = player;
        // 玩家所在队伍
        const PlayerTeam = this.teams[team];
        // 该战队存活玩家的数量
        const aliveNum = PlayerTeam.filter(item => item.isDead).length;
        // 该队伍是否所有玩家全部阵亡
        let allDead = aliveNum === PlayerTeam.length;
        if (allDead) {
          // 所有玩家死亡，那么本队战败，所有玩家失败
          console.log(`${team}战队已战败`);
          PlayerTeam.forEach((item) => {
            item.lose();
          });
          // 除已败战队的其它战队
          const otherTeams = Object.keys(this.teams).filter(item => item !== team);
          otherTeams.forEach((item) => {
            console.log(`${item}战队胜利`);
            this.teams[item].forEach((player) => {
              player.win();
            });
          });
        }
      }
    }
  })();
  
  const player1 = new Player('玩家一', '红队');
  const player2 = new Player('玩家二', '红队');
  const player3 = new Player('玩家三', '红队');
  const player4 = new Player('玩家四', '红队');
  const player5 = new Player('玩家五', '红队');
  const player6 = new Player('玩家六', '蓝队');
  const player7 = new Player('玩家七', '蓝队');
  const player8 = new Player('玩家八', '蓝队');
  const player9 = new Player('玩家九', '蓝队');
  const player10 = new Player('玩家十', '蓝队');
  
  const director = new PlayerDirector();
  director.changeTeam(player1, '蓝队')
  player9.exit();
  ```

## 9.备忘录模式

- 概念

  随时记录一个对象的状态变化，随时可以恢复之前的某个状态（如撤销功能）

- 使用场景：数据缓存，减少http请求 

## 10.迭代器模式

- 概念

  在不暴露对象内部结构的同事，可以顺序的访问集合对象内部的各个元素。

- forEach、every、map等都可以说是迭代器

## 11.解释器模式

- 概念

  定义一种文法的标识，并定义一种解释器，通过这个解释器来即系对应文法的内容。

- 理解

  原生js获取DOM元素的方式是有限的，而JQ为我们提供了更为复杂的选择方式，比如：`$('#wrap p:odd')`，这个参数规则就是JQ定义的一套选择元素的文法，而最终解析这个字符串，使之能获取对应的DOM元素的代码就是解释器。 































































































































































