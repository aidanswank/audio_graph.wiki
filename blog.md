## jan 1 2023
[commit](https://github.com/aidanswank/audio_graph/commit/0fc286995b24a3a1b1a6a3d45793eae01e6be8f1)<br>
first basic structure of my application, this is just a test to print out the dfs traversal order. modules are represented by simple structs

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
`xmodule* m = (xmodule*)graph.xmodules[ input_ids[ slot ]``
`}`<br>
[commit](https://github.com/aidanswank/audio_graph/commit/311e94ff1cb21790acffd37a2b36c27a39a53bcc)

### july 28 2023
[video link](https://drive.google.com/file/d/1w7B8os2IUuYMqV41MlytJXIOUTtWIEZb/preview)<br>
A video of me using envelopes to modulate oscillator frequency and using envelopes to make a pseudo side-chain like effects with amplitude modulation using the "multiply" modules. The envelopes are triggered with my sequencer part of the program

### aug 1 2023
[video link](https://drive.google.com/file/d/1oisWz5ofnxOgqD0MoJf3Gt2fYfQPJ8qx/view?usp=sharing)<br>
playing with delays, feedback and filters