```go
// Success
Success("Done!")

var success = "Done!"
Successf("%s", success)

// Info
Info("FYI!")
var info = "FYI!"
Infof("%s", info)

// Warning
Warn("Unable to do something!")
var warning = "Unable to do something!"
Warnf("%s", warning)

// Error
Fail("Unable to do something!")

var _, err = os.ReadDir("doesntExist")
FailErr("Label", err)

var message = "Unable to do something!"
Failf("%s", message)
```

![Output](https://user-images.githubusercontent.com/4368524/192121525-f13d53c1-3618-435d-8489-bd5862dfdda2.png)