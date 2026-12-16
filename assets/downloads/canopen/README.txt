CVP5C CANopen object dictionary
===============================

This folder contains the CANopen object dictionary in standard exchange
formats:

- CVP5C_CANopen_ObjectDictionary.eds
- CVP5C_CANopen_ObjectDictionary.xdd
- CVP5C_CANopen_ObjectDictionary.xml

Source:

- Firmware/GE_VALVE_CAN/ObjectDictionary_CAN_Backups/2026_December

Important integration note:

The object dictionary contains entries for firmware variants and future
configurations. The CANopen Integration page of the site describes the current
delivered configuration: EV1 only, no digital outputs, and no external analog
input. For this configuration, implement the PDO and SDO objects marked as
active in that page.

Revision 2 (15 December 2026):

- 0x2105 (SYSParam): sub-indexes 3, 4 and 5 now match the firmware:
  3 = Rqst_EV1_map, 4 = Rqst_EV2_map, 5 = Dither_Freq.
  In revision 1 of the EDS and XDD files, Dither_Freq was listed on
  sub-index 3: writing the dither frequency there starts the EV1 mapping
  cycle, which drives the coil up to 100% PWM.
  DISCARD revision 1 and re-import these files in your master.
- Corrected limits: ramps 10..50000 mA/s, ZeroOffs 0..20,
  CAN_ID_TARGET_DEV 0..127.
