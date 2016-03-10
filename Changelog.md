# Changelog

## 0.0.7

- Fix some issues with relative paths in the screenshots. Now they should show up whatever you use, relative or absolute paths

## 0.0.6

- Change how the screenshots are referenced, now it just takes the data from the metadata.

## 0.0.5

- Move inline CSS to a file, and use (tricky) CSS to show the screenshot. All this, because jenkins default configuration doesn't allow JS.

- Don't show images if they don't exist.

## 0.0.4

- Use `example.metadata` to pass the screenshot path


## 0.0.3

- Remove a require that basically broke the formatter

## 0.0.2

- Use a branch from jeweler (PR merge pending), so it works with 2.3.0