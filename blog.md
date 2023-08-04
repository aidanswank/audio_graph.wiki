## aug 31 2022
modifed [color node editor](https://github.com/Nelarius/imnodes/blob/master/example/color_node_editor.cpp) to allow audio. all previous "nodes" were broken.<br><br>

current modules
- white noise generator<br>
- output with gain knob<br>
[commit](https://github.com/aidanswank/node_editor/commit/e6c1dfa96efeedb8814cdf890b1a0ef2a95903fd)

## dec 12 2022
trying to refactor so i dont have to hardcode every module, no switch statements<br>
- modifed "test osc" and "output" module to work with "uinodes2" instead of the previous huge union struct "UiNodes"<br>
- seperated audio_evaluate into different file, node editor file is getting way to big<br>
[commit](https://github.com/aidanswank/node_editor/commit/c6a8fac9983cf1efdf925155990bb96a00de639d)

## jan 1 2023
[commit](https://github.com/aidanswank/audio_graph/commit/0fc286995b24a3a1b1a6a3d45793eae01e6be8f1)<br>
first basic structure of my application, this is just a test to print out the dfs traversal order. modules are represented by simple structs. This addresses the problem I was getting with the previous repo, in which the post order that the DFS was returning didnt work for sharing midi queues of data between multiple plugins.

## jan 2 2023
adding vst3 modules. i used a fork of easyvst that i made that adds mac os support with this function that bridges mac native windows with sdl2<br>
we check if its supported<br>
`if (_view->isPlatformTypeSupported(Steinberg::kPlatformTypeNSView) != Steinberg::kResultTrue) {`
	`_printError("Editor view does not support NSView");`
	`return false;`
`}`

then we attach
`if (_view->attached( getNSView(wmInfo.info.cocoa.window) , Steinberg::kPlatformTypeNSView ) != Steinberg::kResultOk) {`
	`_printError("Failed to attach editor view to cocoa");`
	`return false;`
`}`

the function must be compiled as a .mm object c++ file\
`void* getNSView(NSWindow* nsWindow)
{
    return (__bridge void*)([nsWindow contentView]);
}`

the vst3 sdk is not included in the repo<br>
[commit](https://github.com/aidanswank/audio_graph/commit/7d0c65cfd825247e68f05055c73bea0be037f23e)<br>
[easyvst fork repo](https://github.com/aidanswank/EasyVst/commit/4dea08d0b25173112154c0854ab93256edfe3cf3)

## jan 2 2023
testing signal graph with filter from [this video](https://www.youtube.com/watch?v=jtNaaKw2WEw&t=541s)<br>
[commit](https://github.com/aidanswank/audio_graph/commit/415505be5c5cc4207e90eaa015a18cc53916fa76)

## jan 12 2023
created `std::map<int,int>` that connect the gui pins ids to the audio engine ids<br>
[commit](https://github.com/aidanswank/audio_graph/commit/e7bf7aecf8b8944f7121f436c9592e297472bb71)

## jan 17 2023
inside the audio callback other modules can be accessed through the slot index<br>
`if(input_ids[ slot ]) {`
   `xmodule* m = (xmodule*)graph.xmodules[ input_ids[ slot ]`
`}`
[commit](https://github.com/aidanswank/audio_graph/commit/311e94ff1cb21790acffd37a2b36c27a39a53bcc)

## jan 24 2023
connecting multiple cables to the same pin "slot". Its represented as a vector of vectors and all my code interacting with it, and checking for [0][0]=-1 isnt ideal<br>
[commit](https://github.com/aidanswank/audio_graph/commit/01ed998a3fea2fcff1ca7ae9d81b2383f3b7f5e5)<br>

## jan 25 2023
[commit](https://github.com/aidanswank/audio_graph/commit/04f79060b4efdd8ca7a930d7598965acbd857ed0)<br>
`void audio_settings_gui(audio_interface* interface)` function that takes in the audio interface pointer<br>
gui callbacks and drawing are all handled in this function<br>

## feb 12 2023
[commit](https://github.com/aidanswank/audio_graph/commit/3d1264b9d4058a4de8fda1eae24d969c281659af)<br>
Piano roll sequencer with patcher module. playback at this time doesnt work correctly<br>

## feb 13 2023
hardcoding patches patch for debugging sequencer playback so I doesnt need to be created each time<br>
[commit](https://github.com/aidanswank/audio_graph/commit/3997caffafbf825180c0e14aefbba4eaee3d2e33)

`xmodule* midi_seq = module_midi_sequencer__create(graph);`<br>
`graph.xmodules.push_back( midi_seq );`<br>

`xmodule* vst3_inst = module_vst3_instrument__create(graph);`<br>
`graph.xmodules.push_back( vst3_inst );`<br>

`link_module(1, 2, &graph); // midi seq to vst`<br>
`link_module(3, 0, &graph); // vst to output`<br>

## march 28 2023
[video](https://drive.google.com/file/d/1Z6JYa_fE014-F3FcHxiotxu9i91AyWeJ/view?usp=sharing)<br>
vowel like sounding fm patch. i think its fm + ring modulation

## july 28 2023
[video link](https://drive.google.com/file/d/1w7B8os2IUuYMqV41MlytJXIOUTtWIEZb/view?usp=sharing)<br>
A video of me using envelopes to modulate oscillator frequency and using envelopes to make a pseudo side-chain like effects with amplitude modulation using the "multiply" modules. The envelopes are triggered with my sequencer part of the program

## may 7 2023
[video](https://drive.google.com/file/d/1GwE2ucmL4lEjmjJyqHMnyrOgT84JdDS5/view?usp=sharing)<br>
an example using vst3 module. im using a free vst called [surge](https://surge-synthesizer.github.io/). Im looping some MIDI notes using surge xt for synth leads and drums. I also have a LFO connected to a filter that is synced with the BPM. The surgext vst path is hardcoded at the moment.

## may 12 2023
[video](https://drive.google.com/file/d/1wkSLUGl0m8ed6yLyF03O8Fa89_jAOtF_/view?usp=sharing)<br>
simple fm, white noise LFOs, distortion, mixer routing patch<br>
this was played at emct exhibition<br>



## aug 1 2023
[video link](https://drive.google.com/file/d/1oisWz5ofnxOgqD0MoJf3Gt2fYfQPJ8qx/view?usp=sharing)<br>
playing with delays, feedback and filters