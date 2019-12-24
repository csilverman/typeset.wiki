This describes how I'm organizing files and code within Typeset.

## File structure

```
 assets
  └ fonts
  └ scss
```

### Local font files

Font files go in /fonts. They should have their own subfolder, named the same as each font file itself.

```
 fonts
  └ cygnito-mono
     └ cygnito-mono.eot
     └ cygnito-mono.svg
     └ cygnito-mono.ttf
```

It might be more organized to collect families into folders also, but that makes it a more complicated as far as the mixin I'm using to generate font-face rules, so for now, I'm keeping all fonts in the same directory, whether they're part of a family or not. 

```
 fonts
  └ cygnito-mono
     └ cygnito-mono.eot
     └ cygnito-mono.svg
     └ cygnito-mono.ttf
  └ boldine-regular
     └ boldine-regular.eot
     └ boldine-regular.svg
     └ boldine-regular.ttf
  └ boldine-semi-rounded
     └ boldine-semi-rounded.eot
     └ boldine-semi-rounded.svg
     └ boldine-semi-rounded.ttf
```
