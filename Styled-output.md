## Styled Output

```go
ttuy.Style("Text", ttuy.Bold, ttuy.Green) // returns string
```

<img width="240" alt="Screen Shot 2022-09-23 at 14 06 15" src="https://user-images.githubusercontent.com/4368524/192031417-28a22355-fc20-49eb-913a-dcb90155ff07.png">

## Pre-styled output

![Output](https://user-images.githubusercontent.com/4368524/192121525-f13d53c1-3618-435d-8489-bd5862dfdda2.png)

### Success message
```go
// Success
ttuy.Success("Done!")

var success = "Done!"
ttuy.Successf("%s", success)
```

### Info message
```go
// Info
ttuy.Info("FYI!")
var info = "FYI!"
ttuy.Infof("%s", info)
```

### Warning message
```go
// Warning
ttuy.Warn("Unable to do something!")
var warning = "Unable to do something!"
ttuy.Warnf("%s", warning)
```

### Error messages
```go
// Error
ttuy.Fail("Unable to do something!")

var _, err = os.ReadDir("doesntExist")
ttuy.FailErr("Label", err)

var message = "Unable to do something!"
ttuy.Failf("%s", message)
```

## Banners

### Small Banner

`Banner(message)` returns a banner around `message` made of # signs.

```go
Banner("Title")
```

<img width="771" alt="Screenshot 2023-03-11 at 23 12 18" src="https://user-images.githubusercontent.com/4368524/224523920-1729a4d3-b99e-47ba-96c4-6f1b3d41761a.png">

### Big Banner

`BigBanner(message)` returns a box around `message` made of # signs.

```go
BigBanner("Title")
```

<img width="771" alt="Screenshot 2023-03-11 at 23 12 13" src="https://user-images.githubusercontent.com/4368524/224523916-f47c5c8f-7e16-47f1-bd79-6b0c04e3b697.png">

Both banners are the width of the terminal window.