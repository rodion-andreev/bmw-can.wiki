So back at my "emulate the CAS enough to be able to diagnose / maintain the DDE standalone" project. I think I have a handle on most of what's going on as ProTool is scanning the car, and faking it should be pretty straightforward.

While digging through this, I noticed that the VO returned by C_FA_LESEN is encoded in some fashion. I see mention of a FA_STREAM2STRUCT job that is supposed to do the decoding here, but searching turns up almost nothing. I don't actually need to know the VO, since I just need to cough it up when asked, but I assume *someone* must know how the encoding works...

Since I managed not to find a description of how the tools talk to individual ECUs anywhere (and the loopybunny site's page on the subject isn't linked), here's what I've been able to work out so far.

BMW assign specific CAN message IDs to ECUs for the purpose of addressing specific devices. There's a partial list on the loopybunny page, but I'll reproduce it here for the sake of searchability (and adjust it a bit)

0x00 JBBF, Junction Box Module
0x01 MRS, Airbag
0x40 CAS. CAS ELV. car access sytem
0x41 DWA, AntiTheft Alarm System.
0x50 SINE, Siren And Tilt Sensor.
0x56 FZD, functional roof sensor
0x60 KOMBI, Intrument Cluster,
0x64 PDC, Rear Parking Sensors
0x72 FRM, Footwell module
0x78 KLIMA, Climate control.
0xef broadcast / all-call
0xf1 D-CAN adapter

Whenever a module is talking as part of one of these conversations, it uses the CAN ID that is 0x600 + the module ID. Conversations always start with a message from the D-CAN adapter (the test system), of the form:

0x6f1: XX YY Z1 Z2 Z3 Z4 Z5 Z6
XX = ID of the module being addressed
YY = length in bytes of the command
Z1-6 = command bytes


These command bytes line up with the KWP2000 commands / subcommands listed in Tool32 jobs, which is awfully convenient.

The response from the addressed module looks like:

0x6XX: 0xf1 0x10 LL DD DD DD DD DD
XX = ID of the module responding
LL = total length of the response in bytes
DD = first 5 bytes of the response, where the first YY bytes are the same as the command, except that the first byte has bit 0x40 set. Padded with 0xff if there are less than 5 bytes in the reply.


If the response is 5 bytes or less, this is the end of the exchange. However if it's longer, the D-CAN probe will respond with:

0x6f1: XX 0x30 0x00 0x01 0x00 0x00 0x00 0x00
XX = ID of the module being asked to complete its response


The addressed module will then deliver the remainder of its response, with a sequence of messages of the form:

0x6XX: 0xf1 SS DD DD DD DD DD DD
SS = sequence number, starts with 0x21 and counts up.
DD = data bytes, padded with 0xff


As an example, here is the probe reading the VIN from CAS:

41 0:02.489.646 6f1 8 40 03 22 10 10 00 00 00 VIN read
42 0:02.513.397 640 8 F1 10 14 62 10 10 57 42 “WB”
43 0:02.514.073 6f1 8 40 30 00 01 00 00 00 00
44 0:02.514.345 640 8 F1 21 41 50 4E 37 33 35 “APN735”
45 0:02.516.107 640 8 F1 22 58 39 41 32 36 36 “X9A266”
46 0:02.518.709 640 8 F1 23 33 38 36 FF FF FF “386”