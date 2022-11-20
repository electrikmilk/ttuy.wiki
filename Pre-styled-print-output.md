```go
// Success
ttuy.Success("Done!")

var success = "Done!"
ttuy.Successf("%s", success)

// Info
ttuy.Info("FYI!")
var info = "FYI!"
ttuy.Infof("%s", info)

// Warning
ttuy.Warn("Unable to do something!")
var warning = "Unable to do something!"
ttuy.Warnf("%s", warning)

// Error
ttuy.Fail("Unable to do something!")

var _, err = os.ReadDir("doesntExist")
ttuy.FailErr("Label", err)

var message = "Unable to do something!"
ttuy.Failf("%s", message)
```

![Output](https://user-images.githubusercontent.com/4368524/192121525-f13d53c1-3618-435d-8489-bd5862dfdda2.png)