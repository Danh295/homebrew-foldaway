# homebrew-foldaway

The Homebrew tap for [foldaway](https://github.com/Danh295/foldaway): it tidies your Downloads once you're done with
them, shows you what it moved, and puts anything back. macOS only.

```
brew install danh295/foldaway/foldaway
foldaway start
brew services start foldaway
```

`brew services stop foldaway` stops the 30-minute timer. The formula builds foldaway from source.

The formula is maintained in the main repository at `packaging/homebrew/foldaway.rb` and copied here on each release;
see `packaging/homebrew/RELEASING.md` there. Report problems at https://github.com/Danh295/foldaway/issues.

The first release (v0.1.0) is not published yet; until then `Formula/` is empty.
