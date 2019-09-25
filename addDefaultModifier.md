### addDefaultModifier(modifiers)

Add a modifier to implicitly apply to every variable in a template unless a variable has the _nofilter_ flag.

modifiers is a string or array of strings

    Latte.prototype.addDefaultModifier('escape');  //global modifier for every instance of Latte

    var t = new Latte(...);

    t.addDefaultModifier(["regex_replace:'/bar/':'buh'", 'upper']);
            //modifiers for this instance only (applied AFTER global modifiers)

    t.fetch(...);

in template :

    {$foo = '<b>bar</b>'}
    {$foo}
    {$foo nofilter}

output :

    &LT;B&GT;BUH&LT;/B&GT;
    <b>bar</b>

see also [registerFilter](https://github.com/pfaciana/latte-js/wiki/registerFilter)