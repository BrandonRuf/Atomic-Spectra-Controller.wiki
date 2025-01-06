Welcome to the Atomic-Spectra-Controller wiki!

Monochromator_api provides a scriptable interface for the Arduino in charge of moving the stepper motor driving the Monochromator stage. To create an instance, you will first want to know which COM ports are available on your system:

```python
Monochromator_api.list_com_ports()
```

This will list them all, and you can pick the Arduino in charge of moving the monochromator (e.g. "COM4" or something), then create an instance of the Monochromator_api with

```python
m = Monochromator_api(port='COM4')
```
Now if you type m. the auto-completion will show what options are available; you can read about how they work with the built-in help function, but here are some brief descriptions of the most important for this lab:

* home(): Runs the stepper motor forward (increasing stage position) until it hits a fixed limit switch, then returns the stage to its previous position. The Arduino now knows the absolute position of the stage relative to the limit switch location and all moves are referenced to this. When you create an instance of Monochromator_api() as above, this function is immediately called to prevent a "no knowledge" situation. 

* setPosition(): Set the absolute position of the monochromator stage [in units of stepper motor steps].

* getPosition(): Returns the current absolute position of the monochromator stage [in units of stepper motor steps].

* getPMT(): Returns the detector photomultiplier tube (PMT) voltage.
