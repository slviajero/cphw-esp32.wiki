This is a minimal app to be used as key for the Copenhagen Wheel 

The app finds the characteristic string of a wheel and then sends the passcode. With this a connection is established and the wheel is unlocked. After the unlock the ESP32 can be switched off and the wheel continues to run. There is a default timeout of the wheel of 10 minutes for a disconnect. If the bike is parked for this time, the key has to be used again. If the bike is in motion, no key action is needed. 

To make the app working the right passcode has to be found. Run the app once and then find the right passcode. Recompile it with the right passcode and you have a key for your wheel.
