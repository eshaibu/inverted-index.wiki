## Inverted Index 1.0.0 Release Notes

This application was designed to allow for full-text searches of **JSON** file(s). It takes in a JSON array of text objects, creates an index from the array and allow users to search for words contained in the array.

### Features
* Users should be able to click an 'Upload File' to upload one or more book files with the format below:
```
[
  {
    "title": "Alice in Wonderland",
    "text": "Alice falls into a rabbit hole and enters a world full of imagination."
  },
  {
    "title": "The Lord of the Rings: The Fellowship of the Ring.",
    "text": "An unusual alliance of man, elf, dwarf, wizard and hobbit seek to destroy a powerful ring."
  }
]
```

* Users should be able to click a 'Create Index' button to create index of a selected file uploaded
* Users should be able to search for words through files that have been indexed

### Reviewers
* [Faical Tchirou](https://github.com/ftchirou)
* [Oreoluwa Agunbiade](https://github.com/fandela-oagunbiade)
* [Enogwe Victor](https://github.com/andela-venogwe) 

