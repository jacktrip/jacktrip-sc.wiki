# Creating a new Mixer class

JackTrip Virtual Studio Mixers classes inherit from `BaseMix` and implement three functions. `new`, `start`, and `stop`. Note that mixer classes must inherit from `BaseMix`, since they require its `connect` function.

```
YourMixerClass : BaseMix {
    *new {}
    start {}
    stop {}
    
    // Optional: Implement gui{} to allow for user interactivity from their local SuperCollider IDE.
    gui {}
}
```

The `new` function represents the class constructor. Arguments passed to new can be used to set instance variables for the configs

```
*new { | maxClients = 16, autopan = true, panSlots = 3, selfVolume = 1.0, hpf = 20, lpf = 20000 |
    ^super.new(maxClients).autopan_(autopan).panSlots_(panSlots).hpf_(hpf).lpf_(lpf);
}
```

The `start` function implements a routine that (a) defines Synth implementations using `SynthDef` (b) sends the compiled synth to the server, and (c) signals `BaseMix` that the mix has started. (Note the variable `server` is used in place of the more standard `s`). This is done by calling `BaseMix`'s implementation of `sendSynthDef`, which reads the function from the `synthdefs` directory, compiles it into OSC, and sends it to the server. Within the `synthdefs` directory, the file name must be the SynthDef name plus the `.scd` extension. For example: the SynthDef named `JackTripSimpleMix` reads in the implementation from `JackTripSimpleMix.scd`.

```
// starts up all the audio on the server
start {		
    Routine {
        var b, g, node;
        serverReady.wait;
        g = ParGroup.basicNew(server, 200);

        // create a bundle of commands to execute
        b = server.makeBundle(nil, {

            // this.synthDef implemented in BaseMix
            // this.synthDef accepts a string for a name, reads in the implementation from
            // the corresponding file, and sends the compiled version to the server using that
            // name. This handles both (a) and (b) as described above.
            this.sendSynthDef("JackTripSimpleMix"); 

            server.freeAll;
            server.sendMsg("/p_new", 200, 1, 0);
        });

        // wait for server to receive bundle
        server.sync(nil, b);

        // Creates a Synth Node on the server. The name that is passed in here
        // must correspond to a name that was previously sent earlier in the routine, so that
        // the server knows which SynthDef to execute.
        node = Synth("JackTripSimpleMix", [\mix, defaultMix, \mul, masterVolume], g, \addToTail);

        // signal that the mix has started, handling part (c) as described above.
        this.mixStarted.test = true;
        this.mixStarted.signal;
    }.run;
}
```

The `stop` function can simply free all audio Synths on the server.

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

An Options object is as follows:
```
{
    "src":"masterVolume",      /* the name of the instance variable being set by this option */
    "label":"Master Volume",   /* the display name of the option in the VS web UI */
    "type":"",                 /* can be "number", "boolean", or "string" */
    "defaultVal":1,            /* the default value */
    "field": { }               /* the field object */
    "conditions": []           /* an array of conditions that affect whether 
                                  this option is currently settable */
    }
    
    // Note that for range sliders, "src" be an array of two variable names, and "defaultVal" should be
    // an array of two Number values. For example, when implementing a BandPass filter, the src might be
    // "src" : ["hpf", "lpf"] for high pass filter and low pass filter, with "defaultVal" : [20, 20000].

}
```

A conditions object consists of a variable, operator, and value. For example,
the condition below says that this option will only be visible
if the variable `autopan` has the value `true`. The stated variable must also
exist as the "src" value in another option. The only supported operators are
=, !=, >, >=, <, <=

```
{
    "variable":"autopan",
    "operator":"=",
    "value":true
}
```

The field determines the style of the form input in the VS Web UI and is dependent on the kind of form
input you want to use.


## Slider Options

Sliders require a field called "marks" which is represented by an array formatted { "value": value, "label": label }.
The label should always be a string, while the value field should be typed based on the SC options type, as should
the "min", "max", "step", and "scale" values. The "scale" field scales the mark values so that the user see's
scale * value for the markings. In the example below, the rendered slider goes from 0 to 300, even though
the values passed to SuperCollider go from 0 to 3. Since sliders display the values as the user drags them,
this also allows us to make it more UI friendly since a '100' is displayed when the pin is at the '100%' label,
instead of displaying a '1'.

An example field object is as follows for sliders:

```
{
    "type":"slider",
    "fieldOptions": {
         "marks": [
             {
                 "value":1,
                 "label":"100%"
             },
             {
                 "value":2,
                 "label":"200%"
             }
         ],
         "min":0,
         "max":3,
         "step":0.05,
         "scale":100,

         // Note: if you want your slider to be logarithmically scaled, set "logarithmic" : true. If so,
         // the "scale" and "step" values will be ignored. If "logarithmic" isn't specified here
         // it will default to false, in which case the scale and step will apply.

         "logarithmic": false
     }
}
```

## Range Slider Options

Range sliders are basically identical to normal sliders, except that the "src" and "defaultVal" in the option's
top level should be arrays.

```
{
    "src": ["hpf", "lpf"],
    "label": "Bandpass Filter (Hz)",
    "type": "number",
    "defaultVal": [20, 20000],
    "field": {
    "type":"range",
    "fieldOptions":{
        "marks":[
            {
                "value":20,
                "label":"20"
            },
            {
                "value": 20000,
                "label": "20000"
            }
        ],
        "logarithmic": true,
        "min": 20,
        "max": 20000
    }
}
```

## Dropdown Options

Dropdowns only require the "labels" field, which consists of an array of objects that have a
"value" and a "label" field. The label is displayed in the dropdown options, while the value
is the value passed to SuperCollider and should be typed appropriately.

An example field object for dropdowns is as follows:

```
{
    "type":"dropdown",
    "fieldOptions": {
        "labels":[
            {
                "value":true,
                "label":"Mix-to-Mono (Default)"
            },
            {
                "value":false,
                "label":"Stereo"
            }
        ]
    }
}
```