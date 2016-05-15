###Appends values to a specified array in a data file
      <?php
        include("DPDB/DPDB.php");
        $DPDB = new phpDatabase;
        
        $DPDB->database = "your_database";
        $DPDB->file_name = "file in database";
        $DPDB->Array = "array in file";
        //if you want to specify an index
        $DPDB->APPEND("array_index","array_value");
        //if you don’t specify an index a numerical index will be the default
        $DPDB->APPEND("array_value");