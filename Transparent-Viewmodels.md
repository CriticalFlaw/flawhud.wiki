**Disclaimer**: Due to users experiencing issues relating to their own graphics settings, the config necessary to use Transparent Viewmodels in-game will not be included. The material files and entry in hudslayout.res (disabled by default) are included, so you're responsible for acquiring and modifying your config accordingly. For more information, visit the TeamFortress.TV [thread](http://www.teamfortress.tv/21928/transparent-viewmodels-in-any-hud).

1. Add the following to your graphics config, `autoexec.cfg` or otherwise.

- **mat_motion_blur_enabled 1**
- **mat_motion_blur_strength 0**
- **mat_disable_bloom 1**
- **mat_hdr_level 0**
- **mat_colcorrection_disableentities 1**
- **mat_colorcorrection 0**

2. Open `flawhud/scripts/hudlayout.res` and enable the Transparent Viewmodels node by setting the visible & enabled values from 0 to 1

![img](https://i.imgur.com/X9GJdQe.png)

To enable transparent viewmodels, you must first install the mastercomfig's Transparent Viewmodels addon or update your graphics configs to work with this feature. Then open `flawhud\scripts\hudlayout.res` and under **TransparentViewmodels** change the values of **visible** and **enabled** from 0 to 1. For more information, read the the TeamFortress.TV [thread][tftv-link].