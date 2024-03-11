# Wand関連

### reset_mana_on_activate
これをtrueにすると手に持った時にmanaがリセットされる

# Spell関連

### Parameters
* triggerは
```yaml
triggers: kill
triggers:
  - kill
```
どちらでも指定できる

# Effect関連

### Explode
asynchronous: falseにしないと動かない

### オフセット
* particle_offset: 0,0,0 のような形でパーティクルのぶれを纏めて設定できる
* particle_offsetはもともと0.3が設定されている
* particle_sizeでパーティクルの大きさ設定できる(補完やリファレンスにない)
* particle_speedでパーティクルの速度を設定できる(補完やリファレンスは間違ったものを出してくる<-???)

### other
hit_blockedをeffectsに入れると盾で防いだ時にパーティクルを出せる？(不明)
# Variable関連

### ModifyVariable
scopeがmageでclearをtrueにするとSpellがvariableを認識できなくなる(要検証)