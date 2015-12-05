```
//サウンドエンジン
soundEngin = new LitroSound();
soundEngin.init();
//効果音用
sePlayer = new LitroPlayer();
sePlayer.init('se');
//Pack名："HU"をロード
sePlayer.loadPack(1, "name:HU", function(){
	//menuクラスの<li>にマウスオーバーで0番目の効果音を紐付け
	sePlayer.eventPlay('.menu li', 'mouseover', 0);
});
```