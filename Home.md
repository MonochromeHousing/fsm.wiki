For testing the effects of this repo's changes to the main looplab branch, the following script was used:

```
package main

import (
    "github.com/MonochromeHousing/fsm" // the fsm library fork
    "context" // the fsm library uses this
    "fmt"
)

func main () {
    theFSM := fsm.NewFSM(
        "INITIAL_STATE",
        fsm.Events{
            {Name: "theEvent", Src: []string{"INITIAL_STATE"}, Dst: "INITIAL_STATE_"},
            {Name: "theEvent_", Src: []string{"STATE1"}, Dst: "STATE2"},
        },
        fsm.Callbacks{
            "INITIAL_STATE": func(_ context.Context, e *fsm.Event) {
                fmt.Println("INITIAL STATE's callback got called!")
            },
            "theEvent": func(_ context.Context, e *fsm.Event) {
                fmt.Println("theEvent callback got called!")
            },
            "before_theEvent": func(_ context.Context, e *fsm.Event) {
                fmt.Println("before_theEvent callback got called!")
            },
            "leave_INITIAL_STATE": func(_ context.Context, e *fsm.Event) {
                fmt.Println("leave_INITIAL_STATE callback got called!")
            },
            "leave_state": func(_ context.Context, e *fsm.Event) {
                fmt.Println("leave_state callback got called!")
            },
            "enter_INITIAL_STATE": func(_ context.Context, e *fsm.Event) {
                fmt.Println("enter_INITIAL_STATE callback got called!")
            },
            "enter_state": func(_ context.Context, e *fsm.Event) {
                fmt.Println("enter_state callback got called!")
            },
            "after_theEvent": func(_ context.Context, e *fsm.Event) {
                fmt.Println("after_theEvent callback got called!")
            },
            "after_event": func(_ context.Context, e *fsm.Event) {
                fmt.Println("after_event callback got called!")
            },
        },
    )
    err := theFSM.Event(context.Background(), "theEvent") // Check that various callbacks are called due to this self-transition
    //err = theFSM.Event(context.Background(), "theEvent_") // Check that this event throws an error since it does not lead to/from our state
    if err != nil {
        fmt.Println(err)
    } else {
        fmt.Println("OK")
    }
}
```

All possible callback formats are tested. All of them print successfully.

Note that the callbacks for `theEvent` and `after_theEvent` clash, and `INITIAL_STATE` clashes with `enter_INITIAL_STATE`, meaning that if you run this script, one or the other but not both will print. You may get `theEvent` instead of `after_theEvent`, or the reverse, and similar for `INITIAL_STATE` and `enter_INITIAL_STATE`. The same phenomenon occurs in the main looplab branch, so this behaviour is not a result of the changes of this repo. If only one of them is defined, that one will always run successfully.