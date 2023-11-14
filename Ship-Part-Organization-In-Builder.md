# Ship Part Organization In Builder

A description of how data in ESM relates to behavior of parts and menu organization in Starfield's ship builder.

## Record data

These descriptions are not exhaustive, these records can have many other properties. This section only describes the known properties that are relevant to behavior and structure of parts in the ship builder.

**COBJ -- Constructible Object**

* `CNAM - Created Object` -- a reference to a GBFM.
* `SNAM - Menu Sort Order` -- When multiple COBJ use the same value, only one of them appears in the Ship Builder menu.
* `FNAM - Category (sorted)` -- The Ship Builder tab where the new menu item appears.
* `DATA - Value` -- Purchase price.

**GBFM Generic Base Form**

* `Components \ Component # \ BFCB - Component Type [BGSPropertySheet_Component]`
  Important Properties: `ShipModuleVariant`

* `Components \ Component # \ BFCB - Component Type [BGSKeywordForm_Component]` 
  Important Keywords: `ShipModuleManufacturer...`, `ShipModPosition...`


## Basic data hierarchy

**Example of part without any flips or variants**

```
[COBJ -- Constructible Object] co_SMS_Struct_Hope_Marker_A [COBJ:00227DBE]
|
+--[CNAM - Created Object] SMS_Struct_Hope_Marker_A [GBFM:00227DC3]
   |
   + [GBFM Generic Base Form] SMS_Struct_Hope_Marker_A [GBFM:00227DC3]
     |
     + [Components\Component #\Component Data - Form Links\Linked Forms\Form #\FLKW - Keyword] SpaceshipLinkedExterior [KYWD:0000662F]
     |
     + [Components\Component #\Component Data - Form Links\Linked Forms\Form #\FLFM - Linked Form] ShipPI_SMOD_Struct_Hope_Marker_A [PKIN:00232864]
       |
       + [PKIN - Pack-in] ShipPI_SMOD_Struct_Hope_Marker_A [PKIN:00232864]
         |
         + [CNAM - Cell] PackInShipPISMODStructHopeMarkerAStorageCell [CELL:002329AE]
```
   