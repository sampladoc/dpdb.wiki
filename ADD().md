###Creates a data file, an array and adds the values specified to the array

      <?php
        include("DPDB/DPDB.php");
        $DPDB = new phpDatabase;
        $DPDB->database = "your_database";
        $DPDB->file_name = "file in database";
        $DPDB->Array = "array in file";
        //if you want to specify an index
        $DPDB->ADD(array("array_index","… more indices"),array("array_value","…more array values"));
        
      ?>