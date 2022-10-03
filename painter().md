`painter()` is an internal **ttuy** function for printing updatable text.

For example, `Menu()` uses `painter()` to display a menu of options and sends updates when a new option has been selected.

## Usage

```go
var lastText string
painter(func() (template string) {
    var text = "Text"
    if text != lastText {
        template = text
        lastText = template
    } else {
        template = lastText
    }
})
```

`painter()` intelligently updates the content printed, it checks to make sure each line it prints has actually changed, the line count of the content can change to have more or fewer lines and it will adapt, it will make room for longer lined content, and replace longer content with shorter lined content.

It continues printing the content to the screen until `stopPainting()` is called.

It is currently used by [`Menu()`](https://github.com/electrikmilk/ttuy/blob/main/menu.go), [`Viewport()`](https://github.com/electrikmilk/ttuy/blob/main/viewport.go), and [`Prompt()`](https://github.com/electrikmilk/ttuy/blob/main/prompt.go).

Read [`painter.go`](https://github.com/electrikmilk/ttuy/blob/main/painter.go) to learn more.