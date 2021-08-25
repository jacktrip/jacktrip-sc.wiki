# Creating a new Mixer class

JackTrip Virtual Studio Mixers classes inherit from `BaseMix` and implement three functions. `new`, `start`, and `stop`. Note that mixer classes must inherit from `BaseMix`, since they require its `connect` function.

```
YourMixerClass : BaseMix {
    *new {}
    start {}
    stop {}
    
    // Optional: Implement gui{} to enable user interactivity 
    gui {}
}
```

The `new` function represents the class constructor. Arguments passed to new can be used to set instance variables for the configs

```
*new { | maxClients = 16, autopan = true, panSlots = 3, selfVolume = 1.0, hpf = 20, lpf = 20000 |
    ^super.new(maxClients).autopan_(autopan).panSlots_(panSlots).hpf_(hpf).lpf_(lpf);
}
```

The `start` function implements a routine that (a) defines Synth implementations using `SynthDef` (b) sends the Synths to the server, and (c) signals `BaseMix` that the mix has started:

```
start {
    var node;
    var g = 200;
	
    Routine {
        
        // wait for the server to be ready and free all existing nodes
	serverReady.wait;
	server.freeAll;
        
        // sends a SynthDef to the server. This does not start the execution yet.
        SynthDef("my_synth", {
            ...implementation of my_synth
        }).send(server);

	server.sendMsg("/p_new", g, 1, 0);

	// wait for server to receive synthdefs
	server.sync;

        // begin the execution of a synthdef
	node = Synth("my_synth", [], g, \addToTail);

	// signal that the mix has started
	this.mixStarted.test = true;
	this.mixStarted.signal;
    }.run;
}
```

The `stop` function frees all audio Synths on the server

```
stop {
    server.freeAll;
}
```

The `gui` function is optional and enables users to set their own mixer controls using the GUI that they run locally.


# Integrating with the JackTrip Virtual Studio UI

In order for your mixer to be integrated into the JackTrip Visual Studio UI, you must supply a configuration JSON in a file named `config.json`. This needs to be within the specific mixer subdirectory under the `mixers` directory. Thus, the directory structure looks like:

```
- jacktrip-sc
    - mixers
        - YourMixerName
            - YourMixerName.sc
            - config.json
```

Each `config.json` should be formatted as follows:

```
{
    "label": "Your Mixer Name"  /* used only for the UI display in JackTrip Virtual Studio */
    "class": YourMixer          /* must be the same as the SCLang class name */
    "options": []               /* an array of options objects, in the order they 
                                   should appear in the Virtual Studio interface */
}
```





