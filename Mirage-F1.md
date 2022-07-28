## How to use the Mirage F1 with DCS-Interface
---
###### Example for making a Fuselage bombs pushbutton
1. Launch Stream Deck
2. Launch DCS
3. Start the Mirage F1 Ready for Takeoff Instant Action Mission
4. Drag a DCS-Interface Momentary Button With Lamp onto the Stream Deck area
5. Open `C:\..\DCS World\Mods\aircraft\Mirage-F1\Cockpit\Common\clickabledata_common.lua` and `C:\..\DCS World\Mods\aircraft\Mirage-F1\Cockpit\Mirage-F1\Mirage-F1_Common\clickabledata_common_F1C.lua`
6. In DCS hover over the Fuselage bombs pushbutton (BOMB FUS) to read `Fuselage bombs pushbutton`
7. Search the files in step 5 for `Fuselage bombs pushbutton`. Here is the result: `elements["PNT-618"] = default_2_position_tumb(_("Fuselage bombs pushbutton"), 0, devices.MAIN, devCmds.Cmd594, 618, 1, {0, 1}, true, false, nil, false)`
8. In DCS-Interface, the Button ID will be `3` followed by the numbers that are after `Cmd`. In this case, the Button ID is `3594`
9. In DCS-Interface, the Device ID is `1`
10. Send Value while Pressed is `1`
11. Send Value while Released is `Disable`
12. You should be able to now press the Momentary Button and watch the Fuselage bombs pushbutton depress
13. If you want to add detection for lights, open the next menu  in DCS-Interface (Image State Change on DCS Update Settings)
14. The DCS ID for lights is *typically* the number that follows `PNT` + 1. In this case it is `619` from step 7. Refer to the `Mirage-F1CE.lua` ExportScripts file to confirm
15. Congratulations, you have made a button and its corresponding light. The knowledge of the Button ID, Device ID, and DCS ID will take you far.
16. You will notice that you cannot make the light come back up by pressing the button again. Try working around the problem by using an Incremental Input Rotary with the knowledge above. Good luck!


## Media

---
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/ef26a69e00fd31a3591457863a8730ec9f1033b5/docu/Pics/Mirage%20F1/MF1_pic01.jpg">  
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/abf9c97eb44c3cdc3d2a225ac459096402617146/docu/Pics/Mirage%20F1/MF1_pic02.jpg"> 
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/abf9c97eb44c3cdc3d2a225ac459096402617146/docu/Pics/Mirage%20F1/MF1_pic03.jpg">  
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/7d79f00891230798f95bb6a7d22fc21cda06a554/docu/Pics/Mirage%20F1/MF1_pic04.jpg"> 
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/abf9c97eb44c3cdc3d2a225ac459096402617146/docu/Pics/Mirage%20F1/MF1_pic05.jpg">  
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/d826255e9bc99e9609c09f1ecb2e05b99b270d76/docu/Pics/Mirage%20F1/MF1_pic06.jpg">
<br/>
<img src="https://raw.githubusercontent.com/asherao/DCS-ExportScripts/7fe9e8939edbb7a0681044ab71eadd55ad45fa81/docu/Pics/Mirage%20F1/MF1_pic07.jpg">

## Stream Deck IDs

---
 ID  | Description                       | Status           | Output e.g.
-----|-----------------------------------|------------------| -------------
 8000 | VOR ILS                           | Done             | VOR_ILS<br/>108.00
 8001 | TACAN                             | Done             | TACAN<br/>X 09
 8002 | Omnibearing                       | Done             | OMNI<br/>123
 8003 | VOR, ILS, OMNI                    | Done             | VOR_ILS 108.00<br/>TACAN X 09<br/>OMNI 123
 8004 | Engine                            | Done             | 3,050 RPM<br/>383 °C
 8005 | Fuel Dial                         | Done             | Fuel (L)<br/>Tot 3,816+<br/>G 1,900<br/>D 1,916
 8006 | Fuel Roller                       | Done             | Fuel (L)<br/>Tot 4,241<br/>G 1,900<br/>D 1,916
 8007 | Flight Instruments                | Done             | FLT INST<br/>00080 ft<br/>1013 mb<br/>0 fpm
 8008 | QFE Calc                          | Done             | QFE Calc<br/>Tgt 1013<br/>Alt 1013<br/>Tgt 0ft
 8009 | QFE Calc                          | Done             | mRad 000<br/>Baro 1013<br/>Tgt 1013
 8010 | Timer and Clock                   | Done             | Time<br/>C 06h00<br/>T 00m25
 8011 | UHF Channel and Freq                       | Done             | UHF<br/>CH 2<br/>245.000
 8012 | V/UHF Channel and Freq| Done             | V/UHF<br/>CH M<br/>127.500
 8013 | Radio Channels and Freqs| Done             | V/UHF (8)<br/>127.500<br/>UHF (1)<br/>245.000
 8014 | Chaff Amount                      | Done             | 30<br/>Chaff
 8015 | Flare Amount                      | Done             | 14<br/>Flare
 8016 | Countermeasure<br/>Amounts        | Done             | C 30<br/>F 14
 8017 | Countermeasure<br/>Select         | Done             | C F<br/>H ⫷ L<br/>A ⫷ A<br/>F ⫷ R<br/>F E
 8018 | Selected Mrad                     | Done             | 000<br/>Mrad
 8019 | Accelerometer                     | Done             | G 1.5<br/>MAX 2.6<br/>MIN-0.8
 8020 | Engine Relight<br/>Helper         | Done             | ❌Cutoff<br/>✅RPM<br/>✅Kts<br/>❌RESTART
 8021 | isCutoff                          | Done             | 0, else 1 if in cutoff
 8022 | HSI Repeater 1                    | Done             | HDG 214<br/>BUG 360<br/>DST 045
 8023 | HSI Repeater 2                    | Done             | HDG 214<br/>N1 214<br/>N2 360
 8024 | HSI Additional Tgt                | Done             | VECT.<br/>➤BRG 010<br/>DST 034
 8025 | Tacan Partial<br/>Button 1        | Done             | TACAN<br/>0-
 8026 | Tacan Partial<br/>Button 2        | Done             | TACAN<br/>-9
 8027 | Weapon Pushbutton<br/>isExtGon    | Done             | 0, else 1 if on or selected
 8028 | Weapon Pushbutton<br/>isMgFuson   | Done             | 0, else 1 if on or selected
 8029 | Weapon Pushbutton<br/>isCanAon    | Done             | 0, else 1 if on or selected
 8030 | Weapon Pushbutton<br/>isBombVolon | Done             | 0, else 1 if on or selected
 8031 | Weapon Pushbutton<br/>isExtDon    | Done             | 0, else 1 if on or selected
 8032 | Weapon Pushbutton<br/>isMDon      | Done             | 0, else 1 if on or selected
 8033 | Weapon Pushbutton<br/>isCanSRoQon | Done             | 0, else 1 if on or selected
 8034 | Weapon Pushbutton<br/>isBombFuson | Done             | 0, else 1 if on or selected
 8035 | Gears                             | Done             | Gear⇓<br/>⚪🔴⚪<br/>⚪🟢🟢
 8036 | Flaps Readout                     | Done             | Flap⇔<br/>⚪⚪<br/>🟢🟡
 8037 | AoA Indicator                     | Done             | AoA🔴<br/>22
 8038 | Autopilot isPAon                  | Done             | 0, else 1 if on
 8039 | Autopilot isALTon                 | Done             | 0, else 1 if on
 8040 | Autopilot isCAPon                 | Done             | 0, else 1 if on
 8041 | Autopilot isRon                   | Done             | 0, else 1 if on
 8042 | Autopilot isGon                   | Done             | 0, else 1 if on
 8043 | Depression Table<br/>Calculator   | Done             | MATRA F4<br/>320kts/-10°<br/>4,000ft<br/>65 Mrad
 8044 | Depression Table<br/>Mrad         | Done             | Mrad<br/>65
 8045 | Depression Table<br/>Dive Ange    | Done             | Dive<br/>-10°
 8046 | Depression Table<br/>Altitude     | Done             | Alt<br/>4,000ft
 8047 | Depression Table<br/>Knots        | Done             | Kts<br/>320ft
 8048 | Depression Table<br/>Weapon       | Done             | MATRA<br/>F4
 8049 | Animated FLow Indicator Helper    | Proof of Concept | 1 or 0
 8050 | Unused                      | Nothing |
 8051 | Parachute Brake Limit             | Done             | Chute<br/>🟡
 8052 | isChuteOverspeed                  | Done             | 0 if below 200kts<br/>1 if below 210kts<br/>2 if above 210kts
 8053 | Oxygen Amount Readout             | Done             | Chute<br/>🟡
 8054 | isOxyDanger                       | Done             | 0 if above 38%<br/>1 if above 13%<br/>2 if below 13%
 8055 | Max Altitude Readout              | WIP              | Ceiling<br/>MAX ✅<br/>SVC ❌
 8056 | isAltitudeMax                     | WIP              | 0 if below 50,000ft<br/>1 if below 55,000ft<br/>2 if above 55,000ft
 8057 | isAlternatorZone                  | WIP              | 0 if out of zone<br/>1 if in zone
 8058 | Economy Descent Schedule          | Done             | ECON DES<br/>RPM 6500<br/>Brake IN<br/>IAS 300kts
 8059 | Operational Descent Schedule      | Done             | OP DES<br/>RPM ~6500<br/>Brake IN<br/>0.92/450kts<br/>Path -10°
 8060 | Fast Descent Schedule             | Done             | FAST DES<br/>RPM 6500<br/>Brake OUT<br/>Dive -20°
 8061 | Letdown Descent Schedule          | Done             | LETDOWN<br/>RPM 6500<br/>Brake OUT<br/>IAS 300kts<br/>Path -10°
 8062 | isAirspeedLimit                   | Done             |0 if not limit<br/>1 if above limit
 8063 | currentAirspeed                   | Done             | IAS<br/>257 kts
 8064 | isAirspeedLimitMach               | WIP              | 
 8065 | machReadout                       | WIP              | 
 8066 | Trim Readout Tile                 | Done             | TRIM<br/>Rud 85% R<br/>Roll 1% L<br/> Pitch 30% U
 8067 | Cockpit Pressure Altitude         | Done             | Press<br/>10,500 ft
 8068 | Radar Volume Calculator           | Done             | RDR VOL<br/>NM HI/LO<br/>60 55/-14<br/>30 24/18
 8069 | Radar Angle Calculator            | Done             | RDR ANGLE<br/>5 NM<br/>5000 altΔ<br/>9°
8070 | Subsonic Climb Schedule<br/>Clean Mil Power          | Done             | SUB CLMB<br/>CLEAN MIL<br/>470/0.92
8071 | Subsonic Climb Schedule<br/>Clean Max Power           | Done             | SUB CLMB<br/>CLEAN MAX<br/>500/0.95
8072 | Subsonic Climb Schedule<br/>Fuel Tank Mil Power            | Done             | SUB CLMB<br/>TANK MIL<br/>422/0.84
8073 | Subsonic Climb Schedule<br/>Fuel Tank Max Power            | Done             | SUB CLMB<br/>TANK MAX<br/>475/0.92
8074 | Supersonic Climb Schedule           | Done             | SUPER<br/>SUB to 30K<br/>610 to 36K<br/>M1.8 to ALT
8075 | Fuel Time Remaining Calculator (unset)          | Done             | Fuel Calc<br/>Set Mrad w/<br/>10s fuel<br/>T - 00m00<br/> Fuel 2252
8075 | Fuel Time Remaining Calculator (set)          | Done             | Fuel Calc<br/>T - 02m51<br/>Rate - 15<br/>Fuel 1911<br/>00h21m13
 8076 | IFF M1                 | Done             | IFF M1<br/>42
 8077 | IFF M3A                 | Done             | IFF M1<br/>4523
 8078 | IFF M1 and M3A                 | Done             | IFF<br/>M1 42<br/>M3A 4523
 8079 | Pressure Converter (Main Altimeter)              | Done             | Pressure<br/>0950 mbar<br/>713 mmhg<br/>28.05 inhg