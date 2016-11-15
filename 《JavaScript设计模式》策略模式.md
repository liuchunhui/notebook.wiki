策略模式定义：定义一系列的算法，把他们一个个封装起来，并且使他们可以互相替换。
一个基于策略模式的程序至少由两部分组成，第一部分是一组策略类，策略类封装了具体的算法，并负责具体的计算过程。第二部分是环境类Context，Context接受客户的请求，随后把请求委托给某一个策略类。
再详细一点，定义一系列的算法，把他们各自封装成策略类，算法被封装在策略类内部方法里。在客户对Context发起请求的时候，Context总是把请求委托给这些策略中间的某一个进行计算。

```
// 面向对象版策略模式

// 策略类
var performanceS = function () {}
performanceS.prototype.calculate = function (salary) {
    return salary * 4;
}
var performanceA = function () {}
performanceA.prototype.calculate = function (salary) {
    return salary * 3;
}
var performanceB = function () {}
performanceB.prototype.calculate = function(salary) {
    return salary * 2;
}

var Bonus = function () {
    this.salary = null;  // 原始工资
    this.strategy = null;  // 绩效工资
}
Bonus.prototype.setSalary = function (salary) {
    this.salary = salary;
}
Bonus.prototype.setStrategy = function (strategy) {
    this.strategy = strategy;
}
Bonus.prototype.getBonus = function () {
    return this.strategy.calculate(this.salary);
}

var bonus = new Bonus();
bonus.setSalary(10000);
    
bonus.setStrategy(new performanceS());
console.log('S=', bonus.getBonus());

bonus.setStrategy(new performanceA());
console.log('A=', bonus.getBonus());

bonus.setStrategy(new performanceB());
console.log('B=', bonus.getBonus()); 
```
```
// javascript实现
var strategies = {
    'S': function (salary) {
	return salary * 4;
    },
    'A': function (salary) {
	return salary * 3;
    },
    'B': function (salary) {
	return salary * 2;
    }
}

var calculateBonus = function (level, salary) {
    return strategies[level](salary);
}

console.log('js=', calculateBonus('S', 10000));
console.log('js=', calculateBonus('A', 10000));
console.log('js=', calculateBonus('B', 10000));
```