## Background
`doing` is a CLI tool for keeping track of what you're doing. This is `do`, a slim-downed version with a few extra features.

### Motivation
This is an exercise in refactoring and object-oriented programming.

## Technical Structure
There are three main objects. A `Taskpaper`, a `Do`, and a `Storage`.

### `Do::Cmd`
- Has knowledge of the `.dorc`
- This is where I compose all the other classes.

### `Do::Config`
- Has knowledge of the `.dorc`
- `#read`
- `#init` (creates file)

### `Do::Query`
- Has knowledge of the `.dorc`
- Takes in a Do::Paper, and does the more complex queries that are not simple "find this in the paper".
  - For expample, "find all the entries from yesterday" belongs here. "find section X" belongs in Taskpaper.

### `Do::Formatter`
- Has knowledge of the `.dorc`
- Takes a query result, and returns something formatted for the command line (or whatever was requested)

### `Do::Paper`
- Has knowledge of the `.dorc`
- Mostly wraps a Taskpaper, but holds all the formatting sugar like `autotag` and such.
- Concept of 'All', 'Currently', 'Meanwhile', 'Later', 'Archive'
- `#tag`
- `#format_title` (with tags and dates and such)
```ruby
class Do::Paper < Taskpaper
  def new_entry
    super(format_title(title))
  end
  def format_title(title)
    autotag(title)
  end
end
```

### `Taskpaper`
- Has **no** knowledge of the `.dorc`
  - Does have its own config for things like `date_format`
- `#to_structure` (turns plaintext into a structure)
- `#to_s` (turns a structure into plaintext)
- `#section_add`, `#section_find`, `#sectionify`
- `#entry_add`, `#entry_find`, `#entryify`
- `#tag_add`, `#tag_find`
- `#note_add`
- `Taskpaper::Outline`, `Taskpaper::Task`, `Taskpaper::Note`, `Taskpaper::Project`

### `Storage::Local`
- Has **limited** knowledge of the `.dorc`
  - Specifically, just where the `do_file` is to be located
- `#read` (whole file)
- `#write` (whole file)
- `Storage::Quiver`

```ruby
Storage::Local.write(Taskpaper.rendered)
```
### `Cmd`
- `#fork_editor` (writes to a temp file, then reads that file and returns that)

### `Time`
- `#chronify` (takes a string and returns a date for backdating)
- `#chronify_qty` (takes a string and turns it into seconds)

## Resources
The `TaskPaperRuby` project has some nice implementations of a Ruby way of parsing/manipulating a TaskPaper.
- [TaskpaperDocument](https://github.com/mattgemmell/TaskPaperRuby/blob/master/src/taskpaperdocument.rb)
- [TaskpaperItem](https://github.com/mattgemmell/TaskPaperRuby/blob/master/src/taskpaperitem.rb)