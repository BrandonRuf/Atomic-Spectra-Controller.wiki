Welcome to the Atomic-Spectra-Controller wiki!

Monochromator_api provides a scriptable interface for the Arduino in charge of moving the stepper motor driving the Monochromator stage. To create an instance, you will first want to know which COM ports are available on your system:

> Monochromator_api.list_com_ports()

This will list them all, and you can pick the arduino in charge of moving the monochromator (e.g. "COM4" or something), then create an instance of the Monochromator_api with

> m = Monochromator_api(port='COM4')

