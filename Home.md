![KerbalismBanner]
This is the Chinese wiki page of Kerbalism.
Kerbalism 是坎巴拉太空计划的一个 mod，它为游戏增加了生存需求、辐射、部件故障和一个重做的科学点数收集系统。

超越了原版只专注于常规的轨道力学操作，现在你能体验到全新的太空带来的全套工程设计挑战。Mod 的所有机制都可以在一定程度上进行配置，如果你不喜欢其中的某些机制，完全可以不用。Mod 的很大一部分是完全根据数据驱动的，所以你只需要一个文本编辑器和少量的浓缩咖啡就可以创建自己的游戏配置，又或者简单点，直接用其他玩家分享的配置文件就行。

## 不要以为载具不在，它一直都在

与原版不一样，可观测宇宙（坎巴拉游玩场景的范围）并不是以当前载具为中心的半径为3公里的球体。 所有的计算模拟都包含已加载的载具和未加载的载具，无一例外。结合我们巧妙的近似值运算代码和普遍的常识，在游戏性能表现上完全可以接受。对游戏的性能影响很大程度上与载具的数量没有很强的关联性。

## 资源

这不是你认为的那种经典的后滞型事件的资源模拟形式。消耗和产出的结果永远都是一致的，无论时间加速的速度多快或当前储存的容量多大。你为长期居住站或采矿基地建立的复杂的转换工序会很简单的成功运行。

## 环境

宇宙环境是以一种简单而有效的方式建立的。温度是使用太阳的直接照射通量或天体反射的间接的太阳照射通量和天体表面直接发出的的红外冷却辐射来计算的。

The simulation of the latter is especially interesting and able to reproduce good results for worlds with and without atmosphere. Radiation is implemented using an overlapping hierarchy of 3D zones, modeled and rendered using signed distance fields. These are used to simulate inner and outer belts, magnetosphere and even the heliopause. Solar weather is represented by Coronal Mass Ejection events, that happen sporadically, increase radiation and cause communication blackouts.

[![Kerbalism Radiation Belts](https://github.com/Kerbalism/Kerbalism/raw/master/misc/img/showcase/radiation.png)](https://www.youtube.com/watch?v=CXmeSMBzf1c)

## Habitats

The habitats of vessels are modeled in terms of internal volume, external surface, and a set of dedicated pseudo
resources. These elements are then used to calculate such things as: living space per-capita, the pressure, CO2 and humidity levels of the internal atmosphere, and radiation shielding. Individual habitats can be enabled or disabled, in the editor and in flight, to reconfigure the internal space and everything associated with it during the mission.
Inflatable habitats are driven directly by the part pressure.

## Life support

Your crew need a constant intake of Food, Water and Oxygen. Failure to provide for these needs will result in
unceremonious death. Configurable supply containers are provided.

Kerbals evolved in particular conditions of temperature, and at a very low level of radiation. You should reproduce these conditions wherever your crew go, no matter the external temperature or radiation at that point. Or else death ensues. The vessel habitat can be climatized at the expense of ElectricCharge. Environment radiation can be shielded by applying material layers to the hull, with obvious longevity vs mass trade off.

## Psychological needs

The era of tin can interplanetary travel is over. Your crew need some living space, however minimal. Failure to provide enough living space will result in unforeseen events in the vessel, the kind that happen when operators lose concentration. While not fatal directly, they often lead to fatal consequences later on. Some basic comforts can be provided to delay the inevitable mental breakdown. Nothing fancy, just things like windows to look out, antennas to call back home, or gravity rings to generate artificial gravity. Finally, recent research points out that living in a pressurized environment is vastly superior to living in a suit. So bring some Nitrogen to compensate for leaks and keep the internal atmosphere at an acceptable pressure.

## ECLSS

A set of <abbr title="Environmental Control and Life Support System">ECLSS</abbr> components is available for installation in any pod. The scrubber for example, that must be used to keep the level of CO2 in the internal atmosphere below a threshold. Or the pressure control system, that can be used to maintain a comfortable atmospheric pressure inside the vessel. In general, if you ever heard of some kind of apparatus used by space agencies to keep the crew alive, you will find it in this mod.

## ISRU

The stock <abbr title="In Situ Resource Utilization">ISRU</abbr> converters can host a set of reality-inspired chemical processes. The emerging chains provide a flexible and at the same time challenging system to keep your crew alive. The stock ISRU harvesters functionality has been replaced with an equivalent one that is easier to plan against, as it is now vital for long-term manned missions. The means to harvest from atmospheres and oceans is also present, given the importance of atmospheric resources in this regard.

No life-support like mod would be complete without a greenhouse of some kind. The one included in this mod has a
relatively complete set of input resources and by-products, and some more unique characteristics like a lamp that adapts consumption to natural lighting, emergency harvesting, pressure requirements and radiation tolerance.

A planetary resource distribution that mimics the real solar system completes the package.

## Reliability

Components don't last forever in the real world. This is modeled by a simple system that can trigger failures on
arbitrary modules. Manufacturing quality can be chosen in the editor, per-component, and improve the MTBF but also
requires extra cost and mass. The crew can inspect and repair malfunctioned components. Redundancy now becomes a key aspect of the design phase.

## Science

<img src="https://github.com/Kerbalism/Kerbalism/raw/master/misc/img/showcase/experiments.png" align="left">

Experiments don't return their science output instantly, they require some time to run. Some complete in minutes, others will take months. Not to worry, experiments can run on vessels in the background, you don't have to keep that vessel loaded.

There are two different kinds of experiments: sensor readings and samples. Sensor readings are just plain
data that can be transferred between vessels without extra vehicular activities, they also can be transmitted back directly.
Samples however require the delicate handling by kerbals, and cannot be transmitted but have to be recovered instead. They also can be analyzed in a lab, which converts it to data that can be transmitted. Analyzing takes a long time, happens transparently to loaded and unloaded vessels alike, and can't be cheated to create science out of thin air. An interesting method is used to bridge existing stock and third-party experiments to the new science system, that works for most experiments without requiring ad-hoc support.

Transmission rates are realistic, and scale with distance to the point that it may take a long time to transmit data from the outer solar system. Data transmission happens transparently in loaded and unloaded vessels. The resulting communication system is simple, yet it also results in more realistic vessel and mission designs.

<img src="https://github.com/Kerbalism/Kerbalism/raw/master/misc/img/showcase/telemetry-demo.gif" align="right">

## Automation

Components can be automated using a minimalist scripting system, with a graphical editor. Scripts are triggered
manually or by environmental conditions. You can create a script to turn on all the lights as soon as the Sun is not visible anymore, or retract all solar panels as soon as you enter an atmosphere etc.

## User Interface

Kerbalism has a nice user interface. A planner UI is available in the editor, to help the user design around all the new mechanics introduced. The planner analysis include resource estimates, habitat informations, redundancy analysis, connectivity simulation, multi-environment radiation details and more. To monitor the status of vessels, the monitor UI is also provided. This looks like a simple list of vessels at first, but just click on it to discover an ingenuous little organizer that allow to watch vessel telemetry, control components, create scripts, manage your science data including transmission and analysis, and configure the alerts per-vessel.

<img src="https://github.com/Kerbalism/Kerbalism/raw/master/misc/img/showcase/planner-demo.gif"  align="left">

## Modules Emulation

Most stock modules and some third-party ones are emulated for what concerns the mechanics introduced by the mod. The level of support depends on the specific module, and may include: simulation of resource consumption and production in unloaded vessels, fixing of timewarp issues in loaded vessels, the ability to disable the module after malfunctions, and also the means to start and stop the module in an automation script.

[KerbalismBanner]: https://github.com/Kerbalism/Kerbalism/raw/master/misc/img/banner.png
[CKAN]: https://forum.kerbalspaceprogram.com/index.php?/topic/154922-ckan-the-comprehensive-kerbal-archive-network-v1264-orion/
[Github releases]: https://github.com/Kerbalism/Kerbalism/releases
[Module Manager]: https://github.com/sarbian/ModuleManager/releases
[CommunityResourcePack]: https://github.com/BobPalmer/CommunityResourcePack/releases
[Readme]: https://github.com/Kerbalism/Kerbalism/edit/master/README.md