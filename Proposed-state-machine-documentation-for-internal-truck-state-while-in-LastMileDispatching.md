Please comment on this state diagram.<br><br>
The legend is:
* Square = state entry
* Circle = can exit from this state
* Black text = truck physical actions
* Blue text = message sent by AHS
* Green = message sent by LMD

This state machine does not cover all LMD messaging, only those that impact the internal truck state through its journey in the LMD.  These states are not exposed (they might be once we decide to re-sync on a connection...)
> Please notice that when the truck in in an exception, it does not affect this state machine as the truck remains in the same state, but it's just "paused" until the exception is resolved or that the truck quits..

<br><br><br>
![LastMileDispatching-Truck-StateMachine V1 drawio](https://github.com/open-autonomy/spot/assets/16707386/f5de58c1-47b8-4112-8c75-e22cc3f5d959)

