代理模式是一个对象提供一个代用品或占位符，以便控制对他的访问。
```
// 例小明想给A送花

// 小明自己去送花
var Flower = function (name) {
    console.log('生产' + name + '完成');
    this.name = name;
}
Flower.prototype.getName = function (name) {
    return this.name;
}

var xiaoming = {
    sendFlower: function (target) {
        var flower = new Flower('玫瑰花');
	target.receiveFlower(flower);
    }
}

var A = {
    receiveFlower: function (flower) {
	console.log('收到花：', flower.getName());
    }
}
xiaoming.sendFlower(A);

// 小明想通过B去给A送花，此时B就作为代理的身份
var B = {
    receiveFlower: function (flower) {
	A.receiveFlower(flower);
    }
} 

console.log('通过B送花');
xiaoming.sendFlower(B);
```