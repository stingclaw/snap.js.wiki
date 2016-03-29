Here is an exhaustive list of each function that SnapJS provides. For the condensed version, check out the [short version](http://github.com/stingclaw/snap.js/wiki/Functions-(Short)).

### char

The `char` function is similar to JavaScript's `substring`, except it provides one character and is not a method. It takes two parameters, a string to parse, and the location inside the string. For example:

    var firstChar = char('Hello World', 0);

`firstChar` in this case is 'H', character 0 in the string 'Hello World'.

### name

The `name` function is a short version of getting the jQuery selector with the `name` attribute. It returns a jQuery selector.

    var title = name('title');

### ph

The `ph` function gets or sets the placeholder text from a `name` selector. The `name` function is built into it, so something like the following would not return the correct value:

    var placeholderText = ph(name('title'));

However, the following would:

    var placeholderText = ph('title');

The `ph` function achieves the same functionality as the following, written in plain jQuery:

    var placeholderText = $('[name=title]').attr('placeholder');

### val

The `val` function has not been implemented yet in v0.4, but will do the same as the `ph` function but with the `val` attribute.

### selectify

This function fills a select menu with options from an object or an array. For example, you could have an array of values and make a select menu with them:

    var values = ['Foo', 'Bar', 'Baz', 'Qux', 'Norf']
    selectify(values, name('myMenu'));

The menu named 'myMenu' would then look like this:

    <select name='myMenu'>
        <option val='Foo'>Foo</option>
        <option val='Bar'>Bar</option>
        <option val='Baz'>Baz</option>
        <option val='Qux'>Qux</option>
        <option val='Norf'>Norf</option>
    </select>

The second parameter in the `selectify` function can take any valid jQuery/SnapJS selector.

For the first parameter, you can also use an object:

    var values = {
        'Foo': 'Bar',
        'Baz': 'Qux'
    };
    selectify(values, 'myMenu');

`myMenu` takes the object keys and fills that into the `val` attribute of each option. The respective value of each key is filled into the displayed text inside each `<option>` tag.

### lorem

This method fills a selector with a certain number of Lorem Ipsum filler paragraphs (if no parameter is given, it will fill with one paragraph), such as the following:

    $('div').lorem(3);

It can also be added as an attribute in an element:

    <div lorem="3"></div>

Both examples achieve the same effect, the latter without JavaScript.