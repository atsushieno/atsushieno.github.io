---
title: "AAP 1.0 Preview Post Mortem (en)"
pubDatetime: 2026-11-27T02:15:00+09:00
author: atsushieno
timezone: "Asia/Tokyo"
---

It is a translated post from my [Japanese entry](https://monogatari.audiopluginlab.com/posts/monogatari-ng/2026/09/20260927/).

In July, under the name "AAP 1.0 Preview", I released AAP v0.11.1, UAPMD v0.5.0 and nearly ten AAP plugins on the Google Play Store. In the two months since then, I have been getting a lot of feedback from the community. Because of that, I think I should clearly state, as the developer, what AAP and UAPMD stand for, where they fit and what role they play. This post collects those points as a post mortem of the AAP 1.0 Preview release.

### Overview of requests to the AAP ecosystem and how we handle them

Right now, these are the main complaints and requested improvements in user feedback about AAP:

- UAPMD is not optimized for mobile
- AAP plugin UIs are not optimized for mobile
- Audio processing lags on older devices

I have no plans to address any of these, and each has its reasons. In short:

- You cannot really deliver the same experience on desktop and on mobile
- DAWs that do offer a mobile-optimized UX do not support arbitrary third-party plugins (e.g. FL Mobile)
- AAP provides something Android never had before: a plugin format that anyone can implement
- Instruments are artistic applications. Providing only the instrument "mechanism" on mobile does not give you the same experience as on desktop
- If you heavily optimize existing applications for mobile, you can no longer keep up with upstream updates
- The real value of AAP-JUCE is that JUCE plugins, both existing ones and ones not yet written, become usable as plugins on Android
  - Android has no platform-level instrument ecosystem other than AAP, so nobody else is going to build this
    - AUv3 on iOS does have such an ecosystem (a small one)
- AAP is not a magic tool that automatically optimizes the mobile UX of existing plugins (especially JUCE plugins)
- AAP's JUCE plugin ports are designed to use the desktop versions with as few changes as possible
- UAPMD(-APP) is just one host that supports AAP
- At its core, UAPMD is a cross-platform sequencer engine library. Providing a DAW that is easy to use on Android is not a top priority
- The combination of AAP and UAPMD aims to play back "music" made of multiple tracks
- AAP does not prioritize UX on Android devices that are not Pro Audio ready, and it drops devices that can only run old OS versions
  - A device without reasonable performance cannot play "music" with any combination of plugins you like, so please be satisfied with something like a SoundFont-based MIDI sequencer


## AAP as an open format

### Why an open format matters

AAP lets you combine any host with any plugin. This is different from plugin formats that only work in one vendor's products, such as Avid AAX, FL Studio Native Plugins or Reaper JSFX. (With the ysfx project anyone can build a JSFX host, and I have in fact integrated it into UAPMD, but here I count JSFX as vendor-specific.)

On the other hand, unlike VST3, LV2 or CLAP, AAP is not a plugin format defined by an API alone. You build plugins and hosts with the modules published in the aap-core GitHub repository. In that respect it is closer to AudioUnit. However, unlike proprietary macOS, which contains the AudioUnit implementation, AAP as a whole is published under the MIT license.

AAP version 1.0 will keep going in this direction. By the time AAP2 is designed, the host side may also be pure API and IDL. I don't think any format lasts 20 years. (Nominally VST3 has been around for 19 years as of this writing, but I would say it was practically nonexistent until 2018.)

### An open plugin format cannot impose wide-ranging constraints

At the moment, no DAW on Android tries to support arbitrary plugin formats. Mobile platforms are highly constrained. For example, if a plugin can show a UI that covers the whole screen on top of the DAW, the UX suffers.

You could "rule" and specify a screen size and require plugins to fit within it. But as I will discuss in the plugin section, "plugin development is artistic work", and "no developer is going to build a separate plugin just for Android." The more format-specific constraints there are, the less realistic it is to expect anyone to comply with them.

### The challenges for an open format on Android are process isolation and distributability

AAP was built for Android. Its most important feature is that plugins are distributed as ordinary APKs, which makes open plugin development possible.

One reason for this design is that Google Play Store prohibits distributing apps that dynamically load arbitrary native code. Across the wider Android platform (the ecosystem outside Google Play Store), loading dynamic libraries of unknown origin is also increasingly restricted. If that were allowed, there would be no need to depend on separate APKs that cannot share an in-process memory space.

Also, very few language runtimes can build DSP in a realtime-safe way. In general you cannot do the same thing in JavaScript. Working around this requires an audio DSL specialized for DSP, such as Reaper JSFX or Cmajor. Android allows JIT compilation at runtime, so it has more options than iOS here. Even so, these DSLs offer far less freedom than plugins written natively in C++. (Imagine implementing a NAM plugin or an SFZ sampler "in FAUST" or "in Cmajor".)

WebAssembly is still a promising technology in this respect. A plugin built with WebAssembly and a Web UI could be loaded and run entirely inside the host process. WebCLAP does exactly this. Because the Web Audio API enforces AudioWorklet, which runs in a separate process, separating GUI and DSP is mandatory. However, there are not yet many plugins with Web UIs. Development also has to deal with interop with the JavaScript runtime (or, if an SDK like JUCE hides that, you can only code within the limits of that SDK's API), so it is somewhat more work than typical plugin development. Right now, the only plugins that support WebCLAP are experimental ones.


## AAP "plugins"

### Plugin development is artistic work

An audio plugin is software that connects synthesizer code (in the broad sense) to a plugin format. Most DSP needs only audio input/output and MIDI input from outside, and few plugin products are optimized for the features of one specific plugin format. Most of them could be built for VST3, AU, LV2, or even Reaper JSFX. A GUI comes on top of that, but the plugins are designed to play from their inputs even without a GUI. The GUI is also often written as cross-platform source code (though the built binaries are usually not cross-platform).

A synthesizer product has many design elements: how to build the engine, how to process audio and MIDI (or similar) input, what parameters to expose, how those parameters affect the DSP, and what presets to ship. Audio plugin development is largely a creative act of "building an instrument". It is work based on artistic choices, not only a question of coding skill.

This work depends heavily on the individual. Providing an Android plugin format API with equivalent features does not mean Android app developers will build similar plugins. They might manage one specific product, but there are countless audio plugin products in the world, each with its own character. Reimplementing all of them is not realistic. Being able to use existing instruments as they are, as much as possible, matters a lot.

### aap-juce: the gateway to the AAP ecosystem

Fortunately, JUCE, which has a large share of audio plugin development today, supports Android as a platform. AAP provides aap-juce as a way to build JUCE plugins as Android plugins.

Just as the CLAP ecosystem brought in the JUCE ecosystem through clap-juce-extensions, AAP brings in the JUCE ecosystem through aap-juce.

The AAP community does not give JUCE any special treatment. However, other plugin SDKs such as iPlug2 and DPF do not support Android (especially for GUIs), so among AAP's options JUCE is by far the largest share. That is why most plugins ported in the AAP project come from JUCE.

AAP also includes a project called AAP-LV2, which can bring in LV2 plugins almost as they are, but it does not bring in their GUIs. LV2 is a desktop plugin format. It has no GUI API for Android, and no LV2 plugin provides a GUI that works on Android. The same is true of JUCE plugins: plugins that use a WebView are still just code that runs as a native desktop GUI.

### Use the original source with as few changes as possible

Plugins are ported to AAP in a way that the developer can keep maintaining. For a ported plugin, it is important to keep pulling in code developed upstream. A port that can no longer pull in upstream changes becomes outdated, drifts into sounds that are incompatible with the original, and hurts the user experience.

So ports are maintained by keeping as close to the original as possible and keeping changes to a minimum. If you keep adding small improvements on a whim, like "this would be easier to use on mobile", you can no longer follow upstream changes. I think this is like the CAP theorem in distributed systems: keeping the original intact, optimizing for mobile, and fast evolution with both projects staying independent are three wishes that cannot all be satisfied at once.

JUCE pays reasonable attention to Android and has improved its usability there, but it is hard to call it optimized for mobile platforms, and plugin developers do not think of Android as a target platform. After all, there is no common plugin format, so there is nothing you could call a plugin market. It is unreasonable to ask developers to release products for a market that doesn't exist. So AAP first aims to build an ecosystem that anyone can use and anyone can freely join.

### There is a limit to how many plugins can be supported

Since the AAP 1.0 Preview release, the request I have heard most often is "Is there no Vital?" There are two specific reasons Vital cannot be supported:

- **Vital's source has not been updated since its first GitHub release**: Vital was released when JUCE was still at 6.0.x, and Vital makes significant changes to the JUCE source code. The font rendering changes from JUCE 8.0 onward have a particularly large impact. A build that simply swaps in the latest JUCE breaks the GUI layout so badly that it cannot be displayed properly.
- **Only Vital's code is open; the presets are proprietary**: The OSS part of Vital contains no presets. It does not even include oscillator wavetable data. So even if you build it and get it working, you have to prepare your own presets. On Android, where you cannot expect fine-grained parameter editing in the GUI, that makes it not very practical.

Some also say Vital is heavy and therefore not well suited to mobile. It is fairly heavy on desktop too, but that is natural for a modern, feature-rich synth. Still, that alone is not a strong enough reason not to port it (if we're talking about heavy, OB-Xf is quite heavy too).

Vital was also made in the era when Projucer was mainstream (although it was published in the JUCE 6.0.x era, when CMake was supported), so its port would be costly to maintain, and I can only support such plugins if they are really worthwhile. In fact, Vital was one of the main reasons I supported Projucer projects (the other was Helio Sequencer), but I may drop Projucer support soon.

A significant part of the work on the AAP ecosystem has been build management. This has become much lighter now that Claude Code and Codex take over maintenance and porting work, but I still have to do maintenance myself. In some ways things have gotten worse, since new tasks such as Play Store releases, which I used to ignore, now come up. There is a limit to how many plugins atsushieno can support.


## AAP "hosts"

### UAPMD: a PoC project for a sequencer engine

First, UAPMD is a "MIDI 2.0 native sequencer engine". What end users see as the application called "UAPMD" is `uapmd-app`, a "demo application" serving as a proof of concept for uapmd. Furthermore, `uapmd-app` is built desktop first. On Android it is intended only to "play back" songs edited on the desktop and to support minimal edits such as small adjustments.

The Compose-first counterpart is uapmd-kmp, a Kotlin binding, plus `uapmd-cmp`, an application that ports almost all of uapmd-app's features. Its Compose UI is optimized for Android, so interactions that ImGui does not anticipate come naturally, such as "dragging the plugin list in the plugin list window scrolls it". In ImGui, instead of the list scrolling, the plugin list window itself moves (!).

That said, a port of a proof-of-concept app is still only a proof of concept. It is basically meant as a demonstration: "with AAP, you can build a DAW with this much functionality and this much performance on Android too."

Conversely, UAPMD is not aiming to be simply "a DAW that can play multiple tracks, even with cheap sound sources". You can do that right away with older technology such as SoundFonts. It also does not aim to achieve this with the mechanisms of a closed DAW under its specific limitations. In a sense, JSFX support already covers that. But that is far from the goal of "letting DTMers (desktop music producers) make music on Android with the same instruments they use on desktop every day."

### greenhouse: a plugin host

Until UAPMD was built, the AAP ecosystem went a long time without a plugin host that worked properly as a PoC. The MainActivity included in each plugin APK is a Jetpack Compose app for testing that the plugin works. It was never meant for exploring sound design, let alone for making music. UAPMD lets you pull in SMF or audio files from outside, place them on tracks, assign plugins to them and design sounds. It has proven that it can play songs, but the user experience beyond that is not great, and as mentioned, that is not its main goal.

greenhouse, a plugin host made in the AAP community, fills this gap well. You chain one instrument and multiple effects in series and play them with a MIDI keyboard. For each plugin you can show its GUI and work with parameters and presets. It is simple, but it is a host that lets you fully explore sound design with each plugin.

### aap-juce-helio: the potential of JUCE plugin hosts

Unlike clap-juce-extensions, aap-juce also publishes aap_audio_plugin_client, an AAP implementation of juce_audio_plugin_client that supports developing plugin hosts. A host is the DAW-side code, and very few open-source DAWs use JUCE in particular... That was the situation up to 2025, but it is changing a lot in the era of AI coding. UAPMD is one example: more and more projects build a DAW quickly and publish it as OSS. Still, even finding a DAW built on JUCE, or more specifically on Tracktion Engine, that works properly takes effort, so I will mostly ignore them for now. The situation will probably be different again in 2027.

So, in the traditional sense, there were almost no open-source DAWs using JUCE. Helio Sequencer was one of the few, and I built an integration of it long ago as an application of aap-juce: [aap-juce-helio](https://github.com/atsushieno/aap-juce-helio). It was not really usable until this year, when AAP plugin GUI support and various stability improvements arrived. This year, crashes rarely happen anymore except from the OOM Killer. I think it is now quite usable as "an unmodified Android build of the original with AAP hosting integrated".

That said, upstream does not officially "support" its Android build in the first place, and it has no special usability considerations. It also cannot currently play as many tracks as UAPMD. I have not tested this DAW extensively, though; I have only assigned plugins to the sequence it opens with by default and checked them.

[aap-juce-magda](https://github.com/atsushieno/aap-juce-magda) is an experimental port of a DAW built on Tracktion Engine. It does not seem to perform well enough, even compared to Helio Sequencer. I can't tell whether that is a problem in the app itself or in Tracktion Engine. Either way, I don't think it is a real option at the moment.

If mobile plugin hosts or DAWs are developed with JUCE, AAP will be one of the foundational technologies that make them more useful. Whether existing DAWs automatically become mobile-friendly products is a different question.


## Summary

So, as I said at the beginning, I have laid out what AAP and UAPMD stand for, where they fit and what role they play. For both AAP and UAPMD, the technology and market choices rest on reasonably sound reasons. This may change with external factors, such as adoption of the AAP ecosystem or how AI coding changes product development, but things will broadly continue in this direction until the AAP 1.0 release.

