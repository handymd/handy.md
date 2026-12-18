# handy:// links

Links to a note, or that open, search, make and add to notes. They work on a device with handy.md. Percent-encode the values.

| Link | What it does |
|---|---|
| `handy://note/Journal/2026-12-08.md` | Opens the note at that path in the library. `#Heading` after it goes to a heading |
| `handy://open?note=Weekly%20plan` | Opens a note by its title, alias or file name. `&heading=…` goes to a heading |
| `handy://new?title=…&text=…&tags=a,b&folder=…` | Makes a note. A name that is taken gets a new one, and nothing is written over |
| `handy://new?template=Meeting%20Notes&title=…` | Makes a note from a template, which is part of the Lifetime version. Without it, makes the note with no template |
| `handy://append?note=…&text=…&heading=…` | Adds text to the end of a note, or of one heading's section |
| `handy://search?q=…` | Shows a search |
| `handy://tag/work/projects` | Shows the notes with a tag |

`show=no` on `new` or `append` writes the file without bringing up a window.

On a Mac, to open one from a shell:

```bash
open "handy://append?note=Inbox&text=-%20%5B%20%5D%20Call%20the%20plumber&show=no"
```

- `new` and `append` change the user's library. Do it when they asked for it, and say what you wrote.
- A link can't overwrite, rename, move or delete a note, and it gives nothing back. For those, connect the MCP server.
- For apps that chain steps, each action is also `handy://x-callback-url/new?…&x-success=…&x-error=…`.
