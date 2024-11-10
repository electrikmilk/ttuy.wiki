## Bind Keys

To bind keys, ttuy uses [`github.com/eiannone/keyboard`](https://github.com/eiannone/keyboard), then the binding details with the struct.

```go
BindKey(key keyboard.Key, binding KeyBinding)
```

```go
// KeyBinding describes a key binding to an action.
type KeyBinding struct {
	// Description of what the handler will do.
	descriptor string

	// Representation of key (e.g. ^C).
	keyString string

	// Called when the key is pressed.
	handler func()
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

## Print Key Bindings

To list keybindings, use `PrintKeyBindings()`.

```go
PrintKeyBindings(separator string)
```

This returns a styled string of the registered key bindings.

### Example

```go
^C Exit • ^Q Toggle highlight
```