### playerData
 - slot-[int]:
   - uuid:
     - type: `varchar(32)`
     - primary: `true`
   - data:
     - type: `varchar`
     - default: `[]`
 - registeredPlayers:
   - uuid:
     - type: `varchar(32)`
   - name:
     - type: `varchar(32)`
   - online:
     - type: `varchar`

### inventories
 - slot-[int]:
   - uuid:
     - type: `varchar(32)`
     - primary: `true`
   - nbt:
     - type: `blob`