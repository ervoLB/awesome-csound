# Awesome Csound

A curated list of [Csound](https://csound.com/) tools, products, extensions, and learning materials to help musicians, sound designers, researchers, and developers learn and build with Csound.

**Official Resources:** [Csound Website](https://csound.com/) · [Csound Forum](https://forum.csound.com/) · [Csound on GitHub](https://github.com/csound/csound)

## Contents

- [Tools](#tools)
- [Products](#products)
- [Extensions](#extensions)
- [Learning Materials](#learning-materials)

## Tools

IDEs, web environments, frontends, live coding tools, composition environments, and editor extensions.

- [Csound Web IDE](https://ide.csound.com/) - Browser-based IDE running Csound via WebAssembly with zero installation, live code evaluation, GUI widgets, project sharing, and built-in examples. *(Csound 7)*
- [Cabbage](https://cabbageaudio.com/) - Cross-platform audio software framework for turning Csound instruments into VST3, CLAP, and AU plugins or standalone apps; Cabbage 3 pairs Csound 7 with HTML/CSS/JS interfaces and a VS Code workflow. *(Csound 7 in Cabbage 3; Csound 6 in Cabbage 2)*
- [CsoundQt](https://csoundqt.github.io/) - Classic cross-platform desktop IDE with a code editor, interactive GUI widget panel, live oscilloscope, integrated Reference Manual browser, and hundreds of ready-to-play examples. *(Csound 6 & Csound 7)*
- [Blue](https://blue.kunstmusik.com/) - Modular timeline-based music composition environment built on Csound, featuring soundObject libraries, parameter automation, and Python, Clojure, or JavaScript score generation.
- [apeCsound](https://github.com/alessandropetrolati/apeCsound) - Free apeSoft plugin (AU, VST3, AUv3) and standalone app for macOS, Windows, Linux, and iPadOS that lets you write, edit, and hot-reload `.csd` code live inside your DAW with 144 automatable parameters. *(Csound 7)*
- [Quince 2.0](https://quince.marcoll.de/) - Computer-aided composition environment for Apple Silicon macOS that maps timeline events, automation curves, and p-field matrices directly to Csound instruments and `.csd` exports. *(Csound 6 & Csound 7)*
- [Bol Processor](https://bolprocessor.org/) - Open-source music composition and improvisation environment supporting grammar-based polymetric structures and real-time Csound synthesis. *(Csound 7 in v3.6.2+)*
- [Csound Web Editor](https://github.com/ervoLB/csound-web-editor) - Fast browser-based Csound editor ([live demo](https://ervolb.github.io/csound-web-editor/)) with syntax highlighting, opcode hover docs, built-in examples, generated widget controls, MIDI support, and an embeddable `<csound-web-editor>` web component for your own sites. *(Csound 7)*
- [Csound Portfolio](https://github.com/ervoLB/csound-portfolio) - GitHub template for publishing your Csound instruments as a static website ([live demo](https://ervolb.github.io/csound-portfolio/)) where visitors play them with knobs, sliders, and a keyboard and can read and edit the code; add a `.csd` file, push, and host free on GitHub Pages. *(Csound 7)*
- [csound-live-code](https://github.com/kunstmusik/csound-live-code) - Library and web application for live coding electronic music with Csound in real time.
- [AudioGuide](https://github.com/benhackbarth/audioguide) - Cross-platform Python environment for concatenative sound synthesis that renders audio mosaics automatically using Csound.
- [Maelzel](https://github.com/gesellkammer/maelzel) - Python computer music framework combining algorithmic composition, score notation, and real-time Csound synthesis.
- [Csound VS Code Extension](https://github.com/csound/csound-vscode-plugin) - Official Visual Studio Code extension providing Csound syntax highlighting, opcode hover documentation, and direct audio evaluation. *(Csound 6 & Csound 7)*
- [csound-vim](https://github.com/luisjure/csound-vim) - Syntax highlighting, templates, opcode lookup, and playback tools for editing Csound files in Vim and Neovim. *(Csound 6 & Csound 7 in v1.0+)*
- [csound-mode](https://github.com/hlolli/csound-mode) - Emacs major mode for Csound development with syntax highlighting, interactive evaluation, and score/orchestra utilities.
- [Csound Opcode Finder](https://csound.com/opcode-finder.html) - Official interactive web tool for browsing and filtering Csound's 1,500+ unit generators by synthesis and signal processing category.

- [the_grainer](https://github.com/odiliscia/the_grainer) - Csound environment by Oscar Pablo Di Liscia for spatial and spectral granulation, shipped as a `.csd` with example soundfiles you can run and adapt for granular sound design.
- [CsModular](https://github.com/gleb812/csmodular) - Web-based modular synthesizer environment built with Csound and HTML5 Canvas, supporting auto-switching audio/control jacks, Web MIDI with MIDI Learn, wavetables, and an interactive terminal.
- [Orchestron](https://github.com/thomassresearch/orchestron) - Visual instrument workshop built on Csound for designing instruments from signal flow upward by wiring oscillators, envelopes, filters, physical models, and control signals in real time.
- [Csound Visual](https://github.com/irregbex/csound-visual) - Open-source visual IDE and environment for Csound 7 on Windows featuring live coding, MIDI 2.0, piano roll, step sequencer, VST3 hosting and export, and live variable inspection. *(Csound 7)*
- [cloud-7](https://github.com/gogins/cloud-7) - Single-page web application by Michael Gogins for algorithmic music composition combining Csound 7, CsoundAC, Strudel, a shader canvas, and a 3D piano roll in the browser or NW.js. *(Csound 7)*
- [litePlay.js](https://github.com/g-ubimus/litePlay.js) - Browser-based lite coding environment powered by Csound and Web Audio ([online editor](https://g-ubimus.github.io/litePlay.js/)) requiring no local installation.
- [csound-distrho](https://github.com/nonameentername/csound-distrho) - Framework for building cross-platform Csound audio plugins using the DISTRHO Plugin Framework (DPF) with a Web UI.
- [Csound Language Server (csound-lsp)](https://github.com/PasqualeMainolfi/csound-lsp) - Rust-based Language Server Protocol (LSP) implementation for Csound 7 bringing diagnostics, completion, and editor integration to VS Code, Zed, Neovim, and Helix. *(Csound 7)*
- [Csound Zed Support](https://github.com/PasqualeMainolfi/csound-zed) - Zed editor extension providing Csound 7 syntax highlighting, indentation, code folding, and opcode autocompletion. *(Csound 7)*
- [Thuja](https://github.com/benmca/thuja) - Python module for algorithmic composition and live coding with Csound, offering Common Music-style itemstreams, score generation, and Ableton Link tempo sync. *(Csound 6)*
- [ggsynth](https://github.com/BPsoda/ggsynth) - Offline Python CLI for designing, rendering, measuring, and parameter-sweeping short sound effects written as native Csound orchestra/score patches, with an agent skill for AI coding agents ([docs](https://bpsoda.github.io/ggsynth/)). *(Csound 7)*
- [hYdra2](https://github.com/HerrSteiner/hYdra2) - Qt 6 heterodyne/`adsyn` analysis-file editor by Malte Steiner with a 3D breakpoint view for editing partial amplitudes and frequencies; modern continuation of the hYdra tool from The Csound Book CD-ROM.
- [Streusel](https://github.com/janishahn/streusel) - Offline music production toolkit for coding agents: write an editable JavaScript score, design instruments in Csound, and render stems, a stereo mix, and a 24-bit WAV master.
- [PythonGranularEngine](https://github.com/DMGiulioRomano/PythonGranularEngine) - Compositional environment for granular synthesis on sampled sound: a YAML DSL describes grain streams that render through Csound (generated `.sco` scores) or NumPy, alongside an automatically generated graphic score.
- [Csound 7 Installer](https://github.com/csound-plugins/installer) - Bootstrap scripts that download and install the official Csound 7 release on Linux, macOS, and Windows 11 with a single command. *(Csound 7)*

## Products

Published instruments, effects, plugins, apps, and hardware platforms built with or powered by Csound.

- [iVCS3](https://csound.com/showcase/2015/11/22/ivcs3) - Official EMS VCS3 analog synthesizer emulation by apeSoft for iOS and macOS, powered underneath by Csound.
- [Hadron Particle Synthesizer](https://csound.com/showcase/2017/03/30/HadronParticleSynthesizer) - Granular and particle synthesis plugin by Øyvind Brandtsegg built on Csound, designed for expressive real-time timbral morphing.
- [Bela](https://bela.io/) - Ultra-low-latency embedded audio and sensor hardware platform (including the Bela Pepper Eurorack module) with built-in support for running Csound patches on standalone hardware.
- [Qu-Bit Electronix Nebulae v2](https://www.qubitelectronix.com/legacy) - Eurorack granular sampler and DSP hardware module capable of loading and running custom Csound `.csd` instruments directly on the module.
- [Castello](https://github.com/lucianoiam/castello) - Lightweight open-source CLAP and VST reverb plugin built around Csound's classic `reverbsc` algorithm.
- [June-21](https://github.com/mikerodd/june-21) - Roland Alpha Juno 2 synthesizer emulator built with Csound and Cabbage.
- [KlownWave](https://github.com/cipp0/KlownWave) - Open-source multi-wavetable synthesizer with FM and effects, exported as an AU/VST plugin using Csound and Cabbage.
- [CsoundVST3](https://github.com/gogins/csound-vst3) - VST3 plugin wrapper hosting the Csound engine with an embedded code editor for running custom `.csd` instruments inside a DAW.
- [ModulysCS](https://csound.com/showcase/2020/11/08/ModulysCS) - Step-sequencer and phrase-generator VST plugin integrating Csound synthesis.
- [Beatfox](https://github.com/micah-frank-studio/Beatfox) - Algorithmic electronic beat generator powered by Csound that continuously creates BPM-sorted rhythm patterns.
- [mioSynth](https://github.com/YeshiNamkhai/mioSynth) - Compact open-source synthesizer instrument built on Csound.
- [Godot Synths](https://github.com/nonameentername/godot-synths) - Collection of playable Csound-powered synthesizers built for the Godot game engine.

- [Liveconvolver4](https://csound.com/showcase/2017/03/30/liveConvolver4) - Csound-based live convolution effect by Øyvind Brandtsegg and Sigurd Saue that convolves two live sources by updating the impulse response one partition at a time without clicks, used in cross-adaptive live performance.
- [Nebulae Unbound](https://github.com/uglifruit/nebulae-unbound) - Collection of 45+ instruments (Csound, Pure Data, SuperCollider), custom firmware, and an HDMI companion display for the Qu-Bit Nebulae V2 Eurorack module.
- [norns_csound](https://github.com/daniel-mckemie/norns_csound) - Audio engine wrapper for monome norns allowing instruments and scripts to be programmed in Csound alongside or instead of SuperCollider. *(Csound 6)*
- [BluemchenCsound](https://github.com/TetsuyaMiwa/bluemchen-csound) - Custom firmware for running Csound 7 on the open-source kxmx_bluemchen Eurorack module (Electrosmith Daisy Seed), exposing its OLED display, rotary encoder, knobs, CV/audio I/O, TRS MIDI input, and microSD WAV read/write. *(Csound 7)*
- [Cage Fibonacci Mix](https://doctorc-cage-fibonacci-mix.netlify.app) - Browser-based tape-study collage instrument by Dr. Richard Boulanger (Dr.C), inspired by Cage's *Williams Mix*, that cuts, reverses, and scatters 55 recordings across eight virtual speakers with three algorithmic conductors. *(Csound 7)*
- [Dr.C Percussion Orchestra](https://doctorc-percussionorchestra.netlify.app) - Browser instrument by Dr. Richard Boulanger with three generative Csound percussion orchestras inspired by Varèse's *Ionisation*, 16 synthesized pads, mix controls, and stereo WAV recording. *(Csound 7)*
- [Weather Sonification](https://doctorc-weathersonification.netlify.app/) - Interactive browser-based audio-visual system by Dr. Richard Boulanger that translates real-time temperature, wind, humidity, and atmospheric pressure data into generative modal music in Csound.
- [Earthquake Sonification](https://doctorc-earthquakesonification.netlify.app/) - Browser-based Csound instrument by Dr. Richard Boulanger that sonifies worldwide USGS earthquake data across four orchestras with play-along and stereo recording.
- [Music of Matter](https://doctorc-musicofmatter.netlify.app/) - Sonification trilogy by Dr. Richard Boulanger turning molecular vibrations, atomic light, and DNA into music with short films, playable Csound ensembles, and an editable score.
- [Pulvis](https://github.com/NJyutong/pulvis-vst) - Granular synthesis plugins built on Csound (a freeze effect and two MIDI instruments) as VST3/AU for DAWs, also available as [modules for CsModular](https://github.com/NJyutong/csmodular-pulvis).
- [Mode Collapse](https://modecollapse.ragesoss.com/) - Browser-based generative music app (ambient, many band styles, fiddle tunes) whose melodies, chords, and sounds evolve as you listen, made with Csound and Python compiled to WebAssembly ([source](https://github.com/ragesoss/mode-collapse)).

## Extensions

Language bindings, game engine and host integrations, plugin opcode libraries, package managers, and UDO collections.

- [@csound/browser](https://www.npmjs.com/package/@csound/browser) - Official Csound WebAssembly npm package for running real-time Csound synthesis and AudioWorklets directly in web browsers. *(Csound 7 in v7.0.0)*
- [csound-wasm](https://github.com/gogins/csound-wasm) - WebAssembly modules for running Csound and CsoundAC in web environments.
- [libcsound (Python)](https://github.com/csound-plugins/libcsound) - Modern Python bindings for Csound via `libcsound`, designed for scripting, Jupyter notebooks, and real-time control. *(Csound 6.18+ & Csound 7)*
- [ctcsound](https://github.com/csound/ctcsound) - Official Python `ctypes` bindings providing a Pythonic interface to the full Csound C API. *(Csound 6)*
- [csound-expression](https://github.com/spell-music/csound-expression) - Mature Haskell framework and embedded DSL for generating Csound instruments, GUIs, and electronic music compositions.
- [csound-api (Node.js)](https://github.com/nwhetsell/csound-api) - Native Node.js bindings to the Csound C API for server-side and desktop JavaScript and TypeScript audio applications.
- [csound-rs](https://github.com/neithanmo/csound-rs) - Rust bindings to the Csound library for embedding Csound synthesis in Rust applications.
- [CsoundUnity](https://github.com/rorywalsh/CsoundUnity) - Unity package integrating the Csound audio engine for procedural game audio, real-time DSP, and MIDI input across desktop, mobile, and XR platforms. *(Csound 7 in v4.0 alpha; Csound 6 in v3.x)*
- [godot-csound](https://github.com/nonameentername/godot-csound) - Godot GDExtension integrating Csound so game developers can generate procedural audio and interactive music inside Godot.
- [csound_pd](https://github.com/csound/csound_pd) - Official `csound6~` external object for embedding and controlling Csound patches inside Pure Data.
- [csound_max](https://github.com/iainctduncan/csound_max) - `csound6~` external object for running Csound orchestras and instruments inside Cycling '74 Max/MSP.
- [risset](https://github.com/csound-plugins/risset) - Command-line package manager for discovering, installing, and updating external Csound plugin opcodes and documentation.
- [csound-plugins (Community)](https://github.com/csound-plugins/csound-plugins) - Extensive collection of external C++ plugin opcodes by Eduardo Moguillansky covering spectral processing, polyphony, MIDI, and utility workflows.
- [csound/plugins (Official)](https://github.com/csound/plugins) - Official Csound plugin opcode repository hosting opcodes with external dependencies such as Python, Faust, and Lua integrations.
- [vst3-risset](https://github.com/csound-plugins/vst3-risset) - Plugin opcodes enabling Csound orchestras to host and automate VST3 audio plugins.
- [csudo](https://github.com/csudo/csudo) - Community-maintained collection of reusable User-Defined Opcodes (UDOs) for synthesis, effects, and utility workflows.
- [Csound Opcode SDK](https://github.com/csound/opcode_sdk) - Official SDK and C++ plugin opcode framework (`plugin.h`) for writing high-performance custom Csound opcodes.
- [csound-plugin-rs](https://github.com/PasqualeMainolfi/csound-plugin-rs) - Rust framework for writing Csound 7 plugin opcodes and building them with Cargo, loaded by Csound like C plugins without C shims or Csound patches (early active development). *(Csound 7)*
- [Make A Lisp for Csound](https://github.com/hlolli/csound-make-a-lisp) - Clojure-style Lisp interpreter written directly in Csound 7, including an interactive browser showcase and REPL. *(Csound 7)*
- [tree-sitter-csound](https://github.com/PasqualeMainolfi/tree-sitter-csound) - Tree-sitter parser grammar for Csound 7 supporting orchestra/score syntax, structs, UDOs, and editor highlighting/indentation. *(Csound 7)*
- [syi-plugins](https://github.com/kunstmusik/syi-plugins) - Native Csound 7 plugin opcode libraries by Steven Yi, including a Juno-60 nonlinear four-pole lowpass filter (`juno60vcf`) and Ambisonic/shoebox spatial processing (`spatial`). *(Csound 7)*
- [getcsound](https://github.com/csound-plugins/getcsound) - Pure-Python package with no runtime dependencies that automatically downloads and installs Csound 7 for Python tools and libraries. *(Csound 7)*
- [csound-nwjs](https://github.com/gogins-dev/csound-nwjs) - Native NW.js and Node.js module binding for embedding Csound in desktop JavaScript applications.
- [godot-csound-distrho](https://github.com/nonameentername/godot-csound-distrho) - Godot addon for csound-distrho that exports self-contained LV2, VST3, CLAP, and AU Csound audio plugins with Godot-built web UIs.

## Learning Materials

Manuals, textbooks, tutorials, example collections, journals, and conference archives.

- [Csound FLOSS Manual](https://flossmanual.csound.com/) - Comprehensive, free, interactive online textbook covering everything from first sounds to advanced synthesis, live audio, UDOs, and Csound in other environments.
- [Csound Reference Manual](https://csound.com/manual.html) - Authoritative official reference documenting Csound's language syntax, command-line flags, and 1,500+ opcodes with runnable examples. *(Csound 6 & Csound 7)*
- [Get Started with Csound](https://csound.com/get-started.html) - Official introductory guide walking new users through installation, `.csd` file structure, and making their first sounds.
- [Interactive Csound Examples](https://csound.com/examples.html) - Curated browser-runnable Csound synthesis and DSP examples you can listen to and inspect immediately without installing anything.
- [Csound Tutorials & Guides](https://csound.com/tutorials.html) - Official hub linking to video series, workshops, and topic-focused learning paths.
- [Iain McCurdy's Realtime Examples](http://iainmccurdy.org/csound.html) - Classic collection of hundreds of real-time Csound instruments, effects, and synthesis demos with interactive GUIs.
- [Csound Journal](https://csound.com/journal.html) - Online archive of peer-reviewed articles, tutorials, and creative instruments written by Csound composers and developers.
- [International Csound Conference (ICSC) Archives](https://csound.com/conferences.html) - Proceedings, papers, and recorded talks from the biennial International Csound Conference.
- [Csound API Examples](https://github.com/csound/csoundAPI_examples) - Official multi-language code examples demonstrating how to embed and control the Csound engine from C, C++, Python, Java, and more.
- [ctcsound Python Cookbook](https://github.com/csound/ctcsound/tree/master/cookbook) - Collection of interactive Jupyter notebooks demonstrating Csound synthesis and algorithmic composition from Python.
- [Vanilla WebAudio Csound Guide](https://vlazzarini.github.io/vanilla/) - Practical guide by Victor Lazzarini on embedding WebAssembly Csound in web pages using vanilla JavaScript and the Web Audio API.
- [ICSC Web Workshop](https://kunstmusik.github.io/icsc2022-csound-web/) - Hands-on workshop by Steven Yi covering web-based Csound development and interactive browser instruments.
- [Cabbage Documentation & Tutorials](https://cabbageaudio.com/docs/introduction/) - Official documentation and step-by-step guides for building Csound-powered audio plugins with Cabbage.
- [The Csound Book (MIT Press)](https://mitpress.mit.edu/9780262522618/the-csound-book/) - Landmark edited volume by Richard Boulanger covering software synthesis, sound design, signal processing, and algorithmic composition in Csound.
- [Csound: A Sound and Music Computing System](https://link.springer.com/book/10.1007/978-3-319-45370-5) - Comprehensive modern textbook by Victor Lazzarini, Steven Yi, John ffitch, Joachim Heintz, Øyvind Brandtsegg, and Iain McCurdy (with [Volume II](https://link.springer.com/book/9789819220359) also published by Springer).
- [Csound Books Catalog](https://csound.com/books.html) - Official catalog of published books on Csound across English, Italian, Spanish, and other languages.

- [csound-expression Tutorial](https://github.com/spell-music/csound-expression/blob/master/tutorial/Index.md) - Step-by-step guide to writing Csound instruments, effects, and GUIs from Haskell with the csound-expression library.
- [Amsterdam Catalog in Haskell](https://github.com/spell-music/amsterdam) - Port of the classic Amsterdam Catalog of Csound Computer Instruments to Haskell (csound-expression), useful for studying well-known synthesis recipes as code.
- [Cross Adaptive Processing Research Project](http://crossadaptive.hf.ntnu.no/) - NTNU research blog documenting Csound-based cross-adaptive and live-processing techniques for improvised electroacoustic performance, with articles, tools, and recordings.
- [Csound Tutorials & The Csound Book (CSD Edition)](https://csound-tutorials.netlify.app/) - Interactive browser-playable and editable editions of Dr. Richard Boulanger's [TOOTs](https://csound-tutorials.netlify.app/learn-toots/), [Chapter 1](https://csound-tutorials.netlify.app/learn-chapter1/), and full [*The Csound Book*](https://csound-tutorials.netlify.app/learn-csound-book/) (32 printed chapters and 43 CD-ROM chapters) in classic and modern Csound 7 style ([source](https://github.com/csounder/csound-tutorials)). *(Csound 6 & Csound 7)*
- [Dr.B's Csound Instrument Library](https://csound-tutorials.netlify.app/library/) - Searchable, browser-playable interactive archive of 4,507 Csound instruments collected since 1979 by Dr. Richard Boulanger, letting you hear, compare, edit, and play instruments with nothing to install. *(Csound 6 & Csound 7)*
- [Learn Csound (Dr.B's Csound Library)](https://csound-tutorials.netlify.app/library/learn/) - Interactive learning hub by Dr. Richard Boulanger with browser-playable lessons by subject and courses on DSP, Csound as a programming language, synthesis, spectral processing, performance instruments, composition, and sound design, plus a shareable notebook for students and teachers.
- [Csound Cookbook](https://github.com/kunstmusik/csound-cookbook) - Interactive synthesis recipe collection by Steven Yi featuring browser-playable examples, explanations, and standalone Csound 7 `.csd` downloads. *(Csound 7)*
- [Dr.C Csound 7 Workshop Demo](https://github.com/csounder/Dr.C-Workshop-Demo) - Attendee materials from Dr. Richard Boulanger's LAC 2026 Csound 7 workshop, with Mac and Linux handouts for setting up Csound 7, CsoundQt 7, and Cabbage, plus offline demos. *(Csound 7)*

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on suggesting new tools, products, extensions, or learning materials, or reporting broken links.
