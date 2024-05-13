How to use
----------

```
<?php

// Example data
$data = array(
    "example" => "test",
    "test" => array(
        "test" => "example"
    )
);

// Load the file
require_once('application/libraries/prettyjson.php');

// Format it nicely with new lines, indentation etc.
$json = new PrettyJSON($data);

// Write to file
$file = fopen("myfile.json", "w");
fwrite($file, $json->get());
fclose($file);
```

\_\_construct($raw)
-------------------

Initialize the processing

Mixed $raw

\[String\] get()
----------------

Get the prettified JSON