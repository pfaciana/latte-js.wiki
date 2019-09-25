continue} leaves the current iteration and begins with the next iteration. It may be inside [{foreach}](https://github.com/pfaciana/latte-js/wiki/foreach), [{section}](https://github.com/pfaciana/latte-js/wiki/section), [{for}](https://github.com/pfaciana/latte-js/wiki/for) and {while} tags.

    {$colors = [white=>'#FFF', black=>'#000', blue=>'#00F', green=>'#0F0', red=>'#F00']}

    {foreach $colors as $color_name => $color_code}
        {if $color_name == "white"}  {* skip this iteration *}
            {continue}
        {/if}
        <span style="color:{$color_code}">{$color_name}</span>
    {/foreach}

see also {continue} in [PHP Smarty documentation](http://www.smarty.net/docs/en/language.function.foreach.tpl#foreach.construct.continue)