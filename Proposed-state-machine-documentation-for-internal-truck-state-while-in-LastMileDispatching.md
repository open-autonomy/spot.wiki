Please comment on this state diagram.<br><br>
The legend is:
* Square = state entry
* Dot = can exit from this state
* Black text = truck physical actions
* Blue text = message sent by AHS
* Green = message sent by LMD

This state machine does not cover all LMD messaging, only those that impact the internal truck state through its journey inside the LMD.  These states are not exposed (they might be once we decide to re-sync on a connection...)
> Please notice that when the truck is in an exception, it does not affect this state machine as the truck remains in the same LMD state, but it's just "paused" until the exception is resolved or that the truck quits LMD..

<br><br><br>
![LastMileDispatching-Truck-StateMachine V1 1 drawio](https://github.com/open-autonomy/spot/assets/16707386/820106e6-482b-46d6-a300-a749e29cb0f1)

