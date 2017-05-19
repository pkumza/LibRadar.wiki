The result of LibD seems like a code bundle for the second stage to exam.
However, I've tried 30 as threshold, it could only found a few libraries.
com/google , com/baidu, etc. are still taken as libraries, that's not right.

# APP: air.air.com.devgameapp.F1CookingGame.apk

## LibRadar's result

```
Lcom/google/android/gms
Lcom/google/ads
Lcom/adobe/flashplayer
Lcom/adobe/flashruntime
Lcom/adobe/air
Lcom/adobe/fre
Lcom/milkmangames
```

## LibD's result

```
Landroid/support/v7/
Lcom/adobe/fre/
Lcom/google/
Lcom/adobe/flashplayer/
Lcom/adobe/air/
Lair/air/com/
Lcom/amazonaws/services/
Lc/m/x/
Lcom/milkmangames/extensions/
```

## Discussion
com/google、air/air/com、c/m/x are probably not libraries。
Since the APK's package name is air.air.com.*, air.air.com should be the app developer's code.

# APP: com.zenlife.apk

## LibRadar

```
Landroid/support
Landroid/support/v4
Lorg/json
Lcom/loopj
Lcom/badlogic
Lcom/google/ads
Lcom/android/vending
Lcom/esotericsoftware
Lcom/doodlemobile/gamecenter
Lcom/flurry/android
Lcom/facebook
```

## LibD

```
Lorg/json/simple/
Lcom/doodlemobile/gamecenter/
Lcom/esotericsoftware/tablelayout/
Lcom/doodleapp/animation/
Lcom/doodlemobile/des/
Lcom/flurry/android/
Lcom/badlogic/gdx/
Lcom/doodleapp/doodleutils/
Lcom/google/ads/
Lcom/android/vending/
Lcom/loopj/android/
Lcom/facebook/
Lorg/freyja/libgdx/
Lcom/zenlife/
```

## Discussion

com/zenlife should not be a library.

## APP 3:/Volumes/banana/apks/com.vg.CarTransporterParkingExtended.apk

```
LibRadar:
Lorg/fmod
Lcom/google/android/gms
Lcom/google/ads
Lcom/sec/android/iap
Lcom/unity3d
Lcom/unity3d/ads
Lcom/neatplug/u3d/plugins
Lcom/outlinegames
Lcom/android/vending
Lcom/amazon/device/iap
Lcom/nuance
Landroid/support
Landroid/support/v4
Lcom/neatplug/u3d
--------
LibD:
Lcom/amazon/device
Lcom/applifier/impact
Lcom/nuance/nmdp
Lcom/vg/CarTransporterParkingExtended
Lcom/outlinegames/unibillAmazon
Lcom/nuance/nmsp
Lcom/unity3d/ads
Lcom/google/firebase
Lcom/outlinegames/unibill
Lcom/google/android
Lcom/android/vending
Lcom/neatplug/u3d
Landroid/support/annotation
Lcom/unity3d/player
Lorg/fmod
Lcom/sec/android
========

```


# Ten Compare

```
APP 1:/Volumes/banana/apks/com.mobiapplabs.realpiano.apk
LibRadar:
Landroid/support
Landroid/support/v4
Lcom/badlogic
Lcom/google/android/gms
Lcom/google/analytics
Lcom/google/tagmanager
Lcom/startapp
Lcom/esotericsoftware
Lcom/ironsource
--------
LibD:
Lcom/startapp/android/
Lcom/mobiapplabs/realpiano/
Lcom/appnext/appnextsdk/
Lcom/google/
Lcom/adience/sdk/
Lcom/badlogic/gdx/
Lcom/esotericsoftware/tablelayout/
Lcom/ironsource/mobilcore/

========
APP 2:/Volumes/banana/apks/com.sumoing.camu.apk
LibRadar:
Landroid/support
Landroid/support/v4
Landroid/support/v7
Lcom/google/android/gms
Lcom/google/ads
Lcom/unity3d
Lcom/unity3d/ads
Lcom/facebook
Lcom/amazon/device/iap
Lcom/android/vending
Luk
--------
LibD:
Landroid/support/v7/
Lcom/amazon/device/
Lcom/applifier/impact/
Lcom/sumoing/camu/
Luk/co/senab/
Lcom/google/
Lcom/unity3d/ads/
Landroid/
Lcom/facebook/
Landroid/annotation/
Lcom/android/vending/

========
APP 3:/Volumes/banana/apks/com.dreamgame.fruitpongpong.apk
LibRadar:
Lorg/cocos2dx
Lorg/cocos2dx
Lu/aly
Lcom/chartboost/sdk
Lcom/google/android/gms
Lcom/google/ads
Lcom/google/gson
Lcom/umeng/analytics
Lcom/umeng/fb
Lcom/umeng
--------
LibD:
Lcom/dreamgame/social/
Lorg/cocos2dx/lib/
Lcom/google/android/
Lcom/common/
Lcom/chartboost/sdk/
Lcom/umeng/analytics/
Lcom/dreamgame/ad/
Lu/aly/
Lcom/google/gson/
Lcom/umeng/fb/
Lcom/dreamgame/fruitpongpong/
Lcom/a/a/
Lcom/appgo/ad/

========
APP 4:/Volumes/banana/apks/com.ninegag.android.app.apk
LibRadar:
Lokhttp3
Landroid/support
Landroid/support/design
Landroid/support/v7
Landroid/support/v4
Lcom/mopub
Lcom/squareup/okhttp
Lcom/android/vending
Lcom/applovin
Lcom/millennialmedia
Lcom/inmobi
Lcom/google/android/exoplayer
Lcom/google/android/gms
Lcom/google/android/youtube/player
Lcom/google/ads
Lcom/google/firebase
Lcom/flurry/android
Lcom/flurry/sdk
Lcom/facebook
Lcom/onesignal/shortcutbadger/impl
--------
LibD:
Lcom/flurry/
Lcom/makeramen/
Lokhttp3/internal/http/
Lcom/mopub/nativeads/
Lcom/android/vending/
Lcom/inmobi/analytics/
Lcom/ninegag/android/
Lcom/google/android/
Lokhttp3/
Lcom/applovin/adview/
Lcom/inmobi/monetization/
Lcom/under9/android/
Lcom/facebook/
Lcom/squareup/okhttp/
Lcom/cocosw/bottomsheet/
Landroid/support/v7/
Lcom/mopub/mraid/
Lcom/inmobi/androidsdk/
Lcom/millennialmedia/android/
Lcom/google/firebase/
Landroid/app/
Lcom/onesignal/
Landroid/support/design/
Lcom/mopub/exceptions/
Lcom/squareup/leakcanary/
Lokhttp3/internal/
Landroid/support/multidex/
Lcom/google/ads/
Lcom/gc/materialdesign/
Lcom/karumi/dexter/
Lokhttp3/internal/cache/

========
APP 5:/Volumes/banana/apks/com.Foose.SkateSurfers.apk
LibRadar:
Landroid/support
Landroid/support/v4
Lorg/fmod
Lcom/chartboost/sdk
Lcom/google/android/gms
Lcom/google/ads
Lcom/unity3d
Lcom/neatplug/u3d/plugins
--------
LibD:
Lcom/neatplug/u3d/
Lcom/google/
Lcom/unity3d/player/
Lorg/fmod/
Lcom/chartboost/sdk/

========
APP 6:/Volumes/banana/apks/com.gamevil.cartoonwars.one.global.apk
LibRadar:
Landroid/support
Landroid/support/v4
Lcom/tapjoy
Lcom/google/android/gms
Lcom/google/ads
Lcom/google/gson
Lcom/threatmetrix
Lcom/flurry/android
Lcom/android/vending
Lcom/gamevil/lib
Lcom/gamevil/nexus2/cpi
Lcom/gamevil/circle
Lcom/lguplus
Lcom/skt
Lcom/google/android/apps
Lcom/kt
--------
LibD:
Lcom/google/android/
Lcom/gamevil/ui/
Lcom/tapjoy/
Lcom/kt/olleh/
Lcom/gamevil/lib/
Lcom/flurry/android/
Lcom/lguplus/common/
Lcom/threatmetrix/TrustDefenderMobile/
Lcom/google/gson/
Landroid/
Lcom/gamevil/circle/
Lcom/skt/arm/
Landroid/support/annotation/
Lcom/android/vending/

========
APP 7:/Volumes/banana/apks/com.ucool.hero.apk
LibRadar:
Landroid/support
Landroid/support/v4
Lbolts
Lorg/fmod
Lcom/adjust/sdk
Lcom/chartboost/sdk
Lcom/google/android/gms
Lcom/google/ads
Lcom/unity3d
Lcom/android/vending
Lcom/amazon/device/iap
Lcom/facebook
Lcom/helpshift
Lcom/tjeannin
--------
LibD:
Lcom/amazon/device/
Lcom/ucool/hero/
Lcom/ucool/u3dplugin/
Lcom/ucool/herodev/
Lbolts/
Lcom/google/
Lcom/facebook/
Lcom/adjust/sdk/
Lcom/chartboost/sdk/
Lcom/tjeannin/apprate/
Landroid/
Lcom/bolts/
Lcom/helpshift/
Landroid/support/annotation/
Lcom/unity3d/player/
Lorg/fmod/
Lcom/android/vending/

========
APP 8:/Volumes/banana/apks/es.fastappstudio.accountmanage.apk
LibRadar:
Lcom/jirbo
Lcom/jirbo/adcolony
Lcom/google/android/gms
Lcom/google/ads
Lcom/heyzap
Lcom/unity3d
Lcom/unity3d/ads
Lcom/fyber
Lcom/immersion/hapticmediasdk
Landroid/support
Landroid/support/v4
Landroid/support/v7
Lcom/rey
Lcom/afollestad/materialdialogs/internal
Lcom/jenzz
--------
LibD:
Lcom/heyzap/cache/
Lcom/google/
Lcom/d/a/
Lcom/heyzap/sdk/
Lcom/b/b/
Lcom/melnykov/fab/
Lcom/immersion/content/
Lcom/jenzz/materialpreference/
Lcom/afollestad/materialdialogs/
Les/fastappstudio/accountmanage/
Lcom/c/a/
Lb/
Landroid/support/v7/
Lcom/jirbo/adcolony/
La/a/a/
Lcom/unity3d/ads/
Lcom/b/a/
Lcom/fyber/
Lcom/a/a/
Lcom/immersion/hapticmediasdk/
Lcom/rey/material/
Ldmax/dialog/

========
APP 9:/Volumes/banana/apks/com.vortexart.football.screen.lock.apk
LibRadar:
Landroid/support
Landroid/support/v4
Lcom/google/android/gms
Lcom/google/ads
Lcom/startapp
--------
LibD:
Lcom/startapp/android/
Lcom/google/
Landroid/
Lcom/vortexart/football/

========
APP 10:/Volumes/banana/apks/com.hemispheregames.osmosdemo.apk
LibRadar:
Landroid/support
Landroid/support/v4
Landroid/support/v13
Lcom/google/android/gms
Lcom/google/android/vending
Lcom/google/ads
Lcom/android/vending
Lpandemic
Lcom/google/dexmaker
Lcom/dd
Lcom/apportable/gl
Lcom/apportable/utils
Lcom/apportable/notifications
Lcom/apportable/media
--------
LibD:
Landroid/support/v13/
Lcom/dd/plist/
Lcom/google/android/
Lcom/apportable/
Lcom/hemispheregames/osmosdemo/
Lpandemic/android/
Lcom/google/dexmaker/
Landroid/annotation/
Lcom/android/
Landroid/support/annotation/

========

```