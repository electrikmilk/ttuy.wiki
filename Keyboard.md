## Bind Keys

To bind keys, ttuy uses [`github.com/eiannone/keyboard`](https://github.com/eiannone/keyboard), then the binding details with the struct.

```go
BindKey(key keyboard.Key, binding KeyBinding)
```

```go
type KeyBinding struct {
	descriptor string
	keyString  string
	handler    func()
}
```

### Example

```go
BindKey(keyboard.KeyCtrlC, KeyBinding{
	descriptor: "Exit",
	keyString:  "^C",
	handler: func() {
		StopPainting()
		fmt.Print("Exited.\n\n")
	},
})
```

## List Key Binds

To list keybindings, use `Hotkeys()`.

```go
Hotkeys(separator srtring)
```

This returns a styled string of the registered keybinds.

#### Example:

```go
^C Exit • ^Q Toggle highlight
```