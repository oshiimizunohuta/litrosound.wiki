`
//サウンドエンジン
soundEngin = new LitroSound();
soundEngin.init();
//効果音用
sePlayer = new LitroPlayer();
sePlayer.init('se');
sePlayer.loadPack(1, "name:HU", function(){
	sePlayer.eventPlay('.menu li', 'mouseover', 0);
});
`