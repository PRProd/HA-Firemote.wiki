## Current Support Overview
| Check              | Status | Last Update                                                                       | Related Info |
| ------------------ |  ----  | --------------------------------------------------------------------------------  | ------------ |
| Firemote Support   | Yes    | Jan 24 2023 [v1.10.2](https://github.com/PRProd/HA-Firemote/releases/tag/v1.10.2) | @PRProd      |
| Author Verified    | Yes    | Jan 24 2023 [v1.10.2](https://github.com/PRProd/HA-Firemote/releases/tag/v1.10.2) | @PRProd      |
| Community Verified | N/A    |                                                                                   |              |

***

## Device Interrogation
| Name                       | Path              | Description                 |
| -------------------------- | ----------------- | --------------------------- |
| mtk-kpd                    | /dev/input/event0 |                             |
| hdmipower                  | /dev/input/event1 |                             |
| amazon_touch               | /dev/input/event2 | Touchscreen Controller      |
| kcmouse                    | /dev/input/event3 | mouse                       |
| Amazon Fire TV Remote      | /dev/input/event4 | A physical remote control   |

***

## Misc Device Details
![Fire TV Stick 2nd Gen 2016-2019](https://m.media-amazon.com/images/G/01/mobile-apps/dex/firetv/firetvstick-single._TTH_.png)
 * **Product Page:** [https://developer.amazon.com/docs/fire-tv/device-specifications-fire-tv-streaming-media-player.html?v=ftvstickgen2](https://developer.amazon.com/docs/fire-tv/device-specifications-fire-tv-streaming-media-player.html?v=ftvstickgen2)
 * **Build Model:** AFTT
 * **HDMI Inputs:** No

***

## Firemote device specific settings and button overrides
 * **Default Event Setting:** event4
 * **Power:** media_player.turn_on or media_player.turn_off depending on power state

