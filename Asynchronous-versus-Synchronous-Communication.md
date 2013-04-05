# Asynchronous versus Synchronous Communication

## JavaScript to Ruby

### Windows

Under Windows the communication between JavaScript and Ruby is synchronous.

That means when you call a ruby method using `window.location = 'skp:rubyMethod'`, the javascript will wait for the ruby method to complete before proceeding with the next javascript statement.

### OSX

Under OSX it just sends the command and continues with the JavaScript without waiting - making it impossible call sequential callbacks to ruby too quickly as they will override each other.

## Ruby to JavaScript

Calling from Ruby to JavaScript using `.execute_script` is synchronous on both platforms. The method will wait for the JavaScript to finish before processing next line of ruby.

So you can do stuff like this:

**HTML**
```html
<input id="sketchupPump" type="hidden">
```

**JavaScript**
```JavaScript
function add(n1, n2)
{
  document.getElementById('sketchupPump').value = n1 + n2;
}
```

**Ruby**
```ruby
dialog.execute_script('add(2,3);')
value = dialog.get_element_value('sketchupPump')
```

The add JavaScript function will here take both arguments and add them together and put the value into a hidden input field with the id `'hidden_input'`.

# Further reading:

* http://sketchucation.com/forums/viewtopic.php?f=180&t=13394
* http://sketchucation.com/forums/viewtopic.php?f=180&t=22698
* More threads on this topic exists over at SketchUcation.