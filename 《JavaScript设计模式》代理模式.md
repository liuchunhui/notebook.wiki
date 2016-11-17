1. 代理模式是一个对象提供一个代用品或占位符，以便控制对他的访问。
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
```
// A通过B去送花，当B监听A10秒钟看情况后再送花。
var A = {
	receiveFlower: function (flower) {
		console.log('收到花：', flower.getName());
	},
	listenGodMood: function (fn) {
		setTimeout(function () {
			console.log('A心情好了');
			fn();
		}, 2000);
	}
}
var B = {
	receiveFlower: function (flower) {
		A.listenGodMood(function() {
			A.receiveFlower(flower);
		});
	}
}
xiaoming.sendFlower(B);
```
2. 保护代理
代理B可以帮助A过滤掉一些请求，这种代理叫做保护代理。比如送花者的年龄太大或太小，在B中就可直接被过滤掉。
3. 虚拟代理
虚拟代理把一些开销很大的对象，延迟到真正需要它的时候才去创建。
```
// 虚拟代理
    var xiaoming = {
			sendFlower: function (target) {
				target.receiveFlower();
			}
		}

    var B = {
    	receiveFlower: function () {
    		A.listenGodMood(function () {
    			var flower = new Flower('百合花');  // 在监听A心情10秒钟变好时，在去买鲜花
    			A.receiveFlower(flower);
    		})
    	}
    }
    xiaoming.sendFlower(B);
```

