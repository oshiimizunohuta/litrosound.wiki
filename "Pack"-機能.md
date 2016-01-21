## サウンド実装下準備
サウンドデータ・パックは準備できているものとする。

1. 呼び出したいサイトのhtmlページでライブラリを読み込めるようにする。  
`<script src="./libs/litrosound/Litrosound.js"></script>`

2. [ユーザーページ](https://ltsnd.bitchunk.net/users)で**Allow URL**を入力。  
**Allow URL**は1で用意したページURLを入力する。

3. 数秒後**Rejected URL**に何も表示されてなければ準備完了。

## 新呼び出し(2016.01.21)
```
/*
LTSND(account_name, pack_name, callback_function);

callback_function(LitrosoundInstance)
{
    LitrosoundInstance.se.eventPlay(css_selector_query, event_type, packed_sound_index);
}
*/

LTSND('shiftal_on', 'HU', function(ltsnd){
	ltsnd.se.eventPlay('.oekaki li img', 'click', 5);
});

```

## 旧呼び出し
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

