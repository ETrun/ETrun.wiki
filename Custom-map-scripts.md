## List of supported maps

* adlernest
* braundorf_b4
* bremen_b3
* frostbite
* fueldump
* goldrush
* oasis
* radar
* railgun
* sp_delivery_te
* supply
* lnatrickjump

## Misc

func_fakebrush for just creating a brush, need to set contents.
e.g. contents 1 = clip => will make it a clip brush..
Trigger: 1073741824
		
Origin is the absolute center of the brush.
To get mins\maxs, just get the distance from the origin to a corner,
and set that as -x -y -z and x y z and you got a brush.
scriptname is like an "identifier" kinda, can be ignored\not used I guess
some more info: http://wolfwiki.anime.net/index.php/Map_scripting

Delete command doesn't work, you gotta use setstate <scriptname> invisible
or do remove in the spawn {} of the thingie:P
