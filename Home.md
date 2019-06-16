**Welcome to the foreach wiki!**

fe() (ForEach) is a simple way to display the content of an (multidimensional) array or also normal variables.
Clone or download the repository and inlcude the file fe.php and you're ready to go!

Here is an example of what you get:

    <?php
    include('path-to-file/fe.php');
    
    $myArray = array(
        'default array entry',
        'lorem',
        'ipsum',
        'multi-1' => array(
            'a key' => 'a value',
            'multi-2' => array(
                'another key' => 'another value'
            )
        ),
        'multi-3' => array(
            'a key' => 'a value',
            'multi-4' => array(
                'another key' => 'another value'
            )
        )
    );
    
    echo fe($myArray);
    
    ?>

This will show you the following HTML table:
[[https://github.com/WebDevels-de/foreach/blob/master/foreach.png|alt=fe()]]

If you are using bootstrap and tooltips are active, you'll also get a tooltip on hoovering the table rows.

Have fun with this simple but effective script! It helped me a lot of times and still doing it!
