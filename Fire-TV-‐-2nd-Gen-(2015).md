| Specs | Image |
| ------------------------- | :-------------------------: |
**Product Page:** [https://developer.amazon.com/docs/fire-tv/device-specifications-fire-tv-streaming-media-player.html?v=ftvgen2](https://developer.amazon.com/docs/fire-tv/device-specifications-fire-tv-streaming-media-player.html?v=ftvgen2)<br><br>**Build Model:** AFTS<br><br>**HDMI Inputs:** No | ![Fire TV - 2nd Gen (2015)](https://m.media-amazon.com/images/G/01/mobile-apps/dex/firetv/firetv-single._TTH_.png) |

## Current Firemote Support
| Check              | Status | Last Update                                                                    | Related Info |
| ------------------ |  ----  | -----------------------------------------------------------------------------  | ------------ |
| Firemote Support   | Yes    |                                                                                |              |
| Author Verified    | No     |                                                                                |              |
| Community Verified | Yes    |                                    | [#268](https://github.com/PRProd/HA-Firemote/issues/268) |

***

## Device Inputs
| Name                       | Path              | Description                 |
| -------------------------- | ----------------- | --------------------------- |
| ssusb                      | /dev/input/event0 |                             |
| hdmipower                  | /dev/input/event1 |                             |
| mtk-kpd                    | /dev/input/event2 |                             |
| WOWLAN                     | /dev/input/event3 |                             |
| amazon_touch               | /dev/input/event4 |                             |
| kcmouse                    | /dev/input/event5 | mouse                       |
| Amazon Fire TV Remote      | /dev/input/event6 | A physical remote control that appears only when a remote is currently attached/associated with this device |


***

## Firemote device specific settings and button overrides
 * **Default Event Setting:** event6

