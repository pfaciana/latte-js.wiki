### Latte.prototype.ldelim / Latte.prototype.rdelim

You can change default delimiters _{_ and _}_ assigning **Latte.prototype.ldelim** and **Latte.prototype.rdelim**

    <script>

        Latte.prototype.ldelim = '<!--{';
        Latte.prototype.rdelim = '}-->';

        var tpl = new Latte('{$foo}:<!--{$foo}-->', {ldelim: '<!--{', rdelim: '}-->'}); //Or they can be passed locally and they would override delimiters passed by prototype.

        tpl.fetch({foo:'bar'});  //will return '{$foo}:bar'

    script>

see also [Escaping Smarty Parsing in PHP Smarty documentation](http://www.smarty.net/docs/en/language.escaping.tpl) and [Latte.prototype.auto_literal](https://github.com/pfaciana/latte-js/wiki/auto_literal) 