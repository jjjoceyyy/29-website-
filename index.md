I love Roblox

![Heh](./smirk.png)

<style> 
	html, body {
		overflow-x: hidden;
	}
	.horizontal-mover {
		position: fixed;
		top: 100px;
		left:  0;
		width: 120px;
		z-index: 1000;
		pointer-events: none;
	animation: moveStraight 7s linear infinite;
	}
	@keyframes moveStraight {
		0% { transform: translateX(-100%); }
		100% { transform: translateX(100vw); }
	}
</style>

<img src="./burger.png" alt="Moving image" class="horizontal-mover" />
