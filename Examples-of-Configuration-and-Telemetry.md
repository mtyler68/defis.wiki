This example attempts to work out the EFIS and Avionics Platform architecture through two examples. The first example is how Line Replaceable Units are configured with the EFIS. The second is how telemetry is selected from multiple sources.

Given the possibility that multiple communication interfaces and protocols could be used, some amount of abstraction should be used to simplify the configuration of LRUs without reducing the power of options through excessive constraint imposition. Assume that units can communicate with the EFIS (and each other) using RS-232, ARINC, CAN, ethernet, wifi, Bluetooth, or any other possible hardware protocol. The hardware protocol is simply a function of the unit and can be abstracted in the EFIS below one or two layer (or fifteen) layers of software. This will be known as the transport layer.

Certain transports support a network of units that share the same transmission lines. These cases would be referred to as Network Transport Layers.

Where does the term "interface" fit in?

On top of the Transport Layer (or Transport for short) is the Protocol. This could be NMEA 0183 or RESTful with JSON data (an HTTP based protocol). Some Protocols allow further Message Formats in cases when the Message Format is not incumbent in the Protocol itself.

Looking forward to the example of GPS fix data, a Garmin GNS or GTN unit may provide NMEA GPS messages via the ARINC transport, a Garmin G5 may provide it as NMEA via an RS-232 transport, a USB GPS receiver may provide it as NMEA from a virtual Comm Port, and a Stratux may provide it as a JSON response to a wifi network REST request. These are four different transports with different protocols and different message formats.

Each unit is able to provide some pertinent data to the EFIS and some decoding of that data is reusable. 

Keep in mind that units like the GTN provide more than just GPS fixes and possibly over multiple transports. For example, the GTN may be a source for an instrument approach, so that data also needs to be decoded from the interface.

It's easy to build a static system and say that GPS telemetry can come from only one source. In fact, this is the best approach when building a system from scratch reserving a refactoring for later that supports multiple sources. So, in the spirit of taking a straight forward, no frills approach, assume we only accept GPS telemetry from a USB connected receiver where the unit treats the USB like a virtual comm port.

In the system the GPS device is connected to, the USB interface needs to be configured as a virtual comm port. From there, the EFIS software establishes a comm port driver to communicate with the device using the NMEA protocol. NMEA messages are then decoded and encoded between the EFIS and the device. Since we're not concerned with multiple sources of GPS telemetry, the decoded GPS telemetry can be transformed into the internal GPS representation and published to the Registry.

Once the data is made available in the Registry, any number of EFIS modules can make use of it. One such module could be an Alert module that applies rules to the GPS telemetry. For example, a watchdog timer can track the age of GPS telemetry and trigger an alert that contacts the Annunciator module that results in a "GPS Aging" annunciation on the screen.
