 ---
uid: SatOps_2.0.1
---

# SatOps 2.0.1

> [!NOTE]
> This version requires:
>
> - DataMiner 10.6.11/10.7.0 or higher.
> - [MediaOps Plan 2.0.0](xref:MediaOps_Plan_2.0.0) or higher.

## Changes

### Fixes

#### Satellite Scheduling: Slot size options could include deprecated transponders [ID 47532]

The slot size options in Satellite Scheduling could include sizes from plans linked to deprecated transponders. A slot size now appears only if it is available from a plan on an active transponder.

#### Satellite Scheduling: Transponder slot names could be missing in MediaOps Plan [ID 47533]

When a transponder slot was assigned in Satellite Scheduling, the resource name in the corresponding MediaOps Plan job could show empty parentheses. SatOps now passes the slot name to MediaOps Plan, so the job displays "T-01 (C12)" instead of "T-01 ()".

#### Satellite Scheduling: Confirmed bookings could fail to move to a free transponder slot [ID 47534]

Moving a confirmed booking to a free slot on another transponder could fail if the booking's original frequency range was already in use on the destination transponder. Satellite Scheduling now checks the frequency range of the selected slot instead.
