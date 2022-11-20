ttuy uses [eiannone's keyboard package](https://github.com/eiannone/keyboard) to respond to key events.

ttuy exposes a generic use of this package `ReadKeys()`.

### `ReadKeys(InputCallback)`

You must provide an `InputCallback`:

`type InputCallback func(key any)`

## Example usage

```go
go ReadKeys(func(key any) {
	switch key {
	case keyboard.KeyCtrlC:
		StopPainting()
	case keyboard.KeyArrowUp:
		// ...
	case keyboard.KeyArrowDown:
		// ...
	}
})
```